# Interaction Annotation Skill

## 依赖
- **Vibma MCP**: 本 skill 需要安装并配置 Vibma MCP 才能使用
- **安装方法**:
  ```bash
  npm install -g @ufira/vibma-tunnel
  # 启动 Vibma tunnel
  VIBMA_PORT=3056 npx @ufira/vibma-tunnel
  ```
- **Figma 插件**: 需要在 Figma 中安装 Vibma 插件并连接到对应端口

## 目的
为设计稿添加专业的交互说明标注，供研发团队参考实现。标注采用「数字标记 + 说明框」的分离式布局，清晰直观。

## 使用场景
- 为 Figma 设计稿添加交互说明
- 标注页面组件的功能和交互行为
- 向开发团队传达设计意图

## 标注规范

### 1. 视觉样式

#### 数字标记（打点）
- **颜色**: 粉色 `{"r": 1, "g": 0.165, "b": 0.792, "a": 1}` (#ff2aca)
- **大小**: 38×38px 圆形
- **数字**: 24px 白色文字，居中显示
- **位置**: 放置在对应功能组件旁边，避免重叠

#### 说明框
- **背景色**: 深灰色 `{"r": 0.192, "g": 0.204, "b": 0.204, "a": 1}` (#313434)
- **边框**: 白色 1px
- **圆角**: 0px（方形）
- **内边距**: 40px
- **间距**:
  - 功能点之间: 26px
  - 标题和说明之间: 12px
- **字体**:
  - 标题: 24px, Medium, 白色
  - 说明: 16px, Regular, 浅灰色 (#e6e6e6)

### 2. 结构布局

```
设计稿区域:
┌─────────────────┐
│                 │  ① ← 数字标记（粉色圆圈）
│   设计稿内容     │  ② ← 数字标记
│                 │  ③ ← 数字标记
│                 │
└─────────────────┘

说明框区域（右侧或上方）:
┌────────────────────────────┐
│  ① 功能模块名称              │
│  • 交互行为描述              │
│  • 状态说明                 │
│                            │
│  ② 功能模块名称              │
│  • 交互行为描述              │
│                            │
│  ③ 功能模块名称              │
│  • 交互行为描述              │
└────────────────────────────┘
```

### 3. 内容规范

#### 编号方式
- 使用阿拉伯数字: 1, 2, 3, 4, 5, 6...
- 每个数字对应一个功能点
- 数字标记和说明框中的数字必须一一对应

#### 描述原则
1. **简洁明确**: 一句话说清楚交互行为
2. **层级清晰**: 标题（数字+名称）+ 详细说明
3. **开发视角**: 从实现角度描述，包含必要的技术细节
4. **状态完整**: 说明默认态、选中态、加载态、空状态等

#### 常用描述模板
- `点击 [组件] → [结果]`
- `点击切换 [状态A/状态B]`
- `横向/纵向滚动 → [内容展示]`
- `上拉加载 → 加载下一页（每页 XX 条）`
- `选中态：[视觉反馈]`
- `空状态：显示 [提示内容]`

### 4. 定位规范

#### 数字标记位置
- 放置在对应功能组件的右侧或上方
- 确保标记不与其他标记重叠
- 标记应该靠近对应的UI组件，视觉关联清晰

#### 说明框位置
- **右侧布局**: x = 设计稿x坐标 + 设计稿宽度 + 50px
- **上方布局**: y = 设计稿y坐标 - 说明框高度 - 50px
- **尺寸**:
  - 宽度: 600px（推荐）
  - 高度: 自适应内容

### 5. Vibma 实现代码模板

#### 步骤 1: 创建数字标记

```javascript
// 为每个功能点创建粉色圆形数字标记
await mcp__Vibma__create_frame({
  items: [
    {
      name: "1",
      x: 1105,  // 根据设计稿调整位置
      y: -70,
      width: 38,
      height: 38,
      cornerRadius: 19,
      fillColor: {"r": 1, "g": 0.165, "b": 0.792, "a": 1},
      layoutMode: "VERTICAL",
      paddingTop: 5,
      paddingBottom: 5,
      paddingLeft: 5,
      paddingRight: 5,
      layoutSizingHorizontal: "HUG",
      layoutSizingVertical: "HUG"
    },
    // 继续添加更多数字标记...
  ],
  depth: 0
});

// 在数字标记里添加数字文字
await mcp__Vibma__create_text({
  items: [
    {
      parentId: "数字标记的nodeId",
      text: "1",
      fontSize: 24,
      fontWeight: 500,
      fontColor: {"r": 1, "g": 1, "b": 1, "a": 1},
      textAlignHorizontal: "CENTER",
      layoutSizingHorizontal: "FILL"
    }
  ]
});
```

#### 步骤 2: 创建说明框

```javascript
// 创建深色背景的说明框
await mcp__Vibma__create_frame({
  items: [{
    name: "分类页交互标注",
    x: 1150,  // 设计稿右侧
    y: -122,
    width: 600,
    height: 100,
    fillColor: {"r": 0.192, "g": 0.204, "b": 0.204, "a": 1},
    strokeColor: {"r": 1, "g": 1, "b": 1, "a": 1},
    strokeWeight: 1,
    layoutMode: "VERTICAL",
    layoutSizingVertical: "HUG",
    paddingTop: 40,
    paddingBottom: 40,
    paddingLeft: 40,
    paddingRight: 40,
    itemSpacing: 26
  }],
  depth: 0
});
```

#### 步骤 3: 为每个功能点创建容器

```javascript
// 为每个功能点创建独立容器（确保标题和说明紧密组合）
await mcp__Vibma__create_frame({
  items: [
    {
      name: "item-1",
      parentId: "说明框的nodeId",
      width: 520,
      height: 100,
      layoutMode: "VERTICAL",
      layoutSizingHorizontal: "FILL",
      layoutSizingVertical: "HUG",
      itemSpacing: 12,  // 标题和说明之间的间距
      fillColor: {"r": 0, "g": 0, "b": 0, "a": 0}  // 透明
    },
    // 继续添加 item-2, item-3...
  ]
});
```

#### 步骤 4: 添加标题（数字+名称）

```javascript
// 为每个功能点创建 header（水平布局：数字圆圈 + 功能名称）
await mcp__Vibma__create_frame({
  items: [{
    name: "header-1",
    parentId: "item-1的nodeId",
    width: 200,
    height: 38,
    layoutMode: "HORIZONTAL",
    layoutSizingHorizontal: "HUG",
    layoutSizingVertical: "HUG",
    itemSpacing: 8,
    fillColor: {"r": 0, "g": 0, "b": 0, "a": 0}
  }]
});

// 在 header 里添加粉色圆圈数字
await mcp__Vibma__create_frame({
  items: [{
    name: "num",
    parentId: "header-1的nodeId",
    width: 38,
    height: 38,
    cornerRadius: 19,
    fillColor: {"r": 1, "g": 0.165, "b": 0.792, "a": 1},
    layoutMode: "VERTICAL",
    layoutSizingHorizontal: "FIXED",
    layoutSizingVertical: "FIXED",
    paddingTop: 5,
    paddingBottom: 5,
    paddingLeft: 5,
    paddingRight: 5
  }]
});

// 添加数字和功能名称文字
await mcp__Vibma__create_text({
  items: [
    {
      parentId: "num的nodeId",
      text: "1",
      fontSize: 24,
      fontWeight: 500,
      fontColor: {"r": 1, "g": 1, "b": 1, "a": 1},
      textAlignHorizontal: "CENTER",
      layoutSizingHorizontal: "FILL"
    },
    {
      parentId: "header-1的nodeId",
      text: "顶部分类标签栏",
      fontSize: 24,
      fontWeight: 500,
      fontColor: {"r": 1, "g": 1, "b": 1, "a": 1}
    }
  ]
});
```

#### 步骤 5: 添加详细说明文字

```javascript
// 在每个功能点容器里添加说明文字
await mcp__Vibma__create_text({
  items: [{
    parentId: "item-1的nodeId",
    text: "• 点击标签切换分类，刷新商品列表\n• 选中态：深色背景 + 白色文字\n• 默认态：浅色背景 + 深色文字\n• 横向滚动查看更多分类",
    fontSize: 16,
    fontColor: {"r": 0.9, "g": 0.9, "b": 0.9, "a": 1},
    layoutSizingHorizontal: "FILL",
    textAutoResize: "HEIGHT"
  }]
});
```

## 实际案例

### 电商分类页标注

#### 数字标记位置
- ① x:1105, y:-70 → 顶部分类标签栏
- ② x:1105, y:100 → 筛选排序栏
- ③ x:1105, y:280 → 商品卡片列表
- ④ x:715, y:-110 → 搜索框
- ⑤ x:1105, y:690 → Tab导航栏
- ⑥ x:1020, y:650 → 返回顶部按钮

#### 说明框内容
```
① 顶部分类标签栏
• 点击标签切换分类，刷新商品列表
• 选中态：深色背景 + 白色文字
• 默认态：浅色背景 + 深色文字
• 横向滚动查看更多分类

② 筛选排序栏
• 点击切换排序方式（综合/销量/价格）
• 价格支持升序/降序切换
• 选中态：文字高亮 + 箭头图标

③ 商品卡片列表
• 点击卡片跳转商品详情页
• 2列网格布局，间距 12px
• 纵向滚动，上拉加载更多（每页 20 条）
• 空状态：显示提示文案 + 空态插画

④ 搜索框
• 点击跳转搜索页面
• 占位文本："搜索商品"
• 右侧显示搜索 icon

⑤ Tab导航栏
• 点击 Tab 切换主页面（首页/分类/购物车/我的）
• 选中态：图标和文字高亮
• 未选中态：默认灰色
• 固定在屏幕底部，不随内容滚动

⑥ 返回顶部按钮
• 页面向下滚动超过 1 屏时显示
• 点击平滑滚动至顶部
• 位置：右下角固定悬浮
• 动画：淡入淡出效果
```

## 使用流程

1. **读取设计稿**: 使用 `ping()` 和 `get_document_info()` 确认连接
2. **搜索目标页面**: 使用 `search_nodes()` 查找要标注的设计稿
3. **分析功能点**: 识别页面中的主要功能模块（通常 4-6 个）
4. **创建数字标记**: 在各功能组件旁边创建粉色圆形标记
5. **创建说明框**: 在右侧创建深色说明框
6. **填充内容**: 为每个功能点创建「标题+说明」的组合结构
7. **调整位置**: 确保数字标记不重叠，说明框不遮挡设计
8. **验证效果**: 使用 `set_selection()` 和 `export_node_as_image()` 验证

## 注意事项

### ✅ 应该做的
- 标注应该帮助开发理解交互，而非重复视觉设计
- 使用开发熟悉的术语（点击、滚动、切换、跳转）
- 包含必要的技术细节（每页数量、布局方式、触发条件）
- 说明各种状态（默认、选中、加载、错误、空状态）
- 每个功能点的标题和说明必须紧密组合（在同一个容器内）
- 数字标记要避免重叠，合理分布在设计稿周围

### ❌ 不应该做的
- 避免过于详细的视觉描述（颜色、间距在设计稿中已体现）
- 避免使用模糊的词汇（如：用户可能...、大概...）
- 不要让标题和说明分离（必须在同一个垂直容器内）
- 不要让数字标记重叠在一起

## 工具集成

使用 Vibma MCP 工具时:
1. `ping()` - 验证连接
2. `get_document_info()` - 获取文档信息
3. `search_nodes()` - 搜索设计稿节点
4. `create_frame()` - 创建容器和标记
5. `create_text()` - 添加文本说明
6. `patch_nodes()` - 调整节点位置
7. `set_selection()` - 高亮标注供用户查看
8. `export_node_as_image()` - 导出预览图

## 更新日志
- 2026-03-08: 初始版本，基于电商项目实践总结
- 2026-03-08: 更新为「数字标记 + 说明框」分离式布局，参考菜谱项目标注规范
