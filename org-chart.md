# Organizational Chart

```mermaid
graph TD
    %% Define Styles
    classDef leadership fill:#1e3a8a,stroke:#000,stroke-width:2px,color:#fff;
    classDef management fill:#3b82f6,stroke:#000,stroke-width:1px,color:#fff;
    classDef expert fill:#e0f2fe,stroke:#0ea5e9,stroke-width:1px,color:#000;
    classDef site fill:#f0fdf4,stroke:#22c55e,stroke-width:1px,color:#000;

    %% Nodes
    TL["<b>Team Leader</b><br>(1 No.)"]:::leadership
    DTL["<b>Deputy Team Leader / Project Engineer</b><br>(1 No.)"]:::management
    
    %% Connections
    TL --> DTL
    
    subgraph Core["Core Technical & Design Team"]
        SME["Senior Marine / Port Engineer<br>(1 No.)"]:::expert
        SE["Structural Engineer<br>(1 No.)"]:::expert
        ARCH["Architect<br>(2 Nos.)"]:::expert
        MEP["MEP Engineer<br>(1 No.)"]:::expert
        GEO["Geotechnical Engineer<br>(1 No.)"]:::expert
        ITMS["ITMS & OCC Expert<br>(1 No.)"]:::expert
    end

    subgraph Site["Cost, Quality & Site Supervision"]
        QAQC["QA/QC Engineer / Quantity Surveyor<br>(2 Nos.)"]:::site
        JE["Junior Engineers Site<br>(5 Nos.)"]:::site
    end

    %% Routing from DTL
    DTL --> SME
    DTL --> SE
    DTL --> ARCH
    DTL --> MEP
    DTL --> GEO
    DTL --> ITMS
    DTL --> QAQC
    
    %% Routing to Site Staff
    QAQC --> JE
    SME -.->|"Site technical guidance"| JE
    SE -.->|"Site technical guidance"| JE
```

## Team Structure Summary

| Category | Role | Count |
|----------|------|-------|
| **Leadership** | Team Leader | 1 |
| **Management** | Deputy Team Leader / Project Engineer | 1 |
| **Technical Experts** | Senior Marine / Port Engineer | 1 |
| | Structural Engineer | 1 |
| | Architects | 2 |
| | MEP Engineer | 1 |
| | Geotechnical Engineer | 1 |
| | ITMS & OCC Expert | 1 |
| **Site Operations** | QA/QC Engineer / Quantity Surveyor | 2 |
| | Junior Engineers (Site) | 5 |
| **TOTAL** | | **20** |

### Reporting Structure

- **Team Leader** oversees the Deputy Team Leader
- **Deputy Team Leader** manages all core technical teams and site operations
- **QA/QC Team** directly supervises Junior Site Engineers
- **Senior Technical Staff** (Marine, Structural) provide site technical guidance
