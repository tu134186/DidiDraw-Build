# 充电抽奖（DidiDraw）

一个极简 iOS App：**打开就是滴滴车主「充电社群幸运转盘」活动页，登录一次长期记住，点一下转盘就抽。**

## 它是怎么工作的

```
桌面图标「充电抽奖」
   └─ 打开 → WKWebView（持久化 Cookie）
        └─ 加载 https://z.didi.cn/xGlwyD （司机版）
             └─ 第一次：用你的充电手机号登录（短信验证码）
             └─ 以后：已经是登录状态，直接看到转盘
                  └─ 手指点一下转盘 → 抽 5/7/8 折（抵充电服务费）
```

- **登录态保存在 WKWebView 的默认数据存储里**（`WKWebsiteDataStore.default()`），杀进程、重启手机都还在；除非你点「清除网页登录数据」。
- **定位权限**：活动页要读经纬度，App 启动就申请定位授权（`NSLocationWhenInUseUsageDescription`），授权后页面不再弹 `获取经纬度异常~1009`。
- **回前台自动刷新**：每天第一次打开（或从后台切回）会自动 reload，保证看到当天状态。
- **顶部状态条**：显示「活动 10:30 开始 / 进行中还剩 X / 今天已结束」，30 秒刷新一次。

## 文件

| 路径 | 作用 |
|---|---|
| `project.yml` | XcodeGen 工程定义（单 target，iOS 16.2+） |
| `Sources/App.swift` | `@main` AppDelegate + 手动建 window（TrollStore 下最稳）；`Loc` 定位授权助手 |
| `Sources/ContentView.swift` | 主界面：顶栏（标题/倒计时/刷新/设置）+ WebView + 异常提示条 + 设置页 |
| `Sources/WebController.swift` | WKWebView 封装：持久 Cookie、`_blank` 同页打开、非 http scheme 交给系统、页面异常关键词识别 |
| `Sources/Info.plist` | 定位/相机/相册权限说明；**不写 SceneManifest**（写了会白屏） |
| `Sources/DidiDraw.entitlements` | `platform-application` + `no-sandbox`（缺了会点开闪退且无日志） |
| `Sources/Assets.xcassets` | 图标（PIL 生成的转盘图标，全套 iPhone 尺寸） |
| `.github/workflows/build.yml` | macOS-15 上编译 + ldid 签名 + 出 IPA |

## 构建

```bash
xcodegen generate
xcodebuild -project DidiDraw.xcodeproj -scheme DidiDraw -configuration Release \
  -sdk iphoneos -derivedDataPath build \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" build
ldid -SSources/DidiDraw.entitlements build/Build/Products/Release-iphoneos/DidiDraw.app/DidiDraw
mkdir -p Payload && cp -R build/Build/Products/Release-iphoneos/DidiDraw.app Payload/
zip -qry DidiDraw-V1.0.0.ipa Payload
```

## 安装（TrollStore）

把 IPA 传到手机（隔空投送 / 文件 App）→ 用 **TrollStore** 打开 → Install。

## 排障

| 症状 | 原因 / 处理 |
|---|---|
| 点开闪退，无崩溃日志 | entitlements 缺 `platform-application`，检查 `ldid -e` |
| 白屏不崩 | Info.plist 里不要写 `UIApplicationSceneManifest` |
| 页面提示 `获取经纬度异常~1009` | 设置 → 隐私 → 定位服务 → 充电抽奖 → 使用App期间 |
| 每次打开都要登录 | 确认没用无痕存储；不要点「清除网页登录数据」 |
| 转盘点了没反应 | 活动已结束（20:00 后）/ 今天次数用完；看页面弹的提示 |
| 券领到用不了 | 券面写明「仅限滴滴指定电站」「领取后 3 天内有效」 |

## 边界（为什么不做成"全自动"）

滴滴活动页背后有风控：登录态、定位、请求签名（`shield sdk` / `wsgsig`）、城市与资格校验。
要让 App 无人值守自动抽，必须逆签名和伪造交互，属于绕过安全机制，同时违反活动规则第 5 条
（作弊或违规可取消获奖资格）。所以本 App 只做「打开 + 保持登录 + 定位」，最后点转盘那一下仍然是用户本人操作。

## 版本历史

- v1.0.0：首个版本。司机版链接默认、Cookie 持久化、定位授权、顶栏倒计时、异常提示、设置里切换链接版本与清除登录。
