# 星海回响 1.3.3 - 大肥鱼之岛伴游共乘、四室透窗与存档加固版

自 1.3 起，项目由「伪从绫开始的面板」正式更名为「星海回响」；3D 鲸鱼小岛独立体验定名为 **「大肥鱼之岛」**。为兼容旧版升级，仓库地址、版本号序列（`1.3.0 -> 1.3.1 -> 1.3.2 -> 1.3.3`）与插件 ID `dsh-whale-status` 继续沿用，已有数据和设置保持保留。

作者：**xinghailiuli**。

大肥鱼之岛 1.3.3：在 1.3.2 的重塑小船、探索舱、声景与手帐基础上，新增星海小船大肥鱼同乘伴游、蓝鲸无缝尾柄与跃水飞溅、漫步渐隐荧光足迹、暴雨避雨、流星雨心愿签、客厅壁炉直接交互、远距四室家具透窗可见，以及 DSH 宿主高并发存档加固，并将独立离线体验包压缩至 **8.17 MB**（8,563,240 字节）。

![大肥鱼之岛 1.3.3 全景（远景四室透窗家具清晰可见）](docs/screenshots/1.3.3/01-island-hero.jpg)

![星海小船大肥鱼伴游视角](docs/screenshots/1.3.3/02-boat-companion.jpg)

## 本次更新（1.3.3）

从 v1.3.2 升级为 **v1.3.3**：

- **星海小船大肥鱼同乘伴游**：航程中大肥鱼上船伴游并支持环绕跟随、伴鱼侧景、船头望海三视角切换，返航准确回归南码头（`pier`）。
- **蓝鲸无缝尾柄与漫步荧光足迹**：放样融合蓝鲸尾柄加双波纹水花飞溅；地面第一人称漫步踩踏生成柔和渐隐荧光足迹，退出自动清理。
- **全距四室家具透窗与环境细节**：关闭闭室远距裁剪，工作区、餐厨、卧室、阅读区家具在全岛全景下透过玻璃完整可见；支持点击客厅壁炉、恶劣天气自动回屋避雨、流星雨心愿签手帐。
- **轻量 10MB 以内离线包与 DSH 存档加固**：离线压缩包瘦身至 8.17 MB（SHA-256 校验附于 Release）；`star-echo-r29` 支持记忆去重及高并发/极限配额原子存读防护，86 + 24 + 97 项自动化测试与 Edge WebGL / 离线包实测全部通过。

- [完整更新详情](docs/UPDATE_1.3.3.md)
- [Release 发布文档](docs/RELEASE_NOTES_1.3.3.md)
- [小黑盒发布文稿](docs/XIAOHEIHE_POST_1.3.3.md)
- [发布下载](https://github.com/xinghailiuli/pseudo-congling-panel/releases/tag/v1.3.3)

## 快速体验与安装

### 1. 独立离线版（无需 DSH 与网络，解压即玩）

下载 [v1.3.3 Release](https://github.com/xinghailiuli/pseudo-congling-panel/releases/tag/v1.3.3) 中的 **`dafeiyu-island-1.3.3-offline.zip`**（约 8.17 MB，建议对照 `SHA256SUMS.txt` 校验）：

1. 将压缩包解压到任意本地文件夹。
2. 用支持 WebGL 2 的新版 Edge 或 Chrome 直接双击打开 **`开始使用.html`**，点击「进入大肥鱼之岛」即可离线进入。
3. 如遇旧版缓存残留，按一次 `Ctrl+F5` 强制刷新即可。

### 2. DSH 桌面面板升级说明

如需在 DeepSeek Harness（DSH）内置面板中使用，请先安装 v1.3.0 基础包 `dsh-whale-status-1.3.0.tgz` 并保留个人配置与数据目录，随后使用本仓库 `integrations/star-echo-r29` 同步小岛组件。QQ、长期记忆、日记与模型生成等功能仍需自行配置兼容服务，详见 [INTEGRATIONS](docs/INTEGRATIONS.md)。

## 源码构建

使用 Node.js 24，在源码目录执行：

```powershell
npm run build
npm test
npm pack
```

## 许可与致谢

角色来源：[PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)。程序代码 MIT；角色、动画及相关衍生素材须署名并遵守非商用限制，不属于全素材 MIT。见 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES.md) 和 [素材来源](assets/SOURCES.md)。
