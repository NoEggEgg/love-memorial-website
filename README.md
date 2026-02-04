# 爱情纪念网站项目文档

## 项目概述

爱情纪念网站是一个专为情侣设计的个人纪念平台，用于记录和展示两人之间的重要时刻、照片、故事和纪念日。该项目采用纯前端技术实现，无需后端服务器，所有数据存储在本地浏览器中，确保数据隐私和安全性。

### 核心价值
- **数据隐私**：所有数据存储在本地浏览器中，不依赖外部服务器
- **易于使用**：直观的用户界面，无需专业技术知识
- **功能丰富**：提供多种纪念方式和展示形式
- **响应式设计**：适配各种设备尺寸，从手机到桌面电脑
- **美观大方**：采用现代化的设计风格，视觉效果出色

## 功能特性

### 核心功能模块图

```mermaid
%% 引用自 images/features-diagram.md
graph TD
    subgraph 核心功能模块
        TM[timelineModule\n时间轴模块]
        PTM[photoWallModule\n照片墙模块]
        AM[anniversaryModule\n纪念日模块]
        SM[storyModule\n爱情故事模块]
        DM[declarationModule\n爱情宣言模块]
        TC[TimeCalculator\n时间计算模块]
    end
    
    subgraph 功能特性
        TM1[添加/编辑/删除节点]
        TM2[照片上传]
        TM3[里程碑标记]
        
        PTM1[本地图片上传]
        PTM2[照片管理]
        PTM3[大图预览]
        
        AM1[多种纪念日类型]
        AM2[自动倒计时]
        AM3[已过纪念日标记]
        
        SM1[创建故事集]
        SM2[章节管理]
        SM3[故事阅读]
        
        DM1[添加宣言]
        DM2[分类展示]
        DM3[编辑删除]
        
        TC1[多种时间显示模式]
        TC2[实时更新]
        TC3[里程碑切换]
    end
    
    TM --> TM1
    TM --> TM2
    TM --> TM3
    
    PTM --> PTM1
    PTM --> PTM2
    PTM --> PTM3
    
    AM --> AM1
    AM --> AM2
    AM --> AM3
    
    SM --> SM1
    SM --> SM2
    SM --> SM3
    
    DM --> DM1
    DM --> DM2
    DM --> DM3
    
    TC --> TC1
    TC --> TC2
    TC --> TC3
    
    classDef module fill:#f9f,stroke:#333,stroke-width:2px
    classDef feature fill:#bbf,stroke:#333,stroke-width:2px
    
    class TM,PTM,AM,SM,DM,TC module
    class TM1,TM2,TM3,PTM1,PTM2,PTM3,AM1,AM2,AM3,SM1,SM2,SM3,DM1,DM2,DM3,TC1,TC2,TC3 feature
```

### 1. 时间轴模块
- **添加重要时刻**：记录相识、相恋、约会、旅行等重要事件
- **编辑和删除节点**：灵活管理时间轴内容
- **节点照片管理**：为每个时间节点添加相关照片
- **里程碑标记**：特殊标记重要的里程碑事件

![时间轴页面](images/timeline-page.png)

**图1：时间轴页面** - 展示了时间轴模块的界面，包含时间计算卡片和重要时刻节点

### 2. 照片墙模块
- **照片上传**：支持本地图片上传和展示
- **照片管理**：编辑照片标题、日期和描述
- **照片预览**：点击照片查看大图预览
- **响应式布局**：适配不同屏幕尺寸的网格布局

![照片墙页面](images/photo-wall-page.png)

**图2：照片墙页面** - 展示了照片墙模块的界面，包含照片网格和预览功能

### 3. 纪念日模块
- **多种纪念日类型**：相识日、恋爱纪念日、结婚纪念日
- **倒计时显示**：自动计算距离下一个纪念日的时间
- **已过纪念日标记**：显示已度过的纪念日
- **分类管理**：按不同类别组织纪念日

![纪念日页面](images/anniversary-page.png)

**图3：纪念日页面** - 展示了纪念日模块的界面，包含多种纪念日类型和倒计时显示

### 4. 爱情故事模块
- **创建故事集**：按主题组织多个故事
- **章节管理**：为每个故事添加多个章节
- **编辑和删除**：灵活管理故事内容
- **故事阅读**：舒适的阅读体验

![爱情故事页面](images/story-page.png)

**图4：爱情故事页面** - 展示了爱情故事模块的界面，包含故事集和章节管理

### 5. 爱情宣言模块
- **添加宣言**：记录爱的表白和承诺
- **编辑和删除**：管理宣言内容
- **分类展示**：按不同类别展示宣言

![爱情宣言页面](images/declaration-page.png)

**图5：爱情宣言页面** - 展示了爱情宣言模块的界面，包含宣言管理和分类展示

### 6. 时间计算功能
- **多种时间显示模式**：按年月日、按天、按年日显示
- **实时更新**：自动计算并更新时间差
- **里程碑切换**：在不同里程碑之间快速切换

### 7. 其他功能
- **响应式设计**：适配移动设备和桌面设备
- **本地数据存储**：使用localStorage持久化存储数据
- **平滑动画**：添加过渡效果和动画
- **键盘导航**：支持键盘操作
- **触摸优化**：优化移动设备触摸体验

## 安装和使用

### 安装
1. **下载项目文件**：将 `love-memorial-website.html` 文件下载到本地
2. **直接打开**：使用任何现代浏览器（如Chrome、Firefox、Edge等）直接打开该文件

### 基本使用

#### 1. 初始化设置
- 首次打开网站时，点击"设置"按钮
- 填写重要的纪念日日期（相识日、恋爱纪念日、结婚纪念日）
- 点击"保存设置"完成初始化

#### 2. 添加内容
- **时间轴**：点击"添加节点"按钮，填写事件信息和上传照片
- **照片墙**：点击"上传照片"按钮，选择本地图片并填写相关信息
- **纪念日**：点击"添加纪念日"按钮，填写纪念日详情
- **爱情故事**：点击"添加故事"按钮，创建故事集和章节
- **爱情宣言**：点击"添加宣言"按钮，写下爱的表白

#### 3. 浏览和管理
- **导航栏**：使用顶部导航栏在不同模块之间切换
- **编辑功能**：点击项目下方的"编辑"按钮修改内容
- **删除功能**：点击项目下方的"删除"按钮移除内容
- **照片预览**：在照片墙上点击照片查看大图
- **故事阅读**：点击故事卡片进入阅读模式

#### 4. 自定义设置
- **时间显示模式**：点击时间计算卡片上的刷新图标切换显示模式
- **里程碑切换**：在时间计算卡片下方选择不同的里程碑

## 代码结构

### 文件结构
```
love-memorial-website.html       # 主项目文件，包含所有HTML、CSS和JavaScript代码
```

### 代码组织
项目采用模块化的JavaScript架构，将功能划分为多个独立模块：

| 模块名称 | 主要功能 | 代码位置 |
|---------|---------|----------|
| DataStorage | 本地数据存储管理 | 1776-1868行 |
| TimeCalculator | 时间计算和显示 | 1870-2149行 |
| timelineModule | 时间轴管理 | 2151-2526行 |
| photoWallModule | 照片墙管理 | 2528-2835行 |
| anniversaryModule | 纪念日管理 | 2837-3101行 |
| storyModule | 爱情故事管理 | 3103-3493行 |
| declarationModule | 爱情宣言管理 | 3495-3743行 |

#### 项目架构图

```mermaid
%% 引用自 images/architecture-diagram.md
graph TD
    subgraph 用户界面层
        UI[用户界面]
    end
    
    subgraph 模块层
        TM[timelineModule\n时间轴模块]
        PTM[photoWallModule\n照片墙模块]
        AM[anniversaryModule\n纪念日模块]
        SM[storyModule\n爱情故事模块]
        DM[declarationModule\n爱情宣言模块]
        TC[TimeCalculator\n时间计算模块]
    end
    
    subgraph 数据层
        DS[DataStorage\n数据存储模块]
        LS[localStorage\n本地存储]
    end
    
    UI --> TM
    UI --> PTM
    UI --> AM
    UI --> SM
    UI --> DM
    UI --> TC
    
    TM --> DS
    PTM --> DS
    AM --> DS
    SM --> DS
    DM --> DS
    TC --> DS
    
    DS --> LS
    LS --> DS
    
    classDef ui fill:#f9f,stroke:#333,stroke-width:2px
    classDef module fill:#bbf,stroke:#333,stroke-width:2px
    classDef data fill:#bfb,stroke:#333,stroke-width:2px
    
    class UI ui
    class TM,PTM,AM,SM,DM,TC module
    class DS,LS data
```

### 核心技术
- **HTML5**：页面结构和语义化标签
- **CSS3**：样式设计和响应式布局
- **JavaScript (ES6+)**：交互逻辑和功能实现
- **localStorage**：本地数据存储
- **FileReader API**：图片上传处理
- **CSS Grid/Flexbox**：响应式布局
- **CSS Transitions/Animations**：平滑过渡效果

#### 技术栈选型

```mermaid
%% 引用自 images/tech-stack.md
graph LR
    subgraph 前端技术
        HTML5[HTML5\n页面结构]
        CSS3[CSS3\n样式设计]
        JS[JavaScript\n交互逻辑]
    end
    
    subgraph 浏览器API
        LS[localStorage\n本地存储]
        FR[FileReader API\n文件读取]
        DOM[DOM API\n文档操作]
    end
    
    subgraph 项目特性
        RWD[响应式设计]
        SPA[单页应用]
        Offline[离线使用]
    end
    
    HTML5 --> RWD
    CSS3 --> RWD
    JS --> SPA
    JS --> Offline
    LS --> Offline
    LS --> SPA
    FR --> SPA
    DOM --> SPA
    
    classDef frontend fill:#f9f,stroke:#333,stroke-width:2px
    classDef api fill:#bbf,stroke:#333,stroke-width:2px
    classDef feature fill:#bfb,stroke:#333,stroke-width:2px
    
    class HTML5,CSS3,JS frontend
    class LS,FR,DOM api
    class RWD,SPA,Offline feature
```

## 数据结构

### 1. 设置数据
```javascript
{
  meetingDate: "2024-01-01",        // 相识日期
  anniversaryDate: "2024-02-14",    // 恋爱纪念日
  weddingDate: "2024-12-25",        // 结婚纪念日
  createdAt: 1704067200000,          // 创建时间
  updatedAt: 1704067200000           // 更新时间
}
```

### 2. 时间轴节点
```javascript
{
  id: "node-1704067200000",          // 节点ID
  title: "初次相遇",                  // 事件标题
  date: "2024-01-01",                // 事件日期
  description: "在咖啡店初次相遇",     // 事件描述
  photos: ["url1", "url2"],          // 照片URL数组
  isMilestone: true,                 // 是否为里程碑
  createdAt: 1704067200000,          // 创建时间
  updatedAt: 1704067200000           // 更新时间
}
```

### 3. 照片数据
```javascript
{
  id: "photo-1704067200000",         // 照片ID
  url: "data:image/jpeg;base64,...", // 照片Base64编码
  title: "初次约会",                  // 照片标题
  date: "2024-01-10",                // 拍摄日期
  description: "第一次约会的照片",      // 照片描述
  createdAt: 1704067200000,          // 创建时间
  updatedAt: 1704067200000           // 更新时间
}
```

### 4. 纪念日数据
```javascript
{
  id: "anniversary-1704067200000",   // 纪念日ID
  title: "一周年纪念日",               // 纪念日标题
  date: "2025-02-14",                // 纪念日日期
  description: "相恋一周年",           // 纪念日描述
  category: "恋爱",                  // 纪念日分类
  isRecurring: true,                 // 是否每年重复
  createdAt: 1704067200000,          // 创建时间
  updatedAt: 1704067200000           // 更新时间
}
```

### 5. 故事数据
```javascript
{
  id: "story-1704067200000",         // 故事ID
  title: "我们的相遇",                // 故事标题
  category: "相遇",                  // 故事分类
  chapters: [
    {
      id: "chapter-1704067200000",   // 章节ID
      title: "初次见面",              // 章节标题
      content: "那天天气很好...",      // 章节内容
      photos: [],                     // 关联照片ID
      createdAt: 1704067200000,       // 创建时间
      updatedAt: 1704067200000        // 更新时间
    }
  ],
  createdAt: 1704067200000,          // 创建时间
  updatedAt: 1704067200000           // 更新时间
}
```

### 6. 宣言数据
```javascript
{
  id: "declaration-1704067200000",   // 宣言ID
  content: "我爱你直到永远",           // 宣言内容
  date: "2024-02-14",                // 发布日期
  category: "表白",                  // 宣言分类
  createdAt: 1704067200000,          // 创建时间
  updatedAt: 1704067200000           // 更新时间
}
```

## 配置和自定义

### 1. 样式自定义
- **颜色方案**：修改CSS中的颜色变量和渐变
- **字体设置**：调整字体类型、大小和粗细
- **布局调整**：修改网格布局、间距和响应式断点
- **动画效果**：调整过渡时间和动画效果

### 2. 功能自定义
- **添加新的纪念日类型**：在纪念日模块中添加新的分类
- **修改时间显示模式**：调整TimeCalculator模块中的显示逻辑
- **添加新的故事分类**：在故事模块中添加新的分类选项
- **自定义照片墙布局**：修改照片网格的列数和间距

### 3. 数据管理
- **数据备份**：手动导出localStorage数据
- **数据恢复**：将备份数据导入localStorage
- **数据清理**：清除不需要的数据

## 浏览器兼容性

### 支持的浏览器
- **Chrome**：版本 60+
- **Firefox**：版本 55+
- **Edge**：版本 79+
- **Safari**：版本 12+

### 不支持的浏览器
- **Internet Explorer**：所有版本
- **旧版Safari**：版本 11及以下
- **旧版Edge**：版本 18及以下

## 性能优化

### 1. 前端性能
- **图片优化**：使用适当的图片格式和大小
- **CSS优化**：减少CSS体积，避免冗余代码
- **JavaScript优化**：减少DOM操作，优化事件处理
- **懒加载**：实现图片懒加载，提高页面加载速度

### 2. 存储优化
- **数据压缩**：优化localStorage数据结构
- **存储限制**：注意localStorage的存储容量限制（通常为5MB）
- **数据清理**：定期清理不需要的数据

### 3. 体验优化
- **加载动画**：添加适当的加载状态和过渡效果
- **错误处理**：优雅处理各种错误情况
- **用户反馈**：提供清晰的操作反馈

## 未来计划

### 1. 功能增强
- **导出功能**：支持导出数据为JSON文件
- **导入功能**：支持从JSON文件导入数据
- **主题切换**：添加深色模式和其他主题
- **密码保护**：为敏感数据添加密码保护
- **分享功能**：生成可分享的链接

### 2. 技术升级
- **PWA支持**：将网站转换为渐进式Web应用
- **IndexedDB存储**：使用IndexedDB替代localStorage，增加存储容量
- **模块化重构**：将代码拆分为多个模块，提高可维护性
- **TypeScript支持**：添加TypeScript类型定义

### 3. 交互优化
- **拖拽功能**：支持拖拽排序和组织内容
- **批量操作**：支持批量编辑和删除
- **搜索功能**：添加内容搜索功能
- **标签系统**：为内容添加标签，方便分类和查找

## 常见问题

### 1. 数据安全吗？
所有数据存储在本地浏览器的localStorage中，不发送到任何服务器，确保数据隐私和安全。但请注意，清除浏览器数据会导致所有内容丢失，建议定期备份重要数据。

### 2. 可以在多设备上使用吗？
由于数据存储在本地浏览器中，默认情况下只能在单个设备上使用。可以通过手动导出和导入数据的方式在不同设备之间转移内容。

### 3. 存储容量有限制吗？
是的，localStorage的存储容量通常为5MB左右，不适合存储大量高分辨率图片。建议使用适度大小的图片，或考虑未来的IndexedDB升级。

### 4. 如何备份数据？
可以通过浏览器的开发者工具手动导出localStorage数据，或使用未来版本的导出功能。

### 5. 网站支持离线使用吗？
是的，网站完全基于前端技术实现，可以在没有网络连接的情况下正常使用。

## 开发说明

### 1. 代码风格
- **缩进**：使用2个空格进行缩进
- **命名规范**：使用驼峰命名法
- **注释**：为重要函数和模块添加JSDoc注释
- **代码组织**：按功能模块组织代码

### 2. 调试技巧
- **浏览器开发者工具**：使用Console查看错误信息和日志
- **localStorage检查**：在Application/Storage标签中查看存储的数据
- **DOM检查**：使用Elements标签检查页面结构

### 3. 贡献指南
- **代码提交**：确保代码符合项目的代码风格
- **功能添加**：遵循项目的模块化设计原则
- **bug修复**：提供清晰的修复方案和测试
- **文档更新**：同步更新相关文档

## 许可证

本项目采用MIT许可证，允许自由使用、修改和分发。

## 致谢

感谢所有为这个项目做出贡献的开发者和设计师，以及使用和支持这个项目的用户。

---

**注意**：本项目仅用于个人纪念和娱乐目的，请勿用于商业用途。所有数据存储在本地浏览器中，请妥善保管您的浏览器数据以防止意外丢失。
