# ACE AML Rule Engine – Production-Oriented Architecture Design

**Document Version:** 1.1.0  
**Architecture Scope:** Rule Engine + AML Data Ingestion Event Integration  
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
- Production Environment အတွက် Monitoring၊ Logging၊ Retry နှင့် Error Handling များ ပါဝင်စေခြင်း။

## 1.2 အခြေခံဝေါဟာရနှင့် စနစ်အလုပ်လုပ်ပုံ

ဤအပိုင်းတွင် Architecture Document တစ်ခုလုံးတွင် အသုံးပြုထားသော အဓိကဝေါဟာရများနှင့် Data တစ်ခုဝင်လာပြီး Rule Result ထွက်လာသည်အထိ လုပ်ဆောင်ပုံကို အခြေခံမှစ၍ ရှင်းပြထားသည်။

### 1.2.1 အဓိကဝေါဟာရများ

| ဝေါဟာရ | အဓိပ္ပာယ် | ဥပမာ |
|---|---|---|
| AML (Anti-Money Laundering) | ငွေကြေးခဝါချမှုနှင့် သံသယဖြစ်ဖွယ် ငွေကြေးလှုပ်ရှားမှုများကို ရှာဖွေစောင့်ကြည့်သည့် လုပ်ငန်းစဉ်နှင့် စနစ် | ပုံမှန်မဟုတ်သော ငွေလွှဲမှုများကို စစ်ဆေးခြင်း |
| Rule | သတ်မှတ်ထားသော Data နှင့် Business Logic ကို အခြေခံ၍ စစ်ဆေးမည့် စည်းမျဉ်း | Account Status သည် Active ဖြစ်ပြီး Risk Score မြင့်ပါက Alert ဖွင့်ရန် |
| Trigger | Rule ကို မည်သည့် Data Object နှင့် မည်သည့် Event/အချိန်တွင် စတင်စစ်ဆေးမည်ကို သတ်မှတ်သည့် အပိုင်း | Accounts Table တွင် INSERT/UPDATE/DELETE ဖြစ်ခြင်း |
| Trigger Operation | Data ပေါ်တွင် ဖြစ်ပေါ်သော ပြောင်းလဲမှုအမျိုးအစား | INSERT = အသစ်ထည့်ခြင်း၊ UPDATE = ပြင်ဆင်ခြင်း၊ DELETE = ဖျက်ခြင်း |
| Trigger Filter | Event တစ်ခုသည် Rule အတွက် စတင်စစ်ဆေးရန် သက်ဆိုင်မှုရှိ/မရှိကို စစ်သည့် အခြေခံ Filter | Account.Status = "Active" |
| Condition | Trigger ကိုက်ညီပြီးနောက် Business Rule အရ အမှန်/အမှား စစ်ဆေးသည့် Logic | Transaction.Amount > 100000 |
| Action | Condition ကိုက်ညီပါက ထုတ်ပေးမည့် ရလဒ် သို့မဟုတ် Command | Score သတ်မှတ်ခြင်း၊ Alert Open Command ထုတ်ခြင်း |
| Database | Application Data များကို စနစ်တကျ သိမ်းဆည်းထားသည့်နေရာ | AML Database ထဲရှိ Accounts Table |
| Transaction | Database Operation အစုတစ်ခုကို အောင်မြင်လျှင် အားလုံးသိမ်း၊ မအောင်မြင်လျှင် ပြန်လည်ပယ်ဖျက်စေသည့် လုပ်ဆောင်မှု | Account Update နှင့် Outbox Event Insert ကို တစ်ပြိုင်တည်း Commit လုပ်ခြင်း |
| Outbox / Transactional Outbox | Business Data ပြောင်းလဲမှုနှင့်အတူ Event ကို Database Transaction တစ်ခုတည်းအတွင်း သိမ်းသည့် Table/Pattern | Account DELETE မလုပ်မီ Before Snapshot ကို Outbox Payload ထဲသိမ်းခြင်း |
| RabbitMQ | Application များအကြား Message များကို Queue မှတစ်ဆင့် ပို့ဆောင်ပေးသည့် Message Broker | Outbox Publisher က Event ပို့ပြီး Worker က လက်ခံခြင်း |
| Queue | နောက်မှ လုပ်ဆောင်မည့် Message/Job များကို ယာယီစီထားသည့် လမ်းကြောင်း | Rule Change Event Queue |
| Worker | Queue မှ Job ကို ယူ၍ သတ်မှတ်ထားသော လုပ်ငန်းကို နောက်ခံတွင် လုပ်ဆောင်သည့် Process | Rule Execution Worker က Condition စစ်ခြင်း |
| Publisher | Outbox ထဲရှိ Pending Event များကို RabbitMQ သို့ ပို့သည့် Process | Outbox Publisher |
| Consumer | RabbitMQ Queue မှ Message ကို လက်ခံဖတ်ရှုပြီး ဆက်လက်လုပ်ဆောင်သည့် Process | Rule Execution Consumer |
| Scheduler | သတ်မှတ်ထားသော အချိန်/အကြိမ်နှုန်းအတိုင်း Execution Job ဖန်တီးပေးသည့် Component | နေ့စဉ် ည ၁၂ နာရီတွင် Account များကို စစ်ဆေးရန် Job ထုတ်ခြင်း |
| Real-Time Execution | Data Change Event ရောက်လာပြီးနောက် အချိန်တိုအတွင်း Asynchronous အနေဖြင့် Rule စစ်ဆေးခြင်း | Account Status ပြောင်းသည့်အခါ Rule စစ်ခြင်း |
| Scheduled Execution | သတ်မှတ်ထားသော အချိန်ဇယားအတိုင်း Data အစုအဝေးကို Rule စစ်ဆေးခြင်း | နေ့စဉ် Transaction များကို စစ်ဆေးခြင်း |
| Snapshot | Event ဖြစ်ပွားချိန်ရှိ Record တစ်ခု၏ တန်ဖိုးများကို မပြောင်းလဲနိုင်သော ပုံစံဖြင့် မှတ်တမ်းတင်ထားခြင်း | DELETE မလုပ်မီ AccountId, Status, RiskLevel တို့ကို သိမ်းခြင်း |
| Idempotency | တူညီသော Event/Request ကို ထပ်မံရရှိသော်လည်း Result ကို ထပ်မံဖန်တီးခြင်းမဖြစ်စေသည့် ကာကွယ်မှု | EventId တူညီပါက Rule ကို ဒုတိယအကြိမ် မလုပ်ဆောင်ခြင်း |
| Dead-Letter Queue (DLQ) | Retry အကြိမ်ရေကုန်ဆုံးသော်လည်း မအောင်မြင်သေးသော Message များကို သီးခြားထားသည့် Queue | Invalid Event ကို စစ်ဆေးရန် သီးခြားထားခြင်း |

### 1.2.2 Rule တစ်ခု၏ အခြေခံဖွဲ့စည်းပုံ

Rule တစ်ခုကို အောက်ပါ အပိုင်းသုံးပိုင်းဖြင့် ဖွဲ့စည်းထားသည်။

1. **Trigger – ဘယ်အချိန်မှာ စစ်မလဲ။**  
   မည်သည့် Table/Object၊ မည်သည့် Operation နှင့် မည်သည့် Execution Mode ကို အသုံးပြုမည်ကို သတ်မှတ်သည်။
2. **Condition – ဘာကိုက်ညီရမလဲ။**  
   Trigger Event မှရရှိသော Data ကို အသုံးပြုပြီး Business Logic ကို စစ်ဆေးသည်။
3. **Action – ကိုက်ညီလျှင် ဘာလုပ်မလဲ။**  
   Score၊ Alert သို့မဟုတ် Case ဆိုင်ရာ Command/Result ကို သတ်မှတ်သည်။

ဥပမာ Rule တစ်ခု -

```text
Rule Name       : High Risk Account Rule
Evaluation Level: Account
Trigger Object  : Accounts
Execution Mode  : Real-Time
Operations      : INSERT, UPDATE, DELETE

Condition:
    Account.RiskLevel = "HIGH"

Action:
    Score       = 25
    Alert Action= Open
    Alert Message = "High risk account requires review."
```

ဤဥပမာတွင် INSERT၊ UPDATE၊ DELETE တစ်မျိုးမျိုး ဖြစ်လာတိုင်း Rule တစ်ခုတည်းကို စတင်စစ်ဆေးနိုင်သည်။ Operation သုံးမျိုးအတွက် Condition တစ်ခုတည်းနှင့် Action တစ်ခုတည်းကို အသုံးပြုသည်။ Operation အလိုက် Rule သုံးခု သီးခြားဖန်တီးရန် မလိုအပ်ပါ။

### 1.2.3 Core Banking API မှ Rule Execution အထိ

ဥပမာ Core Banking System တွင် Account အသစ်တစ်ခု ဖန်တီးသည်ဟု ယူဆပါ။

1. Core Banking System က Account Data ကို AML Data Ingestion API သို့ ပေးပို့သည်။
2. API က Authentication၊ Data Validation နှင့် Duplicate Request ရှိ/မရှိ စစ်ဆေးသည်။
3. API က AML Database Transaction စတင်ပြီး Accounts Table ထဲသို့ INSERT လုပ်သည်။
4. တူညီသော Database Transaction အတွင်း `DataObjectChanged` Event ကို OutboxEvents Table ထဲသို့ INSERT လုပ်သည်။
5. Database Commit အောင်မြင်ပါက API က Core Banking System သို့ `202 Accepted` ပြန်ပေးသည်။
6. Outbox Publisher က Pending Event ကို ဖတ်ပြီး RabbitMQ သို့ Publish လုပ်သည်။
7. Rule Execution Worker က Queue မှ Event ကို လက်ခံသည်။
8. Applicable Rule Resolver က Accounts Object၊ INSERT Operation၊ Real-Time Mode နှင့် Trigger Filter ကိုက်ညီသော Published Rule များကို ရွေးချယ်သည်။
9. Rule Execution Engine က Trigger Filter၊ Condition နှင့် Action ကို အစဉ်လိုက် လုပ်ဆောင်သည်။
10. Result ကို Execution Ledger ထဲတွင် သိမ်းပြီး လိုအပ်ပါက Action Command ကို Action Outbox မှတစ်ဆင့် Alert/Case Integration သို့ ပို့သည်။

အရေးကြီးချက်မှာ `202 Accepted` သည် Data နှင့် Outbox Event ကို Database ထဲတွင် လက်ခံသိမ်းဆည်းပြီးကြောင်းကိုသာ ဆိုလိုသည်။ Rule Evaluation ပြီးဆုံးကြောင်းကို မဆိုလိုပါ။

### 1.2.4 CSV Import မှ Rule Execution အထိ

1. အသုံးပြုသူက CSV File ကို Import UI မှ Upload လုပ်သည်။
2. System က Import Job ဖန်တီးပြီး CSV Row များကို Staging Table ထဲသို့ Load လုပ်သည်။
3. Header၊ Data Type၊ Required Field၊ Duplicate Key နှင့် Relationship များကို Validate လုပ်သည်။
4. Valid Row များကိုသာ သတ်မှတ်ထားသော Batch အလိုက် Target AML Table သို့ သိမ်းသည်။
5. Row အသစ်ဖြစ်ပါက INSERT Event၊ ရှိပြီးသား Row ကို ပြင်ဆင်ပါက UPDATE Event ဖန်တီးသည်။
6. Target Data နှင့် Outbox Event များကို Batch တစ်ခုစီအတွက် Database Transaction တစ်ခုတည်းအတွင်း Commit လုပ်သည်။
7. Outbox Publisher က Event များကို RabbitMQ သို့ ပို့သည်။
8. Rule Execution Worker က Event များကို လက်ခံပြီး သက်ဆိုင်ရာ Rule များကို စစ်ဆေးသည်။

CSV Import တွင် `EvaluateAsRealTime`, `HistoricalBatchReview` နှင့် `ImportOnly` Policy များကို အသုံးပြုနိုင်သည်။ ထို့ကြောင့် Historical Data Import လုပ်ခြင်းကြောင့် Real-Time Alert များ မလိုအပ်ဘဲ ထွက်ပေါ်လာခြင်းကို ထိန်းချုပ်နိုင်သည်။

### 1.2.5 Real-Time နှင့် Scheduled Execution ကွာခြားချက်

| အချက် | Real-Time Execution | Scheduled Execution |
|---|---|---|
| စတင်စေသည့်အရာ | INSERT/UPDATE/DELETE Event | သတ်မှတ်ထားသော Schedule Time |
| Job ထုတ်ပေးသူ | Outbox Publisher မှ RabbitMQ သို့ Event ပို့သည် | Rule Scheduler |
| အလုပ်လုပ်ပုံ | Event တစ်ခုနှင့် သက်ဆိုင်သော Record/Target ကို စစ်ဆေးသည် | သတ်မှတ်ထားသော Data Set ကို Batch အလိုက် စစ်ဆေးနိုင်သည် |
| အသုံးပြုသည့် Runtime | Shared Rule Execution Worker/Engine | Shared Rule Execution Worker/Engine |
| ဥပမာ | Account RiskLevel ပြောင်းလဲသည့်အခါ Rule စစ်ခြင်း | နေ့စဉ် Transaction အားလုံးကို Rule စစ်ခြင်း |

### 1.2.6 Outbox နှင့် RabbitMQ ကို ခွဲခြားနားလည်ရန်

Outbox သည် Database ထဲတွင် Event ကို ယုံကြည်စိတ်ချစွာ သိမ်းဆည်းထားသည့် နေရာဖြစ်သည်။ RabbitMQ သည် ထို Event ကို သက်ဆိုင်ရာ Consumer/Worker များထံ ပို့ဆောင်ပေးသည့် Message Broker ဖြစ်သည်။

```text
Business Data Change
       |
       v
AML Database Transaction
   |               |
   |               +--> Outbox Event
   +--> Target Data
       |
       v
Transaction Commit
       |
       v
Outbox Publisher
       |
       v
RabbitMQ Queue
       |
       v
Rule Execution Worker
       |
       v
Rule Execution Engine
```

Outbox နှင့် Target Data ကို တူညီသော Transaction အတွင်း Commit လုပ်ခြင်းကြောင့် Data သိမ်းပြီး Event မကျန်ခဲ့ခြင်း၊ သို့မဟုတ် Event ရှိပြီး Data မသိမ်းရသေးခြင်းတို့ကို ကာကွယ်နိုင်သည်။ RabbitMQ သို့ Publish လုပ်ခြင်းမှာ နောက်ဆက်တွဲ Asynchronous Process ဖြစ်သည်။

---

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
    subgraph SOURCES["Data Ingestion Sources"]
        CBS["Core Banking System"]
        CBSAPI["AML Data Ingestion API"]
        CSV["CSV Upload / Import UI"]
        STAGE[("Import Staging Tables")]
        IMPORT["CSV Import Worker"]
    end

    subgraph AMLDATA["AML Data Persistence"]
        TARGET[("AML Core / Managed Data Tables")]
        OUTBOX[("Transactional Outbox")]
        META["Metadata Catalog"]
    end

    subgraph EVENTING["Real-Time Event Publishing"]
        PUBLISHER["Outbox Publisher (.NET BackgroundService)"]
        EXCHANGE[["RabbitMQ Exchange"]]
        EVENTQ[["Rule Change Event Queue"]]
    end

    subgraph AUTHORING["Rule Authoring"]
        UI["Rule Builder UI"]
        API["Rule Management API"]
        MGMT["Rule Management Service"]
        VALIDATOR["Rule Validator"]
        LIBRARY["Condition Library"]
        STORE[("Rule Configuration Store")]
        COMPILER["Rule Compiler"]
        ARTIFACT[("Compiled Rule Artifact Store")]
    end

    subgraph SCHEDULED["Scheduled Event Source"]
        SCHEDULER["Rule Scheduler"]
        SCHEDULEQ[["Scheduled Execution Queue"]]
    end

    subgraph RUNTIME["Shared Rule Runtime"]
        CONSUMER["Execution Job Consumers"]
        RESOLVER["Applicable Rule Resolver"]
        ENGINE["Rule Execution Engine"]
        CONTEXT["Evaluation Context Provider"]
        LEDGER[("Execution Ledger")]
        ACTIONOUT[("Action Command Outbox")]
        ACTIONPUB["Action Outbox Publisher"]
    end

    ALERTCASE["Alert / Case Integration"]

    CBS --> CBSAPI
    CBSAPI --> TARGET
    CBSAPI --> OUTBOX

    CSV --> STAGE
    STAGE --> IMPORT
    IMPORT --> TARGET
    IMPORT --> OUTBOX

    TARGET -. "Approved object metadata" .-> META
    OUTBOX --> PUBLISHER
    PUBLISHER --> EXCHANGE
    EXCHANGE --> EVENTQ

    UI --> API
    API --> MGMT
    MGMT --> VALIDATOR
    VALIDATOR --> META
    VALIDATOR --> LIBRARY
    MGMT --> STORE
    MGMT --> COMPILER
    COMPILER --> ARTIFACT

    EVENTQ --> CONSUMER
    SCHEDULER --> SCHEDULEQ
    SCHEDULEQ --> CONSUMER
    CONSUMER --> RESOLVER
    RESOLVER --> ENGINE
    ENGINE --> ARTIFACT
    ENGINE --> CONTEXT
    CONTEXT --> TARGET
    ENGINE --> LEDGER
    ENGINE --> ACTIONOUT
    ACTIONOUT --> ACTIONPUB
    ACTIONPUB --> ALERTCASE
```

#### Diagram Component ရှင်းလင်းချက်

| Component | ဘာအတွက် အသုံးပြုသလဲ |
|---|---|
| Core Banking System | Account/Transaction စသည့် Data များကို AML Data Ingestion API သို့ ပေးပို့သည့် Source System ဖြစ်သည်။ |
| AML Data Ingestion API | Core Banking မှ Data ကို လက်ခံ၊ Authenticate/Validate လုပ်ပြီး AML Database နှင့် Outbox ထဲသို့ Atomic သိမ်းဆည်းသည်။ |
| CSV Upload / Import UI | CSV File Upload၊ Mapping ရွေးချယ်ခြင်းနှင့် Import Job စတင်ခြင်းကို ဆောင်ရွက်သည်။ |
| Import Staging Tables | CSV Row များကို Target Table မထည့်မီ ယာယီသိမ်းဆည်းပြီး Validation ပြုလုပ်ရန် အသုံးပြုသည်။ |
| CSV Import Worker | Valid Row များကို Target Table သို့ Batch အလိုက် Import လုပ်ပြီး သက်ဆိုင်ရာ Outbox Event များ ဖန်တီးသည်။ |
| AML Core / Managed Data Tables | Rule Engine က စစ်ဆေးမည့် AML Core Data နှင့် Approved Managed Data များကို သိမ်းဆည်းသည်။ |
| Transactional Outbox | Data Write နှင့် တူညီသော Database Transaction အတွင်း Event Record ကို Atomic သိမ်းဆည်းသည်။ |
| Metadata Catalog | Trigger Object၊ Evaluation Level၊ Primary Key၊ Operation နှင့် Column Metadata များကို ထိန်းသိမ်းသည်။ |
| Outbox Publisher | Unpublished Outbox Record များကို ဖတ်ပြီး RabbitMQ သို့ Publish လုပ်သည်။ |
| RabbitMQ | Real-Time Change Event နှင့် Scheduled Execution Job များကို Durable Queue ဖြင့် ပို့ဆောင်သည်။ |
| Rule Scheduler | Scheduled Rule များအတွက် သတ်မှတ်ချိန်ရောက်သော Job များ ထုတ်ပေးသည်။ |
| Rule Execution Job Consumers | Queue မှ Real-Time/Scheduled Job များကို လက်ခံပြီး Runtime သို့ ပေးပို့သည်။ |
| Applicable Rule Resolver | Event Object၊ Operation၊ Execution Mode၊ Evaluation Level နှင့် Trigger Filter အရ Rule များကို ရွေးချယ်သည်။ |
| Rule Execution Engine | Published Rule Artifact ကို အသုံးပြု၍ Trigger၊ Condition နှင့် Action ကို Execute လုပ်သည်။ |
| Evaluation Context Provider | Evaluation Target နှင့် Related Data များကို AML Database မှ ရယူသည်။ |
| Execution Ledger | Execution State၊ Result နှင့် Idempotency Key များကို သိမ်းဆည်းသည်။ |
| Action Command Outbox | Rule Result မှ ထွက်လာသော Alert/Case Command များကို ယုံကြည်စိတ်ချစွာ Persist လုပ်သည်။ |
| Action Outbox Publisher | Action Command များကို External Alert/Case Integration သို့ ပို့ဆောင်သည်။ |

**Flow အဓိပ္ပာယ်:** Core Banking API နှင့် CSV Import သည် AML Database ထဲသို့ Data သိမ်းဆည်းသည့်အခါ Data Record နှင့် Outbox Event ကို တူညီသော Database Transaction အတွင်းရေးသားသည်။ Outbox Publisher က Event များကို RabbitMQ သို့ ပို့ပြီး Rule Execution Worker များက Shared Rule Execution Engine ဖြင့် Evaluate လုပ်သည်။ Scheduled Rule များသည် Scheduler မှ Job ထုတ်ပေးပြီး Runtime တစ်ခုတည်းကို အသုံးပြုသည်။

### 3.1 Component Responsibilities

| Component | Responsibility |
|---|---|
| AML Data Ingestion API | Core Banking Data ကို လက်ခံ၊ Validate၊ Idempotency စစ်ဆေးပြီး AML Data + Outbox ကို Atomic Persist လုပ်ရန် |
| CSV Import Worker | Staging မှ Valid Row များကို Batch အလိုက် Target Table + Outbox သို့ Commit လုပ်ရန် |
| Transactional Outbox | Data Change Event များကို Data Write နှင့် Atomic သိမ်းဆည်းရန် |
| Outbox Publisher | Outbox Event များကို Publisher Confirm ဖြင့် RabbitMQ သို့ ပို့ရန် |
| Rule Builder UI | Trigger, Condition, Action ကို ဖန်တီး/ပြင်ဆင်ရန် UI |
| Rule Management API | Rule Configuration နှင့် Lifecycle ဆိုင်ရာ API များ |
| Rule Management Service | Rule Create, Update, Version, Publish နှင့် Retire Logic |
| Rule Validator | Rule Configuration နှင့် Business Validation |
| Metadata Catalog | ခွင့်ပြုထားသော Table/View/Column နှင့် Evaluation Level Mapping |
| Condition Library | Reusable Condition Definition နှင့် Version များ |
| Rule Compiler | Validated Rule Definition ကို Safe Intermediate Representation အဖြစ် ပြောင်းလဲခြင်း |
| Rule Scheduler | Scheduled Rule များအတွက် Execution Job ထုတ်ပေးခြင်း |
| RabbitMQ | Rule Change Event နှင့် Execution Job များကို ပို့ဆောင်ခြင်း |
| Rule Execution Engine | Trigger, Condition နှင့် Action ကို Execute လုပ်ခြင်း |
| Evaluation Context Provider | Rule စစ်ဆေးရန် လိုအပ်သည့် AML Data ကို ရယူခြင်း |
| Execution Ledger | Execution State၊ Idempotency နှင့် Result ကို ထိန်းသိမ်းခြင်း |
| Action Command Outbox/Publisher | Alert/Case Integration Command များကို Reliable Delivery ဖြင့် ပို့ရန် |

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
| Trigger Operations | INSERT, UPDATE, DELETE ထဲမှ တစ်မျိုး သို့မဟုတ် အများအပြားကို Multi-Select ဖြင့် ရွေးချယ်ခြင်း |
| Trigger Filter | Trigger Object ၏ Field များအပေါ် Filter သတ်မှတ်ခြင်း |
| Schedule Definition | Scheduled Mode အတွက်သာ လိုအပ်သည် |

ဥပမာ -

```text
Evaluation Level : Account Level
Trigger Object   : Accounts
Execution Mode   : Real-Time
Trigger Operations : INSERT, UPDATE, DELETE

Trigger Filter:
    Account.Status = "Active"
```

**Multi-Select အလုပ်လုပ်ပုံ**

- INSERT, UPDATE, DELETE တို့ကို တစ်မျိုးချင်း သို့မဟုတ် သုံးမျိုးလုံး ရွေးချယ်နိုင်သည်။
- ရွေးချယ်ထားသော Operation တစ်မျိုးမျိုးအတွက် Event ရောက်လာပါက Rule တစ်ခုတည်းကို စစ်ဆေးမည်။
- Operation အားလုံးသည် Condition Definition တစ်ခုတည်းနှင့် Action Configuration တစ်ခုတည်းကို မျှဝေသုံးစွဲမည်။
- Operation တစ်မျိုးစီအတွက် Rule သီးခြားဖန်တီးရန် မလိုအပ်ပါ။
- Event ၏ Operation သည် Rule ၏ `operations` စာရင်းထဲတွင် ပါဝင်မှသာ Rule ကို ရွေးချယ်မည်။

Trigger Filter သည် Trigger Event ကို Rule အတွက် သက်ဆိုင်/မသက်ဆိုင် စစ်ဆေးရန် အသုံးပြုသည်။ Trigger Filter သည် Condition Tab ရှိ Business Condition များနှင့် မတူညီပါ။


#### 4.1.1 Trigger Object Metadata

**Trigger Object Metadata** ဆိုသည်မှာ AML Rule Engine မှာ Trigger အဖြစ် အသုံးပြုမည့် Database Table/View များ၏ အချက်အလက်များကို စနစ်တကျ မှတ်တမ်းတင်ထားခြင်းဖြစ်သည်။

ဥပမာ AML Database ထဲတွင် အောက်ပါ Table များ ရှိသည်ဆိုပါစို့။

| Database Table | သိမ်းဆည်းထားသော Data |
|---|---|
| Accounts | Customer Account အချက်အလက် |
| Transactions | ငွေလွှဲမှုနှင့် ငွေပေးချေမှု အချက်အလက် |
| Customers | Customer အချက်အလက် |

Rule Builder မှာ User က `Accounts` ကို Trigger Object အဖြစ် ရွေးချယ်လိုက်ပါက System သည် ထို Table ၏ Primary Key၊ Column များ၊ Data Type များနှင့် Support လုပ်နိုင်သော Operations များကို သိရှိထားရန် လိုအပ်သည်။

ထို့ကြောင့် Database Table များကို Rule Builder မှ တိုက်ရိုက် ရွေးချယ်စေခြင်းမပြုဘဲ **Metadata Catalog** မှတစ်ဆင့် စီမံခန့်ခွဲရမည်။

Metadata Catalog ဆိုသည်မှာ AML Rule Engine က အသုံးပြုခွင့်ရှိသော Database Table/View များနှင့် ၎င်းတို့၏ ဖွဲ့စည်းပုံ၊ အသုံးပြုခွင့်နှင့် သက်ဆိုင်ရာ Configuration များကို မှတ်တမ်းတင်ထားသော စာရင်းဖြစ်သည်။

Metadata Catalog ထဲတွင် အနည်းဆုံး အောက်ပါအချက်များ ပါဝင်ရမည်။

| Metadata Field | ရှင်းလင်းချက် | ဥပမာ |
|---|---|---|
| Logical Object Name | Rule Builder UI မှာ User ကို ပြသမည့် Table/View အမည် | Accounts |
| Physical Table/View Mapping | Database ထဲရှိ တကယ့် Table/View အမည် | `aml_core.accounts` |
| Database Schema | ထို Table ရှိနေသော Database Schema အမည် | `aml_core` |
| Evaluation Level Compatibility | ထို Table ကို Account Level သို့မဟုတ် Transaction Level မှာ အသုံးပြုနိုင်ခြင်း | Account Level |
| Primary Key Definition | Record တစ်ခုချင်းစီကို ခွဲခြားသတ်မှတ်နိုင်သော Primary Key | AccountId |
| Supported Change Operations | ထို Table အတွက် Support လုပ်ထားသော Data Change Operations | INSERT, UPDATE, DELETE |
| Allowed Columns | Rule Builder မှာ အသုံးပြုခွင့်ပေးထားသော Column များ | AccountId, Status, Balance |
| Column Data Types | Column တစ်ခုချင်းစီ၏ Data Type | VARCHAR, DECIMAL, DATE |
| Sensitive/Masked Field Indicator | အရေးကြီးသော Data ဖြစ်ခြင်း သို့မဟုတ် ဖုံးကွယ်အသုံးပြုရန် လိုအပ်ခြင်းကို သတ်မှတ်ခြင်း | CustomerNRC = Sensitive |
| Real-Time Capture Enabled Flag | ထို Table ၏ Data ပြောင်းလဲမှုကို Real-Time စောင့်ကြည့်နိုင်ခြင်း ရှိ/မရှိ | Enabled / Disabled |

**ဥပမာ - Metadata Catalog ထဲတွင် Accounts Table ကို မှတ်တမ်းတင်ထားပုံ**

```text
Logical Object Name       : Accounts
Physical Table Name       : aml_core.accounts
Database Schema           : aml_core
Evaluation Level          : Account
Primary Key               : AccountId
Supported Operations      : INSERT, UPDATE, DELETE
Allowed Columns           : AccountId, CustomerId, Status, Balance
Column Data Types         : VARCHAR, VARCHAR, VARCHAR, DECIMAL
Sensitive Field           : CustomerId
Real-Time Capture         : Enabled
Approval Status           : Approved
```

ဤအချက်အလက်များကို အသုံးပြုပြီး Rule Builder သည် User ရွေးချယ်ထားသော Trigger Object အတွက် သက်ဆိုင်ရာ Operations နှင့် Columns များကိုသာ ပြသပေးရမည်။

---

**A. Database Table များကို အသုံးပြုခွင့် စီမံခြင်း (Security Boundary)**

AML Rule Engine မှာ အသုံးပြုမည့် Database Table များကို User က မိမိစိတ်ကြိုက် ဖန်တီးခြင်း၊ ပြင်ဆင်ခြင်း သို့မဟုတ် External Database များသို့ တိုက်ရိုက်ချိတ်ဆက်ခြင်း မပြုလုပ်နိုင်စေရန် ကန့်သတ်ထားရမည်။

အောက်ပါ Security Rules များကို လိုက်နာရမည်။

1. CSV Import/Mapping UI မှ ဖန်တီးမည့် Table များကို AML Database အတွင်းရှိ သတ်မှတ်ထားသော `Managed Schema` အောက်တွင်သာ ဖန်တီးခွင့်ပြုရမည်။

2. User သည် မိမိစိတ်ကြိုက် Database Connection အသစ် သို့မဟုတ် External Database Connection ကို တိုက်ရိုက် သတ်မှတ်ခွင့်မရှိရပါ။

3. User သည် Arbitrary SQL/DDL ကို တိုက်ရိုက် Execute လုပ်ခွင့်မရှိရပါ။ DDL ဆိုသည်မှာ Database Table ဖန်တီးခြင်း၊ ပြင်ဆင်ခြင်းနှင့် ဖျက်ခြင်းတို့အတွက် အသုံးပြုသော SQL Command များကို ဆိုလိုသည်။

4. Table ဖန်တီးခြင်းကို User က SQL ရေးသားစေခြင်းမဟုတ်ဘဲ UI မှ ပေးပို့သော Structured Schema Definition ကို အခြေခံ၍ Server-side Table Provisioner ကသာ ဆောင်ရွက်ရမည်။

5. Rule Builder မှာ Metadata Catalog ထဲသို့ Register လုပ်ပြီး Validation နှင့် Approval အောင်မြင်ထားသော AML Database Table/View များကိုသာ ရွေးချယ်ခွင့်ပြုရမည်။

6. Runtime Data Access ပြုလုပ်ရာတွင် Metadata Catalog မှ ခွင့်ပြုထားသော Table နှင့် Column များကိုသာ အသုံးပြုရမည်။ SQL Query များတွင် Parameterized Query ကို အသုံးပြုရမည်။

**အဓိပ္ပာယ်:** User ကို Database ကို တိုက်ရိုက် စီမံခန့်ခွဲခွင့်မပေးဘဲ AML System က သတ်မှတ်ထားသော စည်းမျဉ်းများအတိုင်းသာ Table ဖန်တီးခြင်းနှင့် အသုံးပြုခြင်းကို ခွင့်ပြုရမည်။

---

**B. Database Table များ ဖန်တီးခြင်းနှင့် စီမံခြင်း (Data Object Provisioning Strategy)**

ACE AML Rule Engine မှာ အသုံးပြုမည့် Database Table များအားလုံးကို UI မှ Dynamic ဖန်တီးခြင်း မပြုလုပ်ရပါ။

Table များကို ၎င်းတို့၏ ရည်ရွယ်ချက်အလိုက် အမျိုးအစားသုံးမျိုး ခွဲခြားစီမံရမည်။

| Object Category | ဘယ်လိုဖန်တီးမလဲ | ဘယ်သူက စီမံမလဲ | Rule Builder မှာ အသုံးပြုနိုင်မည့်အချိန် |
|---|---|---|---|
| AML Core Tables | System Development/Database Migration ပြုလုပ်စဉ် ကြိုတင်တည်ဆောက်မည်။ | သက်ဆိုင်ရာ AML Data Module က စီမံမည်။ | Metadata Catalog မှာ Register လုပ်ပြီး Approval အောင်မြင်မှ အသုံးပြုနိုင်မည်။ |
| Metadata Catalog/System Tables | Application Deployment/Database Migration အတွင်း ကြိုတင်တည်ဆောက်မည်။ | AML Rule Engine က စီမံမည်။ | Rule Builder က Catalog API မှတစ်ဆင့်သာ အသုံးပြုမည်။ |
| Managed Data Tables | CSV Import/Mapping UI မှ Schema သတ်မှတ်ပြီး System က Dynamic ဖန်တီးပေးမည်။ | AML System ၏ Managed Schema အောက်မှာ Data Import Module က စီမံမည်။ | Table ဖန်တီးခြင်း၊ Metadata Registration၊ Validation နှင့် Approval အားလုံး ပြီးမှ အသုံးပြုနိုင်မည်။ |

**Object Category တစ်ခုချင်းစီ၏ အဓိပ္ပာယ်**

**1. AML Core Tables**

AML System ရဲ့ အဓိက Business Data တွေကို သိမ်းဆည်းထားတဲ့ Table တွေဖြစ်သည်။

ဥပမာ -
- Accounts
- Transactions
- Customers

ဒီ Table တွေကို System Development သို့မဟုတ် Database Migration အချိန်မှာ ကြိုတင်တည်ဆောက်ထားရမည်။ CSV Import/Mapping UI မှ User က အသစ်ဖန်တီးခြင်း၊ ဖျက်ခြင်း မပြုလုပ်ရပါ။

**2. Metadata Catalog/System Tables**

AML Rule Engine ရဲ့ Configuration နဲ့ Metadata တွေကို သိမ်းဆည်းထားတဲ့ System Table တွေဖြစ်သည်။

ဥပမာ -
- MetadataObjects
- MetadataColumns
- MetadataRelationships
- MetadataObjectOperations

ဒီ Table တွေကို Application Deployment သို့မဟုတ် Database Migration အတွင်း ကြိုတင်တည်ဆောက်ထားရမည်။ Mapping UI မှတစ်ဆင့် Dynamic ဖန်တီးခြင်း သို့မဟုတ် ဖျက်ခြင်း မပြုလုပ်ရပါ။

**3. Managed Data Tables**

CSV Import/Mapping UI မှတစ်ဆင့် User က မိမိထည့်သွင်းလိုသော Data အတွက် Schema သတ်မှတ်ပေးပြီး AML System က Database Table အဖြစ် ဖန်တီးပေးသော Table များဖြစ်သည်။

ဥပမာ - Bank Statement သို့မဟုတ် External Customer Dataset ကို CSV ဖြင့် Import လုပ်မည်ဆိုပါက User သည် Table Name၊ Column Name၊ Data Type နှင့် Primary Key စသည်တို့ကို UI မှ သတ်မှတ်ပေးနိုင်သည်။

သို့သော် User က Database Table ကို တိုက်ရိုက်ဖန်တီးခြင်းမဟုတ်ပါ။ AML System ၏ Server-side Table Provisioner က Validation ပြီးမှ Table ကို ဖန်တီးပေးရမည်။

---

**C. Managed Data Table ဖန်တီးခြင်းမှ Rule Builder မှာ အသုံးပြုနိုင်သည်အထိ အဆင့်ဆင့် လုပ်ဆောင်ပုံ**

Managed Data Table အသစ်တစ်ခုကို ဖန်တီးသည့်အခါ အောက်ပါအဆင့်များအတိုင်း လုပ်ဆောင်ရမည်။

```mermaid
flowchart TD
    A["1. Mapping UI မှ Table Structure သတ်မှတ်ခြင်း"] --> B["2. Schema Validation ပြုလုပ်ခြင်း"]
    B --> C["3. Server-side Table Provisioner"]
    C --> D[("4. AML Managed Schema အောက်တွင် Table ဖန်တီးခြင်း")]
    D --> E["5. Metadata Catalog ထဲသို့ Register လုပ်ခြင်း"]
    E --> F["6. Metadata Validation နှင့် Approval"]
    F --> G["7. Approved Metadata Catalog"]
    G --> H["8. Rule Builder မှာ ရွေးချယ်အသုံးပြုနိုင်ခြင်း"]

    B -->|Validation Failed| X["Error ပြသပြီး ပြင်ဆင်စေခြင်း"]
    C -->|Provisioning Failed| Y["Retry / Cleanup"]
    F -->|Approval Failed| Z["Rule Builder မှာ အသုံးပြုခွင့်မပေးခြင်း"]
```

**အဆင့်တစ်ခုချင်းစီ၏ ရှင်းလင်းချက်**

| အဆင့် | Component / Process | ဘာလုပ်သလဲ |
|---|---|---|
| 1 | Mapping UI Schema Definition | User က Table Name၊ Column Name၊ Data Type၊ Primary Key စသည်တို့ကို UI မှ သတ်မှတ်ပေးသည်။ |
| 2 | Schema Validation | Table Name၊ Column Name၊ Data Type၊ Length၊ Primary Key နှင့် သက်ဆိုင်ရာ Policy များ မှန်ကန်မှုရှိ/မရှိ စစ်ဆေးသည်။ |
| 3 | Managed Table Provisioner | Validation အောင်မြင်သော Schema ကို အခြေခံ၍ Server-side မှ Database DDL ကို ထုတ်လုပ်ပေးသည်။ |
| 4 | AML Managed Schema | Provisioner က ဖန်တီးပေးသော Managed Table များကို AML Database အတွင်းရှိ သတ်မှတ်ထားသော Schema အောက်တွင် သိမ်းဆည်းသည်။ |
| 5 | Metadata Registration | ဖန်တီးပြီးသော Table ၏ အမည်၊ Column၊ Data Type၊ Primary Key စသည့် အချက်အလက်များကို Metadata Catalog ထဲသို့ မှတ်တမ်းတင်သည်။ |
| 6 | Metadata Validation and Approval | Primary Key၊ Evaluation Level၊ Relationship၊ Allowed Columns နှင့် Runtime မှာ အသုံးပြုနိုင်မှုတို့ကို ထပ်မံစစ်ဆေးပြီး အတည်ပြုသည်။ |
| 7 | Approved Metadata Catalog | စစ်ဆေးအတည်ပြုပြီးသော Table Metadata များကို Rule Engine က အသုံးပြုနိုင်ရန် သိမ်းဆည်းထားသည်။ |
| 8 | Rule Builder Availability | Approval အောင်မြင်ထားသော Table များကိုသာ Trigger Object နှင့် Condition Field ရွေးချယ်မှုတွင် ပြသပေးသည်။ |

**အရေးကြီးသောအချက်**

Table တစ်ခု Database ထဲမှာ ဖန်တီးပြီးသွားတာနဲ့ Rule Builder မှာ ချက်ချင်း အသုံးပြုခွင့်ရတာ မဟုတ်ပါ။

အောက်ပါအဆင့်အားလုံး အောင်မြင်ပြီးမှသာ အသုံးပြုခွင့်ရမည်။

1. Table Provisioning အောင်မြင်ခြင်း။
2. Metadata Registration အောင်မြင်ခြင်း။
3. Metadata Validation အောင်မြင်ခြင်း။
4. Approval အောင်မြင်ခြင်း။

---

**D. Metadata Catalog နှင့် Database Table များအတွက် ထပ်ဆောင်းစည်းမျဉ်းများ**

အထက်ပါလုပ်ငန်းစဉ်များအပြင် Data Structure ပြောင်းလဲမှုများကြောင့် Published Rule များ ထိခိုက်မှုမရှိစေရန် အောက်ပါစည်းမျဉ်းများကို လိုက်နာရမည်။

1. **Metadata Catalog/System Tables များကို UI မှ Dynamic ဖန်တီးခြင်း မပြုရ။**

   Metadata Catalog အတွက် အသုံးပြုသော System Table များကို Database Migration သို့မဟုတ် Application Deployment မှတစ်ဆင့်သာ တည်ဆောက်ရမည်။

2. **AML Core Table များကို သတ်မှတ်ထားသော Deployment Process ဖြင့်သာ ပြင်ဆင်ရမည်။**

   Core Table အသစ်ထည့်ခြင်း သို့မဟုတ် ရှိပြီးသား Schema ပြောင်းလဲခြင်းများကို သက်ဆိုင်ရာ Database Migration နှင့် Deployment Governance အတိုင်း ဆောင်ရွက်ရမည်။

3. **Managed Data Table များကိုသာ Mapping UI မှ Dynamic ဖန်တီးခွင့်ပြုရမည်။**

   User က Schema သတ်မှတ်ပေးနိုင်သော်လည်း Table ကို Server-side Provisioner ကသာ ဖန်တီးပေးရမည်။

4. **Table ဖန်တီးပြီးခြင်းနှင့် Rule Builder မှာ အသုံးပြုနိုင်ခြင်းကို သီးခြားစီ စီမံရမည်။**

   Metadata Registration၊ Schema Validation နှင့် Approval အောင်မြင်ပြီးမှ Rule Builder မှာ အသုံးပြုခွင့်ပေးရမည်။

5. **Provisioning သို့မဟုတ် Registration မအောင်မြင်ပါက မပြည့်စုံသော Data Structure များ မကျန်ရှိစေရ။**

   Table ဖန်တီးခြင်း အောင်မြင်သော်လည်း Metadata Registration မအောင်မြင်ပါက Partial Table/Metadata များကို Cleanup လုပ်နိုင်ရမည်။ ထို့အပြင် Retry ပြန်လုပ်နိုင်သော Recovery Mechanism ကိုလည်း ပံ့ပိုးရမည်။

6. **အသုံးပြုနေသော Published Rule များ၏ Metadata Version ကို ထိန်းသိမ်းရမည်။**

   Approved Object တစ်ခုချင်းစီအတွက် အောက်ပါအချက်များကို သိမ်းဆည်းထားရမည်။
   - Physical Table/Column Mapping
   - Database Schema Version
   - Metadata Version

   ထိုအချက်အလက်များကို Rule Artifact နှင့် နှိုင်းယှဉ်စစ်ဆေးပြီး Compatibility ရှိ/မရှိ ဆုံးဖြတ်နိုင်ရမည်။

7. **Published Rule များကို ထိခိုက်စေနိုင်သော Database Schema ပြောင်းလဲမှုများကို ထိန်းချုပ်ရမည်။**

   အသုံးပြုနေသော Published Rule များတွင် အသုံးပြုထားသည့် Table/Column များကို Drop လုပ်ခြင်း၊ Rename လုပ်ခြင်း သို့မဟုတ် Data Type ပြောင်းလဲခြင်းတို့ကို Impact Analysis နှင့် Controlled Migration မပြုလုပ်ဘဲ ခွင့်မပြုရပါ။

   ဥပမာ `Accounts.Status` ကို Published Rule တစ်ခုက အသုံးပြုနေပါက ထို Column ကို ဖျက်ခြင်း သို့မဟုတ် Data Type ပြောင်းခြင်းမပြုမီ သက်ဆိုင်ရာ Rule များအပေါ် သက်ရောက်မှုရှိ/မရှိ စစ်ဆေးရမည်။

---

**အနှစ်ချုပ်**

Trigger Object Metadata ကို အသုံးပြုရခြင်း၏ အဓိကရည်ရွယ်ချက်မှာ AML Rule Builder မှာ အသုံးပြုမည့် Database Table/View များကို စနစ်တကျ ထိန်းချုပ်နိုင်ရန် ဖြစ်သည်။

- AML Core Tables များကို ကြိုတင်တည်ဆောက်ထားရမည်။
- Metadata Catalog/System Tables များကို System ကသာ စီမံရမည်။
- CSV Import/Mapping UI မှ ဖန်တီးသော Managed Data Tables များကိုသာ Dynamic Provisioning ခွင့်ပြုရမည်။
- Table တစ်ခုကို Rule Builder မှာ အသုံးပြုခွင့်မပေးမီ Metadata Registration၊ Validation နှင့် Approval ပြီးစီးရမည်။
- Published Rule များကို ထိခိုက်စေနိုင်သော Database Schema ပြောင်းလဲမှုများကို ထိန်းချုပ်ရမည်။

**အဓိကမှတ်သားရန်:** Metadata Catalog သည် Database ထဲရှိ Business Data များကို သိမ်းဆည်းသောနေရာ မဟုတ်ပါ။ Rule Engine က ဘယ် Database Table/View ကို ဘယ်လိုအသုံးပြုခွင့်ရှိသည်ဆိုတာကို စီမံထိန်းချုပ်ပေးသော စာရင်းဖြစ်သည်။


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
- AML Data Ingestion API/CSV Import Worker က ရေးသားထားသော Transactional Outbox မှ Event ရယူသည်။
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

## 5. Real-Time Event Architecture – API + CSV + Transactional Outbox

ဤ Project တွင် Core Banking System သည် AML Data Ingestion API မှတစ်ဆင့် Data ပေးပို့မည်ဖြစ်ပြီး CSV Import ကိုလည်း အသုံးပြုမည်ဖြစ်သည်။ ထို့ကြောင့် Database CDC မသုံးဘဲ Application-Level Transactional Outbox ကို Real-Time Event Capture Mechanism အဖြစ် အသုံးပြုမည်။

**အဓိက Design:** AML Data Ingestion API သို့မဟုတ် CSV Import Worker က Target Data ကို သိမ်းဆည်းသည့် Database Transaction တစ်ခုတည်းအတွင်း Outbox Event ကိုပါ သိမ်းဆည်းရမည်။ Outbox Publisher သည် ထို Event များကို နောက်ပိုင်းတွင် RabbitMQ သို့ Asynchronous Publish လုပ်မည်။

### 5.1 Why Transactional Outbox

| Mechanism | ဤ Architecture တွင် အသုံးပြုမှု | အကြောင်းပြချက် |
|---|---|---|
| Transactional Outbox | **ရွေးချယ်ထားသော Primary Mechanism** | API/Import Application က Data Write နှင့် Event Write ကို တူညီသော Transaction အတွင်း Atomic လုပ်နိုင်သည်။ |
| Database CDC | မသုံးပါ | Application က Event ကို တိတိကျကျ ဖန်တီးနိုင်သောကြောင့် Generic DB Log Capture မလိုအပ်ပါ။ |
| Change Tracking | မသုံးပါ | Application Event ကို Outbox မှ တိုက်ရိုက်ရရှိနိုင်သည်။ |
| Polling Target Tables | Real-Time Trigger အတွက် မသုံးပါ | Latency၊ Database Load နှင့် Duplicate/Missed Detection ပြဿနာများ ရှိနိုင်သည်။ |

**သတိပြုရန်:** Transactional Outbox သည် AML Data Ingestion API သို့မဟုတ် CSV Import Worker မှတစ်ဆင့် ဝင်လာသော Write များအတွက်သာ Event ထုတ်ပေးနိုင်သည်။ အခြား Application တစ်ခုက AML Target Table ကို Direct Database Write လုပ်ပြီး Outbox မရေးပါက Rule Engine သည် ထို Change ကို အလိုအလျောက် မသိနိုင်ပါ။ ထို့ကြောင့် သက်ဆိုင်ရာ Write Path အားလုံးကို Ingestion Service/Import Service မှတစ်ဆင့် ဖြတ်သန်းစေရမည်။

### 5.2 Core Banking API Ingestion Flow

```mermaid
sequenceDiagram
    participant CBS as Core Banking System
    participant API as AML Data Ingestion API
    participant DB as AML Database
    participant OB as OutboxEvents
    participant PUB as Outbox Publisher
    participant MQ as RabbitMQ
    participant W as Rule Execution Worker
    participant RE as Rule Execution Engine

    CBS->>API: POST Account/Transaction Data
    API->>API: Authenticate + Validate + Idempotency Check
    API->>DB: Begin Transaction
    API->>DB: INSERT or UPDATE Target Record
    API->>OB: INSERT DataObjectChanged Event
    API->>DB: Commit Transaction
    API-->>CBS: 202 Accepted + IngestionId
    PUB->>OB: Read unpublished events
    PUB->>MQ: Publish persistent message
    MQ-->>PUB: Publisher Confirm
    PUB->>OB: Mark event Published
    W->>MQ: Consume event
    W->>RE: Evaluate applicable rules
```

#### API Ingestion Flow ရှင်းလင်းချက်

1. Core Banking သည် Account/Transaction Data ကို AML Data Ingestion API သို့ ပေးပို့သည်။
2. API သည် Authentication၊ Schema Validation၊ Business Validation နှင့် Idempotency စစ်ဆေးသည်။
3. Database Transaction စတင်ပြီး Operation အလိုက် INSERT၊ UPDATE သို့မဟုတ် DELETE လုပ်သည်။
4. INSERT ဖြစ်ပါက `after` Snapshot၊ UPDATE ဖြစ်ပါက `after` နှင့် လိုအပ်ပါက `before` Snapshot၊ DELETE ဖြစ်ပါက Delete မလုပ်မီ `before` Snapshot ကို ဖမ်းယူသည်။
5. တူညီသော Transaction အတွင်း Snapshot ပါဝင်သော Outbox Event တစ်ခုကို INSERT လုပ်သည်။
6. Commit အောင်မြင်မှသာ API က `202 Accepted` နှင့် Ingestion ID ကို ပြန်ပေးသည်။
7. Outbox Publisher က Unpublished Event များကို ဖတ်ပြီး RabbitMQ သို့ Publish လုပ်သည်။
8. Publisher Confirm ရရှိပြီးမှ Outbox Record ကို Published အဖြစ် Mark လုပ်သည်။
9. Rule Execution Worker က Event ကို Consume လုပ်ပြီး Applicable Rule များကို Execute လုပ်သည်。

**Atomicity အရေးကြီးချက်:** Target Data Commit ဖြစ်ပြီး Outbox Event မရေးနိုင်သည့် အခြေအနေ မဖြစ်စေရန် Data နှင့် Outbox ကို တူညီသော Local Database Transaction အတွင်း သိမ်းရမည်။

### 5.3 CSV Import Event Flow

```mermaid
flowchart TB
    A["Upload CSV"] --> B["Create Import Job"]
    B --> C["Validate File / Header"]
    C --> D[("Staging Tables")]
    D --> E["Validate Rows / Relationships"]
    E --> F{"Valid Rows?"}
    F -- "No valid rows" --> X["Reject / Error Report"]
    F -- "Valid or Partial" --> G["CSV Import Worker"]
    G --> T[("Target AML Tables")]
    G --> O[("Transactional Outbox")]
    T --> CMT["Commit each bounded batch"]
    O --> CMT
    CMT --> P["Outbox Publisher"]
    P --> MQ[["RabbitMQ"]]
    MQ --> W["Rule Execution Workers"]
    W --> R["Rule Execution Engine"]
    R --> Z["Execution Ledger"]
```

CSV Import အတွက် လုပ်ဆောင်ပုံ -

1. CSV ကို Import Job အဖြစ် လက်ခံပြီး Staging Table ထဲသို့ Load လုပ်ရန်။
2. Header၊ Data Type၊ Required Field၊ Duplicate Key နှင့် Relationship များကို Validate လုပ်ရန်။
3. Valid Row များကိုသာ Target Table သို့ Import လုပ်ရန်။
4. INSERT ဖြစ်ပါက `INSERT` Event၊ Existing Record ပြင်ဆင်ပါက `UPDATE` Event ဖန်တီးရန်။
5. Target Row နှင့် Outbox Event ကို တူညီသော Batch Transaction အတွင်း Commit လုပ်ရန်။
6. Batch Commit ပြီးနောက် Outbox Publisher က Event များကို RabbitMQ သို့ ပို့ရန်။
7. Invalid Row များကို Error Report ထဲတွင် ထားပြီး Event မထုတ်ရန်။

**Large CSV Import:** Row အားလုံးကို Transaction တစ်ခုတည်းတွင် မသိမ်းသင့်ပါ။ သတ်မှတ်ထားသော Batch Size ဖြင့် Target Data နှင့် Outbox Event များကို တစ်သုတ်ချင်း Atomic Commit လုပ်ရမည်။ Row တစ်ခုချင်းစီအတွက် Event ထုတ်မည်လား၊ Batch Event ထုတ်ပြီး Worker က Record Key များကို Fan-out လုပ်မည်လားဆိုသည်ကို Throughput Test အပေါ်မူတည်၍ ဆုံးဖြတ်နိုင်သည်။ Rule တစ်ခုချင်းစီ၏ Evaluation Target ကို ခွဲခြားလိုအပ်ပါက Record-Level Event များကို ဦးစားပေးသည်။

### 5.4 Import Evaluation Policy

CSV Import အားလုံးကို Live Real-Time Event အဖြစ် အလိုအလျောက် သတ်မှတ်ခြင်း မပြုသင့်ပါ။ Historical Data ကို Import လုပ်သည့်အခါ Rule အားလုံးကို Live Event အဖြစ် Run လုပ်ခြင်းသည် Alert အများအပြား မလိုအပ်ဘဲ ဖန်တီးနိုင်သည်။

Import Job တွင် အောက်ပါ Evaluation Policy ကို သတ်မှတ်ရန် အကြံပြုသည်။

| Import Evaluation Mode | လုပ်ဆောင်ပုံ |
|---|---|
| `EvaluateAsRealTime` | Import လုပ်သော INSERT/UPDATE Row များအတွက် သက်ဆိုင်ရာ Real-Time Rule များကို Run လုပ်ရန် |
| `HistoricalBatchReview` | Real-Time Event မထုတ်ဘဲ သတ်မှတ်ထားသော Scheduled/Batch Review Process ဖြင့် စစ်ဆေးရန် |
| `ImportOnly` | Data Import သာလုပ်ပြီး Rule Evaluation မလုပ်ရန် |

Import Mode၊ Import Job ID၊ Operator၊ Import Timestamp နှင့် Evaluation Policy ကို Audit လုပ်ထားရမည်။ Policy အရ Event မထုတ်ရသည့် Import များကို နောက်မှ Batch Review လုပ်မည်ဆိုပါက Batch Job ID နှင့် Result ကို သီးခြား Trace လုပ်နိုင်ရမည်။

### 5.5 Transactional Outbox Publisher Responsibilities

Outbox Publisher ကို .NET `BackgroundService` အဖြစ် တည်ဆောက်နိုင်သည်။

- `PublishedAt IS NULL` သို့မဟုတ် Pending Status ရှိသော Outbox Record များကို Batch အလိုက် ဖတ်ရန်။
- Multiple Publisher Instance များအတွက် Row Claiming/Lease သို့မဟုတ် Database Locking အသုံးပြုရန်။
- RabbitMQ သို့ Persistent Message အဖြစ် Publish လုပ်ရန်။
- Publisher Confirm ရရှိပြီးမှသာ Outbox Record ကို Published အဖြစ် Mark လုပ်ရန်။
- Temporary Failure ဖြစ်ပါက Exponential Backoff ဖြင့် Retry လုပ်ရန်။
- Retry အကြိမ်ရေကုန်ဆုံးပါက Dead-Letter/Quarantine Policy အသုံးပြုရန်။
- Publish Failure၊ Oldest Pending Age၊ Retry Count နှင့် Queue Lag များကို Monitor လုပ်ရန်။
- Event Schema Version ကို ထိန်းသိမ်းပြီး Consumer Compatibility စစ်ဆေးရန်။

**Duplicate Delivery:** RabbitMQ Publish အောင်မြင်ပြီး Outbox ကို Published မလုပ်ရသေးခင် Publisher Crash ဖြစ်နိုင်သည်။ Restart ပြီးနောက် Event ကို ထပ်မံ Publish လုပ်နိုင်သဖြင့် Consumer ဘက်တွင် Idempotency မဖြစ်မနေ လိုအပ်သည်။ ဤ Design သည် Exactly-Once မဟုတ်ဘဲ At-Least-Once Delivery + Idempotent Consumer ကို အသုံးပြုသည်။

### 5.6 Outbox Event Data Model

အကြံပြုထားသော Logical Schema -

```sql
CREATE TABLE OutboxEvents
(
    Id              BIGINT IDENTITY(1,1) PRIMARY KEY,
    EventId         UNIQUEIDENTIFIER NOT NULL,
    EventType       NVARCHAR(100) NOT NULL,
    SchemaVersion   INT NOT NULL,
    SourceSystem    NVARCHAR(100) NOT NULL,
    SourceObject    NVARCHAR(200) NOT NULL,
    Operation       NVARCHAR(20) NOT NULL,
    RecordKey       NVARCHAR(500) NOT NULL,
    Payload         NVARCHAR(MAX) NULL,
    CorrelationId   NVARCHAR(100) NULL,
    CreatedAtUtc    DATETIME2 NOT NULL,
    PublishedAtUtc  DATETIME2 NULL,
    Status          NVARCHAR(30) NOT NULL,
    RetryCount      INT NOT NULL DEFAULT 0,
    NextRetryAtUtc  DATETIME2 NULL,
    LastError       NVARCHAR(2000) NULL,
    CONSTRAINT UQ_OutboxEvents_EventId UNIQUE (EventId)
);

CREATE INDEX IX_OutboxEvents_Pending
ON OutboxEvents(Status, NextRetryAtUtc, Id)
WHERE PublishedAtUtc IS NULL;
```

Database Engine အလိုက် Filtered Index၊ Lock Hint နှင့် Identity Syntax များကို ပြင်ဆင်ရမည်။ `Payload` သည် Event Envelope နှင့် Operation အလိုက် လိုအပ်သော Snapshot များကို JSON အဖြစ် သိမ်းဆည်းနိုင်ရမည်။

**Snapshot သိမ်းဆည်းရန် မဖြစ်မနေလိုအပ်သည့် အခြေအနေများ**

- `INSERT` – Record အသစ်ကို Commit လုပ်ပြီးနောက် `after` Snapshot ကို သိမ်းဆည်းရန်။
- `UPDATE` – လုပ်ငန်းလိုအပ်ချက်အရ `before` နှင့် `after` Snapshot နှစ်ခုလုံးကို သိမ်းဆည်းရန်။ အနည်းဆုံး Rule Evaluation အတွက် လိုအပ်သည့် Post-Update Value များကို ရရှိနိုင်ရမည်။
- `DELETE` – Delete မလုပ်မီ Record ၏ `before` Snapshot ကို ဖတ်ယူပြီး Outbox Payload ထဲတွင် မဖြစ်မနေ သိမ်းဆည်းရန်။ Delete ပြီးနောက် Target Table မှ Record ကို ပြန်ဖတ်၍ မရနိုင်သောကြောင့် Worker သည် Outbox Snapshot ကို အသုံးပြုရမည်။

Snapshot ထဲတွင် Rule Evaluation အတွက် အတည်ပြုထားသော Column များကိုသာ ထည့်ရမည်။ Sensitive/PII Field များကို Metadata Catalog နှင့် Data Protection Policy အရ Mask/Exclude လုပ်ရမည်။ Snapshot ကို Outbox Payload ထဲတွင် သိမ်းထားခြင်းကြောင့် Event ကို နောက်ကျမှ Consume လုပ်သည့်အခါတွင်လည်း Event ဖြစ်ပွားချိန်က Data ကို ပြန်လည်အသုံးပြုနိုင်သည်။

### 5.7 Standard Data Change Event Contract

`DataObjectChanged` Event တွင် Operation အလိုက် Snapshot ပါဝင်ရမည်။ `before` နှင့် `after` သည် Record ၏ Event ဖြစ်ပွားချိန်က Value များကို ကိုယ်စားပြုသည်။

```json
{
  "eventId": "7f0f3a1e-6c24-4d5e-8b11-123456789abc",
  "eventType": "DataObjectChanged",
  "schemaVersion": 2,
  "sourceSystem": "CORE_BANKING",
  "sourceObject": "Accounts",
  "operation": "DELETE",
  "recordKey": {
    "AccountId": "ACC-10001"
  },
  "changedColumns": [
    "AccountId",
    "CustomerId",
    "Status"
  ],
  "before": {
    "AccountId": "ACC-10001",
    "CustomerId": "CUS-001",
    "Status": "Active",
    "RiskLevel": "HIGH"
  },
  "after": null,
  "evaluationPolicy": "EvaluateAsRealTime",
  "importJobId": null,
  "correlationId": "corr-12345",
  "occurredAtUtc": "2026-12-08T03:00:00Z"
}
```

Operation အလိုက် Snapshot သတ်မှတ်ချက် -

| Operation | `before` | `after` | အသုံးပြုမည့် Evaluation Data |
|---|---|---|---|
| INSERT | `null` | မဖြစ်မနေ ပါဝင်ရမည် | `after` |
| UPDATE | လိုအပ်ချက်အရ ပါဝင်ရမည် | မဖြစ်မနေ ပါဝင်ရမည် | ပုံမှန်အားဖြင့် `after`; Change Detection လိုအပ်ပါက `before` နှင့် `after` နှစ်ခုလုံး |
| DELETE | မဖြစ်မနေ ပါဝင်ရမည် | `null` | `before` |

Contract Rules -

- `eventId` သည် Unique ဖြစ်ရမည်။
- `operation` သည် `INSERT`, `UPDATE`, `DELETE` တို့အနက် တစ်ခုဖြစ်ရမည်။
- `recordKey` သည် Evaluation Target ကို သီးခြားသတ်မှတ်နိုင်ရမည်။
- `changedColumns` သည် Application က သိရှိထားသော ပြောင်းလဲသည့် Column များကိုသာ ထည့်ရမည်။
- `INSERT` Event တွင် `after` Snapshot မဖြစ်မနေ ပါရမည်။
- `UPDATE` Event တွင် `after` Snapshot မဖြစ်မနေ ပါရမည်။ Before/After Comparison လိုအပ်သည့် Rule များအတွက် `before` ကိုပါ ထည့်ရမည်။
- `DELETE` Event တွင် Delete မလုပ်မီ ဖတ်ယူထားသော `before` Snapshot မဖြစ်မနေ ပါရမည်။ `after` သည် `null` ဖြစ်ရမည်။
- `before`/`after` Snapshot များတွင် Rule Evaluation အတွက် ခွင့်ပြုထားသော Field များကိုသာ ထည့်ရမည်။ Sensitive Data များကို Policy အရ Mask/Exclude လုပ်ရမည်။
- `evaluationPolicy` ဖြင့် Import Event ကို Run လုပ်မည်/မလုပ်မည် ဆုံးဖြတ်နိုင်ရမည်။
- `importJobId` သည် CSV Import မှလာသော Event များကို Trace လုပ်ရန် အသုံးပြုရမည်။
- Snapshot ပါဝင်လာသောကြောင့် Contract ပြောင်းလဲမှုကို `schemaVersion` ဖြင့် ထိန်းချုပ်ပြီး Consumer Compatibility စစ်ဆေးရမည်။

### 5.7.1 DELETE အတွက် Before Snapshot ဖမ်းယူပုံ

DELETE Event ကို ဖန်တီးရာတွင် Record ကို အရင်ဖျက်ပြီးမှ Outbox ကို ရေးသားခြင်း မပြုရပါ။ Record ဖျက်ပြီးသွားပါက Database မှ မူလ Value များကို ပြန်လည်ရယူရန် မဖြစ်နိုင်တော့ပါ။

အောက်ပါ Operation များကို Database Transaction တစ်ခုတည်းအတွင်း ဆောင်ရွက်ရမည်။

```text
BEGIN TRANSACTION

1. DELETE လုပ်မည့် Record ကို Primary Key ဖြင့် ဖတ်ပါ။
2. Rule Evaluation အတွက် ခွင့်ပြုထားသော Column များကို Before Snapshot အဖြစ် ယူပါ။
3. Target Table မှ Record ကို DELETE လုပ်ပါ။
4. Operation = DELETE နှင့် before = Snapshot ပါသော Outbox Event ကို INSERT လုပ်ပါ။
5. Transaction ကို COMMIT လုပ်ပါ။

COMMIT
```

ဥပမာ SQL ပုံစံ (Database Engine အလိုက် Locking Syntax ကို ပြင်ဆင်ရန်) -

```sql
BEGIN TRANSACTION;

-- 1. Capture the record before deleting it.
SELECT
    AccountId,
    CustomerId,
    Status,
    RiskLevel
INTO #BeforeDelete
FROM dbo.Accounts
WHERE AccountId = @AccountId;

-- 2. Delete the target record.
DELETE FROM dbo.Accounts
WHERE AccountId = @AccountId;

-- 3. Persist the DELETE event and its before snapshot
--    in the same transaction.
INSERT INTO dbo.OutboxEvents
(
    EventId,
    EventType,
    SchemaVersion,
    SourceSystem,
    SourceObject,
    Operation,
    RecordKey,
    Payload,
    CreatedAtUtc,
    Status
)
SELECT
    @EventId,
    N'DataObjectChanged',
    2,
    N'CORE_BANKING',
    N'Accounts',
    N'DELETE',
    @RecordKey,
    @PayloadContainingBeforeSnapshot,
    SYSUTCDATETIME(),
    N'Pending';

COMMIT TRANSACTION;
```

အထက်ပါ SQL သည် Logical Example ဖြစ်သည်။ Production Implementation တွင် Concurrent Update/Delete များကြောင့် Snapshot နှင့် Delete Result မကွဲလွဲစေရန် သင့်လျော်သော Transaction Isolation/Locking Strategy ကို ရွေးချယ်ရမည်။ Record မရှိတော့ပါက DELETE Event မထုတ်ရ၊ သို့မဟုတ် Business Contract အရ No-Op အဖြစ် မှတ်တမ်းတင်ရမည်။

### 5.7.2 UPDATE အတွက် Before/After Snapshot ဖမ်းယူပုံ

UPDATE အတွက် Before/After Value နှစ်မျိုးလုံးကို သိမ်းဆည်းထားပါက Rule Engine သည် ပြောင်းလဲမှုမတိုင်မီနှင့် ပြောင်းလဲပြီးနောက် Value များကို နှိုင်းယှဉ်နိုင်သည်။

ဥပမာ -

```json
{
  "operation": "UPDATE",
  "recordKey": {
    "AccountId": "ACC-10001"
  },
  "before": {
    "AccountId": "ACC-10001",
    "Status": "Active",
    "RiskLevel": "MEDIUM"
  },
  "after": {
    "AccountId": "ACC-10001",
    "Status": "Blocked",
    "RiskLevel": "HIGH"
  }
}
```

UPDATE Snapshot များကို Capture လုပ်ရာတွင် `before` သည် Update မလုပ်မီ Value ဖြစ်ပြီး `after` သည် Update ပြီးနောက် Value ဖြစ်ကြောင်း တစ်သမတ်တည်း သတ်မှတ်ရမည်။ Rule Condition သည် ပုံမှန်အားဖြင့် `after` Context ကို စစ်ဆေးနိုင်ပြီး၊ လိုအပ်ပါက `before` နှင့် `after` ကို နှိုင်းယှဉ်သည့် Expression များကို Safe DSL အဖြစ် ပံ့ပိုးနိုင်သည်။

### 5.8 INSERT / UPDATE / DELETE Semantics

| Source Operation | Outbox Event | Snapshot လိုအပ်ချက် | Rule Trigger Operation |
|---|---|---|---|
| Core Banking API မှ Record အသစ် | INSERT | `after` မဖြစ်မနေ | INSERT ကို ရွေးထားသော Rule များ |
| Core Banking API မှ Record ပြင်ဆင် | UPDATE | `after` မဖြစ်မနေ၊ လိုအပ်ပါက `before` ပါ | UPDATE ကို ရွေးထားသော Rule များ |
| CSV မှ Record အသစ် | INSERT | `after` မဖြစ်မနေ | Import Evaluation Policy ခွင့်ပြုပါက INSERT ကို ရွေးထားသော Rule များ |
| CSV မှ Existing Record ပြင်ဆင် | UPDATE | `after` မဖြစ်မနေ၊ လိုအပ်ပါက `before` ပါ | Import Evaluation Policy ခွင့်ပြုပါက UPDATE ကို ရွေးထားသော Rule များ |
| Record ဖျက်ခြင်း | DELETE | `before` မဖြစ်မနေ၊ `after = null` | DELETE ကို ရွေးထားသော Rule များ |

Rule ၏ Trigger Operations သည် Event ထုတ်ပေးသည့် Mechanism မဟုတ်ပါ။ ၎င်းသည် ရရှိလာသော Event များထဲမှ မည်သည့် Operation များကို Rule က လက်ခံမည်ကို သတ်မှတ်သည့် Multi-Select Filter ဖြစ်သည်။

ဥပမာ Rule တစ်ခုတွင် `operations = ["INSERT", "UPDATE", "DELETE"]` ဟု သတ်မှတ်ထားပါက Operation သုံးမျိုးလုံးအတွက် Rule တစ်ခုတည်းကို စစ်ဆေးမည်။ Condition Definition တစ်ခုတည်းနှင့် Action Configuration တစ်ခုတည်းကို မျှဝေသုံးစွဲမည်။ Event Operation သည် ရွေးချယ်ထားသော Operation စာရင်းထဲတွင် မပါဝင်ပါက Rule ကို Execute မလုပ်ပါ။

### 5.9 Applicable Rule Matching

Event ရရှိလာသည့်အခါ အောက်ပါအချက်များအားလုံး ကိုက်ညီသည့် Published Rule များကိုသာ ရွေးချယ်ရမည်။

- Rule သည် Published/Active ဖြစ်ရမည်။
- `ExecutionMode = RealTime` ဖြစ်ရမည်။
- Trigger Object သည် Event Source Object နှင့် Metadata Mapping အရ ကိုက်ညီရမည်။
- Evaluation Level သည် Object Metadata နှင့် ကိုက်ညီရမည်။
- Event Operation သည် Rule ၏ Multi-Select `operations` စာရင်းထဲတွင် ပါဝင်ရမည်။
- Event Evaluation Policy သည် Rule Execution ကို ခွင့်ပြုရမည်။
- Trigger Filter သည် ကိုက်ညီရမည်။

Evaluation Context တည်ဆောက်ရာတွင် Operation အလိုက် Event Snapshot ကို အသုံးပြုရမည်။

- INSERT – `after` Snapshot ကို Record Context အဖြစ် အသုံးပြုရန်။
- UPDATE – ပုံမှန်အားဖြင့် `after` Snapshot ကို အသုံးပြုပြီး Before/After Comparison လိုအပ်ပါက နှစ်ခုလုံးကို Context ထဲသို့ ထည့်ရန်။
- DELETE – Database မှ Record ကို ပြန်ဖတ်ရန် မကြိုးစားဘဲ Outbox ထဲရှိ `before` Snapshot ကို Record Context အဖြစ် အသုံးပြုရန်။

Scheduled Rule များကို Real-Time Event ဖြင့် Execute မလုပ်ရပါ။

### 5.10 Transaction Consistency and Limitations

Transactional Outbox သည် AML Database ထဲရှိ Target Data နှင့် Event Record ကို Atomic ဖြစ်စေသည်။ သို့သော် RabbitMQ Publish နှင့် Rule Evaluation သည် Asynchronous ဖြစ်သောကြောင့် Rule Result သည် Data Commit ပြီးချင်း ချက်ချင်းရမည်ဟု အာမမခံပါ။

Core Banking Transaction ကို AML Rule Result မရမချင်း ခွင့်မပြုလိုသည့် Business Requirement ရှိပါက သီးခြား Synchronous Evaluation API/Decision Flow လိုအပ်သည်။ Outbox Event ကို အသုံးပြုသည့် Flow သည် Post-Commit Asynchronous Evaluation ဖြစ်သည်။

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
| Real-Time Change Event | AML Data Ingestion API/CSV Import Worker မှ Outbox ထုတ်ပေးသော Data Change အခြေပြု Execution Request ဖြစ်သည်။ |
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
| Ingestion Eventing | Outbox Event၊ Publish State၊ Retry နှင့် Delivery Metadata | AML Business Record ၏ Ownership |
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
| RuleTriggerDefinitions | Trigger Configuration (Operations Multi-Select) |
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
| OutboxEvents | Data Change Event၊ Publish State၊ Retry နှင့် Delivery Metadata |
| IngestionRequests | Core Banking API Idempotency နှင့် Request Tracking |
| IngestionBatches | CSV/API Batch Commit နှင့် Processing State |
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
- Outbox Event ကို Target Data နှင့် တူညီသော Database Transaction အတွင်း သိမ်းရမည်။
- Outbox Publisher သည် Publisher Confirm မရမချင်း Event ကို Published ဟု မသတ်မှတ်ရ။
- Consumer သည် Event ID အပေါ် Idempotent ဖြစ်ရမည်။
- Outbox Record နှင့် သက်ဆိုင်ရာ Execution Result ကို တတ်နိုင်သမျှ တူညီသော Local Transaction အတွင်း Commit လုပ်ရမည်။
- Audit Log ကို Append-Only ပုံစံဖြင့် ထိန်းသိမ်းရန် အကြံပြုသည်။

---


## 12. External Data Import, Mapping and Rule API Integration

ဤအပိုင်းတွင် External System များမှ CSV Data များကို AML Database ထဲသို့ Import လုပ်ခြင်း၊ CSV Column များကို Database Table Column များနှင့် Mapping လုပ်ခြင်း၊ လိုအပ်ပါက Table အသစ်ကို အလိုအလျောက် ဖန်တီးခြင်း၊ ရှိပြီးသား Table ထဲသို့ Data အသစ်ထည့်ခြင်း သို့မဟုတ် ရှိပြီးသား Data များကို Update လုပ်ခြင်းနှင့် External System များမှ Rule API ID ကို အသုံးပြုပြီး AML Rule များကို Invoke လုပ်ခြင်းတို့ကို သတ်မှတ်ထားသည်။

ဤ Module သည် External Data များကို AML System ထဲသို့ စနစ်တကျ ထည့်သွင်းနိုင်ရန်နှင့် ထို Data များကို AML Rule Engine မှ အသုံးပြုနိုင်ရန် အဓိကတာဝန်ယူရမည်။

### 12.1 Overall Design Objectives

External Data Import and Mapping Module သည် အောက်ပါလုပ်ဆောင်ချက်များကို ပံ့ပိုးရမည်။

1. CSV File Upload လုပ်ခြင်း။
2. CSV Header နှင့် Sample Data များကို Preview ပြသခြင်း။
3. CSV Column များကို Target Database Column များနှင့် Mapping လုပ်ခြင်း။
4. Table အသစ်ဖန်တီးရန် သို့မဟုတ် ရှိပြီးသား Table ကို အသုံးပြုရန် ရွေးချယ်နိုင်ခြင်း။
5. Create New Table Mode တွင် Managed Schema အောက်၌ Table ကို Auto Create လုပ်ခြင်း။
6. Existing Table Mode တွင် ရှိပြီးသား Table ထဲသို့ Insert, Update သို့မဟုတ် Upsert လုပ်ခြင်း။
7. Primary Key နှင့် Unique Key များကို သတ်မှတ်ခြင်း။
8. CSV Data များကို Staging Table ထဲသို့ ယာယီသိမ်းဆည်းပြီး Validation လုပ်ခြင်း။
9. Table များအကြား Relationship များ သတ်မှတ်ခြင်း။
10. Import Job Status နှင့် Import Result များကို စောင့်ကြည့်နိုင်ခြင်း။
11. Data Change များအတွက် Transactional Outbox Event များ ထုတ်ပေးခြင်း။
12. Mapping Metadata များကို Rule Metadata Catalog နှင့် ချိတ်ဆက်ခြင်း။
13. Approved Data Object များကို Rule Builder တွင် အသုံးပြုနိုင်စေခြင်း။
14. External System များမှ Rule API ID ဖြင့် Rule Evaluation ပြုလုပ်နိုင်ခြင်း။

### 12.2 CSV Import Architecture

CSV Import တွင် အဓိက Target Mode နှစ်မျိုးကို ပံ့ပိုးရမည်။

| Target Mode | ရည်ရွယ်ချက် | လုပ်ဆောင်ချက် |
|---|---|---|
| Create New Table | AML Database ထဲတွင် သက်ဆိုင်ရာ Data Table မရှိသေးသည့်အခါ | CSV Mapping နှင့် Schema Definition ကို အခြေခံ၍ Table အသစ် Auto Create လုပ်ပြီး Data Import လုပ်ခြင်း |
| Import to Existing Table | သက်ဆိုင်ရာ Managed Table ရှိပြီးသားဖြစ်သည့်အခါ | ရှိပြီးသား Table ကို ရွေးချယ်ပြီး CSV Data ကို ထို Table ထဲသို့ Import လုပ်ခြင်း |

**အရေးကြီးသော Design Principle**

CSV Upload လုပ်ရုံဖြင့် Database Table ကို ချက်ချင်း Auto Create မလုပ်ရပါ။

အောက်ပါအဆင့်များ ပြီးဆုံးမှသာ Table အသစ်ဖန်တီးခွင့်ပြုရမည်။

1. CSV Upload
2. CSV Preview
3. Target Mode Selection
4. Column Mapping
5. Schema Definition
6. Validation
7. User Confirmation
8. Server-side Table Provisioning

Existing Table Mode တွင် Table အသစ် မဖန်တီးရပါ။ ရှိပြီးသား Approved Managed Table ကိုသာ အသုံးပြုရမည်။

### 12.3 End-to-End CSV Import Flow

```mermaid
flowchart TB
    EXT[External System] --> CSV[CSV File]
    CSV --> UI[Data Import UI]
    UI --> PREVIEW[CSV Preview]
    PREVIEW --> MODE{Select Target Mode}

    MODE -->|Create New Table| DEFINE[Define New Table Schema]
    MODE -->|Existing Table| SELECT[Select Existing Managed Table]

    DEFINE --> MAP[Column Mapping]
    SELECT --> MAP

    MAP --> VALIDATE[Validate Mapping and Data]
    VALIDATE --> DRYRUN[Import Preview / Dry Run]

    DRYRUN --> CONFIRM{User Confirmation}
    CONFIRM -->|Cancel| CANCEL[Cancel Import]
    CONFIRM -->|Confirm| STAGING[Load Staging Data]

    STAGING --> TARGET{Target Mode}

    TARGET -->|Create New Table| PROVISION[Server-side Table Provisioner]
    TARGET -->|Existing Table| CHECK[Check Existing Table Schema and Keys]

    PROVISION --> CREATE[Create Managed Table]
    CREATE --> IMPORT[Import Valid Rows]

    CHECK --> IMPORT

    IMPORT --> MODE2{Import Mode}
    MODE2 -->|Insert Only| INSERT[Insert New Records]
    MODE2 -->|Update Only| UPDATE[Update Existing Records]
    MODE2 -->|Upsert| UPSERT[Insert or Update Records]

    INSERT --> COMMIT[Commit Data and Outbox]
    UPDATE --> COMMIT
    UPSERT --> COMMIT

    COMMIT --> OUTBOX[Transactional Outbox]
    OUTBOX --> MQ[RabbitMQ]
    MQ --> WORKER[Rule Execution Worker]

    CREATE --> META[Metadata Registration]
    META --> APPROVAL[Metadata Validation and Approval]
    APPROVAL --> BUILDER[Rule Builder Availability]

    COMMIT --> SUMMARY[Import Summary and Error Report]
```

#### Flow Explanation

| Step | Component | Description |
|---|---|---|
| 1 | External System | CSV Data ပေးပို့သည့် External Application ဖြစ်သည်။ |
| 2 | CSV Upload | User သည် CSV File ကို Upload လုပ်သည်။ |
| 3 | CSV Preview | CSV Header နှင့် Sample Data များကို ပြသသည်။ |
| 4 | Target Mode | Create New Table သို့မဟုတ် Existing Table ကို ရွေးချယ်သည်။ |
| 5 | Column Mapping | CSV Column များနှင့် Target Table Column များကို Mapping လုပ်သည်။ |
| 6 | Validation | File၊ Schema၊ Data Type၊ Key နှင့် Mapping များကို စစ်ဆေးသည်။ |
| 7 | Dry Run | Import မလုပ်မီ မည်သည့် Row များ Insert/Update/Reject ဖြစ်မည်ကို ခန့်မှန်းပြသသည်။ |
| 8 | User Confirmation | Import ကို အတည်ပြုသည်။ |
| 9 | Staging | CSV Data များကို ယာယီ Staging Storage ထဲသို့ Load လုပ်သည်။ |
| 10 | Provisioning | Create New Table Mode ဖြစ်ပါက Table အသစ်ဖန်တီးသည်။ |
| 11 | Import Processing | Insert/Update/Upsert Mode အတိုင်း Data Import လုပ်သည်။ |
| 12 | Transactional Outbox | Data Change Event များကို Database Transaction နှင့်အတူ သိမ်းဆည်းသည်။ |
| 13 | RabbitMQ | Outbox Event များကို Message Queue မှတစ်ဆင့် ပို့ဆောင်သည်။ |
| 14 | Rule Worker | သက်ဆိုင်ရာ Rule များကို Execute လုပ်သည်။ |
| 15 | Import Summary | Import Result နှင့် Error Report များကို ပြသသည်။ |

### 12.4 Data Import and Mapping UI

Data Import and Mapping UI သည် CSV Upload၊ Table Selection၊ Schema Definition၊ Column Mapping နှင့် Import Configuration များကို စီမံခန့်ခွဲနိုင်ရမည်။

UI တွင် အောက်ပါလုပ်ဆောင်ချက်များ ပါဝင်ရမည်။

#### 12.4.1 CSV Upload

User သည် CSV File ကို Upload လုပ်နိုင်ရမည်။

System သည် Upload ပြီးနောက် အောက်ပါအချက်များကို စစ်ဆေးရမည်။

- File Extension
- MIME Type
- File Size
- File Encoding
- Delimiter
- Header Row
- Column Count
- Row Count
- Empty File
- Malformed CSV
- Duplicate Header

CSV File သည် သတ်မှတ်ထားသော File Size နှင့် Row Count Limit အတွင်း ရှိရမည်။

#### 12.4.2 CSV Preview

Upload ပြီးနောက် CSV Header နှင့် Sample Rows များကို Preview ပြသရမည်။

ဥပမာ -

```csv
ExternalAccountNo,CustomerRef,AccountStatus,OpenDate
EXT-1001,CUS-001,Active,2026-01-15
EXT-1002,CUS-002,Inactive,2026-02-10
EXT-1003,CUS-003,Active,2026-03-05
```

Preview UI တွင် အောက်ပါအချက်များ ပြသရမည်။

- Source Column Name
- Sample Value
- Detected Data Type
- Empty Value Count
- Invalid Value Count
- Duplicate Value Count
- Suggested Target Column
- Mapping Status

System က Data Type ကို အလိုအလျောက် ခန့်မှန်းနိုင်သော်လည်း User အတည်ပြုခြင်းနှင့် Validation မပြီးမချင်း ထို Data Type ကို အတည်ပြုထားသော Schema အဖြစ် မသတ်မှတ်ရပါ။

#### 12.4.3 Target Mode Selection

CSV Preview ပြီးနောက် User သည် Target Mode နှစ်မျိုးထဲမှ တစ်မျိုးကို ရွေးချယ်ရမည်။

**Option A: Create New Table**

AML Database ထဲတွင် သက်ဆိုင်ရာ Table မရှိသေးပါက အသုံးပြုရမည်။

User သည် အောက်ပါအချက်များ သတ်မှတ်နိုင်ရမည်။

- Logical Table Name
- Table Description
- Column Name
- Data Type
- Maximum Length
- Precision and Scale
- Nullable
- Default Value
- Primary Key
- Unique Key
- Relationship
- Sensitive Field Indicator

System သည် Structured Schema Definition ကို အခြေခံ၍ Server-side Table Provisioner မှ Table အသစ်ဖန်တီးပေးရမည်။

**Option B: Import to Existing Table**

AML Database ထဲတွင် သက်ဆိုင်ရာ Managed Table ရှိပြီးသားဖြစ်ပါက အသုံးပြုရမည်။

User သည် Approved Managed Table များထဲမှ Target Table ကို ရွေးချယ်ရမည်။

System သည် Target Table ၏ Column၊ Data Type၊ Primary Key နှင့် Relationship Metadata များကို Metadata Catalog မှ ရယူပြီး Mapping UI တွင် ပြသရမည်။

Existing Table ၏ Schema ကို CSV Import ကြောင့် အလိုအလျောက် ပြောင်းလဲခြင်း မပြုရပါ။

#### 12.4.4 Column Mapping

CSV Source Column များကို Target Table Column များနှင့် Mapping လုပ်ရမည်။

ဥပမာ -

| CSV Source Column | Target Column | Data Type | Required |
|---|---|---|---|
| ExternalAccountNo | ExternalAccountId | VARCHAR(50) | Yes |
| CustomerRef | CustomerReference | VARCHAR(50) | Yes |
| AccountStatus | Status | VARCHAR(20) | Yes |
| OpenDate | OpenedAt | DATE | No |

Mapping UI တွင် -

- Source Column
- Target Column
- Data Type
- Required/Optional
- Transformation
- Default Value
- Validation Status

တို့ကို သတ်မှတ်နိုင်ရမည်။

Mapping Definition ကို Version ဖြင့် သိမ်းဆည်းရမည်။

### 12.5 Managed Table Provisioning

Create New Table Mode အတွက်သာ Managed Table Provisioning ကို ဆောင်ရွက်ရမည်။

AML Core Table နှင့် Metadata Catalog/System Table များကို CSV Import UI မှ Dynamic Create မလုပ်ရပါ။

User သည် Database Table ကို တိုက်ရိုက်ဖန်တီးခြင်းမဟုတ်ဘဲ UI မှ Structured Schema Definition ကို ပေးပို့ရမည်။

Server-side Table Provisioner သည် Schema Definition ကို Validate လုပ်ပြီး Managed Schema အောက်တွင် Table အသစ် ဖန်တီးရမည်။

#### 12.5.1 Provisioning Flow

```mermaid
flowchart TB
    A[CSV Upload] --> B[Preview CSV]
    B --> C[Select Create New Table]
    C --> D[Define Table Schema]
    D --> E[User Confirmation]
    E --> F[Schema Validation]

    F --> G{Validation Passed?}
    G -->|No| H[Show Validation Errors]
    H --> D

    G -->|Yes| I[Server-side Table Provisioner]
    I --> J[Create Table in Managed Schema]
    J --> K[Register Managed Data Object]
    K --> L[Register Metadata Catalog]
    L --> M[Import CSV Data]
    M --> N[Metadata Validation and Approval]
    N --> O[Rule Builder Availability]
```

#### 12.5.2 Provisioning Security Rules

1. Table များကို AML Database အတွင်းရှိ သတ်မှတ်ထားသော `Managed Schema` အောက်တွင်သာ ဖန်တီးရမည်။
2. User သည် Database Connection အသစ် သို့မဟုတ် External Database Connection ကို တိုက်ရိုက် သတ်မှတ်ခွင့်မရှိရပါ။
3. User သည် Arbitrary SQL/DDL Execute လုပ်ခွင့်မရှိရပါ။
4. Table Creation ကို Server-side Table Provisioner ကသာ ဆောင်ရွက်ရမည်။
5. Table Name နှင့် Column Name များကို Naming Policy ဖြင့် Validate လုပ်ရမည်။
6. Supported Data Type Allowlist ကိုသာ အသုံးပြုခွင့်ပြုရမည်။
7. Column Count၊ String Length၊ Precision နှင့် Scale များကို ကန့်သတ်ရမည်။
8. Primary Key သတ်မှတ်ခြင်းကို မဖြစ်မနေ လိုအပ်စေရမည်။
9. Relationship သတ်မှတ်ပါက Parent/Child Key Data Type ကိုက်ညီမှု စစ်ဆေးရမည်။
10. Table ဖန်တီးပြီးနောက် Provisioning State နှင့် Schema Version ကို Registry တွင် မှတ်တမ်းတင်ရမည်။
11. Provisioning မအောင်မြင်ပါက Partial Table နှင့် Metadata Registration များကို Cleanup/Recovery လုပ်နိုင်ရမည်။
12. Table အသစ်ကို Rule Builder တွင် ချက်ချင်းမပြသဘဲ Metadata Validation နှင့် Approval ပြီးမှသာ အသုံးပြုခွင့်ပေးရမည်။

#### 12.5.3 Provisioning State

Managed Data Object တစ်ခုစီအတွက် အောက်ပါ State များကို ထိန်းသိမ်းနိုင်ရမည်။

| State | Description |
|---|---|
| Draft | Schema Definition ကို ပြင်ဆင်နေဆဲ |
| Validating | Schema Validation ပြုလုပ်နေဆဲ |
| Provisioning | Physical Database Table ဖန်တီးနေဆဲ |
| Provisioned | Table ဖန်တီးပြီးဖြစ်သည် |
| Importing | Initial CSV Data Import လုပ်နေဆဲ |
| PendingApproval | Metadata Approval စောင့်ဆိုင်းနေသည် |
| Approved | Rule Builder တွင် အသုံးပြုခွင့်ရပြီ |
| Failed | Provisioning သို့မဟုတ် Import Failed |
| Deprecated | အသစ်အသုံးပြုခြင်းကို ရပ်ဆိုင်းထားသည် |

### 12.6 Existing Table Import

Import to Existing Table Mode တွင် Table Provisioner က Table အသစ် မဖန်တီးရပါ။

User သည် Metadata Catalog တွင် Register လုပ်ပြီး အသုံးပြုခွင့်ရှိသော Managed Table များကိုသာ ရွေးချယ်နိုင်ရမည်။

Existing Table Import တွင် -

1. Target Table ရွေးချယ်ရန်။
2. CSV Column Mapping လုပ်ရန်။
3. Target Column Data Type စစ်ဆေးရန်။
4. Primary Key/Unique Key သတ်မှတ်ရန်။
5. Import Mode ရွေးချယ်ရန်။
6. Duplicate Key စစ်ဆေးရန်။
7. Dry Run/Preview လုပ်ရန်။
8. User Confirmation ပြီးမှ Import လုပ်ရန်။

Existing Table ၏ Physical Schema ကို CSV Header ကြောင့် အလိုအလျောက် ပြောင်းလဲခြင်း မပြုရပါ။

CSV ထဲတွင် Target Table ၌ မရှိသော Column ပါလာပါက Mapping Error ပြရမည်။

Schema Change လိုအပ်ပါက သီးခြား Schema Change Approval Process ဖြင့် ဆောင်ရွက်ရမည်။

### 12.7 Import Mode: Insert, Update and Upsert

Existing Table ထဲသို့ CSV Import လုပ်ရာတွင် Data Operation သုံးမျိုးကို ပံ့ပိုးရမည်။

| Import Mode | Description | Key ရှိပြီးသား | Key မရှိသေး |
|---|---|---|---|
| Insert Only | Data အသစ်သာ ထည့်သွင်းသည်။ | Duplicate Key Error | INSERT |
| Update Only | ရှိပြီးသား Record ကိုသာ ပြင်ဆင်သည်။ | UPDATE | Reject |
| Upsert | Insert နှင့် Update နှစ်မျိုးလုံး လုပ်ဆောင်သည်။ | UPDATE | INSERT |

#### 12.7.1 Primary Key and Unique Key

Existing Table Import တွင် Record တစ်ခုချင်းစီကို ခွဲခြားနိုင်ရန် Primary Key သို့မဟုတ် Approved Unique Key ကို အသုံးပြုရမည်။

ဥပမာ -

`ExternalAccounts`

| ExternalAccountId | CustomerReference | Status |
|---|---|---|
| EXT-1001 | CUS-001 | Active |
| EXT-1002 | CUS-002 | Inactive |

`ExternalAccountId` ကို Primary Key အဖြစ် သတ်မှတ်ထားပါက CSV Import တွင် ထို Key ဖြင့် Record ရှိ/မရှိ စစ်ဆေးရမည်။

Composite Key အသုံးပြုပါက Key Column အားလုံးကို Mapping နှင့် Validation တွင် သတ်မှတ်ရမည်။

#### 12.7.2 Insert Only

Insert Only တွင် CSV Row တစ်ခုစီကို Record အသစ်အဖြစ် ထည့်သွင်းရမည်။

- Target Table ထဲတွင် Key ရှိပြီးသားဆိုပါက Duplicate Error ပြရမည်။
- ရှိပြီးသား Record ကို Update မလုပ်ရပါ။
- Key အသစ်ဖြစ်ပါက INSERT လုပ်ရမည်။

#### 12.7.3 Update Only

Update Only တွင် Target Table ထဲ၌ ရှိပြီးသား Record များကိုသာ ပြင်ဆင်ရမည်။

- Key ရှိပါက သတ်မှတ်ထားသော Column များကို Update လုပ်ရမည်။
- Key မရှိပါက Record Not Found အဖြစ် Reject လုပ်ရမည်။
- Record အသစ်ကို INSERT မလုပ်ရပါ။

#### 12.7.4 Upsert

Upsert သည် Insert နှင့် Update ကို ပေါင်းစပ်ထားသော Mode ဖြစ်သည်။

- Key ရှိပြီးသားဆိုပါက UPDATE လုပ်ရမည်။
- Key မရှိသေးပါက INSERT လုပ်ရမည်။
- Data မပြောင်းလဲပါက Unchanged အဖြစ် သတ်မှတ်နိုင်ရမည်။
- CSV ထဲတွင် မပါသော Database Record များကို အလိုအလျောက် DELETE မလုပ်ရပါ။

ဥပမာ -

CSV File:

```csv
ExternalAccountId,CustomerReference,Status
EXT-1001,CUS-001,Inactive
EXT-1003,CUS-003,Active
```

Import Configuration:

```json
{
  "targetMode": "ExistingTable",
  "targetObjectId": "OBJ-EXT-ACCOUNT-001",
  "importMode": "Upsert",
  "matchKey": [
    "ExternalAccountId"
  ]
}
```

Import Result:

| ExternalAccountId | CustomerReference | Status | Result |
|---|---|---|---|
| EXT-1001 | CUS-001 | Inactive | Updated |
| EXT-1002 | CUS-002 | Inactive | Unchanged |
| EXT-1003 | CUS-003 | Active | Inserted |

#### 12.7.5 Update Column Selection

Update လုပ်ရာတွင် Primary Key ကို Update မလုပ်ရပါ။

User သည် Update လုပ်ခွင့်ရှိသော Column များကို သတ်မှတ်နိုင်ရမည်။

ဥပမာ -

```json
{
  "importMode": "Upsert",
  "matchKey": [
    "ExternalAccountId"
  ],
  "updateColumns": [
    "CustomerReference",
    "Status"
  ]
}
```

System သည် Key Column၊ System-managed Column နှင့် Update Permission မရှိသော Column များကို Update လုပ်ခွင့်မပြုရပါ။

#### 12.7.6 NULL and Blank Value Handling

CSV Import တွင် Blank Value နှင့် NULL Value ကို သီးခြားသတ်မှတ်ရမည်။

| CSV Value | Meaning | Handling |
|---|---|---|
| `ABC` | Actual Value | Value အဖြစ် သိမ်းဆည်းရန် |
| Empty String | Blank Value | Mapping Policy အတိုင်း ဆောင်ရွက်ရန် |
| `NULL` | Explicit NULL (သတ်မှတ်ထားပါက) | Database NULL အဖြစ် သိမ်းဆည်းရန် |
| Missing Column | Column မပါဝင်ခြင်း | Default/Skip Policy အတိုင်း ဆောင်ရွက်ရန် |

Update လုပ်ရာတွင် Blank Value ကြောင့် ရှိပြီးသား Data ကို မတော်တဆ ဖျက်မိခြင်းမဖြစ်စေရန် Policy သတ်မှတ်ရမည်။

အကြံပြုထားသော Policy များ -

- `IgnoreBlank`: Blank ဖြစ်ပါက ရှိပြီးသား Value ကို မပြောင်းလဲရန်။
- `SetNull`: Explicit NULL ကို Database NULL အဖြစ် သတ်မှတ်ရန်။
- `UseDefault`: Column Default Value ကို အသုံးပြုရန်။
- `RejectBlank`: Required Column တွင် Blank ဖြစ်ပါက Reject လုပ်ရန်။

#### 12.7.7 Duplicate Key Handling

CSV File တစ်ခုတည်းအတွင်း Primary Key တူညီသော Row များ ပါဝင်နိုင်သည်။

ထိုအခြေအနေကို Import မလုပ်မီ စစ်ဆေးရမည်။

| Duplicate Policy | Description |
|---|---|
| Reject Duplicates | Duplicate Key ပါသော Row များကို Reject လုပ်ရန် |
| Keep First | ပထမဆုံး Row ကိုသာ လက်ခံရန် |
| Keep Last | နောက်ဆုံး Row ကိုသာ လက်ခံရန် |
| Manual Resolution | User ကို Duplicate Row များ ရွေးချယ်ဖြေရှင်းစေရန် |

Default အနေဖြင့် `Reject Duplicates` ကို အသုံးပြုရန် အကြံပြုသည်။

Database ထဲတွင် Concurrent Import ကြောင့် Duplicate Key ဖြစ်နိုင်သည့်အတွက် Database Unique Constraint ကိုလည်း မဖြစ်မနေ အသုံးပြုရမည်။

### 12.8 Import Preview and Dry Run

Import မလုပ်မီ User သည် Dry Run ပြုလုပ်နိုင်ရမည်။

Dry Run သည် Database Target Table ကို ပြောင်းလဲခြင်းမရှိဘဲ Import Result ကို ကြိုတင်တွက်ချက်ပြသည့် Process ဖြစ်သည်။

Dry Run တွင် အောက်ပါအချက်များ ပြသရမည်။

- Total Rows
- Valid Rows
- Invalid Rows
- Expected Inserted Rows
- Expected Updated Rows
- Expected Unchanged Rows
- Duplicate Key Rows
- Rejected Rows
- Schema Validation Errors
- Relationship Validation Errors

ဥပမာ -

| Result Type | Count |
|---|---:|
| Total Rows | 1,000 |
| Valid Rows | 970 |
| Expected Inserted | 300 |
| Expected Updated | 600 |
| Expected Unchanged | 70 |
| Rejected Rows | 30 |

Dry Run Result သည် အချိန်နှင့်အမျှ Database Data ပြောင်းလဲနိုင်သောကြောင့် Preview ပြီး Import အတည်ပြုသည့်အချိန်တွင် Key နှင့် Constraint များကို ထပ်မံစစ်ဆေးရမည်။

### 12.9 CSV Data Validation and Transformation

CSV Data များကို Target Table ထဲသို့ မထည့်မီ Validation လုပ်ရမည်။

#### 12.9.1 File Validation

- File Format
- File Size
- File Encoding
- Delimiter
- Header
- Row Count
- Column Count
- Empty File
- Malformed CSV
- Duplicate Header

#### 12.9.2 Column Validation

- Data Type
- Maximum Length
- Decimal Precision
- Date Format
- Required/Nullable
- Default Value
- Allowed Value
- Sensitive Field Policy

#### 12.9.3 Row Validation

- Primary Key
- Unique Key
- Duplicate Key
- Required Field
- Invalid Value
- Relationship Integrity
- Business Validation Rule

#### 12.9.4 Data Transformation

Mapping UI တွင် ခွင့်ပြုထားသော Transformation များကိုသာ အသုံးပြုခွင့်ပြုရမည်။

ဥပမာ -

- Trim Whitespace
- Uppercase
- Lowercase
- Date Format Conversion
- Decimal Conversion
- Default Value Assignment
- Approved Lookup Mapping

User ပေးပို့သော Arbitrary Script၊ SQL သို့မဟုတ် Executable Code များကို Import အတွင်း Execute မလုပ်ရပါ။

### 12.10 Staging and Batch Processing

CSV Data များကို Target Table ထဲသို့ တိုက်ရိုက် Insert မလုပ်ဘဲ Staging Process ကို အသုံးပြုရန် အကြံပြုသည်။

Staging သည် CSV Data များကို Target Table ထဲသို့ မထည့်မီ ယာယီသိမ်းဆည်းပြီး Validation နှင့် Duplicate Check ပြုလုပ်သည့်နေရာဖြစ်သည်။

```mermaid
flowchart TB
    A[CSV Upload] --> B[Create Import Job]
    B --> C[File Validation]
    C --> D[Load Staging]
    D --> E[Column and Row Validation]
    E --> F[Duplicate Key Check]
    F --> G[Dry Run]
    G --> H{User Confirmed?}

    H -->|No| I[Cancel Job]
    H -->|Yes| J[Process Valid Rows]

    J --> K[Batch Transaction]
    K --> L[Insert / Update / Upsert]
    L --> M[Create Outbox Events]
    M --> N[Commit Batch]
    N --> O[Update Import Summary]
```

#### 12.10.1 Batch Processing Rules

- CSV Data များကို Configurable Batch Size ဖြင့် Process လုပ်ရန်။
- Batch တစ်ခုစီတွင် Transaction Boundary သတ်မှတ်ရန်။
- Batch တစ်ခု၏ Data နှင့် Outbox Event များကို တူညီသော Transaction အတွင်း Commit လုပ်ရန်။
- Batch တစ်ခု Fail ဖြစ်ပါက ထို Batch ကို Rollback လုပ်နိုင်ရမည်။
- Retry လုပ်ရာတွင် အောင်မြင်ပြီးသား Batch များကို ထပ်မံ Process မလုပ်ရပါ။
- Import Job တစ်ခုစီအတွက် Progress နှင့် Batch Status ကို မှတ်တမ်းတင်ရန်။
- Large CSV File များကို Memory ထဲတွင် အားလုံး Load မလုပ်ဘဲ Streaming/Chunk Processing အသုံးပြုရန်။

#### 12.10.2 Partial Import Policy

| Policy | Description |
|---|---|
| Reject Entire File | Row တစ်ခုခု Validation မအောင်မြင်ပါက Import တစ်ခုလုံးကို Reject လုပ်ရန် |
| Import Valid Rows | Validation အောင်မြင်သော Row များကိုသာ Import လုပ်ပြီး Invalid Row များကို Error Report ထုတ်ရန် |

မည်သည့် Policy ကို အသုံးပြုမည်ကို Import Configuration တွင် သတ်မှတ်ရမည်။

Partial Import ဖြစ်ပါက Imported Row နှင့် Rejected Row များကို သီးခြားပြသရမည်။

### 12.11 Import Job Management

CSV Import သည် Large Data များအတွက် အချိန်ကြာနိုင်သည့်အတွက် Asynchronous Job အဖြစ် စီမံခန့်ခွဲရမည်။

Import Job တစ်ခုစီတွင် အောက်ပါအချက်အလက်များ ပါဝင်ရမည်။

| Field | Description |
|---|---|
| ImportJobId | Import Job Unique ID |
| SourceFileId | Upload လုပ်ထားသော CSV File ID |
| MappingId | အသုံးပြုထားသော Mapping ID |
| MappingVersion | Mapping Version |
| TargetMode | CreateNewTable / ExistingTable |
| TargetObjectId | Target Data Object ID |
| ImportMode | InsertOnly / UpdateOnly / Upsert |
| EvaluationMode | Real-Time / Historical / ImportOnly |
| Status | Current Job Status |
| TotalRows | CSV Row အရေအတွက် |
| ProcessedRows | Process လုပ်ပြီးသော Row အရေအတွက် |
| InsertedRows | Insert လုပ်ပြီးသော Row အရေအတွက် |
| UpdatedRows | Update လုပ်ပြီးသော Row အရေအတွက် |
| UnchangedRows | Data မပြောင်းလဲသော Row အရေအတွက် |
| RejectedRows | Reject ဖြစ်သော Row အရေအတွက် |
| CreatedAt | Job Created Time |
| CompletedAt | Job Completed Time |
| CreatedBy | Job စတင်သူ |
| CorrelationId | Request Trace ID |

#### 12.11.1 Import Job Status

| Status | Description |
|---|---|
| Pending | Job စောင့်ဆိုင်းနေသည်။ |
| Validating | File နှင့် Mapping Validation လုပ်နေသည်။ |
| Provisioning | New Table ဖန်တီးနေသည်။ |
| Staging | CSV Data ကို Staging ထဲသို့ Load လုပ်နေသည်။ |
| Importing | Target Table ထဲသို့ Data Import လုပ်နေသည်။ |
| Completed | Import အောင်မြင်စွာ ပြီးဆုံးသည်။ |
| CompletedWithErrors | Valid Row များ Import လုပ်ပြီး Error Row များ ကျန်ရှိသည်။ |
| Failed | Job မအောင်မြင်ပါ။ |
| Cancelled | User သို့မဟုတ် System မှ Cancel လုပ်ထားသည်။ |

### 12.12 Idempotency, Retry and Concurrency

Import Job များကို Retry လုပ်သည့်အခါ Duplicate Data သို့မဟုတ် Duplicate Event မဖြစ်စေရန် Idempotency ကို ပံ့ပိုးရမည်။

#### 12.12.1 Idempotency

- Import Request တစ်ခုစီတွင် Idempotency Key ရှိရမည်။
- Import Job ID ကို သီးခြားသတ်မှတ်ရမည်။
- Batch ID နှင့် Row Key များကို မှတ်တမ်းတင်ရမည်။
- Retry ဖြစ်ပါက အောင်မြင်ပြီးသား Batch များကို ထပ်မံ Insert မလုပ်ရပါ။
- Outbox Event များတွင် Unique Event ID ရှိရမည်။
- Consumer Worker များသည် Duplicate Event ရောက်လာပါက Idempotent Processing လုပ်နိုင်ရမည်။

#### 12.12.2 Concurrent Import

Target Table တစ်ခုတည်းကို Import Job အများအပြားက တစ်ချိန်တည်း Update လုပ်နိုင်သည့်အခြေအနေကို ကိုင်တွယ်ရမည်။

- Database Primary Key/Unique Constraint ကို အသုံးပြုရန်။
- Upsert ကို Database Transaction နှင့် Concurrency-safe Operation အဖြစ် ဆောင်ရွက်ရန်။
- Deadlock ဖြစ်ပါက Controlled Retry ပြုလုပ်ရန်။
- Import Job တစ်ခုစီ၏ Batch Transaction ကို သီးခြားထိန်းသိမ်းရန်။
- လိုအပ်ပါက Target Object အလိုက် Import Lock သို့မဟုတ် Concurrency Policy သတ်မှတ်ရန်။
- Concurrent Update ဖြစ်ပါက Last Write Wins သို့မဟုတ် Version-based Conflict Resolution Policy ကို သတ်မှတ်ရန်။

### 12.13 Transactional Outbox Integration

CSV Import မှ Target Table Data ပြောင်းလဲမှုများသည် AML Rule Engine အတွက် Event Source ဖြစ်နိုင်သည်။

ထို့ကြောင့် Target Data နှင့် Outbox Event ကို တူညီသော Database Transaction အတွင်း Commit လုပ်ရမည်။

```mermaid
sequenceDiagram
    participant UI as Import UI
    participant IW as Import Worker
    participant DB as AML Database
    participant T as Target Table
    participant O as Outbox
    participant P as Outbox Publisher
    participant MQ as RabbitMQ
    participant RW as Rule Worker

    UI->>IW: Start Import Job
    IW->>DB: Begin Transaction
    IW->>T: Insert / Update Records
    IW->>O: Create Data Change Events
    IW->>DB: Commit Transaction

    P->>O: Read Pending Events
    P->>MQ: Publish Events
    MQ-->>P: Publisher Confirm
    P->>O: Mark Published

    MQ->>RW: Deliver Event
    RW->>RW: Resolve and Execute Rules
```

#### 12.13.1 Event Generation Rules

| Data Operation | Event Type | Snapshot |
|---|---|---|
| INSERT | INSERT | After Snapshot |
| UPDATE | UPDATE | Before/After Snapshot |
| DELETE | DELETE | Before Delete Snapshot |

Event Generation Rules:

1. Target Data Commit အောင်မြင်သော Row များအတွက်သာ Event ထုတ်ရမည်။
2. Rejected Row များအတွက် Data Change Event မထုတ်ရပါ။
3. INSERT ဖြစ်ပါက After Snapshot ကို သိမ်းဆည်းရမည်။
4. UPDATE ဖြစ်ပါက Before/After Snapshot ကို သိမ်းဆည်းရမည်။
5. DELETE ဖြစ်ပါက Record မဖျက်မီ Before Snapshot ကို သိမ်းဆည်းရမည်။
6. Upsert တွင် Key ရှိပြီးသားဖြစ်ပါက UPDATE Event ထုတ်ရမည်။
7. Upsert တွင် Key မရှိသေးပါက INSERT Event ထုတ်ရမည်။
8. Data မပြောင်းလဲပါက မလိုအပ်သော UPDATE Event မထုတ်သင့်ပါ။
9. Target Data နှင့် Outbox Event ကို တူညီသော Transaction အတွင်း Commit လုပ်ရမည်။
10. Event Publish Retry ဖြစ်ပါက Duplicate Event မဖြစ်စေရန် Unique Event ID နှင့် Idempotency ကို အသုံးပြုရမည်။

#### 12.13.2 Evaluation Mode

CSV Import မှ Data Change Event များကို Rule Engine သို့ ပို့မည်/မပို့မည်ကို Evaluation Mode ဖြင့် ထိန်းချုပ်ရမည်။

| Evaluation Mode | Description |
|---|---|
| EvaluateAsRealTime | Import မှ Data Change Event များကို Real-Time Rule Execution အတွက် Publish လုပ်ရန် |
| HistoricalBatchReview | Historical Data များကို Batch Review အဖြစ် သီးခြားစစ်ဆေးရန် |
| ImportOnly | Data ကိုသာ Import လုပ်ပြီး Real-Time Rule Event မထုတ်ရန် |

`ImportOnly` သည် Data Import အောင်မြင်သော်လည်း Real-Time Rule Execution Event မထုတ်သည့် Mode ဖြစ်သည်။

`HistoricalBatchReview` သည် Historical Data များကို ပုံမှန် Real-Time Alert များနှင့် ခွဲခြား၍ Batch Review လုပ်ရန် အသုံးပြုသည်။

### 12.14 Replace Dataset Mode

`Replace Dataset` ကို လိုအပ်ပါက သီးခြား Import Mode အဖြစ် ပံ့ပိုးနိုင်သည်။

ဤ Mode သည် CSV ထဲတွင် မပါဝင်တော့သော ရှိပြီးသား Record များကို ဖျက်နိုင်သောကြောင့် Upsert နှင့် မတူညီပါ။

Replace Dataset Mode တွင် -

- CSV ထဲတွင် ပါဝင်သော Key များကို Insert/Update လုပ်ရမည်။
- CSV ထဲတွင် မပါဝင်သော Record များကို သတ်မှတ်ထားသော Scope အတွင်း Delete လုပ်နိုင်သည်။
- Delete မလုပ်မီ Before Snapshot ကို Outbox ထဲတွင် သိမ်းဆည်းရမည်။
- DELETE Event ကို Transactional Outbox မှတစ်ဆင့် Publish လုပ်ရမည်။
- User ၏ သီးခြား Permission နှင့် Confirmation လိုအပ်ရမည်။
- Replace Scope ကို မသတ်မှတ်ဘဲ Entire Table ကို အလိုအလျောက် Replace မလုပ်ရပါ။

Default Import Mode အဖြစ် Replace Dataset ကို မသတ်မှတ်ရပါ။

### 12.15 Relationship Mapping

Mapping UI တွင် Table များအကြား Logical Relationship များကို သတ်မှတ်နိုင်ရမည်။

ဥပမာ -

Customer တစ်ဦးတွင် Account အများအပြားရှိနိုင်ပြီး Account တစ်ခုတွင် Transaction အများအပြားရှိနိုင်သည်။

```mermaid
erDiagram
    CUSTOMERS ||--o{ EXTERNAL_ACCOUNTS : has
    EXTERNAL_ACCOUNTS ||--o{ EXTERNAL_TRANSACTIONS : contains

    CUSTOMERS {
        string CustomerId PK
    }

    EXTERNAL_ACCOUNTS {
        string ExternalAccountId PK
        string CustomerId FK
    }

    EXTERNAL_TRANSACTIONS {
        string ExternalTransactionId PK
        string ExternalAccountId FK
        decimal Amount
    }
```

#### Relationship Metadata

| Field | Description |
|---|---|
| RelationshipId | Relationship Unique ID |
| ParentObjectId | Parent Table/Object |
| ParentColumn | Parent Key Column |
| ChildObjectId | Child Table/Object |
| ChildColumn | Child Reference Column |
| Cardinality | One-to-One / One-to-Many / Many-to-One |
| Required | Relationship မဖြစ်မနေ လိုအပ်ခြင်းရှိ/မရှိ |
| ReferentialPolicy | Parent/Child Relationship Validation Policy |
| Status | Active / Inactive |

Relationship များကို Logical Metadata အဖြစ် သိမ်းဆည်းရမည်။

Rule Builder တွင် Related Table Field များကို ရွေးချယ်နိုင်ပြီး Rule Compiler က Validated Relationship Graph အပေါ်မူတည်၍ Join Plan ထုတ်ပေးရမည်။

User ရေးသားသော Arbitrary JOIN SQL ကို လက်မခံရပါ။

### 12.16 Metadata Catalog Integration

Mapping UI မှ ဖန်တီးထားသော Table၊ Column နှင့် Relationship များကို Rule Metadata Catalog တွင် Register လုပ်ရမည်။

Metadata Catalog တွင် အနည်းဆုံး အောက်ပါအချက်များ ပါဝင်ရမည်။

| Metadata | Description |
|---|---|
| LogicalObjectId | Logical Object Unique ID |
| LogicalObjectName | Rule Builder တွင် ပြသမည့် Object Name |
| PhysicalSchema | Managed Schema |
| PhysicalTable | Actual Database Table |
| MappingId | Mapping Definition ID |
| MappingVersion | Mapping Version |
| SchemaVersion | Physical Schema Version |
| PrimaryKeyDefinition | Primary Key Metadata |
| SupportedOperations | INSERT / UPDATE / DELETE |
| ColumnMetadata | Column Name, Data Type, Nullable |
| SensitiveFieldIndicator | Sensitive Field သတ်မှတ်ချက် |
| RelationshipMetadata | Parent/Child Relationship |
| ProvisioningState | Table Provisioning Status |
| ValidationStatus | Metadata Validation Status |
| ApprovalStatus | Metadata Approval Status |

#### Metadata Availability Rules

- Create New Table Mode တွင် Provisioning အောင်မြင်ပြီး Metadata Registration ပြီးရမည်။
- Metadata Validation နှင့် Approval မပြီးမချင်း Rule Builder တွင် မပြသရပါ။
- Existing Table Mode တွင် ရှိပြီးသား Metadata Approval ကို စစ်ဆေးရမည်။
- Approved Existing Table တစ်ခုအတွက် CSV Import တစ်ကြိမ်စီတိုင်း Metadata Approval အသစ် မလိုအပ်ပါ။
- Schema Change သို့မဟုတ် Mapping Change ဖြစ်ပါက သက်ဆိုင်ရာ Validation/Approval ပြန်လည်လုပ်ဆောင်ရမည်။
- Data Import အောင်မြင်ခြင်းနှင့် Rule Builder Availability သည် သီးခြားအခြေအနေများဖြစ်သည်။

### 12.17 Mapping Versioning and Schema Compatibility

Mapping Definition နှင့် Physical Table Schema များကို Version ဖြင့် ထိန်းသိမ်းရမည်။

အောက်ပါအချက်များကို Version Control လုပ်ရမည်။

- Mapping Definition
- Column Mapping
- Data Type
- Primary Key Definition
- Relationship Definition
- Physical Schema
- Schema Version
- Approval Status

Published Rule များသည် အသုံးပြုထားသော Metadata/Schema Version ကို Reference လုပ်ရမည်။

Schema Change မလုပ်မီ အသုံးပြုနေသော Published Rule များအပေါ် Impact Analysis လုပ်ရမည်။

Column Rename၊ Drop၊ Data Type Change နှင့် Primary Key Change များကို Controlled Migration Process ဖြင့်သာ ဆောင်ရွက်ရမည်။

### 12.18 External Rule API Integration

Rule Create/Publish လုပ်ပြီးနောက် External System မှ အသုံးပြုရန် Stable `Rule API ID` တစ်ခု Generate လုပ်ပေးရမည်။

Rule API ID သည် External Integration အတွက် Public Identifier ဖြစ်ပြီး Authentication Secret မဟုတ်ပါ။

Rule API ID သည် Rule Version အသစ် Publish လုပ်သော်လည်း မပြောင်းလဲသင့်ပါ။

External System သည် Rule API ID ကို အသုံးပြုပြီး AML Rule ကို Invoke လုပ်နိုင်ရမည်။

#### 12.18.1 Rule API Flow

```mermaid
sequenceDiagram
    participant EXT as External System
    participant API as AML Rule API
    participant REG as Rule API Registry
    participant ENG as Rule Execution Engine
    participant DB as AML Database

    EXT->>API: Evaluate using RuleApiId and Target Key
    API->>API: Authenticate and Authorize Caller
    API->>REG: Resolve RuleApiId
    REG-->>API: RuleId and Published Version
    API->>ENG: Evaluation Request
    ENG->>DB: Load Target and Related Data
    DB-->>ENG: Evaluation Context
    ENG->>ENG: Evaluate Trigger and Conditions
    ENG-->>API: Evaluation Result
    API-->>EXT: Matched / NotMatched Result
```

#### 12.18.2 Rule API Request Example

```json
{
  "ruleApiId": "RAPI-01JEXAMPLE8Y6T2K3M4N5P",
  "externalSystemId": "EXT-SYSTEM-01",
  "evaluationTarget": {
    "object": "ExternalAccounts",
    "key": {
      "ExternalAccountId": "EXT-1001"
    }
  },
  "correlationId": "ext-corr-000123",
  "idempotencyKey": "EXT-SYSTEM-01-REQ-000123"
}
```

#### 12.18.3 Rule API Response Example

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

`status` သည် API Request Processing State ဖြစ်ပြီး `matchStatus` သည် Business Rule Evaluation Result ဖြစ်သည်။

Rule API သည် Synchronous နှင့် Asynchronous Evaluation နှစ်မျိုးကို ပံ့ပိုးနိုင်ရမည်။

- Synchronous: သတ်မှတ်ထားသော Timeout အတွင်း ပြီးနိုင်သော Evaluation များအတွက်။
- Asynchronous: ကြာချိန်မသေချာသော သို့မဟုတ် High Volume Evaluation များအတွက်။ Request ID ပြန်ပေးပြီး Result Endpoint သို့မဟုတ် Authenticated Webhook ဖြင့် Result ရယူနိုင်ရမည်။

#### 12.18.4 Rule API Security

- OAuth2 Client Credentials သို့မဟုတ် mTLS ဖြင့် Caller Authentication လုပ်ရန်။
- External System တစ်ခုစီအတွက် သီးခြား Authorization သတ်မှတ်ရန်။
- Rule API ID ကို Secret အဖြစ် မသတ်မှတ်ရန်။
- Rate Limit နှင့် Request Size Limit သတ်မှတ်ရန်။
- Idempotency Key နှင့် Correlation ID အသုံးပြုရန်။
- Request/Response Audit Log ထားရှိရန်။
- Sensitive Data များကို API Response တွင် မလိုအပ်ဘဲ မထည့်သွင်းရန်။
- Caller တစ်ခုသည် ခွင့်ပြုထားသော Rule များကိုသာ Invoke လုပ်နိုင်ရန်။

### 12.19 API Endpoints

#### 12.19.1 CSV Import APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/data-imports` | CSV Upload နှင့် Import Job ဖန်တီးရန် |
| GET | `/api/data-imports/{jobId}` | Import Job Status ရယူရန် |
| GET | `/api/data-imports/{jobId}/summary` | Import Summary ရယူရန် |
| GET | `/api/data-imports/{jobId}/errors` | Rejected Row/Error ရယူရန် |
| POST | `/api/data-imports/{jobId}/dry-run` | Import Dry Run ပြုလုပ်ရန် |
| POST | `/api/data-imports/{jobId}/confirm` | Import အတည်ပြုရန် |
| POST | `/api/data-imports/{jobId}/cancel` | Import Job Cancel လုပ်ရန် |
| POST | `/api/data-imports/{jobId}/retry` | Retry ခွင့်ပြုထားသော Failed Batch များကို ပြန်လုပ်ရန် |

#### 12.19.2 Mapping APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/data-mappings` | Mapping Definition ဖန်တီးရန် |
| GET | `/api/data-mappings/{mappingId}` | Mapping Detail ရယူရန် |
| PUT | `/api/data-mappings/{mappingId}` | Draft Mapping ပြင်ဆင်ရန် |
| POST | `/api/data-mappings/{mappingId}/validate` | Mapping Validation လုပ်ရန် |
| POST | `/api/data-mappings/{mappingId}/provision` | New Table Provisioning စတင်ရန် |
| POST | `/api/data-mappings/{mappingId}/imports` | Mapping ဖြင့် CSV Import စတင်ရန် |
| GET | `/api/data-mappings/{mappingId}/versions` | Mapping Version များ ရယူရန် |

#### 12.19.3 Data Object APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/data-objects` | Approved Data Object များ ရယူရန် |
| GET | `/api/data-objects/{objectId}` | Data Object Detail ရယူရန် |
| GET | `/api/data-objects/{objectId}/fields` | Approved Field များ ရယူရန် |
| GET | `/api/data-objects/{objectId}/relationships` | Relationship များ ရယူရန် |

#### 12.19.4 Rule API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/rule-evaluations` | Rule API ID ဖြင့် Rule Evaluation လုပ်ရန် |
| GET | `/api/rule-evaluations/{requestId}` | Asynchronous Evaluation Result ရယူရန် |
| POST | `/api/rule-api-registrations` | External Rule API Registration ဖန်တီးရန် |
| GET | `/api/rule-api-registrations/{ruleApiId}` | Rule API Registration Detail ရယူရန် |

### 12.20 CSV Import API Request Examples

#### 12.20.1 Create New Table

```json
{
  "sourceFormat": "CSV",
  "targetMode": "CreateNewTable",
  "targetDefinition": {
    "objectName": "ExternalAccounts",
    "description": "External Account Data",
    "primaryKey": [
      "ExternalAccountId"
    ],
    "columns": [
      {
        "name": "ExternalAccountId",
        "dataType": "String",
        "maxLength": 50,
        "nullable": false
      },
      {
        "name": "CustomerReference",
        "dataType": "String",
        "maxLength": 50,
        "nullable": false
      },
      {
        "name": "Status",
        "dataType": "String",
        "maxLength": 20,
        "nullable": false
      },
      {
        "name": "OpenedAt",
        "dataType": "Date",
        "nullable": true
      }
    ]
  },
  "mapping": [
    {
      "sourceColumn": "ExternalAccountNo",
      "targetColumn": "ExternalAccountId"
    },
    {
      "sourceColumn": "CustomerRef",
      "targetColumn": "CustomerReference"
    },
    {
      "sourceColumn": "AccountStatus",
      "targetColumn": "Status"
    },
    {
      "sourceColumn": "OpenDate",
      "targetColumn": "OpenedAt"
    }
  ],
  "evaluationMode": "ImportOnly",
  "validationPolicy": "RejectEntireFile",
  "idempotencyKey": "IMPORT-EXT-ACCOUNT-001"
}
```

ဤ Request တွင် Physical Database Schema/Table Name ကို User က တိုက်ရိုက် မသတ်မှတ်ရပါ။ Backend က Managed Schema နှင့် Table Naming Policy အတိုင်း Physical Table Name ကို သတ်မှတ်ပေးရမည်။

#### 12.20.2 Import to Existing Table

```json
{
  "sourceFormat": "CSV",
  "targetMode": "ExistingTable",
  "targetObjectId": "OBJ-EXT-ACCOUNT-001",
  "mappingId": "MAP-EXT-ACCOUNT-001",
  "importMode": "Upsert",
  "matchKey": [
    "ExternalAccountId"
  ],
  "updateColumns": [
    "CustomerReference",
    "Status"
  ],
  "blankValuePolicy": "IgnoreBlank",
  "duplicateKeyPolicy": "RejectDuplicates",
  "evaluationMode": "EvaluateAsRealTime",
  "validationPolicy": "ImportValidRows",
  "idempotencyKey": "IMPORT-EXT-ACCOUNT-002"
}
```

ဤ Request တွင် Target Table ကို Physical Table Name ဖြင့် မရွေးချယ်ဘဲ Approved `targetObjectId` ဖြင့် Resolve လုပ်ရမည်။

### 12.21 Import Error Handling

Import Process တွင် ဖြစ်ပေါ်လာနိုင်သော Error များကို သီးခြား Error Code များဖြင့် ခွဲခြားသတ်မှတ်ရမည်။

| Error Code | Description |
|---|---|
| IMP-001 | Invalid File Format |
| IMP-002 | File Size Exceeded |
| IMP-003 | Invalid CSV Header |
| IMP-004 | Duplicate CSV Header |
| IMP-005 | Invalid Data Type |
| IMP-006 | Required Field Missing |
| IMP-007 | Primary Key Missing |
| IMP-008 | Duplicate Key |
| IMP-009 | Target Table Not Found |
| IMP-010 | Target Table Not Approved |
| IMP-011 | Column Mapping Failed |
| IMP-012 | Schema Validation Failed |
| IMP-013 | Table Provisioning Failed |
| IMP-014 | Relationship Validation Failed |
| IMP-015 | Database Constraint Violation |
| IMP-016 | Concurrent Import Conflict |
| IMP-017 | Import Transaction Failed |
| IMP-018 | Idempotency Conflict |
| IMP-019 | Import Cancelled |
| IMP-020 | Permission Denied |

Error Report တွင် အောက်ပါအချက်များ ပါဝင်ရမည်။

- Import Job ID
- CSV Row Number
- Source Column
- Target Column
- Error Code
- Error Description
- Error Type
- Retryable/Non-Retryable

Sensitive Data များကို Error Log ထဲတွင် မလိုအပ်ဘဲ မသိမ်းဆည်းရပါ။

### 12.22 Security and Access Control

External Data Import နှင့် Mapping Process တစ်ခုလုံးတွင် Security Boundary ကို ထိန်းသိမ်းရမည်။

#### 12.22.1 Database Security

1. Managed Schema အောက်တွင်သာ Dynamic Table ဖန်တီးရန်။
2. User ကို External Database Connection တိုက်ရိုက် သတ်မှတ်ခွင့်မပြုရန်။
3. Arbitrary SQL/DDL Execute လုပ်ခွင့်မပြုရန်။
4. Table Provisioning ကို Server-side Service မှသာ ဆောင်ရွက်ရန်။
5. Metadata Catalog မှ Approved Object/Column များကိုသာ Runtime တွင် အသုံးပြုရန်။
6. Parameterized Query ကို အသုံးပြုရန်။
7. Physical Table/Column Name များကို Server-side Metadata မှ Resolve လုပ်ရန်။

#### 12.22.2 CSV File Security

- Upload File များကို Malware/Virus Scan ပြုလုပ်ရန်။
- File Extension နှင့် MIME Type ကို စစ်ဆေးရန်။
- Temporary Storage တွင် Encryption ဖြင့် သိမ်းဆည်းရန်။
- File Access ကို Permission ဖြင့် ကန့်သတ်ရန်။
- Retention Policy ပြည့်ပါက Temporary File များကို ဖယ်ရှားရန်။
- CSV Formula Injection အန္တရာယ်ကို ကာကွယ်ရန်။
- Error Report တွင် Sensitive Data များကို Mask လုပ်ရန်။

#### 12.22.3 User Permission

| Permission | Description |
|---|---|
| Import.Upload | CSV Upload လုပ်ခွင့် |
| Import.CreateTable | New Managed Table ဖန်တီးရန် Request လုပ်ခွင့် |
| Import.UseExistingTable | ရှိပြီးသား Managed Table ကို အသုံးပြုခွင့် |
| Import.ConfigureMapping | Mapping Definition ပြင်ဆင်ခွင့် |
| Import.Confirm | Import ကို အတည်ပြုခွင့် |
| Import.Cancel | Import Job Cancel လုပ်ခွင့် |
| Import.ViewResult | Import Summary/Error Report ကြည့်ခွင့် |
| Import.ApproveMetadata | Metadata Approval လုပ်ခွင့် |
| Import.ManageSchema | Schema Change ကို စီမံခန့်ခွဲခွင့် |

Create Table၊ Import Confirm နှင့် Metadata Approval တို့အတွက် Role Separation ထားရှိနိုင်ရမည်။

### 12.23 Audit and Monitoring

အောက်ပါလုပ်ဆောင်ချက်များကို Audit Log တွင် မှတ်တမ်းတင်ရမည်။

- CSV Upload
- Mapping Create/Update
- Mapping Version Change
- Target Mode Selection
- Schema Definition Change
- Table Provisioning
- Import Mode Selection
- Import Confirmation
- Import Execution
- Insert/Update/Reject Result
- Import Retry/Cancel
- Metadata Approval
- Rule API Invocation
- API Authentication Failure

Audit Record တွင် အနည်းဆုံး အောက်ပါအချက်များ ပါဝင်ရမည်။

| Field | Description |
|---|---|
| AuditId | Audit Unique ID |
| UserId | လုပ်ဆောင်သူ |
| Action | လုပ်ဆောင်ချက် |
| TargetObjectId | သက်ဆိုင်ရာ Data Object |
| ImportJobId | Import Job |
| CorrelationId | Request Trace ID |
| Timestamp | လုပ်ဆောင်သည့်အချိန် |
| Result | Success/Failed |
| Client/System | လုပ်ဆောင်သည့် Source |
| Details | သက်ဆိုင်ရာ Metadata |

Monitoring တွင် အောက်ပါ Metric များကို စောင့်ကြည့်ရမည်။

- Import Job Count
- Import Success/Failure Rate
- Total Imported Rows
- Rejected Row Count
- Average Import Duration
- Provisioning Failure Count
- Outbox Pending Event Count
- RabbitMQ Publish Failure Count
- Rule Evaluation Failure Count

### 12.24 Operational and Recovery Requirements

- Import Job တစ်ခုစီတွင် Unique Job ID နှင့် Idempotency Key ရှိရမည်။
- Large CSV File များကို Streaming/Chunk Processing ဖြင့် ဆောင်ရွက်ရန်။
- Batch တစ်ခုစီတွင် Transaction Boundary ရှိရမည်။
- Batch Retry လုပ်ရာတွင် Duplicate Data/Event မဖြစ်စေရန်။
- Table Provisioning Failure ဖြစ်ပါက Partial Table/Metadata များကို Cleanup သို့မဟုတ် Recovery လုပ်နိုင်ရမည်။
- Database Failure ဖြစ်ပါက Transaction Rollback လုပ်ရမည်။
- RabbitMQ Failure ဖြစ်ပါက Outbox Event များကို Pending အဖြစ် ထားရှိပြီး Retry လုပ်ရမည်။
- Import Job Cancel လုပ်ပါက လက်ရှိလုပ်ဆောင်နေသော Batch ကို Safe Boundary တွင် ရပ်တန့်ရမည်။
- Import Result နှင့် Error Report များကို Job အလိုက် ပြန်လည်ရယူနိုင်ရမည်။
- Completed Batch များကို Retry လုပ်သည့်အခါ ထပ်မံ Execute မဖြစ်စေရန် Batch Checkpoint ထားရှိရမည်။

### 12.25 Key Design Decisions

ဤ Section အတွက် အောက်ပါ Design Decision များကို အတည်ပြုထားရမည်။

| No. | Design Area | Decision |
|---|---|---|
| 1 | CSV Upload | CSV Upload ပြီးနောက် Preview ပြသရမည်။ |
| 2 | Target Mode | Create New Table နှင့် Import to Existing Table နှစ်မျိုး ပံ့ပိုးရမည်။ |
| 3 | Auto Table Creation | User Confirmation နှင့် Schema Validation ပြီးမှ Server-side Provisioner က Table ဖန်တီးရမည်။ |
| 4 | Table Location | Managed Schema အောက်တွင်သာ Table ဖန်တီးရမည်။ |
| 5 | Existing Table | Approved Managed Table များကိုသာ ရွေးချယ်နိုင်ရမည်။ |
| 6 | Import Mode | Insert Only၊ Update Only နှင့် Upsert ပံ့ပိုးရမည်။ |
| 7 | Primary Key | Stable Primary Key/Unique Key မဖြစ်မနေ သတ်မှတ်ရမည်။ |
| 8 | Duplicate Key | CSV Duplicate Key နှင့် Database Unique Constraint ကို စစ်ဆေးရမည်။ |
| 9 | NULL Handling | Blank၊ NULL၊ Default Value နှင့် Missing Column Policy သတ်မှတ်ရမည်။ |
| 10 | Update Columns | Update လုပ်ခွင့်ရှိသော Column များကို သီးခြားသတ်မှတ်ရမည်။ |
| 11 | Dry Run | Import မလုပ်မီ Preview/Dry Run ပံ့ပိုးရမည်။ |
| 12 | Staging | CSV Data ကို Staging မှတစ်ဆင့် Validate လုပ်ရမည်။ |
| 13 | Batch Processing | Configurable Batch နှင့် Transaction Boundary အသုံးပြုရမည်။ |
| 14 | Idempotency | Retry နှင့် Duplicate Request များကို ကာကွယ်ရမည်။ |
| 15 | Concurrency | Concurrent Import Conflict များကို ထိန်းချုပ်ရမည်။ |
| 16 | Outbox | Target Data နှင့် Outbox Event ကို တူညီသော Transaction အတွင်း Commit လုပ်ရမည်။ |
| 17 | Event Snapshot | INSERT After၊ UPDATE Before/After၊ DELETE Before Snapshot အသုံးပြုရမည်။ |
| 18 | Evaluation Mode | Real-Time၊ HistoricalBatchReview နှင့် ImportOnly ပံ့ပိုးရမည်။ |
| 19 | Metadata | New Table ကို Register/Validate/Approve ပြီးမှ Rule Builder တွင် ပြသရမည်။ |
| 20 | Versioning | Mapping နှင့် Schema Version များကို ထိန်းသိမ်းရမည်။ |
| 21 | Rule API | Stable Rule API ID နှင့် Authenticated API ပံ့ပိုးရမည်။ |
| 22 | Security | Managed Schema၊ Metadata Whitelist နှင့် Parameterized Query အသုံးပြုရမည်။ |
| 23 | Audit | Import၊ Mapping၊ Provisioning နှင့် API Action များကို Audit လုပ်ရမည်။ |
| 24 | Recovery | Retry၊ Rollback၊ Checkpoint နှင့် Recovery Process ရှိရမည်။ |

### 12.26 Final Summary

External Data Import, Mapping and Rule API Integration Module သည် AML System ထဲသို့ External Data များကို လုံခြုံစွာ ထည့်သွင်းပြီး Rule Engine မှ အသုံးပြုနိုင်ရန် တာဝန်ယူရမည်။

CSV Import အတွက် အဓိက Flow နှစ်မျိုးရှိသည်။

**1. Create New Table**

- CSV Upload လုပ်မည်။
- CSV Preview ကြည့်မည်။
- Create New Table ကို ရွေးချယ်မည်။
- Table Schema နှင့် Column Mapping သတ်မှတ်မည်။
- Validation နှင့် User Confirmation ပြုလုပ်မည်။
- Server-side Table Provisioner က Managed Schema အောက်တွင် Table အသစ် Auto Create လုပ်မည်။
- CSV Data များကို Import လုပ်မည်။
- Metadata Registration, Validation နှင့် Approval ပြုလုပ်မည်။
- Approval ပြီးမှ Rule Builder တွင် အသုံးပြုနိုင်မည်။

**2. Import to Existing Table**

- CSV Upload လုပ်မည်။
- CSV Preview ကြည့်မည်။
- Existing Table ကို ရွေးချယ်မည်။
- CSV Column များကို ရှိပြီးသား Table Column များနှင့် Mapping လုပ်မည်။
- Primary Key/Unique Key သတ်မှတ်မည်။
- Insert Only၊ Update Only သို့မဟုတ် Upsert ကို ရွေးချယ်မည်။
- Validation နှင့် Dry Run ပြုလုပ်မည်။
- User Confirmation ပြီးမှ Data Import လုပ်မည်။
- Data Change များကို သတ်မှတ်ထားသော Evaluation Mode အတိုင်း Outbox မှတစ်ဆင့် Rule Engine သို့ ပို့မည်။

**အဓိကဆုံးဖြတ်ချက်**

CSV Import လုပ်တိုင်း Table အသစ်ဖန်တီးရန် မလိုအပ်ပါ။

- Table မရှိသေးပါက `Create New Table` ကို ရွေးချယ်ပြီး Auto Create လုပ်နိုင်သည်။
- Table ရှိပြီးသားဖြစ်ပါက `Import to Existing Table` ကို ရွေးချယ်ပြီး ထို Table ထဲသို့သာ Data Import လုပ်ရမည်။
- Existing Table ထဲသို့ Import လုပ်ရာတွင် Primary Key/Unique Key နှင့် Import Mode အပေါ်မူတည်၍ Insert၊ Update သို့မဟုတ် Upsert လုပ်ဆောင်ရမည်။
- Upsert သည် CSV ထဲတွင် မပါသော Record များကို အလိုအလျောက် Delete လုပ်ခြင်း မဟုတ်ပါ။
- Table Provisioning၊ Data Import၊ Metadata Approval နှင့် Rule Execution တို့ကို သီးခြား Lifecycle များအဖြစ် ထိန်းသိမ်းရမည်။
- Target Data နှင့် Outbox Event များကို တူညီသော Database Transaction အတွင်း Commit လုပ်ရမည်။

ဤ Design သည် CSV Import ကိုသာမက နောင်တွင် API Import၊ External System Integration နှင့် အခြား Data Source များ ထပ်မံချိတ်ဆက်ရာတွင်လည်း တိုးချဲ့အသုံးပြုနိုင်သော Architecture ဖြစ်စေရန် ရည်ရွယ်သည်။


## 13. Rule Validation Matrix

Publish မလုပ်မီ အောက်ပါ Validation များကို အောင်မြင်ရမည်။

| Area | Validation |
|---|---|
| Rule Identity | Rule ID Unique ဖြစ်ရမည် |
| Evaluation Level | Account သို့မဟုတ် Transaction တစ်ခုကို ရွေးထားရမည် |
| Trigger Object | Metadata Catalog တွင် ရှိပြီး Enabled ဖြစ်ရမည် |
| Level Mapping | Trigger Object သည် Evaluation Level နှင့် ကိုက်ညီရမည် |
| Trigger Operations | အနည်းဆုံး Operation တစ်ခု ရွေးထားရမည်၊ ရွေးထားသည့် Operation အားလုံးကို Object က Support လုပ်ရမည် |
| Trigger Filter | Field, Operator နှင့် Value Type မှန်ကန်ရမည် |
| Execution Mode | Real-Time သို့မဟုတ် Scheduled တစ်ခုကို ရွေးထားရမည် |
| Snapshot Contract | DELETE အတွက် Before Snapshot မဖြစ်မနေ၊ UPDATE အတွက် သတ်မှတ်ထားသော Before/After Policy ပြည့်စုံရမည် |\n| Real-Time Source | Trigger Object သည် Ingestion API/CSV Import Outbox Event ထုတ်ပေးနိုင်ရမည် |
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

- Oldest Pending Outbox Event Age
- Outbox Read/Claim Rate
- Outbox Publish Rate
- Outbox Retry Count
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

Rule Execution တစ်ခု၏ Data Ingestion မှ Action Command အထိ Distributed Trace ဖြင့် လိုက်လံစစ်ဆေးနိုင်ရမည်။

---

## 18. Deployment Boundary

Rule Engine အတွက် အကြံပြုထားသော Deployment Unit များမှာ -

| Deployment Unit | Responsibility |
|---|---|
| Rule Builder Web/API | Rule Authoring UI နှင့် Management API |
| Rule Management Service | Rule Lifecycle, Validation, Versioning |
| Compiler Worker | Rule AST/DSL ကို Safe IR အဖြစ် ပြောင်းခြင်း |
| Outbox Publisher | Outbox Event များကို RabbitMQ သို့ Publish လုပ်ခြင်း |
| Rule Scheduler | Scheduled Rule Job ထုတ်ခြင်း |
| Rule Execution Worker | Rule Evaluation နှင့် Action Result တည်ဆောက်ခြင်း |
| Action Outbox Publisher | Action Command များ Publish လုပ်ခြင်း |
| RabbitMQ | Internal Rule Engine Message Transport |
| Rule Database | Configuration, Metadata, Execution Ledger, Ingestion Outbox နှင့် Action Outbox |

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
| Recoverability | Outbox Publish State၊ Durable Queue နှင့် Execution Ledger ဖြင့် Recovery လုပ်နိုင်ရမည် |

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
| Trigger Operations | INSERT/UPDATE/DELETE Multi-Select; Condition နှင့် Action တစ်စုံတည်းကို မျှဝေသုံးစွဲရန် | Operation အလိုက် Rule ထပ်ဖန်တီးရန် မလိုစေရန် |\n| Event Snapshot | INSERT After၊ UPDATE Before/After Policy၊ DELETE Before Snapshot | DELETE ပြီးနောက် Record မရှိတော့သည့်အခြေအနေတွင် Event-Time Data ကို ထိန်းသိမ်းရန် |\n| Real-Time Capture | AML API/CSV Import + Transactional Outbox | Data Write နှင့် Event Write ကို Atomic ဖြစ်စေရန်; CDC မလိုအပ်ရန် |
| Internal Messaging | RabbitMQ | Asynchronous Job Processing နှင့် Retry ပံ့ပိုးရန် |
| Condition Reuse | Immutable Condition Version | Shared Condition ပြင်ဆင်မှုကြောင့် Rule အဟောင်း မပြောင်းလဲစေရန် |
| Rule Versioning | Immutable Published Snapshot | Reproducibility နှင့် Auditability |
| Rule Compilation | Typed DSL/AST to Safe IR | Arbitrary Code Execution ကို ရှောင်ရှားရန် |
| Execution Tracking | Separate Execution Ledger | Rule Configuration Aggregate ကို ပေါ့ပါးစေရန် |
| Action Integration | Outbox + Command Contract | Reliable Delivery နှင့် Duplicate Protection |

---

## 21. Open Design Decisions Before Production

Production Implementation မစတင်မီ အောက်ပါအချက်များကို Project နှင့် Database အခြေအနေအပေါ် မူတည်၍ အတည်ပြုရမည်။

1. AML Database Engine၊ Transaction Isolation Level နှင့် Outbox Publisher Locking Strategy။
2. Core Banking API အတွက် Request Idempotency Key၊ Duplicate Request နှင့် Retry Contract။
3. CSV Import အတွက် Batch Size၊ Partial Success နှင့် Import Evaluation Policy။
4. INSERT/UPDATE/DELETE Event အတွက် Before/After Image လိုအပ်ချက်နှင့် Sensitive Data Policy။
5. Real-Time Latency SLA နှင့် Peak Event Throughput။
6. Account/Transaction တစ်ခုအတွက် Event Ordering လိုအပ်ချက်။
7. Scheduled Rule များအတွက် Misfire နှင့် Catch-up Policy။
8. Score Aggregation၊ Capping နှင့် Normalization Policy။
9. Alert Close နှင့် Case Auto Open အကြား Business Validation Policy။
10. Rule Publish အတွက် Approval/Separation-of-Duties Workflow။
11. Rule Execution Data၊ Outbox နှင့် Audit Data Retention Period။
12. Rule Artifact နှင့် Metadata Catalog Compatibility Policy။
13. Rule Execution Failure အတွက် Retry၊ Manual Replay နှင့် Operational Recovery Procedure۔

---

## 22. Conclusion

ဤ Architecture သည် ACE AML Rule Engine ကို သီးခြား Rule Configuration နှင့် Rule Execution Component အဖြစ် တည်ဆောက်ရန် ရည်ရွယ်ထားသည်။

Rule တစ်ခုတွင် Trigger, Condition, Action ဟူသော အပိုင်းသုံးပိုင်းသာ ပါဝင်ပြီး Account Level သို့မဟုတ် Transaction Level တစ်ခုကို ရွေးချယ်ရမည်။ Trigger Object များကို AML System ၏ ကိုယ်ပိုင် Database ထဲရှိ Approved Metadata Catalog မှသာ ရွေးချယ်နိုင်မည်။

Real-Time Execution အတွက် Core Banking System မှ AML Data Ingestion API သို့ ပေးပို့သော Data နှင့် CSV Import Worker မှ Target Table သို့ Import လုပ်သော Data များကို Transactional Outbox ဖြင့် Event ထုတ်ပေးမည်။ Target Data နှင့် Outbox Event ကို တူညီသော AML Database Transaction အတွင်း Commit လုပ်ပြီး Outbox Publisher က RabbitMQ သို့ Asynchronous Publish လုပ်မည်။ Scheduled Execution အတွက် Rule Scheduler က သီးခြား Job ထုတ်ပေးမည်။ Real-Time Event နှင့် Scheduled Job နှစ်မျိုးစလုံးကို တူညီသော Rule Execution Worker/Engine က စီမံမည်။

Rule Versioning၊ Safe Compilation၊ Idempotent Execution၊ Durable Messaging၊ Execution Ledger နှင့် Action Outbox တို့သည် Production Reliability၊ Auditability နှင့် Operational Recovery အတွက် အဓိက Design အစိတ်အပိုင်းများ ဖြစ်သည်။

External System မှ Rule လိုအပ်သည့် Data များကို CSV ဖြင့် ပေးပို့ပြီး AML Data Import/Mapping UI မှတစ်ဆင့် AML Database ထဲရှိ Managed Table များသို့ Import လုပ်မည်။ Mapping UI တွင် Column Mapping နှင့် Table Relationship များကို သတ်မှတ်နိုင်ပြီး ထို Metadata များကို Rule Builder ၏ Trigger Object နှင့် Condition Field ရွေးချယ်မှုတွင် ပြန်လည်အသုံးပြုမည်။ Rule Create လုပ်ပြီးနောက် Stable Rule API ID ထုတ်ပေးကာ External System သည် AML API မှတစ်ဆင့် ထို ID ကို အသုံးပြုပြီး Rule ကို Invoke လုပ်ကာ Matched/NotMatched Result ကို ပြန်လည်ရယူနိုင်မည်။

Rule Engine သည် Alert နှင့် Case တို့၏ Internal Data/Lifecycle ကို မပိုင်ဆိုင်ဘဲ လိုအပ်သည့် Action Command များကို သတ်မှတ်ထားသော Integration Contract အတိုင်းသာ ထုတ်ပေးမည်။

ဤ Real-Time Event Design သည် AML Data Ingestion API နှင့် CSV Import Worker မှတစ်ဆင့် ဝင်လာသော Write များကိုသာ အာမခံသည်။ အခြား Service များမှ Direct Database Write များကို ခွင့်ပြုပါက ထို Write Path များတွင်လည်း Outbox Event ဖန်တီးပေးရမည်၊ မဟုတ်ပါက Rule Engine သည် ထို Change များကို မသိရှိနိုင်ပါ။ Transactional Outbox သည် Reliable Asynchronous Delivery ကို ပံ့ပိုးသော်လည်း Synchronous AML Decision ကို မဆိုလိုပါ။
