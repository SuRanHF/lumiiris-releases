# 璃瞳 · LumiIris Studio 官方正式版发布仓库

本仓库仅用于托管 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）Android 官方正式安装包、版本更新清单与内置更新公告（不含应用源代码）。

---

## 当前最新正式版

- **版本号**：**`v2.0.12`**（`versionCode = 32`，发布于 `2026-12-06`）
- **文件大小**：`25,448,282` 字节（**`24.27 MB`**，首次启用 R8 压缩与资源裁剪，较 v2.0.11 的 `114.1 MB` 缩小 **78.7%**；签名一致可直接覆盖升级）
- **SHA-256**：`9381d40e37941ca1a4f05f726060100eb1c08e41ff0e61222d5e077b8b769423`

### 下载与在线升级渠道

- **应用内自动升级（推荐）**：打开底部 **「风格与推送 → 立即检查更新」**（支持 Gitee 国内主源 + jsDelivr / GitHub 自动回退）
- **GitHub Releases 下载**：[LumiIris v2.0.12](https://github.com/SuRanHF/lumiiris-releases/releases/tag/v2.0.12) · [直接下载 APK](https://github.com/SuRanHF/lumiiris-releases/releases/download/v2.0.12/LumiIris-v2.0.12.apk)
- **国内加速直链**：[ghfast.top 镜像下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-releases/releases/download/v2.0.12/LumiIris-v2.0.12.apk)
- **天翼云盘备用下载**：https://cloud.189.cn/web/share?code=NRfquinUjm6r （访问码：**`9tv6`**）

---

## 近期正式版更新说明

- **v2.0.12**：重构 PNG 多图自动拆分与配对（保护眼球内部白高光、屏蔽边缘碎块误吸、清理离群大小差异并补全漏配）；启用 R8 压缩将包体由 `114.1 MB` 减至 `24.27 MB`；新增 20 步撤销/重做、多页整套批量导出 PNG、50mm 实寸校验尺、同款多尺寸混排；接入 jsDelivr CDN 更新加速、自动过期缓存清理及设置页存储/工程重命名管理。
- **v2.0.11**：修复手机竖屏排版超 1 页时翻页按钮被底栏遮挡的问题；修复 PNG 成对导入时左右眼变形、大小不一致问题。
- **v2.0.10**：修复小图/低像素原图高清放大导出时的 `Bitmap.setPixels` / `Current page not finished!` 导出失败问题；增加 PDF 导出低内存自动降清分档保护。
- **v2.0.9**：完善 Mac/iPad 广色域、CMYK、调色层与图层样式 PSD 还原；增强导出报错提示与纯文本诊断日志一键导出/复制。
- **v2.0.0 ~ v2.0.8**：引入 2.5D 娃头试戴室、精确眼眶抠图、多风格 UI（Cupertino / Miuix / Liquid Glass / Material 3 Expressive）、最大 100mm 尺寸支持与测试版/正式版更新源切换。

---

## 测试版尝鲜通道

如果想体验提前预览分支版本，可前往独立测试仓库：[SuRanHF/lumiiris-test-releases](https://github.com/SuRanHF/lumiiris-test-releases)

- 正式源默认地址：
  - Gitee 国内镜像：`https://gitee.com/wanoujj/lumiiris-releases`
  - GitHub 官方源：`https://github.com/SuRanHF/lumiiris-releases`
