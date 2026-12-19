# 碰撞体

> **跟着做的里程碑：** 角色盒子碰撞体对齐瓦片地面；向下的地面射线稳定地挡住跳跃。

**本节你会学到：**

- 在实体上制作二维和三维碰撞体组件。
- 理解从组件到运行时碰撞体数组的烘焙管线。
- 为横版关卡烘焙瓦片碰撞网格。
- 用物理查询做玩法上的着地检测和重叠检测。

## 1. 我们要解决的问题

物理模拟吃的是**扁平的碰撞体数组**，不直接读 ECS 组件。Afire 每次 Simulate 都用一条**烘焙管线**重建这些数组：盒子、圆、瓦片网格、三维图元。材质调节接触响应；查询回答玩法问题（着地了吗？捡到了吗？），不必把整套动力学再推进一步。

你会给角色和瓦片地图挂上碰撞体，调材质，再用调试绘制核对它和精灵是否对齐。

里程碑：角色盒子碰撞体的脚底对齐瓦片地面；地面射线能稳定地控制跳跃。

## 1b. 概念深挖 — 碰撞体烘焙策略

### 从 ECS 组件到扁平碰撞体数组

模拟从不直接读 `BoxCollider2DComponent`。每一帧，`ColliderBakePipeline2D::Rebuild` 遍历活动实体，跑已注册的策略：

```cpp
// src/afire/physics/colliders/ColliderBakePipeline2D.cpp
void ColliderBakePipeline2D::Rebuild(
        GameWorld& world, const float cellWorldSize,
        Array<Collider2D>& outColliders, SpatialHashGrid2D& outGrid) {
    outColliders.Clear();
    outGrid.SetCellSize(cellWorldSize);
    ColliderBakeContext2D context{outColliders, outGrid};
    world.ForEachActiveGameObject([&](GameObject* object) {
        for (each registered strategy) {
            if (strategy.Contributes(*object)) {
                strategy.Bake(*object, context);
            }
        }
    });
}
```

每种策略管一种组件：盒子、圆、瓦片网格。它们发出世界空间的 AABB，带上类别位和材质索引。

### 策略模式让 Simulate 保持通用

要加 `PolygonCollider2DComponent`，就新增一个 `IColliderBakeStrategy2D` 并注册，不必改接触求解循环。瓦片策略把实心格展开成许多静态盒子；角色盒子策略读取局部偏移加上实体的世界矩阵。

### 查询复用同一份烘焙网格

`PhysicsQueries2D` 和模拟共用宽相格子尺寸。着地检测和重叠测试查询的是模拟开始时重建的**同一份**碰撞体数组，射线不必再烘焙一遍。

## 2. 核心概念

### 碰撞体组件和烘焙后的碰撞体

制作时用 ECS 组件：`BoxCollider2DComponent`、`CircleCollider2DComponent`、`TilemapCollider2DComponent`、`BoxCollider3DComponent` 等。模拟用的是每步重建的扁平 `Collider2D` / `Collider3D` 数组。**烘焙管线**把组件变成运行时碰撞体，带上世界空间 AABB、类别、触发器标志和材质索引。

在检查器里改组件，下一次 Simulate 重建就会用上。不需要手动按“重新烘焙”。

### 二维基本形状

盒子和圆碰撞体在局部空间里带偏移和尺寸；烘焙时再套上实体变换。动态刚体必须配对刚体组件，并且至少有一个形状。没有碰撞体的动力学体会被积分器跳过。

盒子半长要对齐精灵看得见的脚底。横版手感更多取决于碰撞体，而不是网格包围范围。

### 瓦片碰撞烘焙

`TilemapCollider2DComponent` 把可走或被挡住的格子展开成许多轴对齐盒子。对横版关卡来说，这比每个格子生成一个实体更划算。`TilemapCollisionBake` 把归一化的格子角点经瓦片实体的世界矩阵变到世界空间，给每个实心格做一个世界空间 AABB，再把盒子碰撞体追加进烘焙上下文。

翻转和旋转标志会在投影到世界之前调整归一化角点。翻转后的碰撞必须和第十一部分里翻转后的渲染格子一致，否则角色会在区块边界被看不见的凸沿卡住。

### 物理材质

`PhysicsMaterial2DComponent` / `PhysicsMaterial3DComponent` 存摩擦、恢复系数和合成方式。接触求解器在撞击时读这些参数。地面、冰面、橡皮球可以分别调。PhysicsBallThrow3DDemo 写明了刚体材质和表面材质之间的恢复系数合成规则。

### 物理查询

`PhysicsQueryWorld2D` 重建静态宽相，并提供射线、圆重叠、AABB 重叠，不必跑完整动力学。横版跳跃每帧用一条很短的**向下着地射线**。

查询层遮罩和模拟用同一套 `CollisionFilter2D::ShouldCollide` 规则。“什么挡住移动”和“射线打中什么”才会一致。

| 需求 | API | 要跑动力学吗？ |
|------|-----|-----------|
| 着地检测 | RaycastStatics | 否 |
| 拾取重叠 | OverlapCircleStatics | 否 |
| 移动并碰撞 | Simulate2D | 是 |

### 传感器和实体

触发碰撞体参与重叠查询和触发信号，但默认不该挡住运动，除非设计上故意用实体触发器。`PhysicsQueryFilter2D::hitTriggers` 和 `hitSolids` 把着地检测和拾取扫描分开。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### ColliderBakePipeline2D/3D 的策略注册表

**概念：** 碰撞体组件和烘焙后的碰撞体

**决策：** ColliderBakePipeline2D/3D 的策略注册表

**原因：** 每种形状注册一个 IColliderBakeStrategy；Rebuild 遍历所有活动对象。

**在 Afire 中：** `ColliderBakePipeline2D::Rebuild`

### 组件局部偏移加半长

**概念：** 二维基本形状

**决策：** 组件局部偏移加半长

**原因：** 方便美术制作；烘焙时再套世界矩阵。

**在 Afire 中：** `BoxCollider2DComponent` / `CircleCollider2DComponent` 头文件

### TilemapCollisionBake 模块

**概念：** 瓦片碰撞烘焙

**决策：** TilemapCollisionBake 模块

**原因：** 从瓦片层生成静态网格，大地图上对宽相友好。

**在 Afire 中：** `src/afire/physics/TilemapCollisionBake.cpp`

### PhysicsMaterial2D/3D 组件

**概念：** 物理材质

**决策：** PhysicsMaterial2D/3D 组件

**原因：** 按实体调节；求解器在接触时读取。

**在 Afire 中：** 投球演示里地面上的 `PhysicsMaterial3DComponent`

### PhysicsSubsystem 上的 PhysicsQueryWorld2D

**概念：** 物理查询

**决策：** PhysicsQueryWorld2D 挂在 PhysicsSubsystem 上

**原因：** 和模拟宽相共用格子尺寸。

**在 Afire 中：** `include/afire/physics/PhysicsQueries2D.hpp`

### 烘焙输出里的碰撞体触发标志

**概念：** 传感器和实体

**决策：** 烘焙输出里带碰撞体触发标志

**原因：** 模拟和查询对过滤位的理解一致。

**在 Afire 中：** `PhysicsQueryFilter2D` 结构体

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/physics/colliders/ColliderBakePipeline2D.cpp`
- `src/afire/physics/TilemapCollisionBake.cpp`
- `include/afire/physics/PhysicsQueries2D.hpp`
- `include/afire/ecs/components/physics/2d/TilemapCollider2DComponent.hpp`

### 第 1 步 — 读烘焙管线的 Rebuild

策略遍历活动对象；每个 Contributes 加 Bake 都会追加碰撞体。

*ColliderBakePipeline2D::Rebuild*

```cpp
// src/afire/physics/colliders/ColliderBakePipeline2D.cpp (lines 21–41)
void ColliderBakePipeline2D::Rebuild(
        GameWorld& world, const float cellWorldSize,
        Array<Collider2D>& outColliders, SpatialHashGrid2D& outGrid) {
    outColliders.Clear();
    outGrid.Clear();
    outGrid.SetCellSize(cellWorldSize);
    ColliderBakeContext2D context{outColliders, outGrid};
    world.ForEachActiveGameObject([&](GameObject* object) {
        for (std::size_t i = 0; i < strategies.GetSize(); ++i) {
            const IColliderBakeStrategy2D& strategy = *strategies[i];
            if (strategy.Contributes(*object)) {
                strategy.Bake(*object, context);
            }
        }
    });
}
```

### 第 2 步 — 看瓦片角点如何变成世界 AABB

格子角点经世界矩阵变换，得到碰撞盒子。

*局部瓦片点到世界 AABB*

```cpp
// src/afire/physics/TilemapCollisionBake.cpp (lines 28–58)
void LocalTilePointToWorld(
        const Matrix4& worldMatrix, const float tileWorldSize,
        const std::uint32_t tileX, const std::uint32_t tileY,
        const Vector2& normalized, Vector4& outWorldH) noexcept {
    const float lx = (static_cast<float>(tileX) + normalized.x) * tileWorldSize;
    const float ly = (static_cast<float>(tileY) + normalized.y) * tileWorldSize;
    outWorldH = worldMatrix * Vector4(lx, ly, 0.0F, 1.0F);
}
```

### 第 3 步 — 给横版角色加上 BoxCollider2D

尺寸对齐精灵脚底，并配上动态的 Rigidbody2DComponent。

### 第 4 步 — 在地图实体上烘焙瓦片

把 `TilemapCollider2DComponent` 加到第十一部分的瓦片实体上，和负责渲染的 `TilemapComponent` 是同一个实体。

### 第 5 步 — 调落地材质

角色和地面接触的恢复系数调低，减少平台落地时的弹跳。

### 第 6 步 — 着地检测射线

```cpp
PhysicsQueryFilter2D filter{};
filter.hitSolids = true;
filter.hitTriggers = false;
// short downward ray; gate jump on hit
```

射线长度要和角色胶囊半径匹配。太短的话，斜坡边缘会漏掉地面。

### 第 7 步 — 调试绘制碰撞体轮廓

可选的线段遍叠出 AABB。关卡几何定稿之前，先比较脚底是否对齐。

### 第 8 步 — 三维球的材质

*地面物理材质的恢复系数*

```cpp
// src/afire/demo/PhysicsBallThrow3DDemo.cpp (lines 48–51)
ground->AddComponent<Afire::BoxCollider3DComponent>(Afire::Vector3{hx, hy, hx}, Afire::Vector3{0.0F, hy, 0.0F});
ground->AddComponent<Afire::Rigidbody3DComponent>(Afire::RigidbodyBodyType3D::Static, 1.0F);
ground->AddComponent<Afire::PhysicsMaterial3DComponent>(0.62F, 0.48F, 0.58F);
```

## 5. 和引擎其余部分的关系

**第十一部分**的瓦片地图提供渲染网格；同一个实体上挂 TilemapCollider2D。**第十三部分**在场景快照里序列化碰撞体尺寸。**第十五部分**的脚本可以通过互操作暴露射线辅助函数。BroadPhase2DDemo 用烘焙输出压测大量静态碰撞体。

空格子不产生碰撞体。导出美术时要把洞标成空，不要标成看不见的碰撞格。

## 6. 易错点与调试

- **碰撞体比精灵小** — 脚底会看起来悬空，或者穿进去。
- **改完瓦片忘了重新烘焙** — 在下次完整重载之前可以穿墙。
- **传感器和实体搞混** — 触发器不该挡路，除非设计上就是要挡。
- **查询遮罩对不上** — 射线忽略了地面层的位，跳跃永远开不了。
- **三维盒子没对准网格中心** — BoxCollider3DComponent 的偏移参数写错了。

**调试流程：** Simulate 之后调试绘制碰撞体 AABB。比较精灵脚底 Y 和碰撞体底边 Y，调整碰撞体偏移，直到三者相差在 2 像素以内。

## 7. 练习

1. 用调试绘制把盒子碰撞体对齐精灵脚底，截图确认叠合误差在 2 像素内。
2. 用地面射线控制跳跃；每一帧在空中时记录射线命中距离。
3. 比较恢复系数 0.2 和 0.9 的球；三次弹跳后测量最高点。
4. 统计 32×32 实心瓦片区域里烘焙出的碰撞体数量，并报告 RebuildStatics 的毫秒数。
5. 放一枚触发器金币，确认重叠信号会触发，同时不挡住角色的水平移动。

## 小结

碰撞体是 ECS 组件，每个物理步烘焙成运行时数组。Afire 支持基本形状、瓦片网格、材质，以及和模拟共用宽相设置的查询 API。

---

下一章：[同步变换](04-physics-render-chi.md)。
