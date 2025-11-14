# Figma设计指南 - 会务管理+大屏互动系统官网

## 📋 目录
1. [Figma快速入门](#figma快速入门)
2. [设计规范](#设计规范)
3. [页面设计步骤](#页面设计步骤)
4. [推荐模板和资源](#推荐模板和资源)
5. [设计交付清单](#设计交付清单)

---

## 一、Figma快速入门

### 1.1 注册和安装

**在线版（推荐）**：
1. 访问：https://www.figma.com
2. 点击"Sign up"注册（可以使用Google账号）
3. 选择免费的Starter计划
4. 直接在浏览器中使用，无需下载

**桌面版（可选）**：
1. 下载：https://www.figma.com/downloads/
2. 安装Mac/Windows客户端
3. 登录账号开始使用

### 1.2 创建项目

```
1. 点击左上角"+"号或"New design file"
2. 重命名文件：会务管理+大屏互动系统官网设计
3. 画板尺寸设置：
   - 桌面端：Frame → Desktop (1440x1024)
   - 或自定义：1920x1080
```

### 1.3 必学快捷键

```
F - 创建框架（Frame）
R - 创建矩形
T - 创建文本
Cmd/Ctrl + D - 复制
Cmd/Ctrl + G - 编组
Cmd/Ctrl + / - 搜索功能
Space + 拖动 - 移动画布
Cmd/Ctrl + 鼠标滚轮 - 缩放
```

---

## 二、设计规范

### 2.1 色彩系统

#### 主色调（Primary Colors）
```
主色（深蓝/商务灰）：
- 颜色名：Primary
- Hex：#2C3E50
- RGB：44, 62, 80
- 用途：主按钮、标题、重要文字

辅助色（科技蓝）：
- 颜色名：Secondary
- Hex：#2196F3
- RGB：33, 150, 243
- 用途：链接、图标、强调元素
```

#### 渐变色（Gradients）
```
渐变1（紫色渐变）：
- 名称：Gradient Purple
- 起点：#667eea (102, 126, 234)
- 终点：#764ba2 (118, 75, 162)
- 角度：135°
- 用途：Hero区背景、Banner、卡片悬停

渐变2（浅灰渐变）：
- 名称：Gradient Gray
- 起点：#f5f7fa (245, 247, 250)
- 终点：#e8eef5 (232, 238, 245)
- 角度：135°
- 用途：页面背景、区域分隔
```

#### 中性色（Neutral Colors）
```
背景色：
- 白色：#FFFFFF
- 浅灰：#F5F7FA
- 中灰：#E8EEF5

文字色：
- 深灰（主文字）：#333333
- 中灰（次要文字）：#666666
- 浅灰（辅助文字）：#999999

边框/分割线：
- 浅边框：#E0E0E0
- 中边框：#BDBDBD
```

#### 功能色（Functional Colors）
```
成功/绿色：#43e97b
警告/黄色：#ffc107
错误/红色：#f5576c
信息/蓝色：#4facfe
```

### 2.2 字体系统

#### 字体族（Font Family）
```
中文：
- 首选：PingFang SC（苹方）
- 备选：Source Han Sans CN（思源黑体）
- 备选：Microsoft YaHei（微软雅黑）

英文/数字：
- 首选：Roboto
- 备选：Inter
- 备选：Arial

代码/等宽：
- Roboto Mono
```

#### 字号体系（Type Scale）
```
H1 - 主标题：
- 字号：48px
- 行高：60px (1.25)
- 字重：Bold (700)
- 用途：页面主标题

H2 - 副标题：
- 字号：36px
- 行高：48px (1.33)
- 字重：Bold (700)
- 用途：区域标题

H3 - 三级标题：
- 字号：28px
- 行高：40px (1.43)
- 字重：Bold (700)
- 用途：卡片标题

H4 - 四级标题：
- 字号：22px
- 行高：32px (1.45)
- 字重：SemiBold (600)
- 用途：功能模块标题

Body Large - 大正文：
- 字号：18px
- 行高：28px (1.56)
- 字重：Regular (400)
- 用途：重要说明文字

Body - 正文：
- 字号：16px
- 行高：26px (1.625)
- 字重：Regular (400)
- 用途：主要内容文字

Body Small - 小正文：
- 字号：14px
- 行高：22px (1.57)
- 字重：Regular (400)
- 用途：辅助说明、标签

Caption - 说明文字：
- 字号：12px
- 行高：18px (1.5)
- 字重：Regular (400)
- 用途：注释、版权信息
```

### 2.3 间距系统（Spacing）

使用8px基础单位的倍数：
```
XXS：4px   - 极小间距（图标与文字）
XS： 8px   - 很小间距（列表项内部）
SM： 16px  - 小间距（段落间、表单字段）
MD： 24px  - 中等间距（卡片内边距）
LG： 32px  - 大间距（卡片之间）
XL： 48px  - 很大间距（模块之间）
XXL：64px  - 极大间距（大区域之间）
XXXL:80px  - 页面区域间距
```

### 2.4 圆角系统（Border Radius）

```
无圆角：0px      - 严肃、正式的元素
小圆角：4px      - 按钮、输入框
中圆角：8px      - 卡片、小组件
大圆角：12px     - 大卡片、图片容器
圆形： 50%       - 头像、图标背景
```

### 2.5 阴影系统（Shadows）

```
轻阴影（Light）：
- X: 0, Y: 2px, Blur: 8px
- Color: rgba(0, 0, 0, 0.06)
- 用途：平铺卡片

中阴影（Medium）：
- X: 0, Y: 4px, Blur: 16px
- Color: rgba(0, 0, 0, 0.08)
- 用途：悬浮卡片、弹窗

重阴影（Heavy）：
- X: 0, Y: 8px, Blur: 24px
- Color: rgba(0, 0, 0, 0.12)
- 用途：模态框、重要提示
```

### 2.6 布局系统

#### 栅格系统（Grid）
```
列数：12列
槽宽（Gutter）：24px
外边距（Margin）：
  - 桌面端（≥1200px）：120px (左右各)
  - 平板端（768-1199px）：40px
  - 移动端（<768px）：20px
最大内容宽度：1200px
```

#### 响应式断点（Breakpoints）
```
Desktop Large:  ≥1920px
Desktop:        ≥1440px
Laptop:         ≥1200px
Tablet:         ≥768px
Mobile:         <768px
```

---

## 三、页面设计步骤

### 3.1 准备工作

#### Step 1: 创建Color Styles
```
1. 选择矩形工具（R）
2. 填充颜色为 #2C3E50
3. 右侧点击"Style"旁边的"+"
4. 命名为"Primary"
5. 重复创建所有颜色样式
```

#### Step 2: 创建Text Styles
```
1. 创建文本框（T）
2. 设置字体、大小、行高
3. 选中文本，点击"Text"旁边的"+"
4. 命名为"H1/Bold/48"（格式：层级/字重/字号）
5. 重复创建所有文字样式
```

#### Step 3: 安装必备插件
```
在Figma中按 Cmd/Ctrl + /，搜索"Plugins"

推荐安装：
1. Iconify - 免费图标库
2. Unsplash - 高质量图片
3. Lorem Ipsum - 占位文字
4. Autoflow - 绘制流程线
5. Arc - 创建圆角连接
6. Remove BG - 去除图片背景
```

### 3.2 首页设计步骤

#### 设计导航栏

**Step 1: 创建Frame**
```
1. 按F键，创建Frame
2. 尺寸：1440 x 70px
3. 命名：Nav/Desktop
4. 填充：#FFFFFF
5. 添加阴影：Y=2px, Blur=8px, rgba(0,0,0,0.08)
```

**Step 2: 添加Logo**
```
1. 文本工具（T）输入："产品名称"
2. 字体：Roboto Bold, 20px
3. 颜色：#2C3E50
4. "产品名称"部分改为 #2196F3
```

**Step 3: 导航菜单**
```
1. 创建文本："首页"
2. 字体：PingFang SC Regular, 15px
3. 颜色：#666666
4. 复制（Cmd+D）创建：解决方案、产品功能、成功案例、价格方案
5. 使用Auto Layout（Shift+A）排列，间距32px
```

**Step 4: 右侧元素**
```
1. 语言切换："中/EN ▼"（14px, #666666）
2. 竖线分隔符
3. "登录/注册"链接（14px, #666666）
```

#### 设计Banner导航图

**Step 1: 创建背景**
```
1. 矩形（R）：1440 x 60px
2. 填充：渐变（Linear）
   - 起点：#667eea (左)
   - 终点：#f093fb (右)
   - 角度：90°
```

**Step 2: 添加内容项**
```
结构：[图标] 服务 [10,000+] 企业客户

1. 图标：使用Iconify插件搜索"celebration"
2. 文本："服务"（15px, #FFFFFF, opacity 95%）
3. 高亮数字："10,000+"（16px, #FFFFFF, Bold）
4. 描述："企业客户"（15px, #FFFFFF, opacity 95%）
5. 使用Auto Layout组合，间距8px
```

**Step 3: 排列4个内容项**
```
1. 复制3份，修改内容
2. 选中4个组，使用Auto Layout
3. 设置间距：40px
4. 对齐：居中
```

#### 设计Hero区域

**Step 1: 创建背景**
```
1. Frame：1440 x 700px
2. 填充：渐变
   - 起点：#f5f7fa
   - 终点：#e8eef5
   - 角度：135°
```

**Step 2: 主标题**
```
1. 文本："专业会务管理 + 精彩现场互动"
2. 样式：H1 (48px, Bold, #2C3E50)
3. 对齐：居中
4. 宽度：最大800px
```

**Step 3: 副标题**
```
1. 文本："一站式活动解决方案"
2. 样式：H3 (24px, Regular, #666666)
3. 间距：距主标题16px
```

**Step 4: 数据指标**
```
创建3个数据项（Auto Layout，间距60px）：
- 服务 [10,000+] 企业
- 覆盖 [50万+] 场活动
- [99.9%] 客户满意度

数字使用 #2196F3 颜色，Bold字重
```

**Step 5: CTA按钮**
```
主按钮：
1. 矩形：宽度auto, 高度48px
2. 填充：#2C3E50
3. 圆角：4px
4. 文字："免费试用"（16px, #FFFFFF）
5. 内边距：左右40px, 上下14px

次按钮：
1. 矩形：宽度auto, 高度48px
2. 描边：1px, #2C3E50
3. 填充：透明
4. 文字："观看演示视频 ▶"（16px, #2C3E50）
```

**Step 6: 双卡片展示**
```
卡片结构（使用Auto Layout）：
1. 背景：#FFFFFF
2. 尺寸：500 x 350px
3. 圆角：12px
4. 内边距：40px
5. 阴影：Y=4px, Blur=16px

左卡片：
- 标题："会务管理系统"（24px, Bold）
- 描述："投票 · 票务 · 评分 · 统计"（16px, #666）
- 占位图：480 x 180px, #F5F7FA

右卡片：
- 标题："大屏互动系统"
- 描述："抽奖 · 游戏 · 签到 · 弹幕"
- 占位图：480 x 180px, #F5F7FA

两卡片间距：32px
```

**Step 7: 核心价值说明**
```
1. 矩形：宽度800px, 高度auto
2. 填充：rgba(33, 150, 243, 0.05)
3. 圆角：8px
4. 内边距：24px
5. 文字："灵活组合 · 按需定制 · 模块化部署"
6. 颜色：#2196F3, 18px, Medium
```

#### 设计核心优势区域

**Step 1: 区域标题**
```
1. 文本："为什么选择我们的一体化解决方案？"
2. 样式：H2 (36px, Bold, #2C3E50)
3. 对齐：居中
4. 下边距：60px
```

**Step 2: 优势卡片（创建组件）**
```
卡片结构（320 x 280px）：

1. 图标背景：
   - 圆形：64 x 64px
   - 填充：渐变紫色 #667eea → #764ba2
   - 内部放图标（使用Iconify插件）

2. 标题：
   - "多种互动玩法"
   - 22px, Bold, #2C3E50
   - 距图标20px

3. 描述文字：
   - 14px, Regular, #666666
   - 行高：22px (1.57)
   - 距标题12px

4. 内边距：32px (上下) 20px (左右)
5. 悬停效果（创建变体）：
   - 背景：#F5F7FA
   - 添加向上移动4px的动画
```

**Step 3: 排列卡片**
```
1. 创建5个卡片组件实例
2. 修改每个卡片的图标渐变色（不同颜色）
3. 使用Grid布局：
   - 4列（前4个卡片）
   - 2列（后2个卡片居中）
   - 间距：32px
```

#### 设计功能展示区域

**Step 1: 会务管理系统板块**
```
板块标题：
1. 文本："━━━━━ 会务管理系统 ━━━━━"
2. 28px, Bold, #2C3E50
3. 使用Auto Layout居中

功能卡片（3列Grid，间距24px）：
1. 背景：#FFFFFF
2. 尺寸：360 x 380px
3. 圆角：8px
4. 阴影：轻阴影
5. 内边距：24px

卡片内容：
- 标题：18px, Bold, #2C3E50
- 占位图：312 x 120px, #F5F7FA, 圆角6px
- 描述：14px, Regular, #666, 居中
```

**Step 2: 大屏互动系统板块**
```
功能卡片（5列Grid，间距20px）：
1. 尺寸：240 x 200px
2. 其他样式同上

排列：
- 第一行：5个卡片（滚动抽奖、摇一摇、3D签到墙、弹幕、红包雨）
- 第二行：5个卡片（九宫格、转盘、赛马、照片墙、投票）
```

#### 设计场景化解决方案

**Step 1: 场景标签切换**
```
标签按钮（创建组件+变体）：

Normal状态：
1. 背景：#F5F7FA
2. 圆角：24px
3. 内边距：12px 32px
4. 文字：16px, #666666

Active状态：
1. 背景：#2196F3
2. 文字：#FFFFFF

使用Auto Layout排列3个标签，间距24px
```

**Step 2: 场景内容卡片**
```
1. 场景图片占位：1000 x 400px, #F5F7FA, 圆角12px
2. 标题：32px, Bold, #2C3E50
3. 副标题：18px, Medium, #2196F3
4. 功能列表（2列Grid）：
   - 每项带✓图标（#43e97b）
   - 16px, #333333
   - 背景：#F5F7FA, 圆角8px
   - 内边距：16px
5. 应用场景提示框：
   - 背景：#fff3cd
   - 左边框：4px, #ffc107
   - 文字：14px, #856404
```

### 3.3 使用Components和Variants

#### 创建按钮组件
```
1. 设计主按钮
2. 右键 → "Create component"
3. 命名：Button/Primary
4. 点击右侧"+"添加变体：
   - State: Default, Hover, Pressed, Disabled
5. 为每个状态设置不同样式

变体属性：
- Type: Primary, Secondary, Text
- Size: Small, Medium, Large
- State: Default, Hover, Pressed, Disabled
```

#### 创建卡片组件
```
1. 设计功能卡片
2. Create component
3. 命名：Card/Feature
4. 添加变体：
   - Size: Small, Medium, Large
   - Shadow: None, Light, Medium
```

### 3.4 使用Auto Layout

所有可能改变内容的元素都使用Auto Layout：

```
选中元素 → Shift + A

设置：
- Direction: Horizontal / Vertical
- Gap: 16px, 24px, 32px
- Padding: 16px, 24px, 32px
- Alignment: Top/Center/Bottom
- Distribution: Packed / Space between
```

---

## 四、推荐模板和资源

### 4.1 Figma社区模板（免费）

在Figma中搜索并复制：

#### SaaS Landing Page模板
```
搜索关键词：
- "SaaS Landing Page"
- "B2B Website Template"
- "Product Website Design"
- "Event Management Website"

推荐模板：
1. "Orbit SaaS Landing Page" by Cruip
2. "SaaS Website Template" by Unfold
3. "Software Landing Page" by Uxcrush
```

#### 组件库（Design System）
```
搜索：
- "Material Design System"
- "Ant Design for Figma"
- "IBM Carbon Design System"

使用方法：
1. 在社区找到资源
2. 点击"Duplicate"复制到你的项目
3. 使用组件加速设计
```

### 4.2 图标资源

#### Iconify插件（推荐）
```
1. 安装Iconify插件
2. 搜索图标名称
3. 选择图标样式（Material, Feather, Heroicons等）
4. 插入到设计中
5. 可以改变颜色和大小
```

#### 其他图标库
```
- Heroicons: heroicons.com
- Feather Icons: feathericons.com
- Material Icons: fonts.google.com/icons
- Iconoir: iconoir.com
```

### 4.3 图片资源

#### 使用Unsplash插件
```
1. 安装Unsplash插件
2. 搜索："business meeting" "conference" "wedding"
3. 直接插入高质量图片
4. 图片自动适配占位框
```

#### 其他图片网站
```
- Unsplash.com - 免费高质量图片
- Pexels.com - 免费图片和视频
- Pixabay.com - 免费商用图片
```

### 4.4 插画资源

```
- unDraw: undraw.co（可自定义颜色）
- Storyset: storyset.com（动态插画）
- DrawKit: drawkit.com
- Open Doodles: opendoodles.com
```

### 4.5 学习资源

#### YouTube教程
```
搜索：
- "Figma tutorial for beginners"
- "Figma landing page design"
- "Figma auto layout tutorial"
```

#### 中文教程
```
- B站搜索："Figma教程"
- 知乎专栏："Figma设计"
- 官方中文文档：help.figma.com
```

---

## 五、设计交付清单

### 5.1 设计文件结构

```
会务管理+大屏互动系统官网设计/
├── 📁 01-Design System（设计系统）
│   ├── Colors（颜色）
│   ├── Typography（字体）
│   ├── Components（组件库）
│   └── Icons（图标集）
│
├── 📁 02-Desktop（桌面端设计）
│   ├── 01-首页
│   ├── 02-企业会务解决方案
│   ├── 03-活动营销解决方案
│   ├── 04-婚礼庆典解决方案
│   ├── 05-产品功能页
│   ├── 06-成功案例页
│   ├── 07-价格方案页
│   └── 08-联系我们页
│
├── 📁 03-Responsive（响应式）
│   ├── Tablet（平板）
│   └── Mobile（手机）
│
└── 📁 04-Export（导出资源）
    ├── Images（图片切图）
    ├── Icons（图标SVG）
    └── Assets（其他资源）
```

### 5.2 导出设计稿

#### 导出整页截图
```
1. 选中Frame
2. 右键 → "Copy as PNG"
3. 或右侧Export设置：
   - Format: PNG
   - Scale: 2x（视网膜屏）
   - 点击Export
```

#### 导出切图资源
```
1. 选中需要导出的元素（图标、图片）
2. 右侧点击"+"号
3. 设置：
   - PNG 2x（位图）
   - SVG（矢量图）
4. 统一Export
```

#### 导出图标
```
1. 选中图标
2. Export → SVG
3. 或使用"Copy as SVG"
4. 交给开发直接使用
```

### 5.3 生成设计规范

#### 使用Inspect模式
```
1. 选中元素
2. 右键 → "Copy/Paste"
3. Copy as CSS（复制CSS代码）
4. Copy as SVG（复制SVG代码）
```

#### 导出Design Spec
```
使用插件：Design Lint
1. 安装Design Lint插件
2. 检查设计一致性
3. 生成设计规范文档
```

### 5.4 分享给开发

#### 方法1：分享Figma链接
```
1. 点击右上角"Share"
2. 设置权限："Can view"
3. 复制链接发给开发
4. 开发可以：
   - 查看设计
   - 测量间距
   - 复制CSS代码
   - 下载资源
```

#### 方法2：Dev Mode（付费）
```
Figma的Dev Mode功能：
- 自动生成代码
- 查看设计token
- 跟踪设计变更
```

#### 方法3：导出PDF
```
1. File → Export
2. 选择PDF格式
3. 勾选所有Frame
4. Export
5. 发送PDF给开发参考
```

### 5.5 设计交付物清单

```
✅ Figma设计文件链接（可查看权限）
✅ 设计稿截图（PNG，2x分辨率）
✅ 切图资源（图标SVG、图片PNG）
✅ 设计规范文档（颜色、字体、间距）
✅ 组件库（可复用组件）
✅ 响应式设计（Desktop/Tablet/Mobile）
✅ 交互原型（带点击跳转）
```

---

## 六、快速启动方案

### 方案A：使用模板快速开始（1-2小时）

```
Step 1: 找模板
1. 打开Figma
2. 点击顶部"Community"
3. 搜索："SaaS Landing Page"
4. 找一个喜欢的，点击"Duplicate"

Step 2: 修改模板
1. 替换文字内容（参考PRD和原型）
2. 替换配色（使用我提供的色彩系统）
3. 替换图片（使用Unsplash插件）
4. 调整布局（参考HTML原型）

Step 3: 导出
1. 导出设计稿截图
2. 分享Figma链接
```

### 方案B：从头设计（3-5天）

```
Day 1: 准备工作
- 创建Color/Text Styles
- 安装插件
- 搭建组件库

Day 2-3: 页面设计
- 设计首页（导航、Hero、优势、功能、场景）
- 设计解决方案页（3个）

Day 4: 响应式设计
- 设计Tablet版本
- 设计Mobile版本

Day 5: 完善和导出
- 添加交互原型
- 导出资源
- 整理交付
```

---

## 七、常见问题

### Q1: 如何保持设计一致性？
A: 使用Styles（颜色样式、文字样式）和Components（组件），修改一处，全局更新。

### Q2: 如何多人协作设计？
A: Figma自带实时协作功能，升级到Team计划（免费3个编辑者）可以多人同时编辑。

### Q3: 设计文件太大怎么办？
A:
- 压缩图片（使用TinyPNG插件）
- 删除未使用的组件
- 分页面创建多个文件

### Q4: 如何导出代码？
A:
- Figma自带"Copy as CSS"功能
- 使用Anima插件导出HTML/React代码
- 推荐还是手动开发，代码质量更好

### Q5: 免费版够用吗？
A: 免费版完全够用！限制：
- 3个Figma文件（无限FigJam文件）
- 无限云端保存
- 功能无阉割

---

## 八、推荐Figma社区资源（直接复制使用）

### 免费高质量模板

```
1. "Orbit - SaaS Landing Page"
   作者：Cruip
   链接：搜索 figma.com/community

2. "SaaS Website UI Kit"
   作者：Unfold UI

3. "Event Management Platform UI"
   搜索：event management figma

4. "Material Design 3 Kit"
   Google官方Material Design组件库
```

### 图标库

```
1. "Iconify" 插件 - 10万+图标
2. "Material Symbols" - Google图标
3. "Feather Icons" - 简约线性图标
```

### 插画库

```
1. "unDraw" 插件 - 免费插画
2. "Storyset" - 动态插画
```

---

## 总结

按照这个指南，你可以：

1. **30分钟内**学会Figma基础操作
2. **2小时内**使用模板快速出稿
3. **3-5天**完成完整的高保真设计
4. **无缝交付**给开发团队

如果遇到任何问题，欢迎随时咨询！

---

**下一步行动：**
1. ✅ 注册Figma账号
2. ✅ 创建项目文件
3. ✅ 搜索并复制SaaS模板
4. ✅ 参考PRD和原型开始设计
5. ✅ 完成后分享链接

祝设计顺利！🎨
