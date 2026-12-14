# MiniNav 极简导航

Cloudflare Workers + D1 的响应式导航站，包含前台、管理员后台、网站/分类/搜索引擎管理、主题设置和 JSON 导入导出。

## 功能
- 简约白色苹果风格，电脑/手机自适应
- 顶部搜索引擎切换；后台支持自定义搜索 URL 模板（搜索关键词使用 `%s`）
- 顶部分类筛选与网站卡片，自动从 Google S2 获取 favicon
- 浏览器定位天气（Open-Meteo，无需 API Key）与本地万年历
- 后台账号密码登录；站点、分类、搜索引擎增删改，显示/隐藏，排序
- 背景颜色、背景图 URL/本地上传、遮罩透明度、背景模糊；支持上传站点 Logo（图片≤900KB，数据存储于 D1）
- 后台网站与分类列表支持拖拽排序
- 管理员可在后台修改密码（新密码 PBKDF2 哈希保存，修改后会使现有会话失效）
- 前台深色/浅色模式切换（浏览器本地记忆）
- 天气定位失败时使用后台配置的备用城市
- 网站点击次数统计，在网站管理列表展示
- 导出 JSON 备份、导入 JSON 覆盖数据

## 部署

### 1. 准备 Cloudflare D1
```bash
npm install -g wrangler
wrangler login
wrangler d1 create mininav-db
```
把创建结果中的 `database_id` 填入 `wrangler.toml`，替换 `REPLACE_WITH_D1_DATABASE_ID`。

### 2. 初始化数据库
```bash
wrangler d1 migrations apply mininav-db --remote
```
本地开发时使用 `--local`。

### 3. 设置后台密码
```bash
wrangler secret put ADMIN_PASSWORD
```
输入强密码。默认后台账号为 `admin`；如需更改，修改 `wrangler.toml` 中 `ADMIN_USER` 并部署。

### 4. 部署
```bash
wrangler deploy
```
访问部署后的 Worker URL，点击“管理后台”登录。首次访问 API 会自动初始化默认分类和搜索引擎。

## 本地预览
```bash
wrangler dev
```

## 安全建议
- 请使用高强度 `ADMIN_PASSWORD`。
- 不要将密码写入代码或提交到版本控制。
- 导入 JSON 会覆盖现有导航内容，导入前请先导出备份。
- 浏览器天气定位需用户授权；定位拒绝时网站主体仍可使用。

## 说明
- 上传的背景图和 Logo 以 Data URL 存储在 D1 settings 表中；建议控制在 900KB 内，避免数据库空间及响应体膨胀。
- 网站图标通过 Google S2 favicon 服务获取；个别站点图标可能无法加载，界面会降级显示跳转标识。
- 天气使用 Open-Meteo，定位失败时根据后台备用城市调用地理编码。
- 网站点击量是前台点击事件的近似统计，不代表独立访客数。
