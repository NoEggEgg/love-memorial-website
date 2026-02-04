# 项目架构图

```mermaid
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