The same workflow applies to all sectors.
Agriculture
Health
Education
Water
Finance
Women's Affairs
Trade
etc.
2. Aggregated Report Workflow
This workflow is different.
Instead of handling one sector, it combines reports from all sectors into one consolidated report.
This report is managed by the Administrator at each administrative level.
What is an Aggregated Report?
Suppose one Kebele has reports from:
Agriculture
Education
Health
Water
Finance
Social Affairs
Instead of sending six separate reports to higher management, the Administrator compiles them into one comprehensive report.
Example
Agriculture Report

Education Report

Health Report

Finance Report

Water Report

↓

One Aggregated Report
Kebele Aggregation
The Kebele Administrator receives approved reports from every sector.
Example
Agriculture ✓
Education ✓
Health ✓
Water ✓
Finance ✓
↓
Merge
↓
Kebele Aggregate Report
The Administrator then submits the aggregated report to the Woreda Administrator.
Woreda Aggregation
Suppose the Woreda contains several Kebeles.
Example
Kebele 1 Report

Kebele 2 Report

Kebele 3 Report

Kebele 4 Report

↓

Woreda Administrator

↓

Aggregated Woreda Report
The Administrator combines all Kebele reports into a single Woreda report.
Then forwards it to the Zone Administrator.
Zone Aggregation
The Zone Administrator receives reports from all Woredas.
Example
Woreda A

Woreda B

Woreda C

Woreda D

↓

Zone Administrator

↓

Final Zone Report
The Zone report represents the complete status of the entire Zone.
Complete Aggregated Workflow
Agriculture
Education
Health
Finance
Water
Other Sectors

        │
        ▼

Kebele Administrator

        │
        ▼

Aggregated Kebele Report

        │
        ▼

Woreda Administrator

        │
        ▼

Aggregated Woreda Report

        │
        ▼

Zone Administrator

        │
        ▼

Final Zone Report
Difference Between the Two Workflows
Sector (Single) Report
Aggregated Report
Prepared by one sector
Combines all sectors
Travels through Officer → Head Office at each level
Travels through Administrators
Example: Agriculture report
Example: Monthly district report containing Agriculture, Health, Education, Finance, etc.
Reviewed by sector experts
Reviewed by administrative management
Final output is a sector-specific report
Final output is a consolidated administrative report
Overall System Architecture
                 REPORT MANAGEMENT SYSTEM

                   ┌───────────────┐
                   │    KEBELE     │
                   └───────────────┘
                     │
      ┌──────────────┴──────────────┐
      │                             │
      ▼                             ▼
 Sector Workflow              Administrator
 (Officer → Head)          (Aggregate Reports)
      │                             │
      ▼                             ▼
                WOREDA
      │                             │
      ▼                             ▼
 Sector Workflow              Administrator
 (Officer → Head)          (Aggregate Reports)
      │                             │
      ▼                             ▼
                  ZONE
      │                             │
      ▼                             ▼
 Sector Workflow              Administrator
 (Officer → Head)          Final Zone Report
This design creates two parallel but connected reporting pipelines:
Sector Reporting Pipeline: Each sector (Agriculture, Health, Education, etc.) submits its own report through the Officer → Head Office chain from Kebele to Zone.
Administrative Aggregation Pipeline: At each administrative level, an Administrator collects the approved sector reports, combines them into a single aggregated report, and forwards it to the Administrator at the next level (Kebele → Woreda → Zone).
Together, these workflows ensure that both detailed sector-specific information and high-level consolidated reports are available for decision-making at every level of government.