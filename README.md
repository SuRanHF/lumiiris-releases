# 璃瞳 · LumiIris Studio 官方正式版发布仓库

本仓库仅用于托管 **璃瞳 (LumiIris Studio)**（`com.lumiiris.studio`）Android 官方正式安装包、版本更新清单与内置更新公告（不含应用源代码）。

---

## 当前最新正式版

- **版本号**：**`v2.1.8`**（`versionCode = 41`，发布于 `2026-12-14`）
- **文件大小**：`25,972,570` 字节（**`24.77 MB`**，R8 压缩与资源裁剪构建；与过往正式版签名一致，可直接覆盖升级）
- **SHA-256**：`f5e4c254a6ae726134d1a26a1f60dc7eb2ebcac9b2e825299a4a72a580c7b01e`

### 下载与在线升级渠道

- **应用内自动升级（推荐）**：打开底部 **「设置」**（旧版名为「风格与推送」）→ **「立即检查更新」**（支持 Gitee 国内主源 + jsDelivr / GitHub 自动回退）
- **GitHub Releases 下载**：[LumiIris v2.1.8](https://github.com/SuRanHF/lumiiris-releases/releases/tag/v2.1.8) · [直接下载 APK](https://github.com/SuRanHF/lumiiris-releases/releases/download/v2.1.8/LumiIris-v2.1.8.apk)
- **国内加速直链**：[ghfast.top 镜像下载](https://ghfast.top/https://github.com/SuRanHF/lumiiris-releases/releases/download/v2.1.8/LumiIris-v2.1.8.apk)
- **天翼云盘备用下载**：https://cloud.189.cn/web/share?code=NRfquinUjm6r （访问码：**`9tv6`**）

---

## 近期正式版更新说明

- **v2.1.8（本次正式大更新，汇总 v2.1.0 ~ v2.1.8 全部能力）**：
  - **导入自动分组 & 颜色分组 1:1 对齐电脑版 EXE**：修复多眼大图拆成几十组的问题，同一批拆图稳归 1 组；多图连续导入升级为单次原子批处理；拆图内置外环虹膜 LAB/HSV 自动同色识别（素眼+桃心纵向 2×2 与横向相邻同色对自动聚拢并打色标）；排版引擎补齐跨组同色同直径并组、分区色块/上下分区同色紧贴+异色宽过道与混排同色聚合；分组面板新增「绑同色组」多选绑定与点击色标解绑/拆组。
  - **画布拖拽调序 + 「123 调序」编号板**：画布支持 0.22 秒长按实时让位插队/互换（支持「单对 / 整款」切换且整款绝不劈裂目标款）；新增 4 列编号调序板（点选互换、点选插队、依次点排、置顶、一键反转），1 秒把 `1 2 3 4` 重排为 `3 2 1 4`。
  - **电脑版生产级功能全量对齐**：新增常驻眼珠库、单款与整组铺满权重独立调节、极速多尺寸队列批量出图、左右眼独立分图、可拖拽分区标注、同心眼底垫片、2400 DPI 导出、Photoshop 级重采样、真 CMYK/8 & RGB/8 分层 PSD 导出、自定义文件名模板与 `.lumiiris` 完整工程包互通。
  - **全新精简工作台 UI + 四套实时布局切换**：新增经典 / 方案 A / 方案 B / 方案 C 四套工作台布局实时切换与自定义主题色板，大幅提升画布可视面积，所有方案顶栏均配备一键「排好」。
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
