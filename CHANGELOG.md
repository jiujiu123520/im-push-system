# 更新说明

## 2026-12-15 · PWA 体验与性能大版本

### webpush PWA 前端（`webpush/app.js` + `webpush/index.html`）

#### 新增功能

- **一键复制全文**：每条消息卡片底部新增「复制」按钮，一键复制完整正文；长文处于折叠状态也不影响，复制的是原始全文（`navigator.clipboard` + `execCommand` 自动降级，iOS 兼容）
- **打开自动回顶部**：冷启动与回前台自动滚回最新消息；点通知进入的深链定位不受影响（高亮定位在渲染后执行）
- **按钮热区扩大**：「展开」「复制」可见尺寸微增，点击热区约翻倍（透明 padding 外扩 + 负 margin 抵消），手指好点且布局不突兀

#### 性能优化（冷启动从数秒级降到约 1 秒）

- **初始化并行化**：消息同步（`syncLatest`）与订阅初始化（`initPush`）由串行改为并行；同时去掉每次冷开重复拉取两遍消息的冗余请求，网络请求减半
- **订阅状态乐观渲染**：打开瞬间先用本地缓存显示「已订阅（确认中…）」，Service Worker / 网络确认后自动修正——订阅状态 0 秒可见
- **增量渲染**：新消息前插单卡、删除移除单卡、搜索过滤切换卡片显隐、加载更多尾部追加——高频路径均不再整列 `innerHTML` 重建
- **展开/收起单卡片局部更新**：原实现走全局 `render()` 重建全部卡片（iOS 上数百毫秒延迟），现仅切换该卡片 class，即点即开

#### 缓存与更新机制

- **静态资源版本化**：`index.html` 引用 `app.js?v=xxx`，改版换版本号即绕开缓存
- **nginx 分级缓存**（需配合 `deploy/nginx/push-system.conf`）：入口页/manifest 每次回源校验；`app.js` / `shared.js` / `icon.svg` 缓存 1 天；`sw.js` 严格 no-store

### 部署模板（`deploy/nginx/push-system.conf`）

与线上实际优化状态同步：

- 新增 **gzip** 压缩（JS/JSON/SVG 文本传输量约降 70%）
- `/webpush/` 由全局 no-cache 改为 **map 分级缓存**（见上）
- SSL 配置示例补充 `ssl_session_tickets` 与 `ssl_early_data`（TLS 1.3 0-RTT，复用连接省一个往返；本系统接口均为幂等可安全开启）

### 安装命令（与源码实际状态同步）

```bash
# 国内服务器（经 gh-proxy 加速）
curl -sSL https://gh.jasonzeng.dev/https://raw.githubusercontent.com/jiujiu123520/im-push-system/main/deploy/setup.sh -o /tmp/setup.sh
sudo bash /tmp/setup.sh

# 海外服务器（直连）
curl -sSL https://raw.githubusercontent.com/jiujiu123520/im-push-system/main/deploy/setup.sh -o /tmp/setup.sh
sudo bash /tmp/setup.sh
```

### 已知平台行为（非缺陷）

- iOS 会吊销长期闲置（1~3 天未打开）主屏 PWA 的推送订阅，表现为「锁屏收不到通知」；打开 PWA 时自愈机制会自动重建订阅并提示。**每天打开一次 PWA 可最大限度避免**
- 在 QQ / 微信等第三方内嵌浏览器中打开订阅链接：缓存 / Service Worker / IndexedDB 均受限，且该环境产生的订阅 endpoint 不会被 iOS 唤醒——请始终用主屏图标或 Safari 打开

---

## 更早版本

- `48067d7` fix(webpush): 内联脚本在解析期写 manifest 地址——解决 iOS 预取 manifest 早于 app.js 执行导致主屏图标丢 Key
- `c8434ef` fix(webpush): IndexedDB 失效连接自动重连重试——iOS 冻结后台 PWA 关闭 IDB 连接导致自愈报错
- `c33bd50` fix(webpush): 添加主屏带 Key 不再要求从专属链接页打开
- `3c1bc72` feat(webpush): 主屏图标记住 Key——链接模式重写 manifest 为带 Key 动态版
- `e73a555` feat(admin): Key 管理页新增订阅链接按钮
