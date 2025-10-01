flowchart LR
  %% Swimlanes by role/system
  subgraph Sales
    A1([Start: Sales opens "New Pricing Request" in Teams])
    A2[[Adaptive Card / Form]]
    A3{{Attach files + Fill details}}
  end

  subgraph PowerAutomate["Power Automate"]
    P1([Trigger: On submit])
    P2[Create/Update Ticket in SharePoint/Dataverse]
    P3[Post Confirmation Card in Sales' Teams chat]
    P4{Triage Needed?}
    P5[Assign Owner (Pricing)]
    P6{Info Complete?}
    P7[Send "More Info" Adaptive Card back to Sales]
    P8[Wait for Sales reply]
    P9{Approval Required? (Rules: margin, deal size, exceptions)}
    P10[Launch Approval Flow]
    P11{Approved?}
    P12[Notify Rejection + Guidance]
    P13[Compile Conclusion + Attach Pricing Output]
    P14[Send Outlook summary + Post to Teams]
    P15[Close Ticket + Timestamp]
  end

  subgraph PricingTeam["Pricing Team"]
    R1([Review Queue / Dashboard in Teams tab])
    R2[Work on case; update Status/Notes/Files]
  end

  subgraph Approvers["Approvers (Finance/Management)"]
    AP1[[Adaptive Card in Teams / Email Approval]]
    AP2[Approve / Reject with comments]
  end

  subgraph Data["Data Storage"]
    D1[(SharePoint List or Dataverse Table)]
    D2[(SharePoint Library for Attachments)]
    D3[(Audit Log History List)]
  end

  %% Flow
  A1 --> A2 --> A3 --> P1 --> P2 --> D1
  P2 --> D2
  P2 --> P3

  P3 --> R1
  R1 --> P4
  P4 -- Yes --> P5 --> R2
  P4 -- No --> R2

  R2 --> P6
  P6 -- No --> P7 --> A2
  A2 --> P8 --> P2

  P6 -- Yes --> P9
  P9 -- Yes --> P10 --> AP1 --> AP2 --> P11
  P11 -- No --> P12 --> P2
  P11 -- Yes --> P13

  flowchart TD
  S0([From Pricing: Status = 'Ready for Approval']) --> S1[Evaluate Rules:
  • Margin < X% 
  • Deal size ≥ THB Y
  • Exceptions (non-standard terms)
  • Product type requires Finance/Legal]

  S1 -->|Needs Approval| S2[Create Approval Record + Snapshot of request]
  S2 --> S3[[Adaptive Card to Approvers
  • Summary
  • Key metrics (Margin/IRR)
  • Attachments
  • Approve / Reject / Ask for Changes]]

  S3 -->|Approve| S4[Write decision + comments]
  S4 --> S5[Auto-update Ticket Status = Approved]
  S5 --> S6([Notify Pricing + Sales])

  S3 -->|Reject| S7[Record reason + guidance]
  S7 --> S8[Update Status = Rejected; return to Pricing/Sales]

  S3 -->|"Ask for Changes"| S9[Back to Pricing with comments]
  S9 --> S10[Update ticket; re-submit for approval]


  P9 -- No --> P13

  P13 --> P14 --> A1
  P14 --> D3
  P13 --> P15 --> D1
