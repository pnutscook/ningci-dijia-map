# 定级底图 · 飞书网页应用 部署说明

> **当前状态（已上线）**：GitHub Pages 已部署并验证通过
> 地址：https://pnutscook.github.io/ningci-dijia-map/
> 深链示例：https://pnutscook.github.io/ningci-dijia-map/?lng=121.549805&lat=30.034610&zoom=16
> 仓库：https://github.com/pnutscook/ningci-dijia-map （Pages 源分支 main / 根目录）
> ⚠️ 已知限制：`*.github.io` 在中国大陆需代理（本机实测：直连不通，Clash 全局模式 200）。
> 组内其他人若没有代理会打不开；要人人都能开，需换国内可达托管（对象存储+域名 或 Vercel）。

目标：在飞书群右上角（群侧边栏）点开一个可缩放、可拖动、能打点画范围的定级地价地图。

---

## 0. 交付物

```
dist/index.html          单文件 H5（1.5 MB，含 501 个定级面，无外部数据依赖）
卡片模板_定级查询.json    消息卡片模板（图片 + 字段 + 按钮）
签名服务示例_signature.js 可选：只在需要免登/分享/JSAPI 时用
```

H5 依赖两个外部资源：高德 JS API（webapi.amap.com）。其余全部内联，直接放在静态托管上即可。

---

## 1. 前置：一个 HTTPS 地址

飞书网页应用只接受 **HTTPS**，且域名要填进「H5 可信域名」。三种零成本/低成本方案：

| 方案 | 说明 | 注意 |
|---|---|---|
| GitHub Pages | 建仓库 → 传 `index.html` → Settings→Pages | 地址形如 `https://<user>.github.io/<repo>/`，无需备案 |
| 对象存储静态网站 | 阿里云 OSS / 腾讯云 COS 开「静态网站」+ 默认 HTTPS 域名 | 自定义域名要绑证书 |
| 自有服务器 / Nginx | 放 `dist/` 下 | 需能出公网 HTTPS |

> 域名一旦定下来，后面三处要一致：① 托管地址 ② 飞书 H5 可信域名 ③ 高德 key 的域名白名单。

---

## 2. 上传

把 `dist/index.html` 传到上面选的地址，确保根路径直接打开就是地图。

自检（浏览器打开应看到地图 + 「当前不在飞书内打开」提示条）：

```
https://pnutscook.github.io/ningci-dijia-map/?lng=121.549805&lat=30.034610&zoom=16
```

带 `lng/lat/zoom` 参数应自动定位并反查级别——这是卡片按钮跳转用的格式。

---

## 3. 飞书开发者后台配置

进入 https://open.feishu.cn/app ，选现有机器人应用（或新建自建应用）。

1. **添加能力**：应用能力 → 添加「网页应用」。
2. **网页应用配置**
   - 桌面端主页：`https://pnutscook.github.io/ningci-dijia-map/`
   - 群侧边栏：同一地址（这就是"插件"入口）
   - 移动端主页：同一地址（H5 已做窄屏适配）
3. **安全设置 → H5 可信域名**：填 `pnutscook.github.io/ningci-dijia-map`（不带路径、不带 https://）。
4. **高德 key 白名单**：到高德开放平台给该 key 配置域名白名单，或新建「Web端(JS API)」专用 key 并替换 `index.html` 里的 `key=`。
5. **权限**（仅免登/分享需要，纯看图可跳过）：
   - `contact:user.base:readonly`（拿当前用户 open_id）
   - 无需申请消息类权限
6. **版本管理与发布** → 创建版本 → 申请发布 → 企业管理员审核 → 设置可用范围（建议只放开项目组成员）。

---

## 4. 在群里用起来

**方式一：群侧边栏**
群设置 → 群应用/网页应用 → 添加，之后群右上角即可点开。

**方式二：AppLink（可放在消息卡片按钮里）**

```
https://applink.feishu.cn/client/web_app/open?appId=<cli_xxx>&mode=sidebar
```

带定位参数时用 `lk_target_url`（`path` 参数不能携带 `?` 与 `#`）：

```
https://applink.feishu.cn/client/web_app/open?appId=<cli_xxx>&mode=sidebar
  &lk_target_url=https%3A%2F%2Fpnutscook.github.io%2Fningci-dijia-map%2F%3Flng%3D121.549805%26lat%3D30.034610%26zoom%3D16
```

`mode` 取值：`sidebar`（侧边栏，桌面端推荐）、`window`（独立窗口）、`appCenter`（工作台）、`window-semi`（小窗）。

---

## 5. 验收清单

- [ ] 手机飞书打开，底部面板不遮挡地图操作（已在 390×844 验证）
- [ ] 点地图任意点，右侧/底部出级别、7 类地价、距边界距离
- [ ] 画面/画矩形后显示面积（㎡）和所在级别
- [ ] 「复制定位链接」出的链接贴回群里，点开能定位到同一位置
- [ ] 卫星底图可切换，定级面轮廓仍可见
- [ ] 级别筛选、补绘面开关生效

---

## 6. 可选：免登与分享（需后端签名）

纯查图不需要。若要显示"当前用户"或调 `tt.shareAppMessage` 分享回群，需要：

1. 后端取 `tenant_access_token` → `jsapi_ticket`
2. `signature = sha1("jsapi_ticket=..&noncestr=..&timestamp=..&url=..")`
3. 前端 `h5sdk.config({appId, timestamp, nonceStr, signature, jsApiList:['tt.getSystemInfo','tt.shareAppMessage'], onSuccess, onFail})`

示例见 `签名服务示例_signature.js`。注意 `url` 必须由前端用 `encodeURIComponent(location.href.split('#')[0])` 传，不能手拼。

---

## 7. 数据与合规提示（建议写进报告或图注）

- 定级面：46 个原有 KML 等级面 + 296 个影像判读补绘面（图面色级一致率 95.2%，不代表界址精度）
- 基准日 **2015-12-01**，进测算前须按甬征估委〔2024〕3号第二十七条(二)做期日修正
- 坐标系 **GCJ-02**，与高德底图同框架；导出给 WGS84/CGCS2000 系统时必须转换
- 宗地正式定级须对照官方定级图，本图为初查用途
