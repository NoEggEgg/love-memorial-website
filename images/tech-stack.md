# 技术栈选型图

```mermaid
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