graph TD
    Start([Start: Continuous Monitoring]) --> EWS[Phase 1: Early Whisper Stage]
    
    %% Phase 1: Early Whisper Stage
    EWS --> EWS_Sources{Key Sources<br/>Continuously Monitored}
    EWS_Sources --> CommPR[Commission Press Releases<br/>& Midday Briefings]
    EWS_Sources --> EPPR[EP Press Releases]
    EWS_Sources --> CouncilPR[Council/European Council<br/>Press Releases]
    EWS_Sources --> EPLIVE[EP Live Streaming]
    EWS_Sources --> ECConc[European Council<br/>Conclusions]
    EWS_Sources --> CouncilDocs[Council Agendas,<br/>COREPER, Working Parties]
    EWS_Sources --> EPDocs[EP Plenary Documents<br/>& Committee Activities]
    EWS_Sources --> EPINI[EP INI Reports]
    EWS_Sources --> EPINL[EP INL Initiatives]
    EWS_Sources --> EPThink[EP Think Tank<br/>Publications]
    EWS_Sources --> EEAS[EEAS Press Releases]
    EWS_Sources --> CommEBS[Commission EbS+<br/>Live Streaming]
    EWS_Sources --> OJC[Official Journal C Series]
    EWS_Sources --> WorkProg[Annual Commission<br/>Work Programme]
    EWS_Sources --> ExpertGrp[Expert Group Meetings<br/>& Documents]
    EWS_Sources --> ExternalNews[External Media<br/>Breaking News]
    
    %% Document Types Phase 1
    CommPR --> EWS_Docs{Documents Types}
    EPPR --> EWS_Docs
    CouncilPR --> EWS_Docs
    EPLIVE --> EWS_Docs
    ECConc --> EWS_Docs
    CouncilDocs --> EWS_Docs
    EPDocs --> EWS_Docs
    EPINI --> EWS_Docs
    EPINL --> EWS_Docs
    EPThink --> EWS_Docs
    EEAS --> EWS_Docs
    CommEBS --> EWS_Docs
    OJC --> EWS_Docs
    WorkProg --> EWS_Docs
    ExpertGrp --> EWS_Docs
    ExternalNews --> EWS_Docs
    
    EWS_Docs --> EWS_DocTypes["• Press Releases<br/>• Live Stream Transcripts<br/>• Council Conclusions<br/>• EP Committee Minutes<br/>• INI/INL Reports<br/>• Think Tank Studies<br/>• Expert Group Reports<br/>• External Media Reports<br/>• CELEX Numbers Begin"]
    
    EWS --> KeywordDetect[System: Keyword/Context/<br/>Concept Detection]
    KeywordDetect --> EWS_Alert[Alert User]
    EWS_Alert --> PLP[Phase 2: Pre-Legislative Phase]
    
    %% Phase 2: Pre-Legislative Phase
    PLP --> PLP_Additional{Additional Sources<br/>+ All Phase 1 Sources}
    PLP_Additional --> HYS[Have Your Say Portal<br/>Consultations & Roadmaps]
    PLP_Additional --> SWD[Staff Working Documents<br/>via EUR-Lex]
    PLP_Additional --> GreenP[Green Papers<br/>via EUR-Lex]
    PLP_Additional --> WhiteP[White Papers<br/>via EUR-Lex]
    PLP_Additional --> IA[Impact Assessments<br/>via EUR-Lex]
    PLP_Additional --> Eval[Evaluation Reports<br/>via EUR-Lex]
    PLP_Additional --> Special[Special Reports & Studies<br/>JRC, DG CNECT]
    PLP_Additional --> EESC[EESC Opinions<br/>& Reports]
    PLP_Additional --> CoR[Committee of Regions<br/>Opinions & Activities]
    
    %% Document Types Phase 2
    HYS --> PLP_Docs{Document Types}
    SWD --> PLP_Docs
    GreenP --> PLP_Docs
    WhiteP --> PLP_Docs
    IA --> PLP_Docs
    Eval --> PLP_Docs
    Special --> PLP_Docs
    EESC --> PLP_Docs
    CoR --> PLP_Docs
    
    PLP_Docs --> PLP_DocTypes["• ARES Numbers (Consultations)<br/>• SWD Numbers (CELEX)<br/>• COM Numbers (Green/White Papers)<br/>• Impact Assessments (SWD)<br/>• Evaluation Reports (SWD)<br/>• Special Studies (No CELEX)<br/>• EESC Opinions<br/>• CoR Opinions"]
    
    PLP --> DocConnect[System: Connect to<br/>Earlier Documents]
    DocConnect --> PLP_Alert[Alert User]
    PLP_Alert --> LPP[Phase 3: Legislative Proposal Phase]
    
    %% Phase 3: Legislative Proposal Phase
    LPP --> LPP_Additional{Additional Sources<br/>+ All Previous Sources}
    LPP_Additional --> CommAnn[Commission Press<br/>Announcements]
    LPP_Additional --> EURLex[EUR-Lex Proposals<br/>Search]
    
    CommAnn --> LPP_Docs{Document Types}
    EURLex --> LPP_Docs
    
    LPP_Docs --> LPP_DocTypes["• Commission Proposals<br/>• CELEX: 5YYYYPC#### Format<br/>• Procedure Number Assigned<br/>• Example: 2021/0106(COD)"]
    
    LPP --> ProposalDetect[System: Detect PC in<br/>CELEX Number]
    ProposalDetect --> ProcNum[System: Identify<br/>Procedure Number]
    ProcNum --> TransitionPoint{Transition Point:<br/>CELEX + Procedure<br/>Number Tracking}
    
    TransitionPoint --> LPP_Alert[Alert User:<br/>Legislative Proposal]
    LPP_Alert --> LEG[Phase 4: Legislative Procedure Phase]
    
    %% Phase 4: Legislative Procedure Phase
    LEG --> LEG_Focus{Focus on Procedure<br/>Number Tracking<br/>+ All Previous Sources}
    
    %% Parallel Institutional Processes
    LEG_Focus --> EPProcess[European Parliament<br/>Process]
    LEG_Focus --> CouncilProcess[Council Process]
    LEG_Focus --> CommProcess[Commission Process]
    
    %% EP Process
    EPProcess --> EPCommittee[EP Committee<br/>Deliberations]
    EPCommittee --> EPRapporteur[Rapporteur &<br/>Shadow Rapporteur<br/>Appointments]
    EPRapporteur --> EPReport[Committee Report<br/>& Amendments]
    EPReport --> EPPlenary1[EP First Reading<br/>Vote]
    EPPlenary1 --> EPPosition1[EP Position<br/>First Reading]
    
    %% Council Process
    CouncilProcess --> CouncilWP[Council Working<br/>Party Discussions]
    CouncilWP --> COREPER1[COREPER<br/>Preparations]
    COREPER1 --> CouncilPos[Council General<br/>Approach]
    
    %% Parallel flows converge
    EPPosition1 --> Trilogue{Trilogue<br/>Negotiations}
    CouncilPos --> Trilogue
    CommProcess --> Trilogue
    
    Trilogue --> ProvisionalAgr[Provisional<br/>Agreement]
    ProvisionalAgr --> EPPlenary2[EP Second Reading<br/>Final Vote]
    ProvisionalAgr --> CouncilFinal[Council Final<br/>Adoption]
    
    %% Document Types Phase 4
    EPCommittee --> LEG_Docs{Document Types}
    EPRapporteur --> LEG_Docs
    EPReport --> LEG_Docs
    EPPlenary1 --> LEG_Docs
    CouncilWP --> LEG_Docs
    COREPER1 --> LEG_Docs
    CouncilPos --> LEG_Docs
    Trilogue --> LEG_Docs
    
    LEG_Docs --> LEG_DocTypes["• Committee Agendas & Minutes<br/>• Rapporteur Appointments<br/>• Committee Reports (PE Numbers)<br/>• Amendment Lists<br/>• Voting Lists & Results<br/>• Council Working Documents<br/>• COREPER Agendas<br/>• Council Positions<br/>• Trilogue Documents<br/>• All Linked by Procedure Number"]
    
    %% Additional Tracking Tools
    LEG_Focus --> EUTracker[EU Law Tracker<br/>Monitoring]
    LEG_Focus --> EPObserv[EP Legislative<br/>Observatory]
    LEG_Focus --> EPTrain[EP Legislative<br/>Train Service]
    
    EUTracker --> TrackInfo["• Responsible Commissioner<br/>• Lead DG Service<br/>• Council Configuration<br/>• Working Party Info"]
    EPObserv --> EPGranular["• High Granularity<br/>EP Proceedings<br/>• Procedure Timeline"]
    EPTrain --> EPTrainInfo["• Procedure Tracking<br/>• Related Documents<br/>• Status Updates"]
    
    LEG --> AutoTrack[System: Automated<br/>Procedure Tracking]
    AutoTrack --> LEG_Alert[Alert User:<br/>Procedure Progress]
    LEG_Alert --> ADOPT[Phase 5: Adoption Phase]
    
    %% Phase 5: Adoption Phase
    EPPlenary2 --> ADOPT
    CouncilFinal --> ADOPT
    
    ADOPT --> ADOPT_Monitor{All Previous Sources<br/>Continue Monitoring}
    ADOPT_Monitor --> FinalDetect[System: Final<br/>Document Detection]
    FinalDetect --> OJPub[Publication in<br/>Official Journal]
    
    OJPub --> ADOPT_Docs{Final Documents}
    ADOPT_Docs --> ADOPT_DocTypes["• Final Legislative Act<br/>• Official Journal Publication<br/>• CELEX Number for Final Act<br/>• Procedure Completion"]
    
    FinalDetect --> ADOPT_Alert[Alert User:<br/>Adoption & OJ Publication]
    ADOPT_Alert --> Complete[Process Complete<br/>for COD Procedure]
    
    %% Continuous Phase 1 Monitoring Overlay
    EWS -.-> PLP
    EWS -.-> LPP  
    EWS -.-> LEG
    EWS -.-> ADOPT
    
    %% Relationship Mapping
    TransitionPoint -.-> RelMap[Document Relationship<br/>Mapping System]
    RelMap -.-> EWS_DocTypes
    RelMap -.-> PLP_DocTypes
    RelMap -.-> LPP_DocTypes
    RelMap -.-> LEG_DocTypes
    RelMap -.-> ADOPT_DocTypes
    
    %% Styling
    classDef phase fill:#e1f5fe,stroke:#0277bd,stroke-width:3px
    classDef source fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef document fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef system fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef transition fill:#ffebee,stroke:#c62828,stroke-width:3px
    
    class EWS,PLP,LPP,LEG,ADOPT phase
    class CommPR,EPPR,CouncilPR,EPLIVE,ECConc,CouncilDocs,EPDocs,EPINI,EPINL,EPThink,EEAS,CommEBS,OJC,WorkProg,ExpertGrp,ExternalNews,HYS,SWD,GreenP,WhiteP,IA,Eval,Special,EESC,CoR,CommAnn,EURLex,EUTracker,EPObserv,EPTrain source
    class EWS_DocTypes,PLP_DocTypes,LPP_DocTypes,LEG_DocTypes,ADOPT_DocTypes,TrackInfo,EPGranular,EPTrainInfo document
    class KeywordDetect,DocConnect,ProposalDetect,ProcNum,AutoTrack,FinalDetect,RelMap system
    class TransitionPoint transition
