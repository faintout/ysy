# ysy_mod — EseeCloud（com.juanvision.EseeNetProj）改包

基于 `ysy_381411.apk`（EseeCloud 4.16.5.11，无壳，17 dex，R8 混淆）逐版精简与修复的改包产物。
改动思路：去广告 SDK → 去冗余功能/资源 → 修复启动与运行时闪退 → 移除云存/AI 告警/商城等增值入口 → 精简第三方 SDK → 去掉 App 版本升级。全程保留原 UI 与核心预览/回放能力。

逐版修改记录见 [CHANGELOG.md](CHANGELOG.md)。

## 当前版本：v22（全量）/ v28_pad（平板低功耗）

下载页：[Releases · v28](https://github.com/faintout/ysy/releases/tag/v28)（含 APK 与 CHANGELOG.md 附件）；上一版为 [Releases · v27](https://github.com/faintout/ysy/releases/tag/v27)，更早为 [v26](https://github.com/faintout/ysy/releases/tag/v26) / [v25](https://github.com/faintout/ysy/releases/tag/v25)。v23_pad / v24_pad 为本地中间验证包（未入库）。注意：v23–v25 的手写 v2 签名块格式有误，Android 7+ 会提示"安装包似乎已损坏"无法安装；v26 起已改用官方 apksigner 重签（v1+v2 均通过）。

| 包 | 说明 | 大小 | SHA-256 |
|---|---|---|---|
| [ysy_mod_v22.apk](ysy_mod_v22.apk) | arm64-v8a，minSdk 23，主用版 | 56,886,876 B（54.25 MiB） | `c3331084930a166b3a3bd83e356b4c9fb5e1802c91f9798c6bcae89c0ae125e0` |
| [ysy_mod_v22_pad.apk](ysy_mod_v22_pad.apk) | 双架构（arm64-v8a + armeabi-v7a），minSdk 22，平板/老设备版 | 71,422,603 B（68.12 MiB） | `7e1749066d685553e047bf3f75c182791745136c69ab76a676e14cc3af7c221e` |
| ysy_mod_v23_pad.apk（本地中间包，未入库） | 平板低功耗版（中间版）：去 1.5× 亮度提升/光感与亮度监听，帧停滞检测改 1 分钟采样 | 71,396,656 B（68.09 MiB） | `42343b2e92d20277c40189d977c973dff4a180ab1e6382dad577676f19debb05` |
| ysy_mod_v24_pad.apk（本地中间包，未入库） | 平板低功耗版（中间版）：同 v23，且首采也改 60 s、两次比对没变即触发、P2P 已连接只重播不拆连接 | 71,396,658 B（68.09 MiB） | `e4526313e61abb318021b47235620ea5b8fabca4287872b3e9955322aa9f5748` |
| [ysy_mod_v25_pad.apk](ysy_mod_v25_pad.apk) | 平板低功耗版（早期版）：帧停滞重播退避（15 s×3 → 重建 P2P → 15/15/30/60/120/240/480 s → 再重建，共 3 轮后 5 分钟探测）；正常播放仍 60 s 采样；去掉了 9.5 分钟定时重播（⚠ v2 签名块格式有误，Android 7+ 无法安装） | 71,396,688 B（68.09 MiB） | `ca8a2c3f70a433a06e1c1ea6df5eed0349d0297557ab0c9b3f537400461e0b29` |
| [ysy_mod_v26_pad.apk](ysy_mod_v26_pad.apk) | 平板低功耗版：在 v25 基础上清除全部自营广告/运营位/云存推广（首页弹窗、列表 banner/悬浮图标、预览/事件页广告、云存推广页、消息/我的页运营位、广告信封等，共 97 个方法置空）；官方 apksigner 重签（v1+v2，可覆盖安装 v23–v25） | 71,384,441 B（68.08 MiB） | `a7a3f09ed9eddbea33bcf2415286378229ba90f35842fc8384a7713e9c52c6d8` |
| [ysy_mod_v27_pad.apk](ysy_mod_v27_pad.apk) | 平板低功耗版（上一版）：在 v26 基础上屏蔽原版「startPlay 后 60 秒无首帧 → 连接失败/联系客服」全屏错误层（`LiveControlPresenter.lambda$startPlay$4` 保留 `dismissLoading` 后直接 return），长时间断流时改由 v25 的退避重连循环持续自愈、不再弹窗卡死 | 71,384,441 B（68.08 MiB） | `f207059d87909e4d9e6b52a1e9f13e4d238d07e57b6c8a2ddfa3ae863c68ab05` |
| [ysy_mod_v28_pad.apk](ysy_mod_v28_pad.apk) | 平板低功耗版（最新）：在 v27 基础上修复「横屏预览自动重连时界面被强制退回竖屏」——跳过 `X35DisplayFloatFragment` 收到 `play_error` 时对横屏的 `requestOrientation(1)` 强转，并屏蔽 6 秒延迟的 -50「网络连接失败」弹窗/`stopPlay`，重连全程保持横屏且不被打断 | 71,384,442 B（68.08 MiB） | `1a7011dd9eca1230d32cbccf289d75e1102a597774b40e57fd76bceec6f3b97a` |

- 安装前需卸载原版（重签名，签名不同）。
- 包名不变：`com.juanvision.EseeNetProj`。
- 微信登录/微信相关 SDK 因重签名不可用；支付与登录走原有账号密码通道。

## 版本一览

| 版本 | 关键改动 | 大小 |
|---|---|---|
| v1 | 去广告 SDK、去 10 分钟播放限制、加常亮与自动重连 | 206.8 MB |
| v2 | 跳过开屏广告（修复低配平板卡死） | 197 MiB |
| v3 | 广告业务层桩化 + 资源瘦身 | 105.9 MB |
| v4 | 删 zendesk/exoplayer2/推送/日志 SDK，资源再压 | 58.7 MB |
| v5 | 自动重连前判断并重建 P2P 通道 | 58.7 MB |
| v6 | 清理 manifest 残留组件，修启动闪退；出平板版 | 58.7 MB |
| v7 | 补回 `libc++_shared.so`，修第二个启动闪退 | 59.1 MB |
| v8 | 重建 `public.xml` 资源 ID，修资源错位闪退 | 60.1 MB |
| v9 | 补回被误删的 R8 共享类，补全桩抽象方法，登录后崩溃修复 | 60.1 MB / 74.6 MB(pad) |
| v10 | 删底部 tab 与模块（已回滚） | 74.5 MB(pad) |
| v11 | 回滚 v10，定向移除云存/AI 告警入口 | 74.6 MB(pad) |
| v12/v13 | 精简我的页、去底部客服入口、修复菜单中文 | 74.6 MB(pad) |
| v14 | 删消息页 AI 示例卡与已下线入口独立类，修 ARouter VerifyError | 74.6 MB(pad) |
| v15 | 删多语言 raw、孤儿图片资源 | 74.6 MB(pad) |
| v16 | 删极光 JPush（保留接口与必需壳类） | 74.6 MB(pad) |
| v17 | 删 HMS，OAID stub | 74.6 MB(pad) |
| v18 | 删支付宝 SDK，保留支付 stub | 74.6 MB(pad) |
| v19 | 删 firebase/datatransport/rxjava/grpc 闭包与 billing | 54.25 MiB / 68.12 MiB(pad) |
| v20 | 去掉 App 版本升级链路 | 54.25 MiB / 68.12 MiB(pad) |
| v21 | 彻底去掉启动云存推广页（CloudBoot）与残留广告入口，ADService.obtain 恒返回 null | 54.25 MiB / 68.12 MiB(pad) |
| v22 | 告警详情页去广告：AI 示例卡、云存开通卡片、升级云存橙色横幅与悬浮球 | 54.25 MiB / 68.12 MiB(pad) |
| v23_pad | 平板低功耗与重连降频：取消预览 1.5× 亮度提升与光感/亮度监听，帧停滞检测由 1 Hz×20 次改为 1 分钟×2 次 | 68.09 MiB(pad) |
| v24_pad | 按「每分钟采样、两次比对没变即重播」调整：首次采样也延到 60 s、阈值 1、P2P 已连接时只重播不 disconnect+connect | 68.09 MiB(pad) |
| v25_pad | 帧停滞重播改指数退避：3 次快重播→重建 P2P→15/15/30/60/120/240/480 s→再重建（最多 3 轮）→5 分钟探测；帧数增加才算恢复，变小视为新会话 | 68.09 MiB(pad) |
| v26_pad | 清除剩余全部自营广告与运营位：首页图片弹窗、设备列表上下 banner/悬浮图标、预览/事件页 banner/浮窗、云存推广弹窗与推广页、消息页 banner/插播广告、我的页跑马灯/广告信封、退出弹窗广告、活动面板等（97 个方法改最小返回） | 68.08 MiB(pad) |
| v27_pad | 去掉原版 60 秒无首帧兜底报错（全屏「连接失败 / 联系客服」+ 强转横屏），断流恢复完全交给 v25 退避重连循环 | 68.08 MiB(pad) |
| v28_pad | 修横屏自动重连被强制退回竖屏：去掉横屏 `play_error` 的 `requestOrientation(1)`，屏蔽 6 秒延迟 -50「网络连接失败」弹窗与 stopPlay | 68.08 MiB(pad) |

## 目录说明

- `CHANGELOG.md`：v1–v20 每个版本的修改记录、根因、验证结果与遗留问题。
- `ysy_mod_v22.apk` / `ysy_mod_v22_pad.apk` / `ysy_mod_v25_pad.apk` / `ysy_mod_v26_pad.apk` / `ysy_mod_v27_pad.apk` / `ysy_mod_v28_pad.apk`：安装包（同一签名，v26_pad 起可直接覆盖 v25_pad 及之前版本，v1+v2 签名）。
- 中间版本、构建脚本、解包工程、测试日志留在本地 `_apk_work/`，不纳入仓库。
