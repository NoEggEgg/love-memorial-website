# 核心功能模块图

```mermaid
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