# 🖋️ 源生笔迹

在思源正文、PDF 和白板上手写。停笔后能自动排齐、平滑笔画，也能把中英文换成手写体，给分数、根号和上下标排版。

[📦 下载 0.19.0](https://github.com/jiangeeeeee/siyuan-native-handwriting/releases/download/v0.19.0/package.zip)　·　适用于思源笔记 **3.8.4 及以上版本**

## ✨ 0.19.0 新增 · 智能美化

上课记得快，字越写越斜？点一下手写工具栏的「智能美化」，打开总开关。**停笔 0.9 秒后开始整理，接着写就重新计时。** 不用每行点一次确认。

| 🪶 你想怎么写 | 打开这几项 |
| :--- | :--- |
| 字排整齐，还能看出是自己写的 | 打开「自动排齐」。想把笔画里的小抖动抚平，再加上「原迹美化」。 |
| 课堂笔记里夹着英文和数字 | 打开「文字识别」，选「霞鹜文楷」或「马善政」。识别把握大的行会直接换成选好的字迹。 |
| 边听课边推公式 | 打开「公式识别」。把算式另起一行写，分式、根号和上下标更容易看清。 |

四项初始都关闭。第一次打开总开关，会同时打开「自动排齐」和「文字识别」。也可以单独点任意一项。关掉总开关就能暂停，下次再开，仍用你上次的选择。

### ✍️ 写歪了，停笔排齐

![手写两行信号放大实验记录，停笔后按行排齐，保留原来的笔锋](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0190-ink.gif)

### 🖌️ 中文和英文，换一种字迹

![把采样笔记中的中文和英文换成马善政手写体](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0190-text.gif)

### 📐 从手写算式到排好版的勾股定理

![手写勾股定理，识别后平方的上标和等号在原处排好](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0190-formula.gif)

三张动图用样例笔画回放，右侧展示对应的开关。模型和字体随安装包提供，识别在本机完成，无需上传笔迹。

| 📎 写完之后 | 怎么操作 |
| :--- | :--- |
| 写得慢，想多等一会儿 | 在「停笔后处理」里选 1.5 秒或 2.5 秒。 |
| 有个字没认准 | 先接着写。有待校对的内容时，工具栏会亮起小点。想核对时再点「智能美化 → 待校对」，对照原迹改字，或者保留手写。 |
| 公式少了一个下标 | 在校对框里改公式，也能选中一段，套上分式、根号或求和符号。变量大小写和复杂上下标建议再核对一遍。 |
| 想换回自己写的字 | 刚处理完可以直接撤销。隔几天再改，就圈住那一行，点「美化或还原笔迹 → 还原原迹」。 |
| 不想让笔尖挡住字 | 首次使用默认隐藏手写笔指针。喜欢十字、圆点或空心圆，可在「更多」里切换。已有设置会保留。 |

只处理刚写下的笔迹。字挤得太紧、算式太复杂时，可能只保留手写。每个编辑器临时保留最近 32 条校对建议，关掉文档后笔迹仍在，下次可以重新圈选。多台设备同步使用时，建议都更新到 0.19.0 或更高版本。

## 🧰 已有功能

### 🔍 扩宽页边，放大原题

![导入讲义后，按住 Ctrl 滚动滚轮放大波形，拖动右下角滑块微调，点击百分比复位，再上下翻页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0180-zoom.gif)

| 想做什么 | 怎么用 |
| :--- | :--- |
| 🔍 看清图上的小字 | 把鼠标移到图上，按住 **Ctrl** 向上滚放大，向下滚缩小。Mac 上也可以用 **⌘**。 |
| 🎚️ 微调大小 | 拖动右下角的滑块，在 **50%～300%** 之间调节。点「−」「＋」每次调 10 个百分点，点百分比回到 **100%**。 |
| ✍️ 在页边写解答 | 先用「扩充页面」留出空白，再放大原题。原文、笔迹和文字块一起缩放，原 PDF 和页边宽度都保留。 |
| 📖 来回对照例题 | 松开 Ctrl 就能上下翻页。先画眼前这一页，再提前准备相邻页。刚翻过的几页会短暂保留，回看时少等一次。 |
| 📝 边读边记 | 减少滚动时重复更新工具栏的次数。和「源生工作台」一起用时，建议同时更新到工作台 0.9.1。 |

缩放适用于用「插入 PDF」或书架导入后打开的**页面笔记**。从「更多 → PDF 页面」打开原 PDF 时，使用阅读器自带的缩放。

### 📚 按封面找讲义

| 功能 | 用法 | 动图 |
| :--- | :--- | :--- |
| 📥 导入 PDF | 在正文点「插入 PDF」，或在书架点「导入 PDF」。选好文件后挑个分类，也能当场新建。 | [导入讲义](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0172-import.gif) |
| 🗂️ 整理书架 | 每个分类是一篇思源文档。每行可排 1 至 6 份，封面下能看页数和上次编辑时间。点书名旁的「… → 移动到分类」就能换书架。 | [调整列数](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0172-shelf.gif) |
| 🔎 找回旧讲义 | 打开「源生笔迹-PDF仓库 → 未分类」。点书架上方的眼睛图标，在文档树里查看原来的文档。 | |
| 📌 挪动图文块 | 按住块标拖到本页任意位置。拖到一半按 Esc 取消，松手后也可以撤销。 | [原页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0172-drag.gif) · [空白页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0173-drag.gif) |

### 📖 读讲义，做批注

| 功能 | 用法 | 动图 |
| :--- | :--- | :--- |
| 📖 接着读 | 再点书架封面，回到这台设备上次读到的那一页。点正文里的摘录链接，就能回到原题。 | [续读](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0173-resume.gif) |
| 🧭 翻页 | 点大纲跳到章节，在缩略图下输入页码，按回车直达。 | [大纲](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0150-outline.gif) · [跳页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-jump.gif) |
| ⭐ 收藏 | 点亮缩略图上的小星星，复习时打开「收藏」，集中看这一组题。 | [收藏](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-favorites.gif) |
| 🖍️ 画重点 | 鼠标拖选 PDF 原文，添一条波浪下划线，或给整句涂上高亮。原文需要能选中文字。 | [标注](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-markup.gif) |
| 📝 写解答 | 双击建块，回车另起一块。清空文字后点别处，空块自动消失，只有图片的块会保留。也可以从块菜单删除，保留页面和手写。 | [图文混排](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0170-blocks.gif) |
| 🔗 摘录回正文 | 圈住原题和笔迹，点「引用到正文」，默认插在刚才的光标处。展开「插入位置」可另选文档。点正文链接回到原页，点页上角标查看引用。 | [跳回原题](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0160-backlink.gif) |
| ↕️ 插入空间 | 从缺了一步推导的地方向下拖，下面的笔迹跟着下移，原题不动。想带上图文块，在「更多 → PDF 页面」里勾选一起移动。 | [腾出空白](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0170-space.gif) |
| 📐 加页和扩页 | 用「插入页」加一张方格纸或横线纸，用「扩充页面」加宽页边。右键或长按缩略图，可在前后插入空白页。 | [扩页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v016-pages.gif) · [插页](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-blank.gif) |
| 📑 整页整理 | 右键或长按缩略图，复制、剪切整页。在同一思源窗口打开另一份 PDF，也能连同笔迹和图文块一起粘贴。 | [复制](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-transfer.gif) · [剪切](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-cut.gif) |
| 🧽 重新做题 | 从橡皮里选「清除本页手写笔迹」，保留高亮、图形和思源块。清错了可以撤销。 | [清除手写](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-erase.gif) |
| 📤 对照与分享 | 在「更多 → PDF 页面」打开原 PDF。圈出一道题导出 PNG，或把带批注的讲义另存为 PDF。 | [看原件](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0170-original.gif) · [导出](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v016-export.gif) |

### 🖋️ 手写、画图和白板

| 功能 | 用法 | 动图 |
| :--- | :--- | :--- |
| 📓 随文批注 | 在段落、公式和图片旁落笔。前面添一段文字，批注会跟着对应的段落移动。 | [正文手写](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/01-writing.gif) · [连写公式](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0173-ink.gif) |
| ✒️ 选笔调色 | 钢笔写公式，铅笔打草稿，马克笔划重点。压感、粗细、稳定性和透明度都能调，常用墨色存进色卡。 | [选笔](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/02-brushes.gif) · [快写](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0170-ink.gif) |
| 🖐️ 笔和鼠标 | 笔写字，单指翻页，双指缩放。用鼠标画图时，勾选「鼠标参与手写」。 | [平板](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v016-tablet.gif) · [鼠标](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v016-mouse.gif) |
| ➰ 圈选笔迹 | 沿着一行字画一圈，拖动、复制或剪切这几笔，选框保留手绘轮廓。 | [圈选](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-lasso.gif) |
| 🎨 工具栏 | 拖动手柄换位置，调整大小和透明度。在「更多 → 主题与外观」里选六套内置主题，还能保存 16 套自己的配色。 | [位置](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v01616-toolbar.gif) · [主题](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0170-themes.gif) · [调色](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0170-palette.gif) |
| 📏 作图 | 选好坐标系，拖出大小，再画曲线。还有直尺、圆规、流程图和电路符号。 | [坐标图](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v016-axes.gif) |
| 🗒️ 白板 | 一篇笔记可建多张白板。拖动小地图找回板书，插回正文后，点链接继续写。 | [小地图](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0170-board.gif) · [双链](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/07-whiteboard-backlink.gif) |
| 🔦 课堂演示 | 把题目和答案放在不同图层，讲到哪一步再显示。激光笔划过的轨迹会自动淡出。 | [图层](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/08-layers.gif) · [激光笔](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/09-laser.gif) |

### 🗃️ 整理与备份

| 操作 | 用法 |
| :--- | :--- |
| 🗑️ 移除链接或删除整份 PDF | 右键正文里的 PDF 链接，选「删除 PDF」。只想去掉这处链接，选「仅移除当前引用」。要删除整份，也可以从书架封面右键菜单进入。 |
| ↩️ 恢复 PDF | 删除整份前会检查引用和子文档，并在工作空间保存备份。需要找回时，点「更多 → 恢复已删除的 PDF」。 |
| 💾 备份笔迹 | [同步](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v0160-sync.gif)期间，插件会等思源应用完改动再保存。自动备份只处理有改动的文档，也可[导出 JSON](https://raw.githubusercontent.com/jiangeeeeee/siyuan-native-handwriting/v0.19.0/docs/demos/v016-backup.gif) 留存。 |

> 💡 在 iPad 上用 Apple Pencil 写不出字时，可先关闭系统设置里的「随手写」再试。

## 📦 安装

在思源「设置 → 集市」里安装本地包，选择下载的 `package.zip`。启用后点文档右上角的笔形按钮。更新前先保存手头的笔记，更新后重启思源。

## 🗓️ 版本记录

| 版本 | 更新 |
| --- | --- |
| **0.19.0** | 加入智能美化。停笔后自动排齐、平滑笔画，支持中英文手写体和公式排版。可按需校对、撤销或还原原迹。首次使用默认隐藏手写笔指针。 |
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
