# The Sterling 网页预览

本预览按参考网站的首页结构制作，并保留可替换的纯色图片区块。首屏原有的“即将推出 / Coming soon”已经改为 WhatsApp 联系入口；所有 WhatsApp 链接均指向 `https://wa.me/85284939175?&text=`，查询热线也统一为 `85284939175`。

## 页面文案与动画

- 完整项目定位使用“西九盛與靜．都會核心”。
- 大标题依参考页面视觉排版使用两行“盛與靜 / 都會核心”。
- 页面滚出视口时动画状态会重置，再次进入时会重新播放。
- 占位视觉均为不同颜色的纯色区块，方便后续替换为正式图片。

## 上传楼盘资料

将 PDF 文件放入 `assets/files/documents/`，并使用以下文件名：

- `sales-brochure.pdf`
- `price-list.pdf`
- `floor-plans.pdf`
- `payment-plan.pdf`

资料页会自动识别已上传的 PDF 并将“Awaiting file”改为“Open PDF”。

## 上传楼盘照片

将照片放入 `assets/files/photos/`，使用以下文件名：

- `photo-01.jpg` 至 `photo-06.jpg`

资料页会在对应位置自动显示照片。要增加更多照片或资料卡片，需要在 `files.html` 的 `photos` 或 `documents` 列表中增加一项。
# thesterling
