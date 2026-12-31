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

---

## 后续可做（v22 后遗留）

- GMS 12.25 MB：19 个业务类引用（地图 / Google 登录 / Play 评分）。
- 阿里云 19.62 MB + fastjson：123 个业务类引用（linkvisual / IoT / AliLog）。
- 梯队 3：原生库 linkvisual / OAID、已下线业务类、assets 小项。
- 设备告警页（`AlertMessageDisplayActivity`）仍有 AI 示例卡 ItemAiCard 和云存升级浮层。
