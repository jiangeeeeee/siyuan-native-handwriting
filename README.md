# 🖋️ 源生笔迹

在思源正文、PDF 和白板上手写。连续写汉字时，前面的字可以先排好。中英文能换成手写体，分数、根号和上下标也能自动排版。

[📦 下载 0.19.1](https://github.com/jiangeeeeee/siyuan-native-handwriting/releases/download/v0.19.1/package.zip)　·　思源笔记 3.8.4 及以上

## ✨ 0.19.1 新增

打开「智能美化」，勾选「文字识别」或「公式识别」。写完接着往下记，不用逐行点确认。

| 🖋️ 边写边排　写到下一个汉字时，前面认准的字就能先排好。 |
| :--- |
| ![连续写下“取相邻两点之间的差值”，停笔后再排完最后两个字](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0191-flow.gif) |
| **📓 上下分行**　“正弦”和“余弦”写得近，插件会尝试分两行读，让它们各自对着原来的波形。 |
| ![上下紧挨的两行字分别排在两条波形旁](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0191-stack.gif) |
| **🔤 中英混排**　FFT 全大写，Hz 只大写首字母。插件会参考字高和前后文判断大小写，也会核对英文单词之间的空格。 |
| ![把带有 50 Hz 和 FFT 的两行采样笔记换成霞鹜文楷](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0191-mixed.gif) |
| **📐 公式排版**　写 x²、x₁ 时，插件会看小数字在字母的右上方还是右下方。等号和数字挨得近，也会再核对笔画。 |
| ![手写二次方程，排版后保留平方的上标和下一行的等号](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0191-power.gif) |
| **🔎 重新识别**　圈住排好的文字，点「美化或还原笔迹 → 重新识别」。看过预览，点「应用」才会替换。 |
| ![在笔迹美化窗口把“电流力向”重新识别为“电流方向”，再点应用](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0191-retry.gif) |

动图用示例笔画回放，排版结果来自本机识别。两行字贴得太紧，仍可能漏字。圈住这一行，点「美化或还原笔迹 → 还原原迹」，就能找回自己写的那一版。

## 🧰 已有功能

### ✒️ 按自己的习惯写

| 想怎么写 | 在「智能美化」里怎么选 | 动图 |
| :--- | :--- | :--- |
| 📏 字写得有点斜 | 打开「自动排齐」。想让笔画更平滑，再打开「原迹美化」。 | [两行字排齐](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0190-ink.gif) |
| 🖌️ 换一种字迹 | 打开「文字识别」，在霞鹜文楷和马善政之间切换。 | [换成马善政](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0190-text.gif) |
| 🧮 推导公式 | 打开「公式识别」。有分数、根号或上下标时，建议把整条算式另起一行写。 | [勾股定理](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0190-formula.gif) |
| ⏱️ 慢慢写 | 「停笔后处理」默认等 0.9 秒，也可以选 1.5 秒或 2.5 秒。 | |
| 📝 课后再核对 | 有需要核对的内容时，点「可选校对」，对照手写改字，也能保留原迹。 | |

四个选项可以单独开，也能搭配用。第一次打开总开关，会同时开启自动排齐和文字识别。模型和字体随包安装，识别时无需上传笔迹。

### 🔍 放大讲义，留出草稿区

| 操作 | 用法 | 动图 |
| :--- | :--- | :--- |
| 🔎 看清图上的小字 | 在 PDF 页面笔记里按住 **Ctrl** 滚动滚轮。Mac 也可以用 **⌘**。松开按键就能翻页。 | [放大看图](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0180-zoom.gif) |
| 🎚️ 微调比例 | 拖动右下角的滑块，在 50% 到 300% 之间调节。点百分比回到 100%。 | |
| 🖊️ 在页边列式 | 用「扩充页面」加宽页边，再放大原题。手写和文字块会跟着原题一起缩放。 | [扩充页面](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-pages.gif) |

### 📚 按封面找讲义

| 功能 | 用法 | 动图 |
| :--- | :--- | :--- |
| 📥 导入 PDF | 在正文点「插入 PDF」，或在书架点「导入 PDF」。选好文件后挑个分类，也能当场新建。 | [导入讲义](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0172-import.gif) |
| 🗂️ 整理书架 | 每个分类是一篇思源文档。每行可排 1 至 6 份，封面下能看页数和上次编辑时间。点书名旁的「… → 移动到分类」就能换书架。 | [调整列数](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0172-shelf.gif) |
| 🔎 找回旧讲义 | 打开「源生笔迹-PDF仓库 → 未分类」。点书架上方的眼睛图标，在文档树里查看原来的文档。 | |
| 📌 挪动图文块 | 按住块标拖到本页任意位置。拖到一半按 Esc 取消，松手后也可以撤销。 | [原页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0172-drag.gif) · [空白页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0173-drag.gif) |

### 📖 读讲义，做批注

| 功能 | 用法 | 动图 |
| :--- | :--- | :--- |
| 📖 接着读 | 再点书架封面，回到这台设备上次读到的那一页。点正文里的摘录链接，就能回到原题。 | [续读](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0173-resume.gif) |
| 🧭 翻页 | 点大纲跳到章节，在缩略图下输入页码，按回车直达。 | [大纲](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0150-outline.gif) · [跳页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-jump.gif) |
| ⭐ 收藏 | 点亮缩略图上的小星星，复习时打开「收藏」，集中看这一组题。 | [收藏](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-favorites.gif) |
| 🖍️ 画重点 | 鼠标拖选 PDF 原文，添一条波浪下划线，或给整句涂上高亮。原文需要能选中文字。 | [标注](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-markup.gif) |
| 📝 写解答 | 双击建块，回车另起一块。清空文字后点别处，空块自动消失，只有图片的块会保留。也可以从块菜单删除，保留页面和手写。 | [图文混排](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0170-blocks.gif) |
| 🔗 摘录回正文 | 圈住原题和笔迹，点「引用到正文」，默认插在刚才的光标处。展开「插入位置」可另选文档。点正文链接回到原页，点页上角标查看引用。 | [跳回原题](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0160-backlink.gif) |
| ↕️ 插入空间 | 从缺了一步推导的地方向下拖，下面的笔迹跟着下移，原题不动。想带上图文块，在「更多 → PDF 页面」里勾选一起移动。 | [腾出空白](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0170-space.gif) |
| 📐 加一页草稿纸 | 用「插入页」加一张方格纸或横线纸。右键或长按缩略图，可在前后插入空白页。 | [插页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-blank.gif) |
| 📑 整页整理 | 右键或长按缩略图，复制、剪切整页。在同一思源窗口打开另一份 PDF，也能连同笔迹和图文块一起粘贴。 | [复制](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-transfer.gif) · [剪切](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-cut.gif) |
| 🧽 重新做题 | 从橡皮里选「清除本页手写笔迹」，保留高亮、图形和思源块。清错了可以撤销。 | [清除手写](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-erase.gif) |
| 📤 对照与分享 | 在「更多 → PDF 页面」打开原 PDF。圈出一道题导出 PNG，或把带批注的讲义另存为 PDF。 | [看原件](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0170-original.gif) · [导出](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-export.gif) |

### 🖋️ 手写、画图和白板

| 功能 | 用法 | 动图 |
| :--- | :--- | :--- |
| 📓 随文批注 | 在段落、公式和图片旁落笔。前面添一段文字，批注会跟着对应的段落移动。 | [正文手写](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/01-writing.gif) · [连写公式](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0173-ink.gif) |
| ✒️ 选笔调色 | 钢笔写公式，铅笔打草稿，马克笔划重点。压感、粗细、稳定性和透明度都能调，常用墨色存进色卡。 | [选笔](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/02-brushes.gif) · [快写](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0170-ink.gif) |
| 🖐️ 笔和鼠标 | 笔写字，单指翻页，双指缩放。用鼠标画图时，勾选「鼠标参与手写」。 | [平板](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-tablet.gif) · [鼠标](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-mouse.gif) |
| ➰ 圈选笔迹 | 沿着一行字画一圈，拖动、复制或剪切这几笔，选框保留手绘轮廓。 | [圈选](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-lasso.gif) |
| 🎨 工具栏 | 拖动手柄换位置，调整大小和透明度。在「更多 → 主题与外观」里选六套内置主题，还能保存 16 套自己的配色。 | [位置](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v01616-toolbar.gif) · [主题](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0170-themes.gif) · [调色](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0170-palette.gif) |
| 📏 作图 | 选好坐标系，按住并拖出大小，再画曲线。也能画流程图和电路符号。 | [坐标图](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-axes.gif) · [直尺](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-ruler.gif) · [圆规](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-compass.gif) |
| 🗒️ 白板 | 一篇笔记可建多张白板。拖动小地图找回板书，插回正文后，点链接继续写。 | [小地图](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0170-board.gif) · [双链](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/07-whiteboard-backlink.gif) |
| 🔦 课堂演示 | 把题目和答案放在不同图层，讲到哪一步再显示。激光笔划过的轨迹会自动淡出。 | [图层](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/08-layers.gif) · [激光笔](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/09-laser.gif) |

### 🗃️ 整理与备份

| 操作 | 用法 |
| :--- | :--- |
| 🗑️ 移除链接或删除整份 PDF | 右键正文里的 PDF 链接，选「删除 PDF」。只想去掉这处链接，选「仅移除当前引用」。要删除整份，也可以从书架封面右键菜单进入。 |
| ↩️ 恢复 PDF | 删除整份前会检查引用和子文档，并在工作空间保存备份。需要找回时，点「更多 → 恢复已删除的 PDF」。 |
| 💾 备份笔迹 | [同步](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v0160-sync.gif)期间，插件会等思源应用完改动再保存。自动备份只处理有改动的文档，也可[导出 JSON](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.1/docs/demos/v016-backup.gif) 留存。 |

> 💡 在 iPad 上用 Apple Pencil 写不出字时，可先关闭系统设置里的「随手写」再试。

## 📦 安装

在思源「设置 → 集市」中搜索「源生笔迹」，也可以选择本地安装，打开下载的 `package.zip`。启用后，点文档右上角的笔形按钮开始写。更新前先保存笔记，更新后重启思源。

## 🗓️ 版本记录

| 版本 | 更新 |
| --- | --- |
| **0.19.1** | 连写时先排好认准的汉字。改进上下两行、中英文大小写、单词间距和公式上下标的识别。圈住已排好的文字，可以按原笔迹重新识别。 |
| 0.19.0 | 加入智能美化。停笔后自动排齐、平滑笔画，支持中英文手写体和公式排版。可按需校对、撤销或还原原迹。首次使用默认隐藏手写笔指针。 |
| 0.18.0 | 新增导入 PDF 的滚轮缩放和右下角滑块。提前加载相邻页，改善长笔记滚动与输入。修复部分旧 PDF 引用影响删除的问题，保留仍在使用的内容。 |
| 0.17.3 | PDF 记住上次读到的位置。修复空白页文字块拖不动、松手后闪回原位的问题，减少安卓平板正文手写时的卡顿。 |
| 0.17.2 | 新增「源生笔迹-PDF仓库」。导入时可选分类，书架按封面找书，每行可排 1 至 6 份。修复拖动页内图文块时整页消失、块掉到页间的问题。 |
| 0.17.1 | 修复删除最后一个批注块时 PDF 页面一并消失的问题。圈选摘录默认插在正文光标处，也可从下拉菜单选择其他文档。删除整份 PDF 前会检查引用并备份，删错后可以恢复。 |
| 0.17.0 | 增加六套内置主题和自定义主题，优化平板笔迹预览。修复 PDF 块编辑、整页复制和剪切、插入空间、原件入口及白板交互问题。 |
| 0.16.16 | 缩略图支持收藏、按页码跳转、前后插空白页，以及同一窗口内跨 PDF 复制和剪切整页。手绘套索保留原来的轮廓，工具栏图标统一对齐。 |
| 0.16.15 | 新增清除本页手写、拖动插入空间和引用小窗。空块自动收起，页面笔记沿用 PDF 原名，鼠标可切换选字与手写。 |
| 0.16.14 · 本地测试 | 加入页内笔迹统一下移、可选的块移动、引用角标，以及大纲、引用和缩略图导航。 |
| 0.16.13 · 本地测试 | 鼠标拖选原文后可直接标注。圈选摘录并入手写工具栏，两种阅读界面共用旧附件笔迹的擦除和撤销。 |
| 0.16.12 · 本地测试 | 附件默认进入页面笔记，原文、旧附件笔迹和新建思源块可在同一页查看。 |
| 0.16.11 · 本地测试 | 在 PDF 页面笔记上直接手写，左右扩页后笔迹仍对准原处。 |
| 0.16.10 · 本地测试 | 修复鼠标经过 PDF 页面时反复弹出超级块预览的问题。 |
| 0.16.9 · 本地测试 | 原笔记里的旧 PDF 附件链接也能进入页面笔记。 |
| 0.16.8 · 本地测试 | 用每页 PDF 作底图，支持页内段落、图片和超级块。 |
| 0.16.7 · 本地测试 | PDF 中可粘贴文字、图片，摘录链接和截图分别成段。 |
| 0.16.6 | 修复波浪下划线末端的压感误差，自动备份只处理有改动的文档。 |
| 0.16.5 | 平板双指撤销后可直接单指滚动，PDF 连续书写只重绘笔尾。 |
| 0.16.4 | 改进鼠标与笔尖画图，支持 PDF 页边留白、模板插页、波浪下划线和矢量导出。 |
| 0.16.3 | 更新插件首页说明，程序沿用 0.16.1 正式版。 |
| 0.16.2 · 测试版 | 平板正文优先画出首点，第一段移动轨迹提前显示。 |
| 0.16.1 | 正文、白板和 PDF 合并同一帧内的笔尾重绘，保留有效采样点。 |
| 0.16.0 | 导入的 PDF 自动归档，摘录可插到光标处，同步结束后再写入笔迹。 |
| 0.15.1 | 修复标题区域旧批注定位和白板撤销，加入三极管与笔尖标记。 |
| 0.15.0 | 优化长正文和 PDF 的落笔响应，加入大纲、缩略图和六套主题。 |
| 0.14.16 | PDF 支持双指缩放，扩展平板手写与工程绘图工具。 |
| 0.14.15 | 修复白板打开时正文光标闪动，以及侧栏伸缩时笔迹定位的问题。 |
| 0.14.14 | 工具栏避开文档标签，调整数位笔进出书写区时的光标显示。 |
| 0.14.13 | 段间空白可以连续书写，激光笔可设停留时间。 |
| 0.14.12 | 橡皮和圈选记住上次设置，白板支持导入与粘贴图片。 |
| 0.14.11 | 修复在图片上落笔误触和正文撤销顺序。 |
| 0.14.10 | 连续书写时暂缓后台编码，停笔后再处理。 |
| 0.14.9 | 正文顶部加入常驻手写入口，圈选可以跨笔记粘贴。 |
| 0.14.8 | 每篇笔记可建多张白板，减少隐藏页面的内存占用。 |
| 0.14.7 | 优化密集笔迹的局部擦除和批量撤销。 |
| 0.14.6 | 滚动时按可见范围绘制笔迹，提前准备首笔画布。 |
| 0.14.5 | 减少重复备份文件，支持整理旧同步记录。 |
| 0.14.4 | 修复触屏擦除后切回画笔的问题。 |
| 0.14.3 | 白板插回正文时可选择是否建立双链。 |
| 0.14.2 | 圈选区可拍成图片，复制到剪贴板或下载。 |
| 0.14.1 | 改进圈选移动、选区照片和白板双指缩放。 |
