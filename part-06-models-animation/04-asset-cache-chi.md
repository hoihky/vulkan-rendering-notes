# 资源缓存

> **跟着做的里程碑：** 十个相同道具共享同一个缓存里的 Mesh 指针；磁盘只读一次。

**本章你会学会：**

- 说明 GameWorldAssetCache 的映射类型和路径键。
- 在多个实体之间安全地共享 Mesh 和 SkinnedGltfAsset。
- 用 Register* API 做异步或编辑器驱动的预加载。

## 1. 我们要解决的问题

每个实例都重新加载同一块石头，既浪费 I/O，又在 CPU 上复制内存。没有缓存的话，五十个道具引用同一个 `.glb`，文件会被解析五十次，堆也会被切碎。

跟着做：经 `GameWorld` 把同一份 glTF 加载两次，确认指针相等，再用不同变换生成很多实例。

### 给初学者的资源缓存

没有缓存时，生成 50 棵树、每棵都调用 `LoadGltf("tree.glb")` 会：

- 从磁盘读文件 50 次
- 解析 JSON / 二进制 50 次
- 在内存里分配 50 份相同的顶点数据

**缓存 = 从路径到已加载资源的字典：**

```text
LoadMesh("props/rock.glb")
  if map contains path → return existing Mesh*
  else parse file, store in map, return pointer

Instance 1, 2, 3... all share same Mesh* — only Transform differs per entity
```

**指针相等测试：** `LoadMesh(path) == LoadMesh(path)` 应该为 **真**。地址相同就是缓存命中。

**线程安全：** Spark 的 `GameWorldAssetCache` 在加载时由主线程使用；异步预加载用 `Register*` API，在生成之前先把缓存预热。

**何时失效：** 编辑器重新导出 `.glb` 会改磁盘上的文件。开发构建可能需要热重载或清缓存；发行构建在关卡开始时加载一次。

## 1b. 概念深挖 — Spark 里的缓存结构

### 五张平行哈希表，同一套路径键

`GameWorldAssetCache` 按资源类型各持一张表，键都是 `Utf8String` 路径：

```cpp
// include/spark/scene/assets/GameWorldAssetCache.hpp (lines 132–144)
    HashMap<Utf8String, SharedPtr<Mesh>, ...> meshCache;
    HashMap<Utf8String, GltfAsset, ...> gltfCache;
    HashMap<Utf8String, GltfSceneDocument, ...> gltfSceneCache;
    HashMap<Utf8String, SkinnedGltfAsset, ...> skinnedGltfCache;
    HashMap<Utf8String, SharedPtr<Texture2D>, ...> textureCache;
```

`LoadGltf("chair.glb")` 和 `LoadMesh("chair.glb")` 打的是 **不同** 的表。刚性 glTF 路径存的是带材质的完整 `GltfAsset`；对 `.glb` 调用 `LoadMesh` 会转给 `LoadGltf(path).mesh`。

### SkinnedGltfAsset — 共享的骨骼、网格和移动提示

```cpp
// include/spark/scene/assets/GameWorldAssetCache.hpp
struct SkinnedGltfAsset {
    SharedPtr<SkinnedMesh> mesh;
    SharedPtr<Skeleton> skeleton;
    Array<GltfMaterialDesc> materials;
    std::uint32_t walkClipIndex = 0;
    Quaternion bindUpAlignment{Quaternion::Identity};
    float bindFacingYawOffset = 0.0F;
};
```

`LoadSkinnedGltf` 只解析一次，按名字自动探测走路片段（子串 `"walk"`），再把整个结构缓存起来。十个 NPC 共享一个 `SkinnedGltfAsset` 指针；每个实体有自己的 `AnimatorComponent`，时间互不影响。

### 给异步加载用的 Register* API

`GameWorldAssetLoader` 在工作线程解码，再在主线程调用 `RegisterGltf` / `RegisterSkinnedGltf`：

```text
RequestGltf(path)  →  worker: parse file  →  main: RegisterGltf(asset, path)
                                                      ↓
                                              gltfCache[path] = asset
```

玩法代码轮询 `IsGltfReady(path)`，只在注册之后才生成实体，避免第一帧出现加载一半的网格。

### 流式加载的保留与释放

`RetainAsset` / `ReleaseAsset` 按 `CachedAssetKind` 给缓存项做引用计数。计数到零时条目可以被逐出。编辑器流式加载和关卡卸载用这个，不会漏出 `SharedPtr` 环。

## 2. 核心概念

### 以路径为键的缓存

`GameWorldAssetCache` 为网格、glTF 包、蒙皮 glTF 和纹理各持一张表，键是 `Utf8String` 路径。第一次加载打磁盘；之后返回同一个 `SharedPtr`。

### 共享所有权的语义

类似 `SharedPtr<const Mesh>` 的共享：**加载之后 CPU 数据不可变**。变换和材质按实体变化；改一份已缓存的网格会弄坏每一个实例。

### SkinnedGltfAsset 包

蒙皮导入一次返回网格、骨骼、walkClipIndex 和绑定对齐提示。生成代码不必为了动画元数据再解析文件。

### 给异步加载器用的 Register API

`RegisterGltf` / `RegisterSkinnedGltf` 让后台任务插入结果。键和同步的 Load* 路径相同，玩法代码可以保持统一。

### 不加载的 TryGet*

`TryGetCachedSkinnedGltf` 和 `TryGetMeshByKeyOrPath` 这类查找，给编辑器预览和示例用：资源可以预加载，第一帧生成不必堵住。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### GameWorld 上的 GameWorldAssetCache

**概念：** 以路径为键的缓存

**决策：** GameWorld 上的 GameWorldAssetCache

**原因：** 单一职责：资源 I/O，不是实体图。示例调用 `world.LoadGltf(path)`。

**在 Spark 中：** `include/spark/scene/GameWorldAssetCache.hpp`

### Load* 返回 SharedPtr

**概念：** 共享所有权的语义

**决策：** Load* 返回 SharedPtr

**原因：** 最后一个实体放开时，引用计数释放 CPU 内存；第一版没有手动逐出缓存。

**在 Spark 中：** `LoadMesh` / `LoadGltf` 的实现

### 单独的 skinnedGltfCache

**概念：** SkinnedGltfAsset 包

**决策：** 单独的 skinnedGltfCache

**原因：** 骨骼和片段跟网格指纹绑在一起；AnimatorComponent 引用 `SharedPtr<Skeleton>`。

**在 Spark 中：** `SkinnedGltfAsset` 结构 — GameWorldAssetCache.hpp

### RegisterGltf / RegisterSkinnedGltf

**概念：** 给异步加载器用的 Register API

**决策：** RegisterGltf / RegisterSkinnedGltf

**原因：** GameWorldAssetLoader 可以在线程外填缓存；主线程从缓存指针生成。

**在 Spark 中：** `src/spark/scene/GameWorldAssetLoader.cpp`

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/scene/GameWorldAssetCache.hpp`
- `src/spark/scene/GameWorldAssetCache.cpp`
- `src/spark/scene/GameWorldAssetLoader.cpp`

### 步骤 1 — 读缓存的公开 API

*LoadMesh、LoadGltf、LoadSkinnedGltf、Register*、TryGet*。*

```cpp
// include/spark/scene/GameWorldAssetCache.hpp (lines 46–71)
/**
 * Path-keyed mesh / glTF / texture caches (Single Responsibility: asset I/O, not entity graph).
 * Owned by <c>GameWorld</c> and shared with async loaders via register APIs.
 */
class GameWorldAssetCache {
public:
    [[nodiscard]] SharedPtr<Mesh> LoadMesh(const char* path);
    [[nodiscard]] GltfAsset LoadGltf(const char* path);
    void RegisterGltf(const GltfAsset& asset, const char* cacheKey);
    [[nodiscard]] SkinnedGltfAsset LoadSkinnedGltf(const char* path);
    void RegisterSkinnedGltf(const SkinnedGltfAsset& asset, const char* cacheKey);
    [[nodiscard]] SharedPtr<Texture2D> LoadTexture(const char* path);
    SharedPtr<Mesh> RegisterMesh(const SharedPtr<Mesh>& mesh, const char* cacheKey = nullptr);
    SharedPtr<Texture2D> RegisterTexture(const SharedPtr<Texture2D>& texture, const char* cacheKey = nullptr);
    [[nodiscard]] SharedPtr<Mesh> TryGetMeshByKeyOrPath(const char* keyOrPath) const;
    [[nodiscard]] SharedPtr<Texture2D> TryGetTextureByKeyOrPath(const char* keyOrPath) const;
    [[nodiscard]] bool TryGetCachedSkinnedGltf(const char* path, SkinnedGltfAsset& out) const;
    [[nodiscard]] bool TryGetAxisAlignedBoundsForKeyOrPath(const char* keyOrPath, Vector3& outMin, Vector3& outMax)
            const;

private:
    HashMap<Utf8String, SharedPtr<Mesh>, Detail::Utf8StringHasher> meshCache;
    HashMap<Utf8String, GltfAsset, Detail::Utf8StringHasher> gltfCache;
    HashMap<Utf8String, SkinnedGltfAsset, Detail::Utf8StringHasher> skinnedGltfCache;
    HashMap<Utf8String, SharedPtr<Texture2D>, Detail::Utf8StringHasher> textureCache;
};
```

### 步骤 2 — 顺着 LoadMesh 的未命中路径走

*查路径 → 非 glTF 调用 TryLoadFromObj，.glb / .gltf 转给 LoadGltf。*

```cpp
// src/spark/scene/GameWorldAssetCache.cpp (lines 47–63)
SharedPtr<Mesh> GameWorldAssetCache::LoadMesh(const char* path) {
    if (path == nullptr || path[0] == '\0') {
        return SharedPtr<Mesh>();
    }
    if (IsGltfPath(path)) {
        return LoadGltf(path).mesh;
    }
    const Utf8String key(path);
    if (const SharedPtr<Mesh>* cached = meshCache.Find(key)) {
        return *cached;
    }
    auto mesh = MakeShared<Mesh>(Utf8String(path));
    if (!Mesh::TryLoadFromObj(path, *mesh)) {
        return SharedPtr<Mesh>();
    }
    meshCache.Add(key, mesh);
    return mesh;
```

### 步骤 3 — 跟着 LoadSkinnedGltf

*TryLoadSkinnedCharacterFromGltf → 放进 skinnedGltfCache 的 SharedPtr 包。*

```cpp
// src/spark/scene/GameWorldAssetCache.cpp (lines 97–123)
SkinnedGltfAsset GameWorldAssetCache::LoadSkinnedGltf(const char* path) {
    SkinnedGltfAsset empty{};
    if (path == nullptr || path[0] == '\0') {
        return empty;
    }
    const Utf8String key(path);
    if (const SkinnedGltfAsset* cached = skinnedGltfCache.Find(key)) {
        return *cached;
    }
    SkinnedMesh mesh;
    Skeleton skeleton;
    SharedPtr<Texture2D> tex;
    std::uint32_t walkClip = 0;
    Quaternion bindUp{};
    float facingYaw = 0.0F;
    if (!TryLoadSkinnedCharacterFromGltf(path, mesh, skeleton, &tex, &walkClip, &bindUp, &facingYaw)) {
        return empty;
    }
    SkinnedGltfAsset asset{};
    asset.mesh = SharedPtr<SkinnedMesh>(new SkinnedMesh(MoveTemp(mesh)));
    asset.skeleton = SharedPtr<Skeleton>(new Skeleton(MoveTemp(skeleton)));
    asset.baseColorTexture = tex;
    asset.walkClipIndex = walkClip;
    asset.bindUpAlignment = bindUp;
    asset.bindFacingYawOffset = facingYaw;
    skinnedGltfCache.Add(key, asset);
    return asset;
```

### 步骤 4 — 工具侧使用 Register

*RegisterSkinnedGltf：编辑器 / 异步路径插入预加载的包。*

```cpp
// src/spark/scene/GameWorldAssetCache.cpp (lines 126–134)
void GameWorldAssetCache::RegisterSkinnedGltf(const SkinnedGltfAsset& asset, const char* cacheKey) {
    if (!asset.mesh || !asset.skeleton || cacheKey == nullptr || cacheKey[0] == '\0') {
        return;
    }
    skinnedGltfCache.Add(Utf8String(cacheKey), asset);
    if (asset.baseColorTexture) {
        textureCache.Add(Utf8String(cacheKey), asset.baseColorTexture);
    }
}
```

### 步骤 5 — 多个实例共享一份网格

```cpp
auto tree = world.LoadGltf("assets/models/Tree_1.glb");
for (int i = 0; i < 5; ++i) {
    auto* t = world.CreateGameObject();
    t->AddComponent<MeshComponent>(tree.mesh, SceneMeshSlot::Custom, Vector3::One);
}
```

打印 `tree.mesh.Get()` 的地址，各次生成应该相同。

### 步骤 6 — 在示例初始化时预加载

CharacterCameraDemo 在关卡加载时缓存角色和树，这样 `ApplyAvatarModel` 不会在玩法中途堵住磁盘 I/O。

### 步骤 7 — 里程碑检查：重复生成，只加载一次

只在缓存未命中时打日志。生成十个相同的 glTF 道具，应该只记一次导入，并复用 SharedPtr 地址。

## 5. 它和引擎其余部分怎么接

**自定义网格池** 按网格指针指纹去重 GPU 几何，不是按路径。CPU 上的缓存共享会自动减少场景快照里不重复的自定义网格。第七部分的纹理缓存是同一套模式。

## 6. 坑与调试

- **修改已缓存的网格** — 改一处就弄坏所有实例；把加载后的数据当成不可变。
- **导入选项不同，路径却相同** — Spark 只按路径做键；如果要加翻转标志，就分叉路径或扩展键。
- **重载却不让 GPU 池失效** — CPU 更新了，VkBuffer 还是旧的；抬高指纹，或重启渲染器。
- **加载失败得到空 SharedPtr** — AddComponent 之前一定要检查。

## 7. 练习

1. 把同一份 glTF 加载两次，断言 SharedPtr 地址相等。
2. 生成 10 棵树，记下 meshCache 大小始终为 1。
3. 草拟一个包含文件修改时间的热重载键。

## 小结

GameWorldAssetCache 按路径用 SharedPtr 去重 CPU 网格、glTF 包和蒙皮资源。

---

下一章：[自定义网格池](05-custom-mesh-pool-chi.md)。
