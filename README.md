# ACE AML Rule Engine – Production-Oriented Architecture Design

**Document Version:** 1.0.0  
**Architecture Scope:** Rule Engine Only  
**Target Framework:** .NET 8 / C#  
**Authoring UI:** Blazor Server  
**API:** ASP.NET Core REST API  
**Message Broker:** RabbitMQ  
**Database:** AML System-owned relational database (database-specific implementation)

---

## 1. Introduction

ACE AML Rule Engine သည် AML System ၏ သတ်မှတ်ထားသော Data Object များအပေါ် Rule များကို သတ်မှတ်၊ Validate၊ Publish နှင့် Execute ပြုလုပ်ပေးသည့် သီးခြား Rule Processing Component ဖြစ်သည်။

ဤ Architecture Document သည် Rule Engine ၏ အတွင်းပိုင်း Design၊ Rule Configuration၊ Trigger Processing၊ Condition Evaluation၊ Action Generation၊ Real-Time Table Change Capture၊ Scheduled Execution၊ Rule Versioning၊ Compilation နှင့် Runtime Execution တို့ကိုသာ ဖော်ပြထားသည်။

Alert Management၊ Case Management၊ Investigation၊ Customer Management၊ Transaction Ingestion နှင့် အခြား AML System Module များ၏ Internal Architecture များသည် ဤ Document ၏ Scope ပြင်ပတွင် ရှိသည်။ Rule Engine သည် လိုအပ်သည့်အခါ Alert/Case ဆိုင်ရာ Command သို့မဟုတ် Event များကို Integration Contract အဖြစ်သာ ထုတ်ပေးမည်ဖြစ်သည်။

## 1.1 Architecture Objectives

- AML Business Modules များကို သီးခြားတာဝန်ယူမှုရှိစေရန် ခွဲခြားထားခြင်း။
- Rule Engine ကို AML System ၏ သီးခြား Module တစ်ခုအဖြစ် တည်ဆောက်ခြင်း။
- Rule များကို Application Code ပြင်ဆင်စရာမလိုဘဲ Configuration မှတစ်ဆင့် ဖန်တီး၊ ပြင်ဆင်၊ စီမံနိုင်ခြင်း။
- Trigger Source ကို AML System ၏ ကိုယ်ပိုင် Database ထဲရှိ Table များမှ Configuration အဖြစ် ရွေးချယ်နိုင်ခြင်း။
- Condition နှင့် Rule များကို Dynamic Evaluation ပြုလုပ်နိုင်ခြင်း။
- Transaction Processing နှင့် Rule Execution များကို Asynchronous Architecture ဖြင့် ဆောင်ရွက်နိုင်ခြင်း။
- Alert၊ Case နှင့် Investigation Process များကို သီးခြား Module များဖြင့် စီမံနိုင်ခြင်း။
- Rule Versioning နှင့် Audit Trail ကို ထိန်းသိမ်းနိုင်ခြင်း။
- Production Environment အတွက် Monitoring၊ Logging၊ Retry နှင့် Error Handling များ ပါဝင်စေခြင်း။
- AML System ၏ အခြား Module များနှင့် API သို့မဟုတ် Messaging မှတစ်ဆင့် Integration ပြုလုပ်နိုင်ခြင်း။

---

## 2. Core Rule Model

Rule တစ်ခုတွင် အောက်ပါ Tab သုံးခုသာ ပါဝင်မည်ဖြစ်သည်။

1. **Trigger** – မည်သည့် Data Object နှင့် မည်သည့်အချိန်တွင် Rule ကို စတင်စစ်ဆေးမည်ကို သတ်မှတ်ခြင်း။
2. **Condition** – Trigger ဖြစ်လာသည့်အခါ မည်သည့် Business Condition များနှင့် ကိုက်ညီရမည်ကို သတ်မှတ်ခြင်း။
3. **Action** – Condition ကိုက်ညီပါက မည်သည့် Result/Action ကို ထုတ်ပေးမည်ကို သတ်မှတ်ခြင်း။

Rule ဖန်တီးရာတွင် Evaluation Level ကို မဖြစ်မနေ ရွေးချယ်ရမည်။

- **Account Level** – Account တစ်ခုကို အခြေခံ၍ Rule စစ်ဆေးခြင်း။
- **Transaction Level** – Transaction တစ်ခုကို အခြေခံ၍ Rule စစ်ဆေးခြင်း။

### 2.1 Conceptual Rule Structure

```text
Rule
 ├── RuleId
 ├── RuleVersion
 ├── RuleName
 ├── EvaluationLevel
 ├── Trigger
 │    ├── TriggerObject
 │    ├── ExecutionMode
 │    ├── TriggerOperations
 │    ├── TriggerFilters
 │    └── ScheduleDefinition (Scheduled mode only)
 ├── Condition
 │    ├── ConditionMode (New / Existing)
 │    ├── ConditionDefinition
 │    └── ConditionVersionReference
 └── Action
      ├── Score
      ├── AlertAction (Open / Close)
      ├── AlertMessage
      └── CaseAction (Auto Open / Manual Open)
```

### 2.2 Rule ID

- Rule ID ကို System မှ အလိုအလျောက် Generate လုပ်ရမည်။
- Public Rule ID အဖြစ် UUID သို့မဟုတ် ULID ကို အသုံးပြုနိုင်သည်။
- Database Internal Primary Key နှင့် Public Rule ID ကို သီးခြားထားရမည်။
- API မှ Rule ကို Invoke လုပ်ရာတွင် Public Rule ID ကို အသုံးပြုရမည်။
- Rule ID သည် Rule Version ပြောင်းလဲသော်လည်း မပြောင်းလဲရပါ။

### 2.3 Evaluation Level

| Evaluation Level | ရည်ရွယ်ချက် | ဥပမာ Trigger Object |
|---|---|---|
| Account Level | Account တစ်ခုအပေါ် စစ်ဆေးခြင်း | Accounts |
| Transaction Level | Transaction တစ်ခုအပေါ် စစ်ဆေးခြင်း | Transactions |

Trigger Object တစ်ခုသည် မည်သည့် Evaluation Level များနှင့် သက်ဆိုင်သည်ကို Metadata Catalog တွင် ကြိုတင်သတ်မှတ်ထားရမည်။ UI သည် ရွေးချယ်ထားသော Evaluation Level နှင့် ကိုက်ညီသည့် Trigger Object များကိုသာ ပြသရမည်။

---

## 3. Rule Engine High-Level Architecture

```mermaid
flowchart TB
    subgraph AUTHORING["Rule Authoring"]
        UI["Rule Builder UI<br/>Trigger | Condition | Action"]
        API["Rule Management API"]
        MGMT["Rule Management Service"]
        VALIDATOR["Rule Validator"]
        CATALOG["Metadata Catalog"]
        LIBRARY["Condition Library"]
        STORE[("Rule Configuration Store")]
    end

    subgraph COMPILE["Rule Preparation"]
        COMPILER["Rule Compiler"]
        ARTIFACT[("Compiled Rule Artifact Store")]
    end

    subgraph EVENTING["Trigger Event Sources"]
        CDC["CDC / Outbox Capture Adapter"]
        NORMALIZER["Change Event Normalizer"]
        SCHEDULER["Rule Scheduler"]
        BROKER[["RabbitMQ"]]
    end

    subgraph RUNTIME["Rule Runtime"]
        CONSUMER["Execution Job Consumer"]
        ENGINE["Rule Execution Engine"]
        CONTEXT["Evaluation Context Provider"]
        LEDGER[("Execution Ledger")]
    end

    subgraph INTEGRATION["External Integration Boundary"]
        DATA[("AML-Owned Data Tables")]
        ACTIONOUT["Action Command Publisher"]
        ALERTCASE["Alert / Case Integration"]
    end

    UI --> API
    API --> MGMT
    MGMT --> VALIDATOR
    VALIDATOR --> CATALOG
    VALIDATOR --> LIBRARY
    MGMT --> STORE
    MGMT --> COMPILER
    COMPILER --> ARTIFACT

    DATA --> CDC
    CDC --> NORMALIZER
    NORMALIZER --> BROKER
    SCHEDULER --> BROKER

    BROKER --> CONSUMER
    CONSUMER --> ENGINE
    ENGINE --> ARTIFACT
    ENGINE --> CONTEXT
    CONTEXT --> DATA
    ENGINE --> LEDGER
    ENGINE --> ACTIONOUT
    ACTIONOUT --> ALERTCASE
```

#### Diagram Component ရှင်းလင်းချက်

| Component | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Rule Builder UI | Trigger၊ Condition၊ Action များကို အသုံးပြုသူက ဖန်တီး/ပြင်ဆင်သည့် UI ဖြစ်သည်။ |
| Rule Management API | UI မှလာသော Rule Configuration Request များကို လက်ခံပြီး Application Service သို့ ပို့ပေးသည်။ |
| Rule Management Service | Rule Create၊ Update၊ Version၊ Publish နှင့် Retire လုပ်ငန်းစဉ်များကို စီမံသည်။ |
| Rule Validator | Rule Structure၊ Field၊ Data Type၊ Trigger နှင့် Business Constraint များကို စစ်ဆေးသည်။ |
| Metadata Catalog | Rule တွင် အသုံးပြုခွင့်ရှိသော Table/View/Column၊ Data Type နှင့် Evaluation Level Metadata များကို ထိန်းသိမ်းသည်။ |
| Condition Library | ပြန်လည်အသုံးပြုနိုင်သော Condition Definition နှင့် Version များကို သိမ်းဆည်းသည်။ |
| Rule Configuration Store | Rule Configuration နှင့် Lifecycle ဆိုင်ရာ အချက်အလက်များကို Persist လုပ်သည်။ |
| Rule Compiler | Validate ပြီးသော Rule ကို Runtime တွင် လုံခြုံစွာ Execute လုပ်နိုင်သည့် Safe Intermediate Representation သို့ ပြောင်းလဲသည်။ |
| Compiled Rule Artifact Store | Compile ပြီးသော Immutable Rule Artifact များကို သိမ်းဆည်းပေးသည်။ |
| CDC / Outbox Capture Adapter | AML Database Change သို့မဟုတ် Transactional Outbox Event များကို ဖမ်းယူသည်။ |
| Change Event Normalizer | Database-specific Change Format များကို Standard Change Event Contract အဖြစ် ပြောင်းလဲသည်။ |
| Rule Scheduler | Scheduled Rule များအတွက် သတ်မှတ်ချိန်ရောက်သော Execution Job များ ထုတ်ပေးသည်။ |
| RabbitMQ | Change Event နှင့် Execution Job များကို Durable Messaging ဖြင့် သက်ဆိုင်ရာ Consumer များထံ ပို့ဆောင်သည်။ |
| Execution Job Consumer | RabbitMQ မှ Execution Job ကို လက်ခံရယူပြီး Execution Engine သို့ ပေးပို့သည်။ |
| Rule Execution Engine | Published Rule Artifact ကို အသုံးပြု၍ Trigger၊ Condition နှင့် Action ကို လုပ်ဆောင်သည်။ |
| Evaluation Context Provider | Rule Evaluation အတွက် လိုအပ်သော AML Data နှင့် Related Data များကို ရယူစုစည်းပေးသည်။ |
| Execution Ledger | Execution State၊ Result နှင့် Idempotency Record များကို သိမ်းဆည်းသည်။ |
| AML-Owned Data Tables | AML System က ပိုင်ဆိုင်ထိန်းချုပ်သည့် Core နှင့် Approved Managed Data များကို သိမ်းဆည်းထားသည်။ |
| Action Command Publisher | Rule Result အပေါ်မူတည်၍ Alert/Case စသည့် External Module များအတွက် Command များ ထုတ်ပေးသည်။ |
| Alert / Case Integration | Rule Engine မှရရှိသော Command Contract များကို လက်ခံပြီး သက်ဆိုင်ရာ Alert/Case Module နှင့် ချိတ်ဆက်ပေးသည်။ |

**Flow အဓိပ္ပာယ်:** Rule Authoring မှစ၍ Validation၊ Compilation နှင့် Artifact သိမ်းဆည်းခြင်းကို ဆောင်ရွက်သည်။ Database Change သို့မဟုတ် Schedule မှရရှိသော Job များကို RabbitMQ မှတစ်ဆင့် Runtime သို့ ပို့ပြီး Evaluation ပြုလုပ်ကာ Result နှင့် Action Command များ ထုတ်ပေးသည်။


### 3.1 Component Responsibilities

| Component | Responsibility |
|---|---|
| Rule Builder UI | Trigger, Condition, Action ကို ဖန်တီး/ပြင်ဆင်ရန် UI |
| Rule Management API | Rule Configuration နှင့် Lifecycle ဆိုင်ရာ API များ |
| Rule Management Service | Rule Create, Update, Version, Publish နှင့် Retire Logic |
| Rule Validator | Rule Configuration နှင့် Business Validation |
| Metadata Catalog | ခွင့်ပြုထားသော Table/View/Column နှင့် Evaluation Level Mapping |
| Condition Library | Reusable Condition Definition နှင့် Version များ |
| Rule Compiler | Validated Rule Definition ကို Safe Intermediate Representation အဖြစ် ပြောင်းလဲခြင်း |
| CDC / Outbox Capture Adapter | AML Database Table Change များကို ဖမ်းယူခြင်း |
| Change Event Normalizer | Database-specific Change များကို Standard Event အဖြစ် ပြောင်းလဲခြင်း |
| Rule Scheduler | Scheduled Rule များအတွက် Execution Job ထုတ်ပေးခြင်း |
| RabbitMQ | Rule Execution Job နှင့် Change Event များကို ပို့ဆောင်ခြင်း |
| Rule Execution Engine | Trigger, Condition နှင့် Action ကို Execute လုပ်ခြင်း |
| Evaluation Context Provider | Rule စစ်ဆေးရန် လိုအပ်သည့် AML Data ကို ရယူခြင်း |
| Execution Ledger | Execution State၊ Idempotency နှင့် Result ကို ထိန်းသိမ်းခြင်း |
| Action Command Publisher | Alert/Case Integration Command များ ထုတ်ပေးခြင်း |

---

## 4. Rule Authoring Design

Rule Builder UI သည် Rule တစ်ခုကို Tab သုံးခုဖြင့်သာ ဖန်တီးနိုင်ရမည်။

```mermaid
flowchart LR
    A["Create Rule"] --> B["Select Evaluation Level"]
    B --> C["Trigger Tab"]
    C --> D["Condition Tab"]
    D --> E["Action Tab"]
    E --> F["Validate Rule"]
    F --> G{"Valid?"}
    G -- No --> C
    G -- Yes --> H["Publish Rule"]
```

#### Diagram Component ရှင်းလင်းချက်

| Component / Step | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Create Rule | Rule အသစ်တစ်ခု စတင်ဖန်တီးသည့် အဆင့်ဖြစ်သည်။ |
| Select Evaluation Level | Rule သည် Account တစ်ခုချင်းအပေါ် စစ်မည်လား၊ Transaction တစ်ခုချင်းအပေါ် စစ်မည်လား ရွေးချယ်သည်။ |
| Trigger Tab | Rule ကို မည်သည့် Data Object နှင့် မည်သည့် Event/အချိန်တွင် စတင်စစ်ဆေးမည်ကို သတ်မှတ်သည်။ |
| Condition Tab | Rule ကိုက်ညီရန် လိုအပ်သော Business Condition များကို သတ်မှတ်သည်။ |
| Action Tab | Condition ကိုက်ညီပါက Score၊ Alert သို့မဟုတ် Case ဆိုင်ရာ Result များကို သတ်မှတ်သည်။ |
| Validate Rule | Rule Configuration၊ Metadata၊ Type နှင့် Business Validation များကို စစ်ဆေးသည်။ |
| Valid? | Validation အောင်မြင်/မအောင်မြင် ဆုံးဖြတ်သည့် Decision ဖြစ်သည်။ မအောင်မြင်ပါက ပြင်ဆင်ရန် သက်ဆိုင်ရာ Tab သို့ ပြန်သွားသည်။ |
| Publish Rule | Validation အောင်မြင်သော Rule Version ကို Published အဖြစ် ထုတ်ပြန်ပြီး Execution အတွက် အသုံးပြုခွင့်ပေးသည်။ |

**Flow အဓိပ္ပာယ်:** Rule တစ်ခုကို Evaluation Level ရွေးချယ်ခြင်းမှစ၍ Trigger၊ Condition၊ Action အစီအစဉ်အတိုင်း သတ်မှတ်ပြီး Validation အောင်မြင်မှသာ Publish လုပ်နိုင်သည်။


### 4.1 Trigger Tab

Trigger Tab တွင် အောက်ပါ Configuration များ ပါဝင်ရမည်။

| Field | Description |
|---|---|
| Evaluation Level | Account Level သို့မဟုတ် Transaction Level |
| Trigger Object | Metadata Catalog မှ ခွင့်ပြုထားသော Table/View |
| Execution Mode | Real-Time သို့မဟုတ် Scheduled |
| Trigger Operation | INSERT, UPDATE, DELETE စသည်တို့ထဲမှ ခွင့်ပြုထားသည့် Operation |
| Trigger Filter | Trigger Object ၏ Field များအပေါ် Filter သတ်မှတ်ခြင်း |
| Schedule Definition | Scheduled Mode အတွက်သာ လိုအပ်သည် |

ဥပမာ -

```text
Evaluation Level : Account Level
Trigger Object   : Accounts
Execution Mode   : Real-Time
Trigger Operation: UPDATE

Trigger Filter:
    Account.Status = "Active"
```

Trigger Filter သည် Trigger Event ကို Rule အတွက် သက်ဆိုင်/မသက်ဆိုင် စစ်ဆေးရန် အသုံးပြုသည်။ Trigger Filter သည် Condition Tab ရှိ Business Condition များနှင့် မတူညီပါ။

#### 4.1.1 Trigger Object Metadata

Trigger Object များကို AML Database အတွင်းရှိ Approved Table/View များမှ Metadata Catalog ဖြင့် စီမံရမည်။ ၎င်းတို့တွင် AML မူရင်း Table များနှင့် CSV Import/Mapping UI မှ ဖန်တီးထားသော Managed Table များ ပါဝင်နိုင်သည်။

Metadata Catalog တွင် အနည်းဆုံး အောက်ပါအချက်များ ပါဝင်ရမည်။

- Logical Object Name
- Physical Table/View Mapping
- Database Schema
- Evaluation Level Compatibility
- Primary Key Definition
- Supported Change Operations
- Allowed Columns
- Column Data Types
- Sensitive/Masked Field Indicator
- Real-Time Capture Enabled Flag

**Security Boundary**

- Mapping UI မှ ဖန်တီးသည့် Table များသည် AML Database အတွင်းရှိ Managed Schema/Namespace အောက်တွင်သာ ရှိရမည်။
- User သည် Database Connection အသစ် သို့မဟုတ် External Database Connection ကို တိုက်ရိုက် သတ်မှတ်ခွင့်မရှိပါ။
- User သည် Arbitrary SQL/DDL ကို တိုက်ရိုက် Execute လုပ်ခွင့်မရှိပါ။
- Table ဖန်တီးခြင်းကို Structured Schema Definition မှ Server-side Table Provisioner ကသာ ဆောင်ရွက်ရမည်။
- Metadata Catalog တွင် Registered/Approved ဖြစ်သော AML Database Table/View များကိုသာ Rule တွင် ရွေးချယ်နိုင်ရမည်။
- Runtime Data Access သည် Metadata Whitelist နှင့် Parameterized Query ကိုသာ အသုံးပြုရမည်။

**Data Object Provisioning Strategy (Hybrid Model)**

ACE AML Rule Engine တွင် အသုံးပြုမည့် Database Object များကို အမျိုးအစားသုံးမျိုးခွဲ၍ စီမံရမည်။ Table အားလုံးကို UI မှ Dynamic ဖန်တီးခြင်းမဟုတ်ဘဲ Core/System Table များကို ကြိုတင်တည်ဆောက်ထားပြီး လိုအပ်သည့် Imported Data Table များကိုသာ ထိန်းချုပ်ထားသောနည်းလမ်းဖြင့် Dynamic Provisioning ပြုလုပ်ရမည်။

| Object Category | Provisioning Strategy | Ownership / Control | Rule Builder Availability |
|---|---|---|---|
| AML Core Tables | Database Migration သို့မဟုတ် သတ်မှတ်ထားသော Deployment Process ဖြင့် ကြိုတင်တည်ဆောက်ရန် | သက်ဆိုင်ရာ AML Data Module က Schema နှင့် Business Data ကို ပိုင်ဆိုင်ထိန်းချုပ်ရန် | Metadata Catalog တွင် Register/Approve ပြီးမှ ရွေးချယ်နိုင်ရန် |
| Metadata Catalog/System Tables | Application Deployment/Migration အတွင်း ကြိုတင်တည်ဆောက်ရန်။ UI မှ ဖန်တီး/ဖျက်ခွင့်မပြုရန် | Rule Engine က Metadata နှင့် Approval State ကို ပိုင်ဆိုင်ထိန်းချုပ်ရန် | Rule Builder က Catalog API မှတစ်ဆင့်သာ ဖတ်ရှုအသုံးပြုရန် |
| Managed Data Tables | Data Import/Mapping UI မှ Structured Schema Definition ပေးပို့ပြီး Server-side Table Provisioner ဖြင့် Dynamic ဖန်တီးရန် | AML System ၏ သတ်မှတ်ထားသော Managed Schema အောက်တွင် Data Import Boundary က စီမံရန် | Provisioning၊ Metadata Registration နှင့် Approval ပြီးမှ ရွေးချယ်နိုင်ရန် |

**Managed Data Table Registration Lifecycle**

```mermaid
flowchart LR
    A[Mapping UI Schema Definition] --> B[Schema Validation]
    B --> C[Managed Table Provisioner]
    C --> D[(AML Managed Schema)]
    D --> E[Metadata Registration]
    E --> F[Metadata Validation and Approval]
    F --> G[Approved Metadata Catalog]
    G --> H[Rule Builder Availability]
```

#### Diagram Component ရှင်းလင်းချက်

| Component / Step | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Mapping UI Schema Definition | User က Managed Table အတွက် Table Name၊ Column၊ Data Type၊ Primary Key စသည့် Structured Schema ကို သတ်မှတ်ပေးသည်။ |
| Schema Validation | Schema Name၊ Column Name၊ Data Type၊ Length၊ Key နှင့် Policy ကန့်သတ်ချက်များကို စစ်ဆေးသည်။ |
| Managed Table Provisioner | Validation အောင်မြင်သော Schema အပေါ်မူတည်၍ Server-side မှသာ DDL ထုတ်လုပ်ပြီး Table ဖန်တီးသည်။ |
| AML Managed Schema | Dynamic ဖန်တီးခွင့်ပြုထားသော Managed Table များကို သီးခြား Namespace အတွင်း သိမ်းဆည်းသည့် Database Schema ဖြစ်သည်။ |
| Metadata Registration | Provision လုပ်ထားသော Table နှင့် Column များ၏ Metadata ကို Catalog ထဲသို့ Register လုပ်သည်။ |
| Metadata Validation and Approval | Primary Key၊ Evaluation Level၊ Relationship၊ Allowed Column နှင့် Runtime အသုံးပြုနိုင်မှုတို့ကို စစ်ဆေးအတည်ပြုသည်။ |
| Approved Metadata Catalog | Approval ပြီးသော Object Metadata များကို Rule Engine က အသုံးပြုနိုင်ရန် ထိန်းသိမ်းသည်။ |
| Rule Builder Availability | Approved Object များကိုသာ Trigger Object နှင့် Condition Field ရွေးချယ်မှုတွင် ပြသသည်။ |

**Flow အဓိပ္ပာယ်:** Mapping UI မှ Schema သတ်မှတ်ခြင်းသည် Table ကို တိုက်ရိုက်ဖန်တီးခွင့်မဟုတ်ပါ။ Server-side Provisioner က Validation ပြီးမှ Table ဖန်တီးပြီး Metadata Registration/Approval ပြီးမှ Rule Builder တွင် အသုံးပြုခွင့်ပေးသည်။


- Metadata Catalog ၏ System Tables များသည် Predefined Tables ဖြစ်ပြီး Mapping UI မှတစ်ဆင့် Dynamic ဖန်တီးခြင်းမပြုရပါ။
- AML Core Table အသစ် သို့မဟုတ် Schema ပြောင်းလဲမှုများကို သက်ဆိုင်ရာ Database Migration/Deployment Governance ဖြင့်သာ ဆောင်ရွက်ရမည်။
- Managed Data Table များကိုသာ Mapping UI မှ Dynamic ဖန်တီးခွင့်ပြုရမည်။
- Provisioning အောင်မြင်ခြင်းသည် Rule Builder တွင် ချက်ချင်းအသုံးပြုခွင့်ရခြင်း မဟုတ်ပါ။ Metadata Registration၊ Schema Validation နှင့် Approval ပြီးမှ Rule-Available ဖြစ်ရမည်။
- Provisioning သို့မဟုတ် Registration မအောင်မြင်ပါက Partial Table/Metadata များ မကျန်ရှိစေရန် Compensating Cleanup သို့မဟုတ် Retry-safe Recovery ကို ပံ့ပိုးရမည်။
- Approved Object ၏ Physical Table/Column Mapping၊ Schema Version နှင့် Metadata Version ကို Rule Artifact နှင့် Compatibility စစ်ဆေးနိုင်ရန် ထိန်းသိမ်းရမည်။
- အသုံးပြုနေသော Published Rule များကို ထိခိုက်စေနိုင်သည့် Table/Column Drop၊ Rename သို့မဟုတ် Data Type Change များကို Impact Analysis နှင့် Controlled Migration မရှိဘဲ ခွင့်မပြုရပါ။

#### 4.1.2 Trigger Filter

Trigger Filter ကို Typed Expression အဖြစ် သိမ်းဆည်းရမည်။

ဥပမာ -

```json
{
  "operator": "AND",
  "conditions": [
    {
      "field": "Account.Status",
      "operator": "EQUALS",
      "value": "Active",
      "valueType": "String"
    },
    {
      "field": "Account.IsClosed",
      "operator": "EQUALS",
      "value": false,
      "valueType": "Boolean"
    }
  ]
}
```

Filter Field နှင့် Operator များကို Metadata Catalog နှင့် Type System အပေါ် အခြေခံ၍ Validate လုပ်ရမည်။

#### 4.1.3 Execution Mode

**Real-Time**

- Table Change Event ရရှိလာသည့်အခါ သက်ဆိုင်ရာ Rule များကို စစ်ဆေးသည်။
- CDC သို့မဟုတ် Transactional Outbox မှ Event ရယူသည်။
- Scheduled Rule များကို Real-Time Event ဖြင့် မလုပ်ဆောင်ရပါ။

**Scheduled**

- Rule Scheduler က သတ်မှတ်ထားသော Schedule အတိုင်း Execution Job ထုတ်ပေးသည်။
- Schedule သည် Time Zone၊ Frequency၊ Start/End Time နှင့် Misfire Policy တို့ကို သတ်မှတ်နိုင်ရမည်။
- Scheduled Execution သည် Trigger Object နှင့် သက်ဆိုင်သော Data Set ကို Batch အလိုက် စစ်ဆေးနိုင်ရမည်။

### 4.2 Condition Tab

Condition Tab တွင် Condition ကို နည်းလမ်းနှစ်မျိုးဖြင့် သတ်မှတ်နိုင်ရမည်။

1. **New Condition** – Rule အတွက် Condition အသစ်တည်ဆောက်ခြင်း။
2. **Existing Condition** – Condition Library ထဲရှိ Condition ကို ရွေးချယ်အသုံးပြုခြင်း။

Condition များကို AND / OR Group များဖြင့် ဖွဲ့စည်းနိုင်ရမည်။ Nested Group ကို ပံ့ပိုးပါက Maximum Depth ကို Configuration ဖြင့် ကန့်သတ်ရမည်။

ဥပမာ -

```json
{
  "operator": "AND",
  "groups": [
    {
      "operator": "OR",
      "conditions": [
        {
          "field": "Transaction.Amount",
          "operator": "GREATER_THAN",
          "value": 100000,
          "valueType": "Decimal"
        },
        {
          "field": "Transaction.Currency",
          "operator": "EQUALS",
          "value": "USD",
          "valueType": "String"
        }
      ]
    },
    {
      "operator": "AND",
      "conditions": [
        {
          "field": "Account.Status",
          "operator": "EQUALS",
          "value": "Active",
          "valueType": "String"
        }
      ]
    }
  ]
}
```

#### 4.2.1 Condition Library Versioning

- Existing Condition ကို Rule တစ်ခုတွင် အသုံးပြုသည့်အခါ Condition ID နှင့် Condition Version ကို Reference လုပ်ရမည်။
- Published Condition Version ကို Immutable အဖြစ် ထိန်းသိမ်းရမည်။
- Condition ပြင်ဆင်ပါက Version အသစ်ဖန်တီးရမည်။
- Rule တစ်ခုသည် အသုံးပြုထားသည့် Condition Version ကို အတိအကျ သိမ်းဆည်းရမည်။
- Condition Version အသစ်ထွက်လာခြင်းကြောင့် Published Rule အဟောင်း၏ အပြုအမူ အလိုအလျောက် မပြောင်းလဲရပါ။

#### 4.2.2 Condition Validation

- Field သည် Metadata Catalog တွင် ခွင့်ပြုထားရမည်။
- Operator သည် Field Data Type နှင့် ကိုက်ညီရမည်။
- Value သည် Field Data Type နှင့် ကိုက်ညီရမည်။
- Null Comparison အတွက် သတ်မှတ်ထားသော Operator များကိုသာ အသုံးပြုရမည်။
- Date/Time Comparison တွင် Time Zone နှင့် Date Precision ကို တိကျစွာ သတ်မှတ်ရမည်။
- Division by Zero၊ Invalid Conversion နှင့် Unsupported Function များကို Compile Time တွင် ပယ်ချရမည်။
- Arbitrary SQL၊ Script နှင့် User Code များကို ခွင့်မပြုရပါ။

### 4.3 Action Tab

Action Tab တွင် Rule Condition ကိုက်ညီပါက ထုတ်ပေးမည့် Action များကို သတ်မှတ်ရမည်။

| Action Field | Options | Description |
|---|---|---|
| Score | Configured Numeric Range | Rule မှ ထုတ်ပေးမည့် Score |
| Alert Action | Open / Close | Alert ဖွင့်ရန် သို့မဟုတ် ပိတ်ရန် Command |
| Alert Message | Text / Template | Alert Open ဖြစ်ပါက Message |
| Case Action | Auto Open / Manual Open | Case ဖွင့်ရန် အလိုအလျောက် သို့မဟုတ် Manual Review အဖြစ် သတ်မှတ်ခြင်း |

#### 4.3.1 Score

- Score Range ကို Central Configuration ဖြင့် သတ်မှတ်ရမည်။
- Rule တစ်ခုချင်းစီ၏ Score ကို Publish မလုပ်မီ Validate လုပ်ရမည်။
- Rule Score များကို Additive ပုံစံဖြင့် စုစည်းမည်ဆိုပါက Aggregation Policy ကို သီးခြားသတ်မှတ်ရမည်။
- Maximum Score၊ Normalization နှင့် Capping Policy များကို Configuration ဖြင့် ထိန်းချုပ်ရမည်။
- Duplicate Event ကြောင့် Score ထပ်ပေါင်းခြင်းကို Execution Idempotency ဖြင့် ကာကွယ်ရမည်။

#### 4.3.2 Alert Action

**Open**

- Alert Action = Open ဖြစ်ပါက Alert Message မဖြစ်မနေ လိုအပ်သည်။
- Message ကို Plain Text သို့မဟုတ် Approved Template ဖြင့် သတ်မှတ်နိုင်သည်။
- Template Placeholder များကို Allowlist ဖြင့်သာ ခွင့်ပြုရမည်။
- Rule Engine သည် Alert Record ကို ကိုယ်တိုင် Create မလုပ်ဘဲ Alert Integration Contract သို့ Command ထုတ်ပေးရမည်။

**Close**

- Alert Action = Close ဖြစ်ပါက Alert Close Command ကို ထုတ်ပေးရမည်။
- Open အတွက် အသုံးပြုသည့် Message ကို မဖြစ်မနေ မလိုအပ်ပါ။
- Alert Close လုပ်နိုင်/မလုပ်နိုင်သည့် Business Validation ကို External Alert Module ၏ Contract နှင့် ကိုက်ညီစေရမည်။

#### 4.3.3 Case Action

**Auto Open**

- Rule Engine သည် Auto Open Case Command ကို ထုတ်ပေးရမည်။
- Case Record နှင့် Case Lifecycle ကို Rule Engine က မပိုင်ဆိုင်ပါ။
- Default Validation အနေဖြင့် Alert Action = Open ဖြစ်မှ Auto Open Case ကို ခွင့်ပြုရန် အကြံပြုသည်။ လုပ်ငန်းလိုအပ်ချက်အရ အခြား Policy ကို သတ်မှတ်နိုင်သည်။

**Manual Open**

- Rule Engine သည် Manual Review လိုအပ်ကြောင်း Flag သို့မဟုတ် Event ကို ထုတ်ပေးရမည်။
- Case ကို အမှန်တကယ် ဖွင့်/မဖွင့် ဆုံးဖြတ်ခြင်းသည် External Case Workflow ၏ တာဝန်ဖြစ်သည်။

---

## 5. Real-Time Table Change Capture Architecture

Real-Time Rule များအတွက် AML System ၏ Database Table များတွင် ဖြစ်ပေါ်သည့် Change များကို ဖမ်းယူနိုင်သည့် Mechanism လိုအပ်သည်။

Rule Engine သည် Database Table ကို အမြဲတမ်း Polling လုပ်နေသည့်ပုံစံထက် Database Change Capture သို့မဟုတ် Transactional Outbox ကို ဦးစားပေးအသုံးပြုသင့်သည်။

### 5.1 Recommended Change Capture Options

| Mechanism | အသုံးပြုရန် သင့်လျော်သည့်အခြေအနေ | အားသာချက် | ကန့်သတ်ချက် |
|---|---|---|---|
| Database CDC | Table-level INSERT/UPDATE/DELETE Change များကို ဖမ်းယူရန် | Transaction Log အခြေခံ၊ Change များကို အစဉ်လိုက် ဖတ်နိုင် | Database-specific Setup နှင့် Retention စီမံရန်လို |
| Transactional Outbox | Source Application ကို ပြင်ဆင်နိုင်ပြီး Business Event ထုတ်နိုင်သည့်အခါ | Business Meaning ပါဝင်ပြီး Transaction နှင့် Atomic ဖြစ်နိုင် | Source Application တွင် Outbox Write ထည့်သွင်းရန်လို |
| Change Tracking | Current Row ကို ပြန်ဖတ်ရုံဖြင့် လုံလောက်သည့်အခါ | Lightweight ဖြစ်နိုင် | Full Before/After Image မရနိုင်၊ Delete Handling သီးခြားလို |
| Polling | CDC/Outbox မရနိုင်သည့်အခါ Fallback | ရိုးရှင်းပြီး Database အများစုတွင် လုပ်နိုင် | Latency မြင့်နိုင်၊ Load ပိုများနိုင်၊ Miss/Duplicate Handling ခက်ခဲနိုင် |

**အကြံပြုချက်**

- Generic Table Change များကို ဖမ်းယူရန် Database CDC ကို ဦးစားပေးပါ။
- Source Application ကို ပြင်ဆင်နိုင်ပြီး Business Event ၏ အဓိပ္ပာယ်ကို တိကျစွာ ထိန်းချုပ်လိုပါက Transactional Outbox ကို ဦးစားပေးပါ။
- SQL Server အသုံးပြုပါက SQL Server CDC ကို အသုံးပြုနိုင်ပြီး Debezium SQL Server Connector ကဲ့သို့ CDC Adapter ဖြင့် ဖတ်ယူနိုင်သည်။ ထို့နောက် Normalized Event ကို RabbitMQ သို့ Publish လုပ်နိုင်သည်။
- SQL Server Change Tracking သည် Before/After Image မလိုအပ်ဘဲ Current Row ပြန်ဖတ်နိုင်သည့် Use Case များတွင်သာ သင့်လျော်သည်။
- Polling ကို Low-Latency Real-Time အတွက် ပထမဦးစားပေး Mechanism အဖြစ် မသုံးသင့်ပါ။

### 5.2 Real-Time Change Capture Flow

```mermaid
flowchart TB
    DB[("AML-Owned Database")]
    CAPTURE["CDC / Outbox Capture Adapter"]
    CHECKPOINT[("Capture Checkpoint")]
    NORMALIZER["Change Event Normalizer"]
    EXCHANGE[["RabbitMQ Exchange"]]
    QUEUE[["Rule Change Event Queue"]]
    MATCHER["Applicable Rule Resolver"]
    ENGINE["Rule Execution Engine"]
    LEDGER[("Execution Ledger")]
    ACTION["Action Command Publisher"]

    DB --> CAPTURE
    CAPTURE --> CHECKPOINT
    CAPTURE --> NORMALIZER
    NORMALIZER --> EXCHANGE
    EXCHANGE --> QUEUE
    QUEUE --> MATCHER
    MATCHER --> ENGINE
    ENGINE --> LEDGER
    ENGINE --> ACTION
```

#### Diagram Component ရှင်းလင်းချက်

| Component | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| AML-Owned Database | CDC ဖမ်းယူမည့် AML Database Table များနှင့် Source Data များကို ပိုင်ဆိုင်သည့် Database ဖြစ်သည်။ |
| CDC / Outbox Capture Adapter | Database Change Log သို့မဟုတ် Outbox မှ Change များကို ဖတ်ယူသည်။ |
| Capture Checkpoint | နောက်ဆုံးဖတ်ယူပြီးသော Log Position/Offset ကို သိမ်းဆည်းပြီး Restart ဖြစ်ပါက ဆက်လက်ဖတ်ယူနိုင်စေသည်။ |
| Change Event Normalizer | Database-specific Change များကို Standard Event Contract အဖြစ် ပြောင်းလဲသည်။ |
| RabbitMQ Exchange | Routing Rule အရ Message ကို သက်ဆိုင်ရာ Queue များသို့ ဖြန့်ဝေသည်။ |
| Rule Change Event Queue | Rule Engine က စားသုံးရန် Change Event များကို Durable အဖြစ် သိမ်းဆည်းထားသည်။ |
| Applicable Rule Resolver | Event ၏ Table၊ Operation နှင့် Metadata ကို အခြေခံ၍ သက်ဆိုင်ရာ Published Rule များကို ရှာဖွေသည်။ |
| Rule Execution Engine | ရွေးချယ်ထားသော Rule များကို Evaluate လုပ်သည်။ |
| Execution Ledger | Execution နှင့် Idempotency Result များကို မှတ်တမ်းတင်သည်။ |
| Action Command Publisher | Evaluation Result အရ Action Command များကို ထုတ်ပေးသည်။ |

**Flow အဓိပ္ပာယ်:** Database Change ကို Capture လုပ်ပြီး Checkpoint ထိန်းသိမ်းကာ Standard Event အဖြစ် Normalize လုပ်သည်။ RabbitMQ မှတစ်ဆင့် Rule Resolver နှင့် Execution Engine သို့ ရောက်ရှိပြီး Result ကို Ledger တွင် မှတ်တမ်းတင်ကာ လိုအပ်သော Action Command ထုတ်ပေးသည်။


### 5.3 Change Capture Responsibilities

Capture Adapter သည် အောက်ပါအချက်များကို တာဝန်ယူရမည်။

1. Metadata Catalog တွင် Real-Time Enabled လုပ်ထားသော Table များကိုသာ Monitor လုပ်ရန်။
2. Database Change Log သို့မဟုတ် Outbox မှ Change များကို ဖတ်ရန်။
3. Last Processed Position/Offset ကို Persistent Checkpoint အဖြစ် သိမ်းရန်။
4. Database-specific Change Format ကို Standard Event အဖြစ် ပြောင်းရန်။
5. RabbitMQ သို့ Publish လုပ်ပြီး Publisher Confirm ရရှိမှသာ Checkpoint Advance လုပ်ရန်။
6. Temporary Failure ဖြစ်ပါက Retry ပြုလုပ်ရန်။
7. Poison Message များကို Dead-Letter Queue သို့ ပို့ရန်။
8. Schema Change ဖြစ်ပါက Compatibility Validation ပြုလုပ်ရန်။

Checkpoint ကို Publish မလုပ်မီ Advance လုပ်ပါက Event ပျောက်ဆုံးနိုင်သည်။ ထို့ကြောင့် Publish Confirmation နှင့် Checkpoint Update အစီအစဉ်ကို သေချာစီမံရမည်။ Crash Window ကြောင့် Duplicate Publish ဖြစ်နိုင်သဖြင့် Consumer Idempotency ကို မဖြစ်မနေ ထည့်သွင်းရမည်။

### 5.4 Standard Change Event Contract

```json
{
  "eventId": "01JEXAMPLE8Y6T2K3M4N5P6Q7R8S",
  "eventType": "DataObjectChanged",
  "schemaVersion": 1,
  "source": "AML_DATABASE",
  "sourceSchema": "dbo",
  "sourceTable": "Accounts",
  "operation": "UPDATE",
  "primaryKey": {
    "AccountId": "ACC-10001"
  },
  "changedColumns": [
    "Status",
    "RiskLevel"
  ],
  "before": {
    "Status": "Pending",
    "RiskLevel": "Low"
  },
  "after": {
    "Status": "Active",
    "RiskLevel": "High"
  },
  "commitTimestampUtc": "2026-12-07T10:15:30Z",
  "correlationId": "corr-12345"
}
```

Event Contract ဆိုင်ရာ စည်းမျဉ်းများ -

- `eventId` သည် Unique ဖြစ်ရမည်။
- `operation` သည် INSERT, UPDATE, DELETE တို့အနက် တစ်ခုဖြစ်ရမည်။
- `primaryKey` သည် Row ကို သီးခြားသတ်မှတ်နိုင်ရမည်။
- `changedColumns` တွင် ပြောင်းလဲသည့် Column များသာ ပါဝင်ရမည်။
- `before` နှင့် `after` Image များသည် Capture Mechanism က ပံ့ပိုးသည့်အခါသာ ပါဝင်ရမည်။
- `commitTimestampUtc` သည် Source Commit Time ကို ကိုယ်စားပြုရမည်။
- မလိုအပ်သော PII/Sensitive Data များကို Event ထဲသို့ မထည့်ရပါ။
- Event Contract ပြောင်းလဲပါက `schemaVersion` ကို တိုးမြှင့်ရမည်။

### 5.5 Rule Matching

Change Event ရရှိလာသည့်အခါ Rule Engine သည် အောက်ပါအချက်များနှင့် ကိုက်ညီသည့် Published Rule များကိုသာ ရွေးချယ်ရမည်။

- Rule သည် Active/Published ဖြစ်ရမည်။
- Rule Execution Mode သည် Real-Time ဖြစ်ရမည်။
- Rule Trigger Object သည် Event ၏ Source Table Mapping နှင့် ကိုက်ညီရမည်။
- Evaluation Level သည် Trigger Object Metadata နှင့် ကိုက်ညီရမည်။
- Event Operation သည် Rule ၏ Supported Trigger Operation နှင့် ကိုက်ညီရမည်။
- Trigger Filter သည် ကိုက်ညီရမည်။

Rule တစ်ခုသည် Scheduled Mode ဖြစ်ပါက Table Change Event ကြောင့် Execute မဖြစ်ရပါ။

### 5.6 Consistency Considerations

CDC သည် Source Database Transaction ပြီးဆုံးပြီးနောက် Change ကို Asynchronous ဖတ်ယူခြင်းဖြစ်သောကြောင့် Eventual Consistency ဖြစ်သည်။ CDC ကို အသုံးပြုခြင်းသည် Source Transaction အတွင်း Rule ဆုံးဖြတ်ချက် ပြီးဆုံးကြောင်း မဆိုလိုပါ။

တူညီသော Database Transaction အတွင်း ချက်ချင်းဆုံးဖြတ်ချက် လိုအပ်ပါက Synchronous Application Integration သို့မဟုတ် သတ်မှတ်ထားသော Synchronous Validation API ကို စဉ်းစားရမည်။ Transactional Outbox သည် Event ကို Source Transaction နှင့် Atomic ဖြစ်စေနိုင်သော်လည်း Outbox Event ကို Broker သို့ ပို့ခြင်းသည် ပုံမှန်အားဖြင့် Asynchronous ဖြစ်နေဆဲဖြစ်သည်။

---

## 6. Scheduled Rule Execution

Scheduled Rule များအတွက် Rule Engine အတွင်း Scheduler Component တစ်ခု ထားရှိရမည်။

Scheduler ၏ တာဝန်မှာ -

- Active ဖြစ်ပြီး Scheduled Mode သတ်မှတ်ထားသော Rule များကို ရှာဖွေရန်။
- Schedule Definition အရ Due ဖြစ်သော Rule များကို သတ်မှတ်ရန်။
- Rule ID နှင့် Published Rule Version ကို သတ်မှတ်ထားသည့် Execution Job ထုတ်ပေးရန်။
- Job များကို Bounded Batch ဖြင့် Publish လုပ်ရန်။
- Multiple Scheduler Instance များကြား Duplicate Scheduling မဖြစ်စေရန် Distributed Lock သို့မဟုတ် Database Lease အသုံးပြုရန်။
- Missed Schedule ဖြစ်ပါက Skip, Run Once သို့မဟုတ် Catch-up စသည့် Misfire Policy ကို အသုံးပြုရန်။
- Schedule Time Zone နှင့် Daylight Saving Time ကို တိကျစွာ ကိုင်တွယ်ရန်။

```mermaid
flowchart LR
    S["Rule Scheduler"] --> D["Find Due Scheduled Rules"]
    D --> L["Acquire Schedule Lease"]
    L --> J["Create Execution Job"]
    J --> Q[["RabbitMQ"]]
    Q --> W["Rule Execution Worker"]
    W --> E["Rule Execution Engine"]
```

#### Diagram Component ရှင်းလင်းချက်

| Component / Step | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Rule Scheduler | Scheduled Rule များကို သတ်မှတ်ထားသော အချိန်အတိုင်း စီမံပေးသည်။ |
| Find Due Scheduled Rules | လက်ရှိအချိန်တွင် Execute လုပ်ရန် Due ဖြစ်နေသော Scheduled Rule များကို ရှာဖွေသည်။ |
| Acquire Schedule Lease | Scheduler Instance အများအပြားရှိသည့်အခါ တူညီသော Schedule ကို ထပ်မံလုပ်ဆောင်ခြင်း မဖြစ်စေရန် Lease ရယူသည်။ |
| Create Execution Job | Rule ID၊ Published Version နှင့် Schedule Run Context ပါဝင်သော Execution Job ဖန်တီးသည်။ |
| RabbitMQ | Execution Job ကို Durable Queue အဖြစ် ထိန်းသိမ်းပြီး Worker ထံ ပို့ဆောင်သည်။ |
| Rule Execution Worker | Queue မှ Job ကို လက်ခံပြီး Execution Engine သို့ ပေးပို့သည်။ |
| Rule Execution Engine | Schedule က သတ်မှတ်ပေးသော Rule Version ကို အမှန်တကယ် Evaluate လုပ်သည်။ |

**Flow အဓိပ္ပာယ်:** Scheduler သည် Rule ကို ကိုယ်တိုင် Evaluate မလုပ်ပါ။ Due Rule ကို ရှာဖွေ၊ Lease ရယူ၊ Job ထုတ်ပေးပြီး RabbitMQ မှတစ်ဆင့် Worker/Execution Engine သို့ ပို့ဆောင်ခြင်းသာ တာဝန်ယူသည်။


Scheduler သည် Rule Evaluation ကို ကိုယ်တိုင် မလုပ်ဆောင်ရပါ။ Scheduler သည် Job ထုတ်ပေးပြီး Rule Execution Engine ကသာ Rule ကို Evaluate လုပ်ရမည်။

---

## 7. Rule Execution Architecture

Real-Time Event၊ Scheduled Job နှင့် API Invocation တို့သည် Execution Engine တစ်ခုတည်းကို အသုံးပြုရမည်။

```mermaid
flowchart TB
    RT["Real-Time Change Event"]
    SCH["Scheduled Execution Job"]
    API["Manual/API Invocation"]
    Q[["RabbitMQ / Execution Queue"]]
    W["Execution Worker"]
    RESOLVE["Resolve Published Rule Version"]
    IDEM["Idempotency Check"]
    CTX["Build Evaluation Context"]
    TRIGGER["Evaluate Trigger Filter"]
    CONDITION["Evaluate Condition"]
    ACTION["Build Action Result"]
    LEDGER[("Execution Ledger")]
    OUT["Action Command Outbox"]
    DONE["Complete / Acknowledge"]

    RT --> Q
    SCH --> Q
    API --> Q
    Q --> W
    W --> RESOLVE
    RESOLVE --> IDEM
    IDEM --> CTX
    CTX --> TRIGGER
    TRIGGER --> CONDITION
    CONDITION --> ACTION
    ACTION --> LEDGER
    ACTION --> OUT
    OUT --> DONE
```

#### Diagram Component ရှင်းလင်းချက်

| Component / Step | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Real-Time Change Event | CDC/Outbox မှရရှိလာသော Database Change အခြေပြု Execution Request ဖြစ်သည်။ |
| Scheduled Execution Job | Scheduler က သတ်မှတ်ချိန်ရောက်၍ ထုတ်ပေးသော Execution Request ဖြစ်သည်။ |
| Manual/API Invocation | User သို့မဟုတ် External System က API မှတစ်ဆင့် တောင်းဆိုသော Execution Request ဖြစ်သည်။ |
| RabbitMQ / Execution Queue | Execution Request အမျိုးအစားအားလုံးကို Worker များထံ ပို့ဆောင်ရန် Queue ဖြစ်သည်။ |
| Execution Worker | Queue မှ Job ကို လက်ခံပြီး Execution Process ကို စတင်စီမံသည်။ |
| Resolve Published Rule Version | Rule ID အတွက် Execute လုပ်ရမည့် Published Immutable Version ကို ရွေးချယ်သည်။ |
| Idempotency Check | တူညီသော Event/Request/Target အတွက် ယခင်က Execute လုပ်ပြီးသားရှိမရှိ စစ်ဆေးသည်။ |
| Build Evaluation Context | Rule စစ်ဆေးရန် လိုအပ်သော Trigger Data နှင့် Related Data များကို စုစည်းသည်။ |
| Evaluate Trigger Filter | Trigger Filter ကို စစ်ဆေးပြီး မကိုက်ညီပါက Condition Evaluation ကို ဆက်မလုပ်တော့ပါ။ |
| Evaluate Condition | Trigger Filter ကိုက်ညီပါက Business Condition များကို Evaluate လုပ်သည်။ |
| Build Action Result | Condition ကိုက်ညီသည့်အခါ Score/Alert/Case ဆိုင်ရာ Action Result ကို တည်ဆောက်သည်။ |
| Execution Ledger | Execution Status၊ Result နှင့် Idempotency Key များကို သိမ်းဆည်းသည်။ |
| Action Command Outbox | Action Command များကို Execution Result နှင့်အတူ ယုံကြည်စိတ်ချရစွာ Persist လုပ်ရန် Outbox ဖြစ်သည်။ |
| Complete / Acknowledge | Result နှင့် Command များကို လုံခြုံစွာ Persist/Publish လုပ်ပြီးနောက် Job ကို ပြီးဆုံးကြောင်း Acknowledge လုပ်သည်။ |

**Flow အဓိပ္ပာယ်:** Real-Time၊ Scheduled နှင့် API Invocation တို့သည် Queue/Worker တစ်ခုတည်းကို အသုံးပြုသည်။ Published Version နှင့် Idempotency ကို စစ်ဆေးပြီး Trigger၊ Condition၊ Action အစီအစဉ်အတိုင်း Execute လုပ်သည်။


### 7.1 Execution Steps

1. Execution Job ကို လက်ခံရယူရန်။
2. Rule ID နှင့် Rule Version ကို Resolve လုပ်ရန်။
3. Rule Version သည် Published ဖြစ်ပြီး Execute လုပ်ခွင့်ရှိကြောင်း စစ်ရန်။
4. Idempotency Key ကို စစ်ဆေးရန်။
5. Evaluation Context ကို တည်ဆောက်ရန်။
6. Trigger Filter ကို Evaluate လုပ်ရန်။
7. Trigger Filter မကိုက်ညီပါက `NotMatched` အဖြစ် မှတ်တမ်းတင်ပြီး အဆုံးသတ်ရန်။
8. Condition Expression ကို Evaluate လုပ်ရန်။
9. Condition မကိုက်ညီပါက `ConditionNotMatched` အဖြစ် မှတ်တမ်းတင်ရန်။
10. Condition ကိုက်ညီပါက Action Result ကို တည်ဆောက်ရန်။
11. Execution Result နှင့် Action Command ကို Transactional Outbox/သင့်လျော်သော Atomic Persistence နည်းလမ်းဖြင့် သိမ်းရန်။
12. Action Command ကို Broker သို့ Publish လုပ်ရန်။
13. Publish Confirmation ရရှိပြီးနောက် Job ကို Acknowledge လုပ်ရန်။

### 7.2 Idempotency

အကြံပြုထားသော Idempotency Key -

```text
{EventId}:{RuleId}:{RuleVersion}:{EvaluationTargetKey}
```

Scheduled Execution အတွက် -

```text
{ScheduleRunId}:{RuleId}:{RuleVersion}:{EvaluationTargetKey}
```

API Invocation အတွက် Client က ပေးပို့သော Idempotency Key ကို အသုံးပြုနိုင်သည်။

Execution Ledger တွင် Idempotency Key အပေါ် Unique Constraint ထားရမည်။ Duplicate Job ရောက်လာပါက ယခင် Result ကို ပြန်ပေးခြင်း သို့မဟုတ် AlreadyProcessed အဖြစ် Acknowledge လုပ်ခြင်း ပြုလုပ်ရမည်။

### 7.3 Execution States

| State | Meaning |
|---|---|
| Received | Job ကို လက်ခံရရှိပြီး |
| Processing | Evaluation လုပ်ဆောင်နေ |
| NotMatched | Trigger Filter မကိုက်ညီ |
| ConditionNotMatched | Condition မကိုက်ညီ |
| Matched | Condition ကိုက်ညီ |
| ActionPending | Action Command ပို့ရန် ကျန်ရှိ |
| Completed | Execution ပြီးဆုံး |
| Failed | Retry လုပ်နိုင်သည့် သို့မဟုတ် မလုပ်နိုင်သည့် Error ဖြစ်ပေါ် |
| DeadLettered | Retry Policy ကုန်ဆုံးပြီး DLQ သို့ ရောက်ရှိ |

Execution Ledger သည် Rule Configuration Aggregate ထဲတွင် မပါဝင်ရပါ။ Execution Data သည် သီးခြား Persistence Boundary ဖြစ်ရမည်။

---

## 8. Rule Compiler and Safe Execution

Rule Configuration ကို Runtime တွင် အန္တရာယ်ကင်းစွာ Execute လုပ်နိုင်ရန် Compiler/Preparation Process တစ်ခု ထားရှိရမည်။

### 8.1 Compilation Flow

```mermaid
flowchart LR
    A["Rule Definition"] --> B["Schema Validation"]
    B --> C["Type Validation"]
    C --> D["Build Expression AST"]
    D --> E["Compile to Safe IR"]
    E --> F["Store Immutable Artifact"]
    F --> G["Runtime Engine"]
```

#### Diagram Component ရှင်းလင်းချက်

| Component / Step | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Rule Definition | UI/API မှ ရရှိသော Rule Configuration ဖြစ်သည်။ |
| Schema Validation | Rule Definition ၏ Structure၊ Required Field နှင့် Schema Version ကို စစ်ဆေးသည်။ |
| Type Validation | Field Data Type၊ Operator နှင့် Value Type တို့ ကိုက်ညီမှုရှိမရှိ စစ်ဆေးသည်။ |
| Build Expression AST | Condition များကို Abstract Syntax Tree (AST) အဖြစ် ဖွဲ့စည်းသည်။ |
| Compile to Safe IR | AST ကို Allowlisted Operation များသာ ပါဝင်သော Safe Intermediate Representation အဖြစ် ပြောင်းလဲသည်။ |
| Store Immutable Artifact | Compile ပြီးသော Artifact ကို Version နှင့် Hash ပါဝင်သည့် Immutable Record အဖြစ် သိမ်းဆည်းသည်။ |
| Runtime Engine | သိမ်းဆည်းထားသော Safe Artifact ကို အသုံးပြုပြီး Rule ကို Execute လုပ်သည်။ |

**Flow အဓိပ္ပာယ်:** Rule Configuration ကို Schema/Type စစ်ဆေးပြီး AST တည်ဆောက်သည်။ ထို့နောက် Arbitrary Code မဟုတ်သော Safe IR အဖြစ် Compile လုပ်ကာ Immutable Artifact အဖြစ် သိမ်းဆည်းပြီး Runtime Engine က အသုံးပြုသည်။


Compiler သည် User ရေးသားထားသော Arbitrary C#၊ Script သို့မဟုတ် SQL ကို Execute လုပ်ရန် မရည်ရွယ်ပါ။

အကြံပြုထားသော Process -

1. Rule Configuration ကို Deserialize လုပ်ရန်။
2. Schema နှင့် Required Field များကို Validate လုပ်ရန်။
3. Metadata Catalog နှင့် Data Type များကို စစ်ဆေးရန်။
4. Condition များကို Abstract Syntax Tree (AST) အဖြစ် ပြောင်းရန်။
5. AST ကို Safe Intermediate Representation (IR) အဖြစ် Compile လုပ်ရန်။
6. Compiled Artifact ကို Rule ID နှင့် Rule Version ဖြင့် သိမ်းရန်။
7. Runtime တွင် Artifact Hash/Version ကို Verify လုပ်ပြီး Execute လုပ်ရန်။

### 8.2 Compiler Isolation

Compiler ကို သီးခြား Worker Process သို့မဟုတ် Container အဖြစ် ခွဲထုတ်ရန် လိုအပ်ပါက အောက်ပါ Isolation များ ထည့်သွင်းရမည်။

- CPU နှင့် Memory Limit သတ်မှတ်ရန်။
- Compilation Timeout သတ်မှတ်ရန်။
- Network Access ပိတ်ထားရန်။
- Database Credential မပေးရန်။
- Restricted Filesystem နှင့် Low-Privilege Identity အသုံးပြုရန်။
- Input Size နှင့် AST Depth ကန့်သတ်ရန်။
- Bounded Work Queue အသုံးပြုရန်။
- Compiler Failure ကြောင့် Rule Management API တစ်ခုလုံး မရပ်တန့်စေရန်။
- Compiled Artifact ကို Hash ဖြင့် Verify လုပ်ရန်။
- Runtime သည် Compiler Process ကို တိုက်ရိုက်မမှီခိုဘဲ Published Artifact ကို အသုံးပြုနိုင်ရန်။

Roslyn ဖြင့် User Code ကို Dynamic Compile/Execute လုပ်ခြင်းထက် Typed DSL/AST ကို Safe IR အဖြစ် ပြောင်းလဲသည့် Design ကို ဦးစားပေးသင့်သည်။

### 8.3 Runtime Data Access Safety

- Physical Table/Column Mapping ကို Metadata Catalog မှသာ ရယူရမည်။
- SQL Identifier များကို Allowlist ဖြင့် Validate လုပ်ရမည်။
- User Value များကို Parameterized Query ဖြင့်သာ ထည့်သွင်းရမည်။
- User Input ကို SQL String ထဲသို့ Concatenate မလုပ်ရပါ။
- Database Query Timeout နှင့် Result Limit သတ်မှတ်ရမည်။
- Runtime Database Account ကို Read-Only နှင့် Least Privilege ဖြင့် သတ်မှတ်ရမည်။
- Evaluation အတွက် မလိုအပ်သော Sensitive Column များကို မဖတ်ရပါ။

---

## 9. Rule Lifecycle and Versioning

### 9.1 Rule Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validated: Validation Passed
    Validated --> Published: Publish
    Published --> Paused: Pause
    Paused --> Published: Resume
    Published --> Retired: Retire
    Paused --> Retired: Retire
    Draft --> Retired: Discard
    Validated --> Draft: Edit
```

#### Diagram State နှင့် Transition ရှင်းလင်းချက်

| State / Transition | ဘာကို ဆိုလိုသလဲ |
|---|---|
| Initial | Rule အသစ်တစ်ခု၏ Lifecycle စတင်သည့် အခြေအနေဖြစ်သည်။ |
| Draft | Rule ကို ဖန်တီး/ပြင်ဆင်နေဆဲဖြစ်ပြီး Publish မလုပ်ရသေးပါ။ |
| Draft → Validated | Validation အောင်မြင်ပြီး Publish ပြုလုပ်ရန် အဆင်သင့်ဖြစ်သည်။ |
| Validated | Configuration နှင့် သက်ဆိုင်ရာ Validation များ အောင်မြင်ထားသော အခြေအနေဖြစ်သည်။ |
| Validated → Published | ခွင့်ပြုထားသော Publish လုပ်ငန်းစဉ်မှတစ်ဆင့် Rule Version ကို အသုံးပြုခွင့်ပေးသည်။ |
| Published | Runtime Execution အတွက် အသုံးပြုနိုင်သော Active Rule Version ဖြစ်သည်။ |
| Published → Paused | ယာယီ Execute မလုပ်စေရန် Rule ကို ရပ်နားထားသည်။ |
| Paused | Rule Configuration ကို ထိန်းသိမ်းထားသော်လည်း ပုံမှန် Execution မလုပ်သည့် အခြေအနေဖြစ်သည်။ |
| Paused → Published | Rule ကို ပြန်လည်အသက်သွင်းပြီး Execution ပြန်ခွင့်ပြုသည်။ |
| Published/Paused → Retired | Rule ကို အသုံးပြုမှုမှ အနားပေးပြီး နောက်ထပ် Execution မလုပ်စေရန် သတ်မှတ်သည်။ |
| Draft → Retired (Discard) | မပြီးဆုံးသေးသော Draft ကို စွန့်လွှတ်/ဖယ်ရှားသည့် Lifecycle Transition ဖြစ်သည်။ |
| Validated → Draft (Edit) | Validation ပြီးသား Rule ကို ပြန်လည်ပြင်ဆင်ရန် Draft သို့ ပြန်ပို့သည်။ |
| Retired | Rule ကို အသုံးပြုမှုမှ အနားပေးထားသော နောက်ဆုံး Lifecycle State ဖြစ်သည်။ |

**Flow အဓိပ္ပာယ်:** Rule သည် Draft မှ Validation အောင်မြင်ပြီး Published ဖြစ်လာသည်။ Published Rule ကို Pause/Resume လုပ်နိုင်ပြီး မလိုအပ်တော့ပါက Retire လုပ်နိုင်သည်။ Edit ပြုလုပ်ရန် လိုအပ်ပါက Validated မှ Draft သို့ ပြန်သွားသည်။


| Status | Description |
|---|---|
| Draft | ပြင်ဆင်နေဆဲ Rule |
| Validated | Validation အောင်မြင်ပြီး Publish လုပ်ရန် အသင့်ဖြစ်နေ |
| Published | Runtime တွင် Execute လုပ်ခွင့်ရှိသော Version |
| Paused | ယာယီ Execute မလုပ်စေလိုသော Rule |
| Retired | အသုံးပြုမှု ရပ်ဆိုင်းထားသော Rule |

Published Version ကို တိုက်ရိုက် Update မလုပ်ရပါ။ ပြင်ဆင်လိုပါက Version အသစ်ဖန်တီးပြီး Validate/Publish ပြုလုပ်ရမည်။

### 9.2 Version Snapshot

Published Rule Version တစ်ခုတွင် အောက်ပါတို့ကို Immutable Snapshot အဖြစ် သိမ်းဆည်းရမည်။

- Evaluation Level
- Trigger Object Reference
- Trigger Configuration
- Execution Mode
- Trigger Filter
- Schedule Definition (ရှိပါက)
- Condition Definition/Condition Version References
- Action Configuration
- Compiler/IR Version
- Metadata Compatibility Version
- Created By / Published By
- Created At / Published At
- Artifact Hash

Execution စတင်ချိန်တွင် အသုံးပြုမည့် Rule Version ကို တိတိကျကျ Resolve လုပ်ရမည်။ Execution အလယ်တွင် Active Version ပြောင်းလဲသွားသော်လည်း လက်ရှိ Execution သည် မူလ Resolve လုပ်ထားသည့် Version ကိုသာ အသုံးပြုရမည်။

---

## 10. Domain and Data Ownership

Rule Engine တွင် Data Ownership ကို အောက်ပါအတိုင်း ခွဲခြားသတ်မှတ်ရမည်။

| Logical Boundary | Owns | Does Not Own |
|---|---|---|
| Rule Configuration | Rule Definition, Trigger, Action, Lifecycle, Version | Execution History |
| Condition Library | Reusable Condition Definition နှင့် Version | Rule Lifecycle |
| Metadata Catalog | Allowed Object/Column Metadata နှင့် Level Mapping | AML Business Data |
| Execution Context | Execution Ledger, Idempotency, Result | Rule Authoring Definition |
| Change Capture | Capture Checkpoint နှင့် Event Offset | Source Business Record |
| Action Integration | Outgoing Command နှင့် Delivery State | Alert/Case Record နှင့် Lifecycle |

### 10.1 Aggregate Boundaries

**Rule Aggregate**

- Rule ID
- Rule Name
- Evaluation Level
- Trigger Configuration
- Condition Reference
- Action Configuration
- Lifecycle State
- Version Snapshot

Rule Aggregate သည် Rule Configuration နှင့် Lifecycle ကိုသာ ထိန်းချုပ်ရမည်။ Execution History အားလုံးကို Aggregate ထဲတွင် ထည့်မထားရပါ။

**Condition Definition Aggregate**

- Condition ID
- Condition Name
- Condition Version
- Typed Expression
- Validation Metadata
- Lifecycle/Publication State

Reusable Condition များကို Version ဖြင့် ထိန်းသိမ်းရမည်။

**Execution Record**

Execution Record သည် သီးခြား Persistence Model ဖြစ်ရမည်။ Rule Aggregate တစ်ခုတည်းအတွင်း Execution အားလုံးကို ထည့်သွင်းခြင်းသည် Aggregate ကြီးမားလာခြင်း၊ Lock Contention နှင့် Throughput ပြဿနာများ ဖြစ်စေနိုင်သည်။

**Metadata Catalog**

Metadata Catalog သည် Approved Database Object များ၏ Metadata ကို ပိုင်ဆိုင်သည်။ AML Business Table များ၏ Data ကို မပိုင်ဆိုင်ပါ။

---

## 11. Persistence Design

အောက်ပါ Table များသည် Logical Schema အကြံပြုချက်ဖြစ်သည်။ Physical Schema နှင့် Naming Convention ကို အသုံးပြုမည့် Database Standard အတိုင်း သတ်မှတ်နိုင်သည်။

| Table | Purpose |
|---|---|
| Rules | Rule Identity နှင့် Current Lifecycle |
| RuleVersions | Immutable Rule Configuration Snapshot |
| RuleTriggerDefinitions | Trigger Configuration |
| RuleConditionReferences | Rule နှင့် Condition Version Mapping |
| RuleActionDefinitions | Action Configuration |
| ConditionDefinitions | Condition Identity |
| ConditionVersions | Immutable Condition Version |
| DataMappings | CSV-to-Table Mapping Definition နှင့် Version |
| DataMappingColumns | Source/Target Column Mapping |
| DataRelationships | Mapped Table Relationship Metadata |
| DataImportJobs | CSV Import Job State နှင့် Summary |
| DataImportErrors | Rejected Row/Column Error Details |
| ManagedDataObjects | Mapping UI မှ ဖန်တီးထားသော Table Registry |
| MetadataObjects | Approved Trigger Object Metadata နှင့် Physical Object Mapping |
| MetadataColumns | Allowed Column Metadata၊ Data Type နှင့် Sensitive Field Flag |
| MetadataRelationships | Approved Object များအကြား Relationship/Join Metadata |
| MetadataObjectOperations | Object တစ်ခုချင်းစီအတွက် Supported Change Operations |
| RuleApiRegistry | External Rule API ID နှင့် Rule Mapping |
| RuleApiAuthorizations | External System အလိုက် Rule API Access |
| CompiledRuleArtifacts | Compiled IR နှင့် Artifact Hash |
| RuleSchedules | Scheduled Rule Definition နှင့် Next Run |
| ScheduleRuns | Scheduler Run/Lease Record |
| ChangeCaptureCheckpoints | CDC/Outbox Position |
| RuleExecutionLedger | Execution State နှင့် Result |
| RuleExecutionIdempotency | Idempotency Key နှင့် Unique Mapping |
| IntegrationOutbox | Action Command/Event များ |
| RuleAuditLogs | Rule Configuration နှင့် Lifecycle Audit |

### 11.1 Persistence Rules

- Published Rule Version များကို Update/Delete မလုပ်ရပါ။
- Rule ပြင်ဆင်မှုတိုင်းသည် Version အသစ်ဖြစ်ရမည်။
- Condition Version များကိုလည်း Immutable ထားရမည်။
- Execution Ledger ကို Rule Configuration Table များနှင့် Logical Boundary ခွဲထားရမည်။
- Idempotency Key အပေါ် Unique Constraint ထားရမည်။
- CDC Checkpoint ကို Durable Storage တွင် သိမ်းရမည်။
- Outbox Record နှင့် သက်ဆိုင်ရာ Execution Result ကို တတ်နိုင်သမျှ တူညီသော Local Transaction အတွင်း Commit လုပ်ရမည်။
- Audit Log ကို Append-Only ပုံစံဖြင့် ထိန်းသိမ်းရန် အကြံပြုသည်။

---

## 12. External Data Import, Mapping and Rule API Integration

ဤအပိုင်းသည် External System မှ CSV Data များကို AML Database ထဲသို့ Import လုပ်ခြင်း၊ Mapping UI မှ Table/Column/Relationship သတ်မှတ်ခြင်းနှင့် External System မှ Rule API ID ဖြင့် Rule ကို Invoke လုပ်ပြီး Match Result ရယူခြင်းတို့ကို သတ်မှတ်သည်။

### 12.1 End-to-End Data Preparation Flow

```mermaid
flowchart TB
    EXT[External System] --> CSV[CSV File]
    CSV --> UI[Data Import and Mapping UI]
    UI --> VALIDATE[CSV and Mapping Validation]
    VALIDATE --> STAGE[(Import Staging Tables)]
    UI --> MAP[Mapping and Relationship Catalog]
    MAP --> PROVISION[Managed Table Provisioner]
    PROVISION --> TARGET[(AML Database Mapped Tables)]
    STAGE --> TARGET
    MAP --> META[Rule Metadata Catalog]
    TARGET --> META
    META --> BUILDER[Rule Builder Trigger and Condition]
    BUILDER --> ENGINE[Rule Execution Engine]
```

#### Diagram Component ရှင်းလင်းချက်

| Component | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| External System | AML ပြင်ပရှိ Data Source ဖြစ်ပြီး CSV Data ကို ပေးပို့သည်။ |
| CSV File | External Data ကို Import လုပ်ရန် အသုံးပြုသည့် File ဖြစ်သည်။ |
| Data Import and Mapping UI | CSV Upload၊ Preview၊ Column Mapping၊ Target Table နှင့် Relationship သတ်မှတ်ရန် အသုံးပြုသည်။ |
| CSV and Mapping Validation | File Format၊ Header၊ Data Type၊ Mapping နှင့် Schema Policy များကို စစ်ဆေးသည်။ |
| Import Staging Tables | Target Table သို့ မထည့်မီ Raw/Temporary Import Data များကို ယာယီသိမ်းဆည်းသည်။ |
| Mapping and Relationship Catalog | Source-to-Target Column Mapping၊ Mapping Version နှင့် Table Relationship များကို ထိန်းသိမ်းသည်။ |
| Managed Table Provisioner | ခွင့်ပြုထားသော Structured Schema အပေါ်မူတည်၍ Managed Table များကို ဖန်တီးပေးသည်။ |
| AML Database Mapped Tables | Validation ပြီး Import လုပ်ထားသော Target Data များကို သိမ်းဆည်းသည်။ |
| Rule Metadata Catalog | Mapped Table၊ Column၊ Key၊ Relationship နှင့် Approval Metadata များကို Rule Engine အသုံးပြုရန် Register လုပ်ထားသည်။ |
| Rule Builder Trigger and Condition | Approved Metadata ကို အသုံးပြု၍ Trigger Object နှင့် Condition Field များကို ရွေးချယ်သတ်မှတ်သည်။ |
| Rule Execution Engine | Published Rule ကို Mapped Data အပေါ် Evaluate လုပ်သည်။ |

**Flow အဓိပ္ပာယ်:** External CSV ကို UI မှတစ်ဆင့် Validate/Map လုပ်ပြီး Staging မှ Target Table သို့ Import လုပ်သည်။ Table/Relationship Metadata ကို Catalog များတွင် Register လုပ်ပြီး Rule Builder က Approved Object များကိုသာ ရွေးချယ်ကာ Runtime တွင် Evaluate လုပ်သည်။


### 12.2 Data Import and Mapping UI

AML System တွင် Data Import/Mapping UI တစ်ခု ပါဝင်ရမည်။ ဤ UI သည် Rule Builder နှင့် ချိတ်ဆက်ထားသော်လည်း Data Mapping ကို သီးခြား Configuration Boundary အဖြစ် စီမံရမည်။

UI မှ လုပ်ဆောင်နိုင်ရမည့်အရာများ -

1. External System မှ ရရှိသော CSV File ကို Upload လုပ်ရန်။
2. CSV Header နှင့် Sample Row များကို Preview လုပ်ရန်။
3. Source Column များ၏ Data Type ကို သတ်မှတ်/စစ်ဆေးရန်။
4. AML Database ထဲတွင် Target Table အသစ် ဖန်တီးရန် သို့မဟုတ် Managed Table ရွေးရန်။
5. CSV Source Column များကို Target Table Column များနှင့် Map လုပ်ရန်။
6. Target Column Data Type၊ Length၊ Nullability နှင့် Default Value သတ်မှတ်ရန်။
7. Primary Key သတ်မှတ်ရန်။
8. Table များအကြား Relationship သတ်မှတ်ရန်။
9. Mapping ကို Validate လုပ်ပြီး Import Preview ကြည့်ရန်။
10. Mapping Definition ကို Version ဖြင့် သိမ်းဆည်းပြီး Import Job စတင်ရန်။
11. Import Summary နှင့် Rejected Row/Error များကို ကြည့်ရန်။

### 12.3 Managed Table Provisioning

ဤ Provisioning Process သည် Hybrid Model အတွင်း Managed Data Table များအတွက်သာ သက်ဆိုင်သည်။ AML Core Table နှင့် Metadata Catalog/System Table များကို Mapping UI မှ Dynamic ဖန်တီးခြင်းမပြုရပါ။ Core/System Table များကို Database Migration/Deployment Process ဖြင့် ကြိုတင်တည်ဆောက်ပြီး ထိန်းသိမ်းရမည်။

Table ဖန်တီးခြင်းကို User ရေးသားသော SQL/DDL ဖြင့် မလုပ်ဆောင်ရပါ။ UI မှ Structured Schema Definition ကို လက်ခံပြီး Server-side Table Provisioner က Validation ပြီးမှ DDL ထုတ်ပေးရမည်။ Provisioning အောင်မြင်ပြီးနောက် Metadata Catalog တွင် Register လုပ်ကာ Validation/Approval ပြီးမှသာ Rule Builder တွင် အသုံးပြုခွင့်ပေးရမည်။

- AML Database အတွင်း သတ်မှတ်ထားသော Managed Schema အောက်တွင်သာ Table ဖန်တီးရန်။
- Table/Column Name များကို Naming Policy ဖြင့် Validate လုပ်ရန်။
- Supported Data Type Allowlist ကိုသာ ခွင့်ပြုရန်။
- Column Count၊ String Length၊ Decimal Precision နှင့် Table Size Limit သတ်မှတ်ရန်။
- Rule Evaluation အတွက် Stable Primary Key မဖြစ်မနေ သတ်မှတ်ရန်။
- Foreign Key/Relationship များကို Parent/Child Key Type ကိုက်ညီမှု စစ်ပြီးမှ ဖန်တီးရန်။
- Table Drop/Rename/Column Type Change များကို အသုံးပြုနေသော Rule များအပေါ် Impact Analysis မလုပ်ဘဲ ခွင့်မပြုရန်။
- Schema Change အားလုံးကို Audit နှင့် Migration Record ထားရန်။
- Provisioned Table ကို `ManagedDataObjects` Registry တွင် Provisioning State၊ Physical Schema/Table Name၊ Mapping Version နှင့် Schema Version တို့နှင့်အတူ မှတ်တမ်းတင်ရန်။
- Metadata Catalog သို့ Registration ပြုလုပ်ရာတွင် Object နှင့် Column Metadata၊ Primary Key၊ Evaluation Level Compatibility၊ Supported Change Operations နှင့် Relationship Metadata တို့ကို စစ်ဆေးရန်။
- Metadata Approval မပြီးမချင်း Object ကို Rule Builder ၏ Trigger Object/Condition Field စာရင်းတွင် မပြသရပါ။
- Object ကို အသုံးပြုနေသော Published Rule ရှိပါက Deprecation/Schema Migration မလုပ်မီ Rule Impact ကို စစ်ဆေးပြီး လိုအပ်သည့် Version Compatibility ကို အတည်ပြုရန်။

### 12.4 Column Mapping Example

CSV Source:

```csv
ExternalAccountNo,CustomerRef,AccountStatus,OpenDate
EXT-1001,CUS-001,Active,2026-01-15
EXT-1002,CUS-002,Inactive,2026-02-10
```

Mapping Definition:

```json
{
  "mappingName": "External Account Import",
  "sourceFormat": "CSV",
  "targetObject": "ExternalAccounts",
  "columns": [
    { "sourceColumn": "ExternalAccountNo", "targetColumn": "ExternalAccountId", "dataType": "String", "maxLength": 50, "primaryKey": true },
    { "sourceColumn": "CustomerRef", "targetColumn": "CustomerReference", "dataType": "String", "maxLength": 50 },
    { "sourceColumn": "AccountStatus", "targetColumn": "Status", "dataType": "String", "maxLength": 20 },
    { "sourceColumn": "OpenDate", "targetColumn": "OpenedAt", "dataType": "Date" }
  ]
}
```

### 12.5 Relationship Mapping

Mapping UI တွင် Table များအကြား Relationship များကို သတ်မှတ်နိုင်ရမည်။ ဥပမာ Customer တစ်ဦးတွင် Account အများအပြားရှိခြင်း၊ Account တစ်ခုတွင် Transaction အများအပြားရှိခြင်း။

```mermaid
erDiagram
    CUSTOMERS ||--o{ EXTERNAL_ACCOUNTS : has
    EXTERNAL_ACCOUNTS ||--o{ EXTERNAL_TRANSACTIONS : contains
    CUSTOMERS { string CustomerId PK }
    EXTERNAL_ACCOUNTS { string ExternalAccountId PK
                        string CustomerId FK }
    EXTERNAL_TRANSACTIONS { string ExternalTransactionId PK
                            string ExternalAccountId FK
                            decimal Amount }
```

#### ER Diagram Entity နှင့် Relationship ရှင်းလင်းချက်

| Entity / Field | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| CUSTOMERS | External Customer အချက်အလက်များကို ကိုယ်စားပြုသော Entity ဖြစ်သည်။ |
| CUSTOMERS.CustomerId (PK) | Customer တစ်ဦးချင်းကို သီးခြားခွဲခြားသတ်မှတ်သည့် Primary Key ဖြစ်သည်။ |
| EXTERNAL_ACCOUNTS | External System မှ ရရှိသော Account အချက်အလက်များကို သိမ်းဆည်းသည့် Entity ဖြစ်သည်။ |
| EXTERNAL_ACCOUNTS.ExternalAccountId (PK) | External Account တစ်ခုချင်းကို သီးခြားသတ်မှတ်သည့် Primary Key ဖြစ်သည်။ |
| EXTERNAL_ACCOUNTS.CustomerId (FK) | Account သည် မည်သည့် Customer နှင့် သက်ဆိုင်သည်ကို ချိတ်ဆက်သည့် Foreign Key ဖြစ်သည်။ |
| EXTERNAL_TRANSACTIONS | External Account များနှင့် သက်ဆိုင်သော Transaction Data များကို သိမ်းဆည်းသည့် Entity ဖြစ်သည်။ |
| EXTERNAL_TRANSACTIONS.ExternalTransactionId (PK) | Transaction တစ်ခုချင်းကို သီးခြားသတ်မှတ်သည့် Primary Key ဖြစ်သည်။ |
| EXTERNAL_TRANSACTIONS.ExternalAccountId (FK) | Transaction ကို သက်ဆိုင်ရာ External Account နှင့် ချိတ်ဆက်သည့် Foreign Key ဖြစ်သည်။ |
| EXTERNAL_TRANSACTIONS.Amount | Transaction Amount ကို သိမ်းဆည်းသည့် Decimal Field ဖြစ်သည်။ |
| CUSTOMERS → EXTERNAL_ACCOUNTS (1-to-many) | Customer တစ်ဦးတွင် External Account အများအပြား ရှိနိုင်သည်။ Account တစ်ခုသည် Customer တစ်ဦးနှင့် သက်ဆိုင်သည်။ |
| EXTERNAL_ACCOUNTS → EXTERNAL_TRANSACTIONS (1-to-many) | Account တစ်ခုတွင် Transaction အများအပြား ရှိနိုင်သည်။ Transaction တစ်ခုသည် Account တစ်ခုနှင့် သက်ဆိုင်သည်။ |

**အသုံးပြုပုံ:** ဤ Relationship များကို Mapping UI/Relationship Catalog တွင် Logical Relationship အဖြစ် မှတ်တမ်းတင်ပြီး Rule Builder မှ Related Table Field များ ရွေးချယ်နိုင်ရန်၊ Runtime Query Plan တွင် မှန်ကန်သော Join လမ်းကြောင်း ထုတ်ပေးနိုင်ရန် အသုံးပြုသည်။


Relationship Metadata တွင် Parent Object/Column၊ Child Object/Column၊ Cardinality၊ Required/Optional နှင့် Referential Integrity Policy ပါဝင်ရမည်။ Database Foreign Key Constraint ကို ဖန်တီးခြင်းသည် Physical Design Decision ဖြစ်သော်လည်း Logical Relationship Metadata ကို မဖြစ်မနေ သိမ်းဆည်းရမည်။ Rule Builder တွင် Related Table Field များကို ရွေးချယ်နိုင်ပြီး Compiler က Validated Relationship Graph အပေါ်မူတည်၍ Join Plan ထုတ်ပေးရမည်။ User ရေးသားသော Join SQL ကို လက်မခံရပါ။

### 12.6 CSV Import Processing

CSV Import ကို Asynchronous Job အဖြစ် ဆောင်ရွက်ရန် အကြံပြုသည်။

```mermaid
flowchart LR
    A[Upload CSV] --> B[Create Import Job]
    B --> C[Validate File and Header]
    C --> D[Load Staging]
    D --> E[Validate Rows and Relationships]
    E --> F{Valid Rows?}
    F -- Yes --> G[Transform and Load Target]
    F -- Partial --> G
    F -- No --> H[Reject Import]
    G --> I[Publish Object as Rule-Available]
    H --> J[Error Report]
```

#### Diagram Component ရှင်းလင်းချက်

| Component / Step | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Upload CSV | User က CSV File ကို Import အတွက် Upload လုပ်သည်။ |
| Create Import Job | Import Request အတွက် Job ID၊ Status နှင့် Idempotency Context ဖန်တီးသည်။ |
| Validate File and Header | File Size၊ Encoding၊ Delimiter၊ Header နှင့် Column Structure ကို စစ်ဆေးသည်။ |
| Load Staging | CSV Row များကို Target Table မဟုတ်သေးသော Staging Table ထဲသို့ Load လုပ်သည်။ |
| Validate Rows and Relationships | Row Data Type၊ Required Field၊ Duplicate Key နှင့် Parent/Child Relationship များကို စစ်ဆေးသည်။ |
| Valid Rows? | Validation ရလဒ်အပေါ်မူတည်၍ အားလုံးမှန်/တစ်စိတ်တစ်ပိုင်းမှန်/အားလုံးမှား ဆုံးဖြတ်သည်။ |
| Transform and Load Target | လက်ခံနိုင်သော Row များကို Mapping Rule အတိုင်း Transform လုပ်ပြီး Target Table ထဲသို့ ထည့်သွင်းသည်။ |
| Reject Import | လက်ခံနိုင်သော Row မရှိပါက Import ကို ပယ်ချသည်။ |
| Publish Object as Rule-Available | Import နှင့် Metadata Approval အားလုံး ပြီးဆုံးပြီးမှ Object ကို Rule Builder တွင် ရွေးချယ်နိုင်အောင် ပြုလုပ်သည်။ |
| Error Report | Reject ဖြစ်သော Row/Column၊ Row Number နှင့် Error Code များကို Report ထုတ်ပေးသည်။ |

**Flow အဓိပ္ပာယ်:** CSV ကို အရင် Staging ထဲသို့ Load လုပ်ပြီး Validation ပြုလုပ်သည်။ Valid Row များကိုသာ Target Table သို့ ထည့်သွင်းပြီး Import/Metadata Approval ပြီးမှ Rule-Available အဖြစ် Publish လုပ်သည်။ Partial Validation ဖြစ်ပါက လက်ခံမည့် Row နှင့် Reject လုပ်မည့် Row Policy ကို Import Configuration အတိုင်း ကိုင်တွယ်ရမည်။


- File Size၊ Row Count၊ Encoding၊ Delimiter နှင့် Column Count ကန့်သတ်ရန်။
- Staging Table သို့ အရင် Load လုပ်ရန်။
- Data Type၊ Required Field၊ Length၊ Duplicate Key နှင့် Relationship Validation လုပ်ရန်။
- Invalid Row များကို Row Number၊ Column နှင့် Error Code ဖြင့် Report ထုတ်ရန်။
- Insert၊ Upsert သို့မဟုတ် Replace Dataset Import Mode ကို ရှင်းလင်းစွာ သတ်မှတ်ရန်။
- Import Job ID နှင့် Idempotency Key ထားရန်။
- Import အောင်မြင်ပြီးမှသာ Target Object ကို Rule Metadata Catalog တွင် Available လုပ်ရန်။
- CSV File များကို Encryption ဖြင့် Temporary Storage တွင် ထိန်းသိမ်းပြီး Retention ပြည့်လျှင် ဖယ်ရှားရန်။

### 12.7 Mapping Metadata Integration with Rule Builder

Mapping UI မှ ဖန်တီးထားသော Table၊ Column နှင့် Relationship များကို Rule Metadata Catalog သို့ Register လုပ်ရမည်။ Catalog တွင် Logical Object ID၊ Physical Table Mapping၊ Mapping Version၊ Evaluation Level Compatibility၊ Primary Key၊ Column Data Type၊ Sensitive Field Flag၊ Relationship နှင့် Import Availability ပါဝင်ရမည်။

Rule Builder ၏ Trigger Tab တွင် Mapped Table များကို Trigger Object အဖြစ် ရွေးချယ်နိုင်ရမည်။ Condition Tab တွင် ထို Table ၏ Field များနှင့် Relationship မှတစ်ဆင့် ချိတ်ဆက်ထားသော Related Table Field များကို ရွေးချယ်နိုင်ရမည်။ Runtime Query Plan ကို Metadata Whitelist၊ Relationship Graph နှင့် Parameterized Query များအပေါ် အခြေခံ၍ ထုတ်ပေးရမည်။

### 12.8 Mapping Versioning and Schema Compatibility

- Mapping Definition ကို Version ဖြင့် ထိန်းသိမ်းရန်။
- Published Rule သည် အသုံးပြုသည့် Mapping/Metadata Version ကို Reference လုပ်ရန်။
- Column Rename/Drop/Type Change များမပြုမီ အသုံးပြုနေသော Rule များအပေါ် Impact Analysis လုပ်ရန်။
- Breaking Schema Change ဖြစ်ပါက Rule ကို Revalidate/Republish မလုပ်မီ Runtime တွင် အလိုအလျောက် မပြောင်းလဲစေရန်။

### 12.9 External Rule API ID

Rule Create လုပ်ပြီးနောက် System သည် External System မှ အသုံးပြုရန် Stable **Rule API ID** တစ်ခု Generate လုပ်ပေးရမည်။ Rule API ID ကို Rule Builder ၏ Trigger Tab တွင် ပြသရမည်။ ၎င်းသည် External Integration အတွက် Public Identifier ဖြစ်ပြီး Authentication Secret မဟုတ်ပါ။ Rule ID နှင့် Rule API ID ကို သီးခြားထားရန် အကြံပြုသည်။ Rule Version အသစ် Publish လုပ်သော်လည်း Rule API ID မပြောင်းလဲရပါ။

External System သည် Rule API ID ကို AML API နှင့် Register/Configure လုပ်ထားပြီး သတ်မှတ်ထားသောအချိန်တွင် Rule ကို Invoke လုပ်နိုင်ရမည်။ API သည် Rule API ID မှ Rule ID နှင့် Published Version ကို Resolve လုပ်ပြီး AML Database ထဲရှိ Mapped Data ကို ဖတ်ကာ Trigger နှင့် Conditions ကို Evaluate လုပ်မည်။ ပြီးနောက် Matched/NotMatched Result ကို External System သို့ ပြန်ပေးရမည်။

```mermaid
sequenceDiagram
    participant EXT as External System
    participant API as AML Rule API
    participant REG as Rule API Registry
    participant ENG as Rule Execution Engine
    participant DB as AML Mapped Tables
    EXT->>API: Evaluate using RuleApiId and Target Key
    API->>REG: Resolve RuleApiId and authorize caller
    REG-->>API: RuleId and Published Version
    API->>ENG: Evaluation Request
    ENG->>DB: Load mapped target and related data
    DB-->>ENG: Evaluation Context
    ENG->>ENG: Evaluate Trigger and Conditions
    ENG-->>API: Matched or NotMatched
    API-->>EXT: Evaluation Result
```

#### Sequence Diagram Participant ရှင်းလင်းချက်

| Participant | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| External System | Rule API ID နှင့် Evaluation Target Key ကို အသုံးပြုပြီး AML Rule ကို Invoke လုပ်သည့် ပြင်ပ Application ဖြစ်သည်။ |
| AML Rule API | External Request ကို လက်ခံ၊ Authenticate/Authorize လုပ်ငန်းစဉ်ကို စတင်ပြီး Rule Evaluation Result ကို ပြန်ပေးသည့် API Boundary ဖြစ်သည်။ |
| Rule API Registry | Rule API ID ကို သက်ဆိုင်ရာ Rule ID နှင့် Published Version သို့ Resolve လုပ်ပြီး Caller Authorization Mapping ကို ထိန်းသိမ်းသည်။ |
| Rule Execution Engine | Resolved Rule Version ကို အသုံးပြု၍ Trigger နှင့် Condition များကို Evaluate လုပ်သည်။ |
| AML Mapped Tables | Evaluation Target နှင့် Related Data များကို သိမ်းဆည်းထားသော AML Database Table များဖြစ်သည်။ |

**Message Flow ရှင်းလင်းချက်**

1. External System သည် RuleApiId နှင့် Target Key ပါဝင်သော Evaluation Request ကို AML Rule API သို့ ပေးပို့သည်။
2. AML Rule API သည် Rule API Registry မှ Rule API ID ကို Resolve လုပ်ပြီး Caller ကို Authorize လုပ်သည်။
3. Registry သည် သက်ဆိုင်ရာ Rule ID နှင့် Published Version ကို ပြန်ပေးသည်။
4. API သည် Evaluation Request ကို Rule Execution Engine သို့ ပေးပို့သည်။
5. Engine သည် AML Mapped Tables မှ Target နှင့် Related Data များကို ဖတ်ယူပြီး Evaluation Context တည်ဆောက်သည်။
6. Engine သည် Trigger နှင့် Condition များကို Evaluate လုပ်ပြီး Matched/NotMatched Result ကို API သို့ ပြန်ပေးသည်။
7. AML Rule API သည် Evaluation Result ကို External System သို့ ပြန်ပေးသည်။


Request Example:

```json
{
  "ruleApiId": "RAPI-01JEXAMPLE8Y6T2K3M4N5P",
  "externalSystemId": "EXT-SYSTEM-01",
  "evaluationTarget": {
    "object": "ExternalAccounts",
    "key": { "ExternalAccountId": "EXT-1001" }
  },
  "correlationId": "ext-corr-000123",
  "idempotencyKey": "EXT-SYSTEM-01-REQ-000123"
}
```

Response Example:

```json
{
  "requestId": "req-000123",
  "ruleApiId": "RAPI-01JEXAMPLE8Y6T2K3M4N5P",
  "ruleVersion": 3,
  "status": "Completed",
  "matchStatus": "Matched",
  "score": 25,
  "correlationId": "ext-corr-000123"
}
```

`status` သည် Request Processing State ဖြစ်ပြီး `matchStatus` သည် Business Evaluation Result ဖြစ်သည်။ `matchStatus` တွင် Matched၊ NotMatched၊ Pending၊ Error တို့ကို အသုံးပြုနိုင်သည်။

Synchronous Evaluation သည် သတ်မှတ်ထားသော API Timeout အတွင်း ပြီးနိုင်သည့် Rule များအတွက်သာ သင့်လျော်သည်။ ကြာချိန်မသေချာသော သို့မဟုတ် High Volume Evaluation များအတွက် `202 Accepted` နှင့် Request ID ပြန်ပေးပြီး Result Endpoint သို့မဟုတ် Authenticated Webhook ဖြင့် Result ရယူသည့် Asynchronous Pattern ကို အသုံးပြုရမည်။

Rule API Registry တွင် RuleApiId၊ RuleId၊ Enabled၊ AllowedExternalSystemId၊ Version Policy၊ CreatedAt၊ ExpiresAt နှင့် LastUsedAt တို့ကို ထိန်းသိမ်းရမည်။ API ID သည် Secret မဟုတ်သောကြောင့် OAuth2 Client Credentials၊ mTLS သို့မဟုတ် Enterprise Authentication ဖြင့် Caller ကို Authenticate လုပ်ပြီး Per-System Authorization၊ Rate Limit နှင့် Audit ထည့်သွင်းရမည်။

## 13. API Design

API သည် Rule Management နှင့် Rule Invocation အတွက်သာ တာဝန်ယူရမည်။

### 12.1 Rule Management Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/rules` | Rule အသစ်ဖန်တီးရန် |
| GET | `/api/rules/{ruleId}` | Rule Detail ရယူရန် |
| GET | `/api/rules` | Rule များကို Search/List လုပ်ရန် |
| PUT | `/api/rules/{ruleId}/trigger` | Draft Trigger ပြင်ဆင်ရန် |
| PUT | `/api/rules/{ruleId}/condition` | Draft Condition Reference/Definition ပြင်ဆင်ရန် |
| PUT | `/api/rules/{ruleId}/action` | Draft Action ပြင်ဆင်ရန် |
| POST | `/api/rules/{ruleId}/validate` | Rule Validate လုပ်ရန် |
| POST | `/api/rules/{ruleId}/publish` | Rule Version Publish လုပ်ရန် |
| POST | `/api/rules/{ruleId}/pause` | Rule ယာယီရပ်ရန် |
| POST | `/api/rules/{ruleId}/resume` | Rule ပြန်လည်ဖွင့်ရန် |
| POST | `/api/rules/{ruleId}/retire` | Rule Retire လုပ်ရန် |
| GET | `/api/rules/{ruleId}/versions` | Rule Version များ ရယူရန် |

### 12.2 Data Import and Mapping Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/data-imports` | CSV Import Job ဖန်တီးရန် |
| GET | `/api/data-imports/{jobId}` | Import Status ရယူရန် |
| GET | `/api/data-imports/{jobId}/errors` | Rejected Row/Error များ ရယူရန် |
| POST | `/api/data-mappings` | Mapping Definition ဖန်တီးရန် |
| GET | `/api/data-mappings/{mappingId}` | Mapping Detail ရယူရန် |
| POST | `/api/data-mappings/{mappingId}/validate` | Mapping Validate လုပ်ရန် |
| POST | `/api/data-mappings/{mappingId}/provision` | Managed Table/Relationship ဖန်တီးရန် |
| POST | `/api/data-mappings/{mappingId}/imports` | Mapping အပေါ် CSV Import စတင်ရန် |
| GET | `/api/data-objects` | Rule တွင် အသုံးပြုနိုင်သော Mapped Object များ |
| GET | `/api/data-objects/{objectId}/relationships` | Object Relationship များ |

### 12.3 Metadata Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/rule-metadata/evaluation-levels` | Evaluation Level များ |
| GET | `/api/rule-metadata/trigger-objects?level=Account` | Level အလိုက် Trigger Object များ |
| GET | `/api/rule-metadata/trigger-objects/{objectId}/fields` | ခွင့်ပြုထားသော Field များ |
| GET | `/api/conditions` | Existing Condition များ |
| GET | `/api/conditions/{conditionId}/versions` | Condition Version များ |

### 12.4 External Rule API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/external/rules/{ruleApiId}/evaluate` | External System မှ Rule Invoke လုပ်ရန် |
| GET | `/api/external/rule-evaluations/{requestId}` | Asynchronous Evaluation Result ရယူရန် |

### 12.5 Rule Invocation Endpoint

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/rule-executions` | Rule ကို API မှတစ်ဆင့် Invoke လုပ်ရန် |
| GET | `/api/rule-executions/{executionId}` | Execution Status/Result ရယူရန် |

### 12.4 Create Rule Request

```json
{
  "ruleName": "High Risk Account Rule",
  "description": "Evaluate active high-risk accounts",
  "evaluationLevel": "Account"
}
```

Response -

```json
{
  "ruleId": "01JEXAMPLE8Y6T2K3M4N5P6Q7R8S",
  "status": "Draft",
  "version": 1
}
```

### 12.5 Trigger Configuration Request

```json
{
  "evaluationLevel": "Account",
  "triggerObjectId": "ACCOUNT_OBJECT",
  "executionMode": "RealTime",
  "operations": [
    "INSERT",
    "UPDATE"
  ],
  "filter": {
    "operator": "AND",
    "conditions": [
      {
        "fieldId": "ACCOUNT_STATUS",
        "operator": "EQUALS",
        "value": "Active",
        "valueType": "String"
      }
    ]
  }
}
```

`triggerObjectId` နှင့် `fieldId` တို့သည် Metadata Catalog မှ ထုတ်ပေးထားသော Identifier များသာ ဖြစ်ရမည်။ API သည် Physical Table Name သို့မဟုတ် SQL ကို လက်မခံရပါ။

### 12.6 Action Configuration Request

```json
{
  "score": 25,
  "alertAction": "Open",
  "alertMessage": "Account requires AML review.",
  "caseAction": "ManualOpen"
}
```

Score Range ကို Server-side Configuration ဖြင့် Validate လုပ်ရမည်။

### 12.7 Rule Invocation Request

```json
{
  "ruleId": "01JEXAMPLE8Y6T2K3M4N5P6Q7R8S",
  "ruleVersion": 3,
  "evaluationLevel": "Account",
  "target": {
    "accountId": "ACC-10001"
  },
  "idempotencyKey": "manual-check-20261207-0001",
  "correlationId": "corr-12345"
}
```

`ruleVersion` မပေးထားပါက API Policy အရ လက်ရှိ Published Version ကို Resolve လုပ်နိုင်သည်။ Audit နှင့် Reproducibility အတွက် Resolved Version ကို Execution Record တွင် မဖြစ်မနေ သိမ်းဆည်းရမည်။

---

## 13. Rule Validation Matrix

Publish မလုပ်မီ အောက်ပါ Validation များကို အောင်မြင်ရမည်။

| Area | Validation |
|---|---|
| Rule Identity | Rule ID Unique ဖြစ်ရမည် |
| Evaluation Level | Account သို့မဟုတ် Transaction တစ်ခုကို ရွေးထားရမည် |
| Trigger Object | Metadata Catalog တွင် ရှိပြီး Enabled ဖြစ်ရမည် |
| Level Mapping | Trigger Object သည် Evaluation Level နှင့် ကိုက်ညီရမည် |
| Trigger Operation | Object အတွက် Support လုပ်ထားသော Operation ဖြစ်ရမည် |
| Trigger Filter | Field, Operator နှင့် Value Type မှန်ကန်ရမည် |
| Execution Mode | Real-Time သို့မဟုတ် Scheduled တစ်ခုကို ရွေးထားရမည် |
| Real-Time Source | Trigger Object အတွက် CDC/Outbox Capture ရရှိနိုင်ရမည် |
| Scheduled Definition | Scheduled Mode ဖြစ်ပါက Schedule Definition ပြည့်စုံရမည် |
| Condition | New Condition သို့မဟုတ် Existing Condition Version တစ်ခု သတ်မှတ်ထားရမည် |
| Condition Type | Field/Operator/Value Type ကိုက်ညီရမည် |
| Condition Version | Reference လုပ်ထားသော Version ရှိပြီး Immutable ဖြစ်ရမည် |
| Action Score | Central Score Range အတွင်း ရှိရမည် |
| Alert Open | Alert Message မဖြစ်မနေ ပါရမည် |
| Alert Close | Close Action သည် Integration Contract နှင့် ကိုက်ညီရမည် |
| Auto Open Case | Default Policy အရ Alert Open ဖြစ်ရန် လိုအပ်သည် |
| Compilation | Safe IR Compilation အောင်မြင်ရမည် |
| Permissions | Publish လုပ်သူတွင် သက်ဆိုင်ရာ Permission ရှိရမည် |

Validation Error များကို Field Path၊ Error Code နှင့် Human-readable Message ပါဝင်သည့်ပုံစံဖြင့် ပြန်ပေးရမည်။

---

## 14. Messaging and Reliability

RabbitMQ သည် Rule Engine အတွင်း Change Event နှင့် Execution Job များကို ပို့ဆောင်ရန် အသုံးပြုမည်။

### 14.1 Suggested Message Types

| Message | Producer | Consumer |
|---|---|---|
| `DataObjectChanged` | Change Capture Adapter | Real-Time Rule Resolver |
| `RuleExecutionRequested` | Scheduler/API/Resolver | Execution Worker |
| `RuleActionRequested` | Execution Engine | Action Integration Publisher |
| `RulePublished` | Rule Management Service | Runtime Cache/Artifact Refresh |
| `RulePaused` | Rule Management Service | Runtime Cache/Resolver |

### 14.2 Reliability Controls

- Durable Queue နှင့် Persistent Message အသုံးပြုရန်။
- Publisher Confirm ကို Enable လုပ်ရန်။
- Consumer Acknowledgement ကို Processing အောင်မြင်ပြီးမှ လုပ်ရန်။
- Transient Failure အတွက် Exponential Backoff ဖြင့် Retry လုပ်ရန်။
- Retry အကြိမ်ရေကို ကန့်သတ်ရန်။
- အကြိမ်ရေကုန်ဆုံးပါက Dead-Letter Queue သို့ ပို့ရန်။
- Consumer များကို Idempotent ဖြစ်အောင် တည်ဆောက်ရန်။
- Queue Length နှင့် Consumer Lag ကို Monitor လုပ်ရန်။
- Poison Message များကို သီးခြားစစ်ဆေးနိုင်ရန်။
- Event နှင့် Command များတွင် Correlation ID ထည့်သွင်းရန်။

### 14.3 Ordering

Account တစ်ခု သို့မဟုတ် Transaction တစ်ခုအတွက် Event Order သည် Business အရ အရေးကြီးပါက Evaluation Target Key အလိုက် Partition/Queue Strategy သတ်မှတ်ရမည်။ RabbitMQ တွင် Global Ordering ရရှိမည်ဟု မယူဆရပါ။ Concurrent Consumer များကြောင့် Processing Order ပြောင်းလဲနိုင်သည့်အတွက် လိုအပ်သည့်နေရာတွင် Version/Sequence Check ထည့်သွင်းရမည်။

### 14.4 Action Delivery

Rule Engine သည် Action Command ကို External Module သို့ ပို့ရာတွင် Outbox Pattern ကို အသုံးပြုသင့်သည်။

- Execution Result နှင့် Action Outbox Record ကို Local Transaction အတွင်း သိမ်းရန်။
- Outbox Publisher က Pending Command များကို Broker သို့ ပို့ရန်။
- Publish Confirmation ရရှိပြီးနောက် Outbox Record ကို Sent အဖြစ် Update လုပ်ရန်။
- External Consumer သည် Command ID ဖြင့် Idempotency ကို ထိန်းသိမ်းရန်။

---

## 15. Security and Audit

### 15.1 Authorization

အနည်းဆုံး Role များကို အောက်ပါအတိုင်း ခွဲခြားနိုင်သည်။

| Permission | Capability |
|---|---|
| Rule Viewer | Rule နှင့် Version များ ကြည့်ရန် |
| Rule Author | Draft Rule ဖန်တီး/ပြင်ဆင်ရန် |
| Rule Validator | Rule Validate လုပ်ရန် |
| Rule Publisher | Rule Publish/Pause/Resume လုပ်ရန် |
| Rule Administrator | Metadata နှင့် Rule Engine Configuration စီမံရန် |
| Rule Invoker | API မှ Rule Invoke လုပ်ရန် |

Publish Permission ကို Author Permission နှင့် ခွဲထားသည့် Separation of Duties ကို အကြံပြုသည်။

### 15.2 Data Security

- Database Credential များကို Rule Configuration ထဲတွင် မသိမ်းရပါ။
- Runtime Data Access ကို Least Privilege ဖြင့် လုပ်ဆောင်ရမည်။
- Sensitive Column များကို Metadata Catalog တွင် သတ်မှတ်ရမည်။
- Event Payload တွင် မလိုအပ်သော PII များ မပါဝင်စေရ။
- Alert Message Template တွင် ခွင့်ပြုထားသော Placeholder များကိုသာ အသုံးပြုရမည်။
- API Authentication နှင့် Authorization ကို မဖြစ်မနေ အသုံးပြုရမည်။
- Transport Encryption နှင့် At-Rest Encryption ကို သက်ဆိုင်ရာ Infrastructure Standard အတိုင်း အသုံးပြုရမည်။

### 15.3 Audit

အောက်ပါ Action များကို Audit လုပ်ရမည်။

- Rule Created/Updated
- Trigger Changed
- Condition Changed
- Action Changed
- Rule Validated
- Rule Published
- Rule Paused/Resumed/Retired
- Condition Version Created
- Metadata Catalog Changed
- Manual Rule Invocation
- Rule Execution Failure/Override (ရှိပါက)

Audit Record တွင် Actor၊ Timestamp၊ Correlation ID၊ Entity ID၊ Version၊ Operation နှင့် Change Summary တို့ ပါဝင်ရမည်။

---

## 16. Performance, Scalability and Resilience

### 16.1 Horizontal Scaling

- Rule Execution Worker များကို Stateless ဖြစ်အောင် တည်ဆောက်ရန်။
- Worker Instance များကို Queue Depth နှင့် Processing Lag အပေါ် မူတည်၍ Scale လုပ်နိုင်ရန်။
- Rule Artifact များကို Version Key ဖြင့် Cache လုပ်ရန်။
- Cache Invalidation ကို Rule Published/Paused Event များဖြင့် ဆောင်ရွက်ရန်။
- Evaluation Context Query များကို Batch လုပ်နိုင်သည့်နေရာတွင် Batch လုပ်ရန်။
- Per-Rule နှင့် Per-Target Concurrency Limit များ သတ်မှတ်ရန်။

### 16.2 Backpressure

- Queue Consumer Prefetch ကို သင့်လျော်စွာ ကန့်သတ်ရန်။
- Database Connection Pool ကို ကန့်သတ်ရန်။
- Rule Execution Timeout သတ်မှတ်ရန်။
- Heavy Rule များကြောင့် အခြား Rule များ မပိတ်ဆို့စေရန် Workload Isolation စဉ်းစားရန်။
- Queue Lag မြင့်လာပါက Admission Control သို့မဟုတ် Worker Scaling Policy အသုံးပြုရန်။

### 16.3 Failure Handling

| Failure | Handling |
|---|---|
| Database Temporarily Unavailable | Bounded Retry, Circuit Breaker |
| RabbitMQ Unavailable | Outbox/Retry နှင့် Publisher Recovery |
| Compiler Unavailable | Publish ကို ယာယီတားပြီး ရှိပြီးသား Published Artifact များ ဆက်လက်အသုံးပြုရန် |
| Invalid Change Event | Quarantine/DLQ နှင့် Alert |
| Rule Artifact Missing | Execution ကို Fail Closed လုပ်ပြီး Operational Alert ထုတ်ရန် |
| Duplicate Event | Idempotency ဖြင့် ထပ်မံ Execute မလုပ်ရန် |
| Worker Crash | Unacknowledged Message ပြန်လည် Queue ဝင်စေပြီး Idempotency ဖြင့် ကာကွယ်ရန် |
| Schema Incompatible | Capture ကို Safe Stop/Quarantine လုပ်ပြီး Schema Compatibility စစ်ဆေးရန် |

---

## 17. Observability

### 17.1 Metrics

အောက်ပါ Metrics များကို စုဆောင်းသင့်သည်။

- Change Capture Lag
- CDC/Outbox Read Rate
- Event Publish Rate
- RabbitMQ Queue Depth
- Consumer Lag
- Rule Execution Throughput
- Rule Execution Duration
- Rule Match/Non-Match Rate
- Per-Rule Error Rate
- Compilation Duration/Failure Rate
- Scheduled Job Delay
- Idempotency Duplicate Count
- Action Command Delivery Lag
- Dead-Letter Message Count

### 17.2 Logging and Tracing

Structured Log များတွင် အောက်ပါတို့ ပါဝင်သင့်သည်။

- Correlation ID
- Event ID
- Rule ID
- Rule Version
- Execution ID
- Evaluation Target Key (Sensitive Data ကို Mask လုပ်ရန်)
- Execution Stage
- Duration
- Result
- Error Code

Rule Execution တစ်ခု၏ Change Capture မှ Action Command အထိ Distributed Trace ဖြင့် လိုက်လံစစ်ဆေးနိုင်ရမည်။

---

## 18. Deployment Boundary

Rule Engine အတွက် အကြံပြုထားသော Deployment Unit များမှာ -

| Deployment Unit | Responsibility |
|---|---|
| Rule Builder Web/API | Rule Authoring UI နှင့် Management API |
| Rule Management Service | Rule Lifecycle, Validation, Versioning |
| Compiler Worker | Rule AST/DSL ကို Safe IR အဖြစ် ပြောင်းခြင်း |
| Change Capture Adapter | CDC/Outbox ဖတ်ယူပြီး Normalized Event ထုတ်ခြင်း |
| Rule Scheduler | Scheduled Rule Job ထုတ်ခြင်း |
| Rule Execution Worker | Rule Evaluation နှင့် Action Result တည်ဆောက်ခြင်း |
| Outbox Publisher | Action Command များ Publish လုပ်ခြင်း |
| RabbitMQ | Internal Rule Engine Message Transport |
| Rule Database | Configuration, Metadata, Ledger, Checkpoint နှင့် Outbox |

Deployment Unit များကို စတင်ချိန်တွင် သီးခြား Service အများအပြားအဖြစ် မခွဲမီ Workload၊ Failure Isolation နှင့် Scaling လိုအပ်ချက်များကို အခြေခံ၍ ဆုံးဖြတ်ရမည်။ Logical Module Boundary ကို ရှင်းလင်းစွာ ခွဲထားပြီး လိုအပ်သည့်အခါ Process Boundary ခွဲထုတ်နိုင်သည့်ပုံစံကို ဦးစားပေးသင့်သည်။

---

## 19. Non-Functional Requirements

အောက်ပါ NFR များကို Design Baseline အဖြစ် သတ်မှတ်ပြီး Production Workload Test ဖြင့် တိကျသော Target များကို အတည်ပြုရမည်။

| Category | Requirement |
|---|---|
| Performance | Real-Time Event-to-Execution Latency ကို တိုင်းတာနိုင်ပြီး Business SLA အတိုင်း သတ်မှတ်ရန် |
| Throughput | Peak Change Event နှင့် Rule Execution Load ကို Load Test ပြုလုပ်ရန် |
| Reliability | Durable Messaging၊ Retry၊ DLQ နှင့် Idempotency ရှိရမည် |
| Consistency | Execution တစ်ခုစီတွင် Rule Version ကို တိကျစွာ Snapshot လုပ်ထားရမည် |
| Scalability | Execution Worker များကို Horizontal Scale လုပ်နိုင်ရမည် |
| Security | RBAC၊ Least Privilege၊ Sensitive Data Protection ရှိရမည် |
| Auditability | Rule Configuration နှင့် Lifecycle Change များကို Trace လုပ်နိုင်ရမည် |
| Maintainability | Typed DSL/AST၊ Versioned Contract နှင့် Modular Design ရှိရမည် |
| Recoverability | Capture Checkpoint၊ Durable Queue နှင့် Execution Ledger ဖြင့် Recovery လုပ်နိုင်ရမည် |

---

## 20. Key Architecture Decisions

| Decision | Selected Direction | Reason |
|---|---|---|
| Rule Structure | Trigger / Condition / Action | Rule Definition ကို ရှင်းလင်းစွာ ခွဲခြားရန် |
| Evaluation Level | Account / Transaction | Evaluation Target ကို တိကျစွာ သတ်မှတ်ရန် |
| Trigger Object Source | AML Database Metadata Catalog | AML Core Table နှင့် Mapping UI မှ ဖန်တီးထားသော Managed Table များကို Whitelist ဖြင့် အသုံးပြုရန် |
| External Data Preparation | CSV Import + Staging + Validated Mapping | Rule လိုအပ်သည့် External Data ကို AML DB ထဲတွင် ထိန်းသိမ်းရန် |
| Mapping UI | Managed Table Provisioning + Relationship Catalog | Source Column နှင့် AML Target Schema ကို UI မှ ထိန်းချုပ်ရန် |
| External Rule Integration | Stable Rule API ID + Authenticated Evaluation API | External System မှ Rule ကို Invoke လုပ်ပြီး Result ရယူရန် |
| Execution Mode | Real-Time / Scheduled | Event-driven နှင့် Time-driven Execution နှစ်မျိုးပံ့ပိုးရန် |
| Real-Time Capture | CDC or Transactional Outbox | Polling ထက် Change Detection ပိုမိုယုံကြည်စိတ်ချရရန် |
| Internal Messaging | RabbitMQ | Asynchronous Job Processing နှင့် Retry ပံ့ပိုးရန် |
| Condition Reuse | Immutable Condition Version | Shared Condition ပြင်ဆင်မှုကြောင့် Rule အဟောင်း မပြောင်းလဲစေရန် |
| Rule Versioning | Immutable Published Snapshot | Reproducibility နှင့် Auditability |
| Rule Compilation | Typed DSL/AST to Safe IR | Arbitrary Code Execution ကို ရှောင်ရှားရန် |
| Execution Tracking | Separate Execution Ledger | Rule Configuration Aggregate ကို ပေါ့ပါးစေရန် |
| Action Integration | Outbox + Command Contract | Reliable Delivery နှင့် Duplicate Protection |

---

## 21. Open Design Decisions Before Production

Production Implementation မစတင်မီ အောက်ပါအချက်များကို Project နှင့် Database အခြေအနေအပေါ် မူတည်၍ အတည်ပြုရမည်။

1. AML System တွင် အသုံးပြုမည့် Database Engine နှင့် CDC Capability။
2. Generic Table CDC နှင့် Business-Level Transactional Outbox တို့အနက် Table/Object တစ်ခုချင်းစီအတွက် ရွေးချယ်မည့် Mechanism။
3. Before/After Image လိုအပ်သည့် Trigger Filter များနှင့် DELETE Event Handling Policy။
4. Real-Time Latency SLA နှင့် Peak Event Throughput။
5. Account/Transaction တစ်ခုအတွက် Event Ordering လိုအပ်ချက်။
6. Scheduled Rule များအတွက် Misfire နှင့် Catch-up Policy။
7. Score Aggregation၊ Capping နှင့် Normalization Policy။
8. Alert Close နှင့် Case Auto Open အကြား Business Validation Policy။
9. Rule Publish အတွက် Approval/Separation-of-Duties Workflow။
10. Rule Execution Data နှင့် Audit Data Retention Period။
11. Rule Artifact နှင့် Metadata Catalog Compatibility Policy။
12. Rule Execution Failure အတွက် Retry၊ Manual Replay နှင့် Operational Recovery Procedure။

---

## 22. Conclusion

ဤ Architecture သည် ACE AML Rule Engine ကို သီးခြား Rule Configuration နှင့် Rule Execution Component အဖြစ် တည်ဆောက်ရန် ရည်ရွယ်ထားသည်။

Rule တစ်ခုတွင် Trigger, Condition, Action ဟူသော အပိုင်းသုံးပိုင်းသာ ပါဝင်ပြီး Account Level သို့မဟုတ် Transaction Level တစ်ခုကို ရွေးချယ်ရမည်။ Trigger Object များကို AML System ၏ ကိုယ်ပိုင် Database ထဲရှိ Approved Metadata Catalog မှသာ ရွေးချယ်နိုင်မည်။

Real-Time Execution အတွက် CDC သို့မဟုတ် Transactional Outbox မှ Change Event များကို ဖမ်းယူပြီး Normalized Event အဖြစ် RabbitMQ သို့ ပို့ဆောင်မည်။ Scheduled Execution အတွက် Rule Scheduler က Job ထုတ်ပေးမည်။ Source သုံးမျိုးစလုံးမှ ရရှိလာသော Execution Job များကို တူညီသော Rule Execution Engine က စီမံမည်။

Rule Versioning၊ Safe Compilation၊ Idempotent Execution၊ Durable Messaging၊ Execution Ledger နှင့် Action Outbox တို့သည် Production Reliability၊ Auditability နှင့် Operational Recovery အတွက် အဓိက Design အစိတ်အပိုင်းများ ဖြစ်သည်။

External System မှ Rule လိုအပ်သည့် Data များကို CSV ဖြင့် ပေးပို့ပြီး AML Data Import/Mapping UI မှတစ်ဆင့် AML Database ထဲရှိ Managed Table များသို့ Import လုပ်မည်။ Mapping UI တွင် Column Mapping နှင့် Table Relationship များကို သတ်မှတ်နိုင်ပြီး ထို Metadata များကို Rule Builder ၏ Trigger Object နှင့် Condition Field ရွေးချယ်မှုတွင် ပြန်လည်အသုံးပြုမည်။ Rule Create လုပ်ပြီးနောက် Stable Rule API ID ထုတ်ပေးကာ External System သည် AML API မှတစ်ဆင့် ထို ID ကို အသုံးပြုပြီး Rule ကို Invoke လုပ်ကာ Matched/NotMatched Result ကို ပြန်လည်ရယူနိုင်မည်။

Rule Engine သည် Alert နှင့် Case တို့၏ Internal Data/Lifecycle ကို မပိုင်ဆိုင်ဘဲ လိုအပ်သည့် Action Command များကို သတ်မှတ်ထားသော Integration Contract အတိုင်းသာ ထုတ်ပေးမည်။
