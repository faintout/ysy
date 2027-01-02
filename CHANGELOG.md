# 修改记录（CHANGELOG）

基线：`ysy_381411.apk`（EseeCloud 4.16.5.11 / `com.juanvision.EseeNetProj`，原包 241,828,673 B，无壳，17 dex，R8 混淆）
工具链：JDK 17、apktool 2.11.1、jadx 1.5.2、uber-apk-signer（v1/v2/v3 签名）、雷电模拟器 9（x86_64 / Android 9）与真机 logcat 实测。

---

## v1 — 去广告首版（206.8 MB）

- 解除 10 分钟播放限制：`X35FloatWidgetPresenter$2.shouldShowSteamDisconnectStatus` 在播放 ≥10 分钟且帧停滞 10 秒时弹「已连续观看超 10 分钟」，现改为自动恢复。
- `X35CommonDisplayActivity` / `X35MainActivity` `onCreate` 加 `FLAG_KEEP_SCREEN_ON(0x80)`，播放常亮。
- `X35FloatWidgetPresenter$2` 增加 `autoRecover()`：发 `bundle_replay_action` 广播触发 stopPlay + startPlay；9.5 分钟主动重连 + 视频帧停滞 20 秒自动重连。
- 删除 20 个广告 SDK 包、anythink 部分适配器及对应 so、`assets/ubix|qumeng`、`lib/armeabi-v7a`。
- 产物：`ysy_mod_v1.apk`（206.8 MB）。

## v2 — 跳过开屏广告（197 MiB）

- 现象：低配平板上广告加载失败导致 Splash 卡死。
- 改法：`SplashActivity` `onCreate` 的 `:cond_4` 处将 `mSplashAD` 置 null，删除两次 `ADService.obtain`，走 `:cond_6 → startAct(null)` 直接进登录/主界面。
- 产物：`ysy_mod_v2.apk`。

## v3 — 广告业务层与资源瘦身（105.9 MB）

- 删除 27 个广告 SDK 目录 + 136 个广告业务类（移入 trash）；对仍被业务引用的 32 个 `com/juanvision/modulelogin/ad/*` 类生成空桩，保留枚举/接口。
- 资源：删 131 个非中文 locale、重复密度文件、raw 语言前缀；`scan_unused_res.py` / `delete_unused_res.py` 删 3571 个未引用资源，res 119.5 MB → ~50 MB。
- 删 assets：`aisr-lib.zip`、`gdt_plugin`、`bdxadsdk.jar`、`qbar`、`jutui`、`anythink`；lib 删 `libaisr` / `libtxy_ai_qbar` / `libavfilter` / `libavdevice`；桩化 `Jagles.handleWriteLib/nativeAiSrEnable`、`QbarNative`、`tencent.cloud.auth.Jni`。
- 第二波：删 LINE / BouncyCastle / FreeMarker / Rhino / X5 / LuaView / greendao-generator / alcs.jsengine，修 `DataBinderMapperImpl` 注册、`SettingActivity`、`BaseCancellationConfirmActivity`、`TmpSdk`。
- 坑：`delete_unused_res` 在 v3 构建后运行，导致 `public.xml` 残留 126 条无定义条目（animator 26 / drawable 71 / mipmap 29），v4 时从 `bak_v2` 恢复 435 个小文件（0.21 MB）+ 补齐 100 个 1×1 png 占位修复。
- 产物：`ysy_mod_v3.apk`。

## v4 — 继续删无关功能 + 资源再压（58.7 MB）

- 删 zendesk 全包（`zendesk/*` 2147 文件、`com/zendesk`、`com/junanvision/zendeskmodel` 245 文件，共 19.9 MB smali）；桩化 `ZendeskApp` / `ZendeskInfoHelper` / `ZendeskMessageUnreadHelper` / `ZendeskLastRequest` / `QueryDatabaseCallback` / `UnreadMessageService` / `Utils` / `FeedbackActivity` / `HelpCenterActivity(+Builder)`；`HelpCenterHelper.initZendeskSdk` 返回 false；manifest 删 12 条 zendesk 组件。
- 删 exoplayer2（18.4 MB）+ `ExoHlsPlayer*` + 2 个 demo databinding；`DemoVideoPlayActivity` 桩成空 Activity（ARouter 路由保留）。
- 删推送：`com/xiaomi`、`com/meizu`、`com/vivo/push`、`cn/jpush`、`com/hihonor/push`、`com/heytap/{msp,mcssdk,mcs}`、`com/juanvision/eseecloud30/{push,service,receiver}`（共 ~17 MB smali）；保留 `com/juanvision/bussiness/push` 接口层与 `JAPushSystem`；`MyApplication.initPush` / `handleMqttPushMessage` / `pushNotifyWithMqttMessage` / `lambda$initPush$2` 置空，删 `MyApplication$4/$5`；manifest 删 45 个推送组件。
- 修 LINE 残留：`MainLoginActivity.callLineAuth` 置空、`onActivityResult` 删 LINE 分支（保留 Google 分支）、删 `MainLoginActivity$1`；`MainLoginViewModel` 删 `lineApiClient` 字段与 `getLineApiClient`、`lambda$startLineLogin$0` 置空。
- 删 glog（`libglog2.so`，桩化 `GLogWrapper/GLogManager`）、agilelogger（`libalog.so`）、15 个无引用 so。
- 资源：19 个 gif 转静态小图（12.5 → 0.13 MB）；206 个大 webp 重压缩 q75（省 7 MB）；49 个大 webp 缩到 560px（省 2.3 MB）；123 个 `ad_/events_/adtaskcen_` 图片占位 1×1（省 3 MB）；`add_img_wifipass_*` 缩 480px；raw 音频 ffmpeg 转 48k mono（3.8 → 1.52 MB，wav 改名 mp3）；删 `values-zh-rTW/zh-rHK`（arsc 3.9 MB）。
- 产物：`ysy_mod_v4.apk`（58,689,510 B，签名 v1/v2/v3 verified，17 dex，40 so）。

## v5 — 自动重连前判断并重连 P2P（58.7 MB）

- 需求：自动重连前先判断 P2P 通道（MonitorDevice / JAConnectorV2）是否断开，断开先重连 P2P 再重播。
- 改 `X35FloatWidgetPresenter.smali`：新增字段 `mPendingP2PReplay`；新增 `ensureP2PForReplay(Z)Z`（取 mDevice/mChannel，经 `getRealWrapper/getRealChannel` 解析真实通道；`isConnected` 且非强制返回 true；否则置 pending，若 `isConnecting` 或强制重建则先 `disconnect([I)` 再 `connect([I)`）、`sendReplayAction()`、`onP2PConnected()`（pending 时 500 ms 后 post `ReplayRunnable`）。
- 新增 `X35FloatWidgetPresenter$ReplayRunnable.smali`（run → sendReplayAction）。
- `X35FloatWidgetPresenter$1.onConnectChanged`：`status==6`（已连接）时调 `onP2PConnected()`。
- `X35FloatWidgetPresenter$2`：`autoRecover()` → `autoRecover(Z)`；新增 `stallRecoverCount`；帧停滞 20 秒触发 `autoRecover(false)`，连续第二次停滞触发 `autoRecover(true)` 强制重建 P2P；帧数恢复时清零 `equalCount/stallRecoverCount`。
- 产物：`ysy_mod_v5.apk`。

## v6 — 修启动闪退（manifest 残留组件）+ 平板适配版

- 现象：一加 ACE 3V 安装后闪退。
- 根因：v3/v4 删了广告/LINE/推送类，但 Manifest 仍残留 284 个组件声明（37 个 provider 如 TTFileProvider / GDTFileProvider / OctopusProvider / SigmobFileProvider / BdFileProvider / MsLifeCycleContent / ATInitializationProvider 等），系统在 `Application.onCreate` 之前实例化 provider 即 `ClassNotFoundException`。
- 修复：脚本按 smali 类索引删除 manifest 中类不存在的 activity / activity-alias / service / receiver / provider 整块（284 个：activity 216 / provider 37 / service 23 / receiver 8）；剩余组件校验存在且无悬空引用。
- 平板：小米平板 2（Intel Atom x5-Z8500 x86_64 + Android 5.1 / API 22），原包 minSdk 23 装不上且 x86 只能靠 houdini 跑 armeabi-v7a。出 `ysy_mod_v6_pad.apk`：minSdk 改 22，从原包恢复 40 个保留 so 的 armeabi-v7a 版本 + `libc++_shared.so`（共 41 个 / 32.4 MB）。
- 产物：`ysy_mod_v6.apk`（58,681,318 B）。

## v7 — 补回 `libc++_shared.so`（第二个启动闪退原因）

- 根因：v4 把 arm64 的 `libc++_shared.so` 当无引用删了，但 `libIOTLink` / `libP2PSDKClient` / `libjnnat` / `libx265` 的 DT_NEEDED 依赖它；`MyApplication.init → Jagles.initialize → JAConnectorV2/GLVideoConnect clinit loadLibrary("JAVideo") → dlopen` 链缺库 → `UnsatisfiedLinkError`。
- 修复：从原包恢复 `lib/arm64-v8a/libc++_shared.so`（1,292,896 B）；核查 41 个 arm64 so 的 DT_NEEDED 非系统依赖全部满足；剩余 `loadLibrary` 仅 `xiaodu-identifier`、`whale` 缺失（原包亦无）。
- 产物：`ysy_mod_v7.apk`（59,086,898 B）、`ysy_mod_v7_pad.apk`。

## v8 — 资源 ID 错位（第三个启动闪退原因）

- 根因：v7 的 `resources.arsc` 中 261 个恢复回来的资源没有 `public.xml` 条目，被 aapt2 重新分配到已删资源的空洞 id，R 常量 / inlined const 指向错误资源（如 `abc_grow` `0x7f010000` 变成指向别的 anim）。
- 修复：按 `bak_v2/res/values/public.xml` 原始 id 重建 `public.xml`（29,217 条 = 现有 29,207 + 恢复的 10 个 raw）；从原包恢复 10 个被 `slim_res` 删掉但代码引用的 raw（`en_*.mp3` 9 个 + `de_some_one_door_bell_call.wav`）。
- 校验：`linkcheck.py` 全量类/方法/字段链接检查（app 代码 0 悬空）；16,307 个被引用 R 字段 100% 解析正确；app 内联 `0x7f` 常量 0 指向已删资源；manifest 39 个 @ref 全在；514 个组件类全存在；so 依赖满足；aapt2 badging 正常。
- 产物：`ysy_mod_v8.apk`（60,058,479 B）、`ysy_mod_v8_pad.apk`（74,594,206 B）。

## v9 — 模拟器实测修掉两个启动闪退 + 登录后三处崩溃

环境：雷电 9 x86_64 Android 9（API 28），ARM 翻译，安装平板包（primaryCpuAbi=armeabi-v7a）。

- 闪退 1：`NoClassDefFoundError: Lcom/byazt/am/n$$ExternalSyntheticApiModelOutline0` @ `huawei PushPreferences.<init>` ← `com.huawei.hms.aaid.InitProvider.onCreate`（进程启动 19 ms，`Application.onCreate` 之前）。
  - 根因：v3/v4 删广告包时连带删掉 R8 跨包共享的 5 个 `$$ExternalSyntheticApiModelOutline0` 和 1 个 `$$ExternalSyntheticLambda1`（`com.domob.sdk.x.c`），被 100+ 保留类引用（huawei hms / firebase / gms / lottie / fastjson / blankj / hjq 权限 / okhttp 等）。
  - 修复：从原包恢复这 6 个类（约 140 KB）。其余 113 个缺失类均为已删死代码路径引用，未恢复（全量闭包 11671 类 / 82 MB 不可取）。
- 闪退 2：`AbstractMethodError: IADManagerAdapter.checkEEConsentInfoUpdate` @ `ADService.checkEEConsentInfoUpdate` ← `SplashActivity.onCreate`。
  - 根因：v3 生成的 `ADManager` 空桩 implements `IADManagerAdapter` + `Application$ActivityLifecycleCallbacks` 但缺 12 个抽象方法。
  - 修复：补 5 个 `IADManagerAdapter` 方法（`canRequestAdInEEA→true`、`obtain→null`、其余空）和 7 个生命周期空回调。
- 登录后崩溃 1：`AbstractMethodError IStsLogCollector.upload()` @ `X35MainPresenter.uploadUserLog`；`NoSuchMethodError UserLogger.put(String,Object)`。
  - 根因：v3 桩化 `CommonStsLog` 只剩 3 个方法且未 `.implements` 三个日志接口，`afterUpload/genSLSLogParams` 被写成 static（原为实例方法），丢了 `put/putAll/get/remove/upload/getContent/getJson/getTag/getTopic/getUserId/putSLSLogExtraParam/appendLogUID/appendYrLabel` 等基类方法，波及 141 个日志/打点子类。
  - 修复：整体重写 `CommonStsLog.smali`（HashMap mMap + 实现 `IStsLogCollector/IStsLog/ISLSReportCollector` 全部方法，`upload()→false`，`getJson→"{}"`）。
- 登录后崩溃 2：`IllegalArgumentException: itemView may not be null` @ `PersonalAdViewHolder.<init>`。桩构造 `ViewHolder-><init>(null)`；改为 `super(binding.getRoot())`（含 `X35DeviceListAdapter$AdViewHolder`）。
- 登录后崩溃 3：`NPE PushServiceListener.startPushService()` @ `X35MainActivity.lambda$intData$1`。v4 置空 `initPush` 后监听器为 null；lambda 里加判空 return。
- 实测：启动→隐私弹窗→同意→登录页正常；账号登录后设备页出现设备卡片→消息/服务页切换正常，全程无 FATAL。
- 产物：`ysy_mod_v9.apk`（60,070,767 B，minSdk 23，41 arm64 so）、`ysy_mod_v9_pad.apk`（74,610,590 B，minSdk 22，41 v7a + 41 arm64 so）。
- 备注：微信 SDK 报 signature check failed（重签名所致，微信登录不可用）；日志上报改为本地 no-op（不再上报 SLS）。

## v10 — 删模块 + 设备页只留播放与回放（后续已回滚）

- 底部导航只剩「设备」：`X35MainPresenter` 将 supportPhoto / supportDemoCenter / supportCustomStore / supportContactUS / supportCustomerStore / supportCloudStore / supportIOT4G / supportAI 全改 false、`getCloudIotTabStatus` 返回 3；`intTabAndFragment` 去掉 `tab_message` / `tab_me` 的 createTab+add（保留 const-string 寄存器赋值，否则 VerifyError）。
- 删除 146 个失效类（X35StoreFragment / X35ContactUsFragment / X35NewMessageCentreFragment / X35PersonalCentreFragment / X35DemoH5CentreFragment / X35DemoCenterFragment 及其内部类、X35PersonCentreAdapter 组、MyPageMarqueeController、PersonalAdViewHolder 等）。
- 设备页清理：隐藏多画面、云存/4G/回放（设备菜单）、AI、消息/设置等控件；卡片菜单与广告位归零；`CommonDevViewHolder` 强制 visible 处改为 gone。
- 坑：删 tab 时连带删掉 `sget`/`const-string` 导致 `intTabAndFragment` VerifyError（v11 修正）；builder 产物 signed+zipalign 后体积常恒定，以 unsigned 体积/哈希比对为准。
- 实测：设备页只剩「设备」tab，点回放直接进 `X35CommonDisplayActivity`，无崩溃。
- 产物：`ysy_mod_v10.apk`、`ysy_mod_v10_pad.apk`（74.5 MB）。
- 遗留：设备卡片左下角仍有 AI 悬浮球（来源未定位）。

## v11 — 回滚 v10（保留原 UI）+ 定向移除云存与 AI 告警

- 回滚：以 v9 为基准重建工程（v10 工程备份在 `apktool_out_v10_removed`），v10 删 tab / 删 146 类作废。
- 首页：`main_item_x35_include_device_menu.xml` 的 `cloud_layout` / `lte_cloud_playback_fl` / `ai_layout` 归零 + gone（保留消息/回放/设置）；隐藏 `iot_4g_use_info`（4G 云存推广条）、`cloud_video_tv`；`bottom_banner` / `activity_top_banner` / `activity_banner2` / `native_ad` gone。
- 我的页：`main_item_x35_person_info.xml` 的 `cloud_ll` / `ai_warn_ll` / `lte_cloud_ll` 归零（保留 4G 流量 / 商城 / 订单 / 设置等）。
- 存储设置：`X35DevSettingStorageVM.initCloudData` 置空（只剩本地存储）；`X35DevSettingDetectionAlarmActivity` 的 AIWarningServiceManageActivity 点击分支跳过；`X35DevSettingAlarmAdapter.convert` 里 AI 告警管理行隐藏。
- 回放：`EventConfigPresenter.configPlayFromOperation` 恒返回 2（本地）；`main_fragment_event_ctrl_layout_x35.xml` 隐藏云回放按钮 / 云提示 / 广告 / 到期提示 / AI 事件等控件；`main_activity_display_x35.xml` 隐藏 `playback_ai_abstract_view`；`CardShopTipPopupWindow.showIcon/showTip` 置空（去升级卡保障气泡）。
- 坑：向非自闭合标签插属性会破坏 XML，需按原 `>` 修复。
- 实测：首页原 UI 保留，卡片菜单只剩 消息/回放；回放页只有「本地回放」，时间轴加载本地卡录像；存储设置只剩本地存储项。
- 产物：`ysy_mod_v11_pad.apk`（74,610,590 B）、`ysy_mod_v11.apk`。

## v12 / v13 — 按截图精简我的页 + 去底部客服按钮 + 修复菜单中文

- 我的页：隐藏两张白卡片（商城/订单/分享/截图录像 + 跑马灯、增值服务 4G 流量）；`X35PersonalCentrePresenter.supportCloudEntry` / `supportOnlineKf` 均 false。
- 主界面：`activity_x35_main.xml` 隐藏 `customer_service_ll` 并把 `menu_tl` end 约束改为 parent；`updateCustomerServiceStyle` 置空、`createCloudServiceTab` 返回 null → 底部只剩 设备/消息/我的。
- 修复卡片菜单文字被裁：v11 令云存/AI 菜单 gone 后，剩余两个 TextView 的 `layout_height=fill_parent` 导致溢出；改 `message_tv` / `playback_tv` 高度为 `wrap_content`。
- 实测：底部 3 tab，卡片显示「消息」「回放」中文；我的页只剩 设置/演示中心/系统权限设置/隐私政策…；无 FATAL。
- 产物：`ysy_mod_v12_pad.apk`、`ysy_mod_v13_pad.apk`、`ysy_mod_v13.apk`。

## v14 — 删消息页 AI 示例卡 + 清理已下线入口独立类

- 消息页 AI 示例卡实为 `X35AlertMessageAdapter` 的 `FakeDescriptionViewHolder`（item 类型 1，服务端下发 `AIFakeDescriptionInfo`），`setFakeDescriptionInfo` 置空；隐藏消息页 `cl_help_container`（客服卡）。
- 移植删除 110 个类：X35StoreFragment/Presenter/Contact、X35ContactUsFragment、AIWarningServiceManage Activity/Presenter/Contact、DianJiangStoreActivity、MyOrderActivity、OfflineCustomerMsgH5Activity、CloudServiceNotBuyActivity、CloudStorageBenefitsView 及对应 binding。
- 配套补丁：`X35MainActivity.intTabAndFragment` 的 pswitch 1/3/4 改 `goto :goto_1`、`updateCustomerStoreTab` 置空；`X35PersonalCentreFragment` 订单点击分支改 `goto :goto_0`；`ARouter$$Group$$ModuleMain` 删 AIWarning 路由、`ModulePerson` 删 4 条路由；Manifest 删对应 5 个 activity 声明。
- v14c 修复：点击设备卡片「消息」→ `VerifyError: ARouter$$Group$$ModuleMain.loadInto register v6 Imprecise Constant`。删 AIWarning 路由块时把 R8 复用给后续条目的 `const/4 v6,0` / `v7,-1` / `v8,0x80000000` 初始化一起删了；在 `AddToneActivity` 条目前补回。
- 实测：首页、消息页（无 AI 示例卡/客服卡）、我的页、设备告警页、设置页均正常。
- 产物：`ysy_mod_v14.apk`、`ysy_mod_v14_pad.apk`、`ysy_mod_v14_v7a.apk`（arm64 + v7a，minSdk 22）。

## v15 — 资源精简

- 现状：v14 树已不含 36 个多语言 values，raw 仅剩 `en_*/de_*` 10 个（0.92 MB），未引用图片 89 个名（0.13 MB）。
- 改动：删 `raw` 中 `en_*` / `de_*` 10 个文件，14 处 `R$raw` 引用改写为中文同名；删 89 个孤儿图片（98 文件）+ public 条目。构建通过。

## v16 — 删极光 JPush（7.41 MB）

- 删除 JPush 主体，保留 `RequestCallback` / `VerifyListener` / `PreLoginListener` 接口与 `JVerificationInterface` stub。
- 保留 `cn.jiguang.q.a$$ExternalSyntheticApiModelOutline0`（被 AliReportThread / androidx.webkit 引用，否则启动崩）。
- manifest 清 jpush 条目。测试通过。

## v17 — 删 HMS（6.56 MB）

- 删 HMS 类与 manifest 中 huawei / agconnect provider / service / meta-data。
- `_ar` stub 返回空 OAID。测试通过。

## v18 — 删支付宝（2.18 MB）

- 删支付宝 SDK，保留 `PayTask` / `AuthTask` stub + `H5PayCallback` + `H5PayResultModel`；删 `AlipayLogin`。
- manifest 清 alipay activity 6 条 + queries。测试通过。

## v19 — 删 firebase / 数据上报闭包（19.95 MB）

- 删除 firebase + internal.firebase + datatransport + rxjava + grpc 闭包 3190 类；billing `zzdt` 桩化（空 zza）、删 `zzds`。
- manifest 清 firebase 组件 / meta-data。无悬空引用。
- 实测：设备 / 消息 / 我的 / 设置均正常。
- 产物：`ysy_mod_v19.apk`（54.25 MB，arm64 only）、`ysy_mod_v19_pad.apk`（68.12 MB，双架构）。对比 v14 减少 3.01 MB（dex 压缩 21.67 → 19.75 MB，res −1.06 MB）。

## v20 — 去掉 App 版本升级

- 核对：v19 升级链路仍在（`checkVersionUpgrade` 启动 / 网络广播 / 点版本触发 → `checkAppUpdate` → `VersionUpdateDialog2`；登录页 `VersionDownloadHelper.checkForce` 也查）。
- 改动：
  - `X35PersonalCentrePresenter.checkVersionUpgrade(Z)`：`notifyResult=false` 直接 return；`true` 时回调 `IView.versionAlreadyNewly()`。
  - `VersionDownloadHelper.checkForce()` 空实现。
  - `VersionUpgradeHelper.isForceUpdate()` 恒 false（`X35MainActivity` 强制更新拦截失效）。
- 实测：点「我的页-版本」显示「当前已是最新版本」loading，倒计时后消失，无 FATAL，页面仍可交互。
- 产物：`ysy_mod_v20.apk`（56,886,876 B，arm64）、`ysy_mod_v20_pad.apk`（71,426,699 B，双架构）。

## v21 — 彻底去掉启动「开屏」推广页（CloudBoot）与残留广告入口

- 复现：模拟器冷启动 v20 实测，`SplashActivity` 之后直接进入 `CloudBootActivity`（服务端下发的云存推广 H5 全屏页），停留后再进 `X35MainActivity`——用户看到的「开屏广告」即此；代码里 `SplashActivity.onCreate` 的 `CloudBootPageHelper.shouldIntercept()` 拦截分支一直未处理。
- 改动：
  1. `CloudBootPageHelper.shouldIntercept(Context)` 恒返回 null（同时封掉 SplashActivity 与 MainLoginActivity 两处入口）。
  2. `ADService.obtain(Context, ADTYPE)` / `obtain(Context, ADTYPE, Z)` 恒返回 null，不再委托给 adapter——全 App 所有剩余广告调用点（X35MainActivity / X35Presenter / X35DeviceListFragment / X35DeviceListPresenter / SettingActivity / CloudHelper 等）彻底失效，即使将来注册了其他 adapter 也不会展示。
  3. `X35DeviceListFragment.tryToShowSplashAd()` 改为空实现（设备页热启动开屏插屏入口，双保险）。
  - 说明：v2 起 `SplashActivity.mSplashAD` 已置 null，第三方广告 SDK 在 v3/v4 已清空；v20 中 TopOn/anythink/bytedance 等 SDK 类均不存在，仅剩桩。本次封堵的是服务端驱动的云存启动页与最后两个 hooks。
- 验证：雷电模拟器 9 安装 v21_pad → force-stop 后冷启动 → `SplashActivity` 后直接 `X35MainActivity`，未再出现 `CloudBootActivity`，无 FATAL（v21_main.png）。
- 产物：`ysy_mod_v21.apk`（56,886,876 B，arm64，minSdk 23，SHA-256 `6356f563b6d7b1475a4a46297499495816913db8396d5fa818f84d51a634f1dd`）、`ysy_mod_v21_pad.apk`（71,422,603 B，双架构，minSdk 22，SHA-256 `db37d7b8825ce18cac82d6e6e6d2577bc5ecf803e08300d9bed991aa70be462d`）。

## v22 — 告警消息详情页（消息 → 点画面变化进入）广告清除

- 复现路径：底部「消息」tab → 第一条「画面变化」→ `AlertMessageDisplayActivity`。
- 该页实测（v21）残留三处推广：
  1. 视频播放完毕叠层里的「开通云存储，查看更长告警视频片段 / 立即开通」卡片（`include_alert_message_cloud_buy_tip`，`display_float_cloud_buy_tips_cl`）。
  2. 列表第一条「AI 画面描述示例」+「解锁 AI 画面描述 >」假告警卡（`AlertMessageDisplayConfigPresenter.injectAIMarketingMessage` 本地构造的假 `AlertMessageInfo`，`aiFakeDescriptionTimeStr != null` 时按 AI 营销条目渲染）。
  3. 列表底部悬浮「升级云存储 / 享更长告警视频录像，存储空间无上限！/ 去试试」橙色横幅（`BuyCloudBannerPopupWindow`，`buy_cloud_banner_popup_window.xml`，由 `showBuyCloudBannerTips` / `showRenewCloudBannerTips` 弹出）；同组的云存悬浮球 `showCloudFloatButtonTips` 一并禁用。
- 改动：
  - `AlertMessageDisplayConfigPresenter.injectAIMarketingMessage(Z, AlertMessageList, I)Z` 恒返回 false（不再插入 AI 营销/示例假消息，含真实 AI 营销条）。
  - `AlertMessageDisplayActivity.showBuyCloudBannerTips(Z)`、`showRenewCloudBannerTips(Z)`、`showCloudFloatButtonTips(IZ)` 置空。
  - `res/layout/include_alert_message_cloud_buy_tip.xml`、`include_alert_message_cloud_buy_upgrade_tip.xml` 根节点改 `visibility=gone`、宽高 `0dip`（保留 id，代码 setVisibility 仍安全，视图零尺寸不可见不可点）。
- 实测（雷电模拟器，v22_pad）：消息 → 画面变化 → 播放中列表无 AI 示例卡、无橙色云存横幅；播放结束仅「重新播放 / 查看回放」，无云存开通卡片；无 FATAL（v22_detail.png / v22_after_play.png）。
- 产物：`ysy_mod_v22.apk`（56,886,876 B，arm64，minSdk 23，SHA-256 `c3331084930a166b3a3bd83e356b4c9fb5e1802c91f9798c6bcae89c0ae125e0`）、`ysy_mod_v22_pad.apk`（71,422,603 B，双架构，minSdk 22，SHA-256 `7e1749066d685553e047bf3f75c182791745136c69ab76a676e14cc3af7c221e`）。

## v23_pad — 低功耗/重连降频（仅平板版）

- 背景：小米平板 2（Atom x5-Z8500 + Android 5.1，直供电 5V）跑 v22_pad 横屏全屏预览约 1 分钟掉电关机；系统亮度调低后可持续数分钟，确认总功率贴着供电上限（横屏全屏渲染约 2 倍像素 + ARM→x86 转译软解 + 背光）。
- 改动（均在 `classes7.dex`，原地改写字节码，不增删指令数以外的 DEX 结构）：
  1. `X35FloatWidgetPresenter.shouldChangeBrightness()` 恒返回 false，`setLightByNow()` 提前返回：取消原版「高清画质」把预览窗口亮度设为系统亮度 ×1.5 的逻辑，窗口亮度恢复跟随系统。
  2. `X35FloatWidgetPresenter.setImageHigh()` 置空（`onDetach` 中 `unregisterSensor` 因 `sensorManager==null` 自动跳过，`unregisterContentObserver` 对未注册 observer 无副作用）：不再注册环境光监听（`TYPE_LIGHT`，`SENSOR_DELAY_UI`）与系统亮度 `ContentObserver`。
  3. `X35FloatWidgetPresenter$2.run()`：自身重投递间隔 `const-wide/16 1000` → `const-wide/32 60000`（1 Hz → 1 次/分钟）；`equalCount` 触发阈值 `const/16 20` → `2`（两次比对帧计数不变才触发）；删除每秒一次的 `JALog.d("X35FloatWidgetPresenter", "FPS check: ...")` 日志（腾出字节码空间，重排全部分支偏移）；`autoRecover(false/true)`、`ensureP2PForReplay`、`bundle_replay_action` 广播与 v5 相同：首次仅停播重播，第二次起强制 disconnect+connect 重建 P2P 后再重播。
  - 触发时序（原实现，1 s 首次采样 + 阈值 2）：进页面 1 s 首采 → 61 s 计 1 → 121 s 计 2 第一次轻恢复（force=false）→ 241 s 第二次且 force=true 才重建 P2P；任一新帧清零 `equalCount/stallRecoverCount`。
- 构建：本机无 JDK，用 Python 直接改 DEX 字节码并重算 adler32/SHA-1，再用 `cryptography` 生成自签 RSA-2048 证书做 v1（JAR）签名 + 手工构造 APK Signing Block v2 签名块（SHA-256，alg 0x0103）；zip 条目保持原压缩方式、STORED 条目 4 字节对齐。脚本在 `.workbuddy/scripts/v23/`，签名密钥/证书在 `.workbuddy/keys/`（未跟踪，勿入库）。
- 校验：dex 解析/反汇编通过、分支目标均落在指令边界；zip 完整性、v1 manifest 5698 条摘要与 SF 覆盖一致、PKCS#7(CMS) 验签通过；v2 签名块结构、内容摘要与 RSA 验签通过。未在真机安装验证（等待平板实测）。
- 产物：`ysy_mod_v23_pad.apk`（71,396,656 B，双架构，minSdk 22，targetSdk 36，v1+v2 签名，SHA-256 `42343b2e92d20277c40189d977c973dff4a180ab1e6382dad577676f19debb05`）。

## v24_pad — 帧停滞恢复改为「每分钟采样、两次比对没变即重播」（仅平板版）

- 背景：v23 实测/评审后按用户逻辑调整：采样间隔 1 分钟；第二次采样与上次比对，有变化=流正常，无变化=流不正常立即恢复；恢复时 P2P 已连接只停播重播，未连接才先重连 P2P 再重播。
- 改动（在 v23 的 `classes7.dex` 基础上再打 3 处补丁）：
  1. `X35FloatWidgetPresenter.init()`：首次投递 `postDelayed(mFPSRunnable, 1000)` → `60000`（`const-wide/16 v2,1000` → `const-wide/32 v2,60000`，4→6 字节，借用该方法尾部 2 字节对齐填充扩容，`insns_size` 93→94，`debug_info_off` 清零；方法内 5 处分支位移不变、目标全部落在指令边界）。首次采样 60 s 只作基准，避免 v23 阈值改 1 后「进页面 1 s 时 frameCount 0 == lastFrameCount 0」误触发重播。
  2. `$2.run()`：触发阈值 `const/16 v4, 2` → `1`（第二次采样发现帧计数与上次相同即触发）。
  3. `$2.run()`：`force` 计算分支 `const/4 v3, 1` → `const/4 v3, 0`，`autoRecover` 恒以 `force=false` 调用 → `ensureP2PForReplay(false)`：P2P 已连接只发 `bundle_replay_action` 广播（`stopPlay+startPlay`），不再在第二次起 `disconnect+connect`；P2P 未连接/连接中才走 connect（或断开重连）→ 连上后 500 ms 重播。
- 行为：进页面 60 s 采基准 → 120 s 比对，仍无新帧即触发恢复（已连接只重播）；仍无帧则每 60 s 再比对再触发一次；任意一帧到来清零计数。
- 残留风险：`isConnected()` 只看本地状态机，P2P 半开（假连接）时只重播可能无效且不会自动重建连接，等 P2P 层上报断开或用户手动退出重进。
- 构建/校验：同 v23（同一签名密钥，v1+v2 签名）；dex 校验和/SHA-1 重算，init 与 run 全部分支字节级校验通过；zip 完整、v1 5698 条摘要一致、v2 RSA 验签与内容摘要通过；STORED 条目 4 字节对齐。未真机验证。
- 产物：`ysy_mod_v24_pad.apk`（71,396,658 B，双架构，minSdk 22，v1+v2 签名，SHA-256 `e4526313e61abb318021b47235620ea5b8fabca4287872b3e9955322aa9f5748`）。脚本在 `.workbuddy/scripts/v24/`。

## v25_pad — 帧停滞恢复改为退避重试 + 3 次后重建 P2P（仅平板版）

- 背景：v24 帧一停滞就每 60 s 重播，P2P 假连接时永远重播无效；改为「重播退避 + 定期重建 P2P 兜底」。
- 改动（重写 `X35FloatWidgetPresenter$2.run()` 全部 213 条指令单元，原地 426 B 内重排，`insns_size` 不变）：
  1. 成功判定：帧数**增加**才清零 `equalCount/stallRecoverCount`（恢复→每 60 s 采样）；帧数**变小**视为解码器重建的新会话，仅更新 `lastFrameCount` 基准、计数保留；相等继续退避。
  2. 状态字段：`stallRecoverCount` = 本轮已重播次数，`equalCount` 复用为已重建 P2P 轮数（0–3）。
  3. 调度：`postDelayed` 移到方法末尾按状态动态取值——正常（e=0,s=0）60 s；首轮（e=0）s=1/2/3 各等 15 s；重建后（e≥1）退避 15/15/30/60/120/240/480 s（`15000 << clamp(s-2,0,5)`）；e≥3 且 s≥8 降频 300 s 探测。
  4. 动作：e=0 且 s>3、或 e≥1 且 s>7 且 e<3 → `autoRecover(true)` 强制 `disconnect+connect` 重建 P2P（`onP2PConnected` 500 ms 后重播），轮数+1、s 清零；其余停滞 → `autoRecover(false)` 普通重播（已连接只发 `bundle_replay_action`）。
  5. 删除 `run()` 末尾对 `shouldShowSteamDisconnectStatus`（9.5 分钟定时重播）的调用，避免绕过退避计数；删除对 `showStreamSpeed` 的调用（`X35DisplayFloatFragment` 中该实现为空，仅保留 `getAllStreamSpeed()` 供 `updateOnTrialTips`）。
- 时序：发现帧不动 → 重播 #1…（每 15 s 一次，3 次）→ 约 45 s 仍无帧 → 重建 P2P → 仍无帧则 15/15/30/60/120/240/480 s 退避重播 → 再重建…共 3 轮，仍失败则每 5 分钟重播探测；任一时刻帧数增加即回到 60 s 正常采样。
- 构建修正：v23/v24 的 v2 签名块两处结构问题（digests 缺 `LP(sequence of LP(alg+digest))` 包装、value 缺 `LP(LP(signer))` 包装、摘要按插入签名块前的旧 EOCD 计算）在 v25 构建脚本中修正，v2 内容摘要与 RSA 验签通过；v1 签名不变。
- 校验：dex 在 APK 内一致且校验和/SHA-1 正确、全部 23 处分支落在指令边界；zip 完整、v1 5621 条摘要一致 + PKCS#7 验签通过、v2 摘要+RSA 通过、STORED 条目 4 字节对齐。未真机验证。
- 产物：`ysy_mod_v25_pad.apk`（71,396,688 B，双架构，minSdk 22，v1+v2 签名，SHA-256 `ca8a2c3f70a433a06e1c1ea6df5eed0349d0297557ab0c9b3f537400461e0b29`）。脚本在 `.workbuddy/scripts/v25/`。
- **后续更正**：该版（以及 v23_pad / v24_pad）手写的 v2 签名块格式有误（见 v26 段"签名修复"），Android 7+ 校验 v2 失败无法安装，仅 v1 有效（Android 5.x 可装）。v26 起改用官方 apksigner 重签修复。

## v26_pad — 彻底清除应用内自营广告/运营位/云存推广（仅平板版）

- 背景：v25 只清掉了亮度与帧监测相关问题。第三方广告 SDK 在 v21/v22 已失效（`ADService.obtain` 恒返回 null），但 App 自营的运营位广告仍在：首页运营位图片弹窗、设备列表上下 banner 与列表内悬浮图标、预览/事件页 banner 与浮窗广告、预览页云存推广弹窗、添加设备后云存推广页、消息页 banner/AI 营销触点/列表内插广告、我的页跑马灯与广告信封、退出登录弹窗广告、活动面板等，多为服务端下发。
- 做法：不改结构，仅对 `code_item` 的 `insns` 区整段替换为最小返回（`return-void` / `const/4 v0,0; return v0` / `return-object` 视返回类型），其余填 `nop`；`insns_size`/`tries`/`registers` 均不变，重算 header adler32 与 SHA-1。共改 3 个 dex、97 个方法：
  - `classes7.dex`（89 个）：
    - 设备列表码：`X35DeviceListFragment` 的 `showHomePopupDialog`、`showAdvertCustomizePrompt`（设备归属广告图）、`handleLoadSelfAdResult`、`showPromotionCloudDialog`、`showPromotionCloudUnSupportTFCardDialog`、`showDeviceAdCloudResult`、`showNewDeviceAdCloudResult`、`showFreeTrialCloudAdDialog`、`remindDevCanTryAdCloud`、`tryToShownAdFreeDialog`、`loadInterstitialAd`、`showInterstitialAd`、`tryToLoadInterAd`、`tryToShowInterAd`、`isInterstitialReady`、`addOrReplaceTopBanner`、`showActivePanel`、`showCloudIntroduceDialog`；
    - 地址：`DeviceListHelper` 的 `getTopBannerAd`、`getBottomBannerAd`、`getAdvertisementUrl`、`processAndShowAds`、`getHomePopupOperation`、`getDeviceListVas`、`getMyPageVas`、`parseShoplineData`、`callbackAdCloudPrompt`、`hasUnSupportTFCardDevicesAndShowH5PromotionDialog`；
    - `X35DeviceListPresenter` 的 `loadTopSelfAd`、`loadBottomSelfAd`、`loadBottomFloatAd`、`getAdvertCustomize`、`canShowBottomSelfBannerAd`；
    - 预览/事件：`X35LiveConfigPresenter`（`loadBannerAd`/`loadFloatAd`）、`X35EventConfigPresenter`（`loadCloudBannerAd`/`loadCloudBannerMiddleAd`/`loadTFBannerAd`）、`X35SurfaceConfigPresenter` 与 `SurfaceConfigPresenter`（`showAdPromotionDialog`/`loadAdBackgroundImage`）、5 个预览 Activity（`X35CommonDisplayActivity`、`CommonDisplayActivityV3`、`X35DualCameraDeviceDisplayActivity`、`X35TripleCameraDeviceDisplayActivity`、`QuadrupleCameraDeviceDisplayActivity` 的 `showCloudPromotion`）、`X35LiveControlFragment`（`showBannerAd`/`showFloatAd`）、事件控制页 5 个类的 banner 方法；
    - 消息/我的：`X35NewMessageCentreFragment`（`handleOperationBanner`/`handleShopLineBanner`/`refreshBanner`/`initBottomFloatView`/`loadAiMarketingTouchForList`/`handlerRefreshAlarmAd`/`adFreeBusinessStart`）、`MyPageMarqueeController`（`start`/`refreshExpect`/`render`/`showOps`/`showShopline`）、`LogoutHelper.preLoadLogoutAD` 与 `LogoutHelper$LogoutDialog.showAdView`、`AlertMessageDisplayActivity.showCloudFloatingBanner`、`X35AlertMessagePresenter.showTipsViewByAdType`、`X35MessageItemAdapter`（`adapterAlarmAdPosition`/`handlerRemoveAlarmAd`/`clearAlarmNativeAd`/`isNativeAdItem`/`getTotalMessageAdNum`）、`X35MainListFragment`（`initAdFreePromote`/`showActiveAdFree`/`addDeductionRewardAdIcon`）、`X35PersonalCentreFragment.adFreeBusinessStart`；
    - 判断类：`MessageCentreBannerHelper` 的 5 个 `shouldShow*Banner` 恒 false、`ShoplineExpectChecker` 两个判断恒 false；
  - `classes13.dex`（1 个）：`AdvertiseEnvelopeDialog.show`（设置页广告信封弹窗）；
  - `classes16.dex`（7 个）：`shouldCheckCloudPromotion` 恒 false（Add2ServerActivity / ConfirmScanDeviceV4Activity / X35ConfirmScanDeviceActivity / AddDeviceSuccessV3Activity / AddIDDeviceActivity / AddLanDevicesActivity / AddQrPairDeviceSuccessActivity），阻断添加设备后跳云存推广页。
- 保留：正常业务（云存到期/离线提醒、固件升级、设备设置、云存商城入口本身）与 v25 的帧监测/亮度修改不动；`handleSelfAd` 等返回对象的方法未改（由数据源置空/入口置空阻断，避免返回 null 引发 NPE）。
- 校验：3 个 dex 校验和/SHA-1 正确、APK 内与补丁一致；v25→v26 的字节差异仅在 header 8–32 与这 97 个方法的 insns 区（0 处越界）；97 个方法逐一反汇编确认首条为 return、其余全 nop；97 个方法中 13 个带 try 表的方法保留原 tries（覆盖的 nop 仍为合法指令边界）；STORED 对齐 0 错。未真机验证。
- **签名修复（解决"安装包似乎已损坏"）**：v23–v25 及 v26 首版使用自写 v2 签名块，存在两处格式错误——digests/signatures 元素缺少内层 `LP(digest)`/`LP(signature)`（官方 apksigner 报 `Malformed APK Signature Scheme v2 signature record #1`），内容摘要也未按 1 MB 分块合并三段后单次 SHA-256。Android 5.x 只用 v1 尚可安装，Android 7+ 校验 v2 失败即提示安装包损坏。v26 现改用官方 `apksigner`（build-tools 34）对对齐后的未签名包重新签名，`v1+v2` 同时通过（证书与 v23–v25 相同，可直接覆盖安装）。
- 产物：`ysy_mod_v26_pad.apk`（71,384,441 B，双架构，minSdk 22，v1+v2 签名，SHA-256 `a7a3f09ed9eddbea33bcf2415286378229ba90f35842fc8384a7713e9c52c6d8`）。官方 `apksigner verify` v1/v2 均通过、`zipalign -c 4` 通过。脚本在 `.workbuddy/scripts/v26/`（`build_apk.py` 生成对齐未签名包，再用 `apksigner sign` 签名）。

## v27_pad — 去掉原版 60 秒无首帧「连接失败 / 联系客服」兜底报错（仅平板版）

- 现象：v26 运行一段时间后弹出全屏提示，正文「连接失败」+ 按钮「联系客服」（且会被强制转到横屏）；退回竖屏重新进入预览又可正常播放。
- 根因（原版逻辑，v25 未处理）：`LiveControlPresenter.startPlay()` 在单通道、播放器未启动时 `postDelayed(mNoFrameTimeoutRunnable, 60000)`（`lambda$startPlay$4$...`）。60 秒内没收到首帧（`onRenderedFirstFrame` 会 `removeCallbacks`），该 runnable 执行 `mRenderPipe.dismissLoading(channel)` + `view.showPlayError(-290, channel)`：
  - `X35LiveControlFragment.showPlayError(-290)`：`sparse-switch` 的 `-290` 分支取 `SRC_myDevice_deviceStatus_authFail` = "连接失败" → `showErrorPromptOnFloat("连接失败")`（非空文案时若当前是竖屏还会 `requestOrientation(1)` 强转横屏）+ `resetStatusPlayError(-290, msg)`；
  - `X35DisplayFloatFragment` 收到 `play_error` 后加载全屏错误层 `main_layout_display_float_play_error_x35`，当文案等于 "连接失败" 时把按钮文字替换为 `devicelist_Contact_Customer_Service` = "联系客服"，点击跳帮助/客服。
- 触发链路：v25 的退避重连在长时间修不回来时，两次 `startPlay`（由 `bundle_replay_action` → `reconnectedAutoPlay()` 的 `stopPlay+startPlay` 触发）间隔会拉长到 60 s 以上（如退避 120/240/480 s，或 3 轮后每 300 s 探测），于是原版这个 60 s 定时器在下一轮重试之前先触发，弹出错误层并被 `resetStatusPlayError` 打断功能栏；退回竖屏再进预览会重建页面重新 `startPlay`，流恢复即正常播放。
- 改动：`classes7.dex` 中 `Lcom/zasko/modulemain/mvpdisplay/presenter/LiveControlPresenter;` 的 `lambda$startPlay$4$com-zasko-modulemain-mvpdisplay-presenter-LiveControlPresenter()V`（25 code units，tries=0）指令区原地改写：保留开头 `mRenderPipe.dismissLoading(channel)`（@0..@21 原样），@22 起改为 `return-void` + 全 `nop`，删除 `getView()/check-cast/showPlayError(-290)`。
- 效果：帧停滞的恢复完全交给 v25 的 60 s 采样 + 退避重播/P2P 重建循环（可长期反复重试、不弹窗、不打断）；首帧正常到达时仍由 `onRenderedFirstFrame` 取消定时器，正常路径不受影响。
- 校验：`classes7.dex` 在 APK 内与补丁一致、校验和/SHA-1 正确；v26→v27 字节差异仅在 header 8–32 与该方法的 insns 区；补丁后反汇编为 `iget-object / if-eqz / iget-object / iget / invoke-interface dismissLoading / return-void` + 13 个 nop；APK 仅 `classes7.dex` 与原包不同；官方 `apksigner verify` v1+v2 通过、`zipalign -c 4` 通过、证书与 v26 相同（可直接覆盖安装）。未真机验证。
- 产物：`ysy_mod_v27_pad.apk`（71,384,441 B，双架构，minSdk 22，v1+v2 签名，SHA-256 `f207059d87909e4d9e6b52a1e9f13e4d238d07e57b6c8a2ddfa3ae863c68ab05`）。脚本在 `.workbuddy/scripts/v27/`。

## v28_pad — 修复自动重连时界面被强制退回竖屏（仅平板版）

- 现象：横屏预览下触发自动重连时，界面会自己切回竖屏（常伴随错误提示出现、画面停住）。
- 根因（原版逻辑，v25–v27 未处理）：
  1. `X35DisplayFloatFragment.onContactAvailable()` 处理 float 桥上的 `play_error` 广播：只要 `play_error` 非空且 `isPortrait()==false`（横屏），就执行 `mIDisplayView.requestOrientation(1)`（@2420–@2442）——即「横屏下任何播放报错都强制锁成竖屏」。横屏控件 `X35LiveControl4LandFragment.showPlayError()` 除 `-270` 隐私外几乎所有错误码都汇到 `showErrorPromptOnFloat(msg)` → `ContactBridge.send(play_error=msg,…)`，消息正好投递到 `X35DisplayFloatFragment`，于是横屏 → 竖屏。
  2. 自动重连期间最常触发的是：P2P 断开（含 v25 每轮第 4 次重试的 `disconnect+connect` 强拆重建）→ `JALivePlayer.onDisconnected` → `onPlayError(-50)` → `LiveControlPresenter$7` 在「网络已连接」分支置 `isDisconnected=true` 并 `postDelayed(ShowDisconnectedPlayErrorRunnable, 6000)`；6 秒后若仍未在播放且无 loading，就 `showPlayError(-50, ch)` → 横屏 fragment 落入 default 分支取「网络连接失败，请稍后重试」→ `showErrorPromptOnFloat(msg)` 对单通道网络错误还会 `stopPlay([])`（把刚发起的重连直接停掉）+ 发 `play_error` → 强制竖屏。
- 改动（`classes7.dex`，仅改指令字节，不改 `insns_size`/`registers`/`tries`）：
  - A. `X35DisplayFloatFragment.onContactAvailable()`：`@2428` 的 `if-eqz v0, +0b`（v0=`isPortrait()`）改为无条件 `goto +0b`（字节 `38 00 0b 00` → `28 0b 00 00`，跳转目标仍是 @2450），跳过 `requestOrientation(1)`；横屏下再遇到任何播放错误提示都不再转竖屏。
  - B. `LiveControlPresenter.lambda$new$7$…()V`（即 `ShowDisconnectedPlayErrorRunnable` 本体，95 units）：方法开头改为 `return-void` + 其余全 `nop`，6 秒延迟的 -50「网络连接失败」弹窗/`stopPlay` 不再触发，重连不被打断也不弹窗。
- 效果：横屏预览下自动重连（60 s 帧停滞采样 + 退避重播/P2P 重建）全程保持横屏、不再被 -50 错误打断；真正断网/离线时的即时报错与其它错误码提示仍保留（只是不再强制改方向）。
- 校验：`classes7.dex` 在 APK 内与补丁一致、校验和/SHA-1 正确；与 v27 的 `classes7.dex` 逐字节对比，差异仅在 header 8–32、A 处 @2428 起 4 字节（3 字节变化）与 B 处 95 units；APK 仅 `classes7.dex` 不同；官方 `apksigner verify` v1+v2 通过、`zipalign -c 4` 通过、证书与前版相同（可直接覆盖安装）。未真机验证。
- 产物：`ysy_mod_v28_pad.apk`（71,384,442 B，双架构，minSdk 22，v1+v2 签名，SHA-256 `1a7011dd9eca1230d32cbccf289d75e1102a597774b40e57fd76bceec6f3b97a`）。脚本在 `.workbuddy/scripts/v28/`。

---

## 后续可做（v22 后遗留）

- GMS 12.25 MB：19 个业务类引用（地图 / Google 登录 / Play 评分）。
- 阿里云 19.62 MB + fastjson：123 个业务类引用（linkvisual / IoT / AliLog）。
- 梯队 3：原生库 linkvisual / OAID、已下线业务类、assets 小项。
- 设备告警页（`AlertMessageDisplayActivity`）仍有 AI 示例卡 ItemAiCard 和云存升级浮层。
