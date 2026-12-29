# diff_性能优化 — xyzt-fds-game

本仓性能差异落点（Unity / URP / C# 游戏前端，无 Web 3D/Three.js/`.jsd` 代码）：
- 帧率与热降级：`Assets/Game/Scripts/WorldStreaming/StreamingConfig.cs` 帧时 EMA（`EmaAlpha=0.08f`、`EmaLightMs=22f`、`EmaModMs=34f`），并发作业上限 `MaxJobsNone=3/Light=2/Mod=1`，上传预算 `UploadBudgetMs=1.5ms/ThrottledUploadMs=1.0ms`。
- 距离画质档位与分块：`StreamingConfig.cs` + `WorldChunkStreamer.cs`，`WorldSizeM=1024`、`ChunkSizeM=64`、粗地形垫底 `CoarseSizeM=128`（`CoarseBackdrop`）、浮空原点 `ShiftThreshold=32f`、`PhysicsRing=1/PrefetchRing=2/VisualRing=6`、`Lod0/1/2=128f(16格)/256f(8格)/384f(4格)`、`SkirtDepth=3f`，槽位走 `Dictionary`+`Stack<Slot>` 复用池。
- 模型加载与遮挡：`Assets/Game/Scripts/Gameplay/ModelLibrary.cs` 加载 `.fbx` 缓存复用；`BuildingOcclusion.cs` 遮挡淡化（`FadeAlpha=0.35f`、`FadeSpeed=3.0f`、`CastRadius=0.45f`、`OverlapRadius=0.3f`）。
- 碰撞前端查询：Unity `CharacterController`/`MeshCollider`/`BoxCollider` 与固定缓冲 `Physics.Raycast`（`BuildingOcclusion.cs` `RaycastHit[16]`、`Projectile.cs`/`CameraFollow.cs` `RaycastHit[8]`），避免每帧 GC 与全表遍历。
- HUD 节流：uGUI（`UIManager.cs`、`MapView.cs`、`StartScreen.cs`、`LoadingScreen.cs`）按数值变化局部更新，动画仅动变换/透明度。
