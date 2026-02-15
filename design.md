# Design Document: Kutumb - Autonomous Agentic Marketplace Adapter

## Overview

Kutumb is an **Asynchronous Agentic Retail Framework** that transforms household procurement through autonomous intelligence loops. Unlike traditional recommendation engines that suggest products, Kutumb operates as a proactive negotiator and inventory manager - continuously monitoring prices across ONDC vendors, reasoning through complex shopping goals, and autonomously executing purchases when conditions align.

### Core Innovation: Asynchronous Intelligence Loop

**The Digital Intent Gap**: Indian households face a complex procurement landscape - fragmented vendors, language barriers, cultural context requirements, and time constraints. Traditional e-commerce requires users to actively search, compare, and transact in real-time.

**Kutumb's Solution**: Asynchronous agentic loops that bridge intent to fulfillment:

1. **Voice-First Goal Capture**: User speaks in Hinglish/Tanglish → Amazon API Gateway → Golang Lambda Orchestrator
2. **Multilingual Processing**: AI4Bharat (IndicTrans2/IndicVoices) converts regional voice to structured English intent
3. **Agentic Reasoning**: Amazon Bedrock Agents (Claude 3.5 Sonnet) decompose complex goals into sub-tasks with multi-step reasoning
4. **Stateful Workflows**: AWS Step Functions manage long-running tasks (multi-day price monitoring, vendor negotiations) with retry and audit
5. **High-Concurrency Polling**: Golang microservices on AWS Lambda/Fargate poll ONDC marketplace APIs for real-time price drops
6. **Semantic Tool Discovery**: Bedrock AgentCore Gateway auto-discovers optimal retail tools for each sub-task
7. **Autonomous Execution**: System executes purchases when Strike_Price conditions are met, within Bedrock Guardrails limits
8. **Asynchronous Replay**: EventBridge captures failed API calls and replays them when vendors come online

### Why Asynchronous Architecture is Essential

**Long-Running Retail Operations**: Shopping goals span days or weeks:
- Price monitoring for 50+ items across 100+ vendors requires continuous polling
- Vendor negotiations may take hours (waiting for stock updates, price changes)
- Cultural events require advance planning (2-4 weeks before festivals)
- Consumption pattern learning happens over months

**Synchronous Limitations**:
- User cannot wait 3 days for a price drop while holding an HTTP connection
- Mobile apps cannot maintain WebSocket connections for multi-day workflows
- Vendor API failures would block user interaction in synchronous systems

**Asynchronous Benefits**:
- User sets goal and disconnects - system works autonomously
- Step Functions maintain state across days/weeks without user connection
- EventBridge replays failed vendor calls when they come back online
- Golang workers scale independently of user-facing API layer

### Why AI is Essential (Not Optional)

**Cultural Context Fuzziness**: Rule-based systems cannot handle the ambiguity and regional variations in Indian household needs:
- "Pongal shopping" means different items in Tamil Nadu vs Maharashtra (Makar Sankranti)
- "Monthly ration" varies by household size, dietary restrictions, and consumption patterns
- Code-mixed speech ("Weekend party-ku groceries vaanganum") requires semantic understanding
- Complex goals like "Plan my daughter's birthday party" require multi-step reasoning and dependency management

**AI Capabilities Required**:
- **Amazon Bedrock Agents (Claude 3.5 Sonnet)**: Multi-step reasoning for goal decomposition, vendor negotiation, budget rebalancing
- **AI4Bharat IndicBERT**: Semantic embeddings for code-mixed intent extraction
- **AI4Bharat IndicTrans2**: Cross-lingual translation preserving cultural meaning
- **AWS OpenSearch Vector Engine**: Semantic matching of household context and past goals
- **Bedrock AgentCore Gateway**: Semantic tool discovery and orchestration

### Responsible AI Design

**Bedrock Guardrails for Autonomous Spending**:
- Transactions >₹500: Voice confirmation required before execution
- Daily spending >₹2000: Pause autonomous mode, request explicit approval
- Budget overrun >10%: Present rebalancing options, require user decision
- New vendor (unverified): Flag in UI, require first-purchase approval
- Unusual patterns (5+ purchases in 1 hour): Pause and alert user

**Transparency and Control**:
- All autonomous decisions logged with AI-generated reasoning
- Step Functions audit trail shows every state transition and decision
- User can review and override any Strike_Price trigger before execution
- Household members can see all pending autonomous purchases
- Spending limits configurable per member, per goal, per day

### Cost Optimization Strategy

**S3 Vectors for 90% Cost Reduction**:
- Store infrequently accessed product embeddings (>1M products) in S3
- Keep frequently accessed household context in OpenSearch Vector Engine
- Automatic promotion/demotion based on access patterns
- Retrieval latency: 2 seconds from S3 vs 100ms from OpenSearch

**Serverless Scaling**:
- Lambda functions scale to zero when idle (no cost)
- Fargate tasks scale based on active Strike_Price triggers
- Step Functions charge per state transition (pennies per workflow)
- EventBridge replay costs only for failed events

### Key Design Principles

- **Asynchronous by Default**: Long-running workflows managed by Step Functions, not blocking user connections
- **Agentic Reasoning**: Bedrock Agents break down complex goals and reason through alternatives
- **Family Life Events Over Transactions**: Optimize for household milestones (festivals, monthly cycles) not individual purchases
- **Autonomous with Guardrails**: System acts independently within Bedrock Guardrails constraints
- **Cultural Intelligence**: AI handles regional variations, dietary customs, and consumption patterns
- **Multilingual Native**: Code-mixed input (Tanglish/Hinglish) is first-class via AI4Bharat
- **Hyper-Local ONDC**: True neighborhood-level vendor discovery via AgentCore Gateway
- **Cost-Optimized at Scale**: S3 Vectors + serverless architecture for millions of households

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        Voice[Voice Input - Hinglish/Tanglish]
        Mobile[Mobile App]
        Notif[Push Notifications via SNS]
    end
    
    subgraph "Ingestion Layer"
        APIGateway[Amazon API Gateway]
        Auth[Cognito Authentication]
        LambdaOrch[Lambda Orchestrator - Golang]
    end
    
    subgraph "Intelligence Brain - Amazon Bedrock"
        BedrockAgent[Bedrock Agents - Claude 3.5 Sonnet]
        AgentCore[Bedrock AgentCore Gateway]
        Guardrails[Bedrock Guardrails]
        RetailTools[Retail Tools Registry]
    end
    
    subgraph "Multilingual Gateway - AI4Bharat"
        IndicTrans[IndicTrans2 - Translation]
        IndicVoices[IndicVoices - Speech]
        IndicBERT[IndicBERT - Embeddings]
    end
    
    subgraph "Stateful Workflows"
        StepFunctions[AWS Step Functions]
        EventBridge[Amazon EventBridge]
        SQS[Amazon SQS - Task Queue]
    end
    
    subgraph "Execution Layer - Golang Workers"
        MarketMonitor[Market Monitor - Lambda/Fargate]
        AutoBuyer[Autonomous Buyer - Lambda]
        GoalInterpreter[Goal Interpreter - Lambda]
        Coordinator[Household Coordinator - Lambda]
    end
    
    subgraph "Contextual Memory"
        OpenSearch[AWS OpenSearch Vector Engine]
        S3Vectors[S3 Vectors - Product Embeddings]
        ElastiCache[ElastiCache Redis - Price Cache]
    end
    
    subgraph "Data Layer"
        RDS[Amazon RDS MySQL - Transactional]
        DynamoDB[DynamoDB - Workflow State]
        S3[S3 - Audit Logs]
    end
    
    subgraph "External Systems"
        ONDC[ONDC Network Registry]
        Payment[Payment Gateway]
        Bhashini[AI4Bharat Bhashini APIs]
    end
    
    Voice --> APIGateway
    Mobile --> APIGateway
    APIGateway --> Auth
    Auth --> LambdaOrch
    
    LambdaOrch --> StepFunctions
    LambdaOrch --> BedrockAgent
    
    BedrockAgent --> AgentCore
    BedrockAgent --> Guardrails
    AgentCore --> RetailTools
    
    BedrockAgent --> GoalInterpreter
    BedrockAgent --> AutoBuyer
    
    GoalInterpreter --> IndicTrans
    GoalInterpreter --> IndicBERT
    GoalInterpreter --> OpenSearch
    GoalInterpreter --> S3Vectors
    
    StepFunctions --> MarketMonitor
    StepFunctions --> AutoBuyer
    StepFunctions --> EventBridge
    
    EventBridge --> SQS
    SQS --> MarketMonitor
    
    MarketMonitor --> AgentCore
    MarketMonitor --> ONDC
    MarketMonitor --> ElastiCache
    
    AutoBuyer --> AgentCore
    AutoBuyer --> ONDC
    AutoBuyer --> Payment
    AutoBuyer --> Guardrails
    
    Coordinator --> RDS
    Coordinator --> Notif
    
    StepFunctions --> DynamoDB
    StepFunctions --> S3
    
    GoalInterpreter --> RDS
    AutoBuyer --> RDS
    MarketMonitor --> RDS
```

### Asynchronous Intelligence Loop Flow

```mermaid
sequenceDiagram
    participant User
    participant APIGateway
    participant LambdaOrch
    participant BedrockAgent
    participant StepFunctions
    participant MarketMonitor
    participant EventBridge
    participant AutoBuyer
    participant ONDC
    
    User->>APIGateway: Voice: "Pongal shopping"
    APIGateway->>LambdaOrch: Route request
    LambdaOrch->>BedrockAgent: Decompose goal
    BedrockAgent->>BedrockAgent: Multi-step reasoning
    BedrockAgent-->>LambdaOrch: Purchase plan with sub-tasks
    LambdaOrch->>StepFunctions: Start workflow
    StepFunctions-->>User: Goal accepted (async)
    
    loop Every 2 minutes
        StepFunctions->>MarketMonitor: Poll prices
        MarketMonitor->>ONDC: Query vendors
        ONDC-->>MarketMonitor: Price data
        MarketMonitor->>ElastiCache: Update cache
    end
    
    alt Vendor API fails
        ONDC-->>MarketMonitor: Error
        MarketMonitor->>EventBridge: Capture failed call
        EventBridge->>EventBridge: Store for replay
        Note over EventBridge: Replay when vendor online
    end
    
    alt Strike price met
        MarketMonitor->>StepFunctions: Trigger purchase
        StepFunctions->>AutoBuyer: Execute purchase
        AutoBuyer->>Guardrails: Check limits
        Guardrails-->>AutoBuyer: Approved
        AutoBuyer->>ONDC: Place order
        ONDC-->>AutoBuyer: Order confirmed
        AutoBuyer->>User: Push notification
    end
```

### Service Responsibilities

**Amazon API Gateway**:
- Receives voice and mobile app requests
- JWT authentication via Cognito
- Rate limiting (10 req/sec per user)
- CORS handling for mobile apps
- Routes to Lambda Orchestrator

**Lambda Orchestrator (Golang)**:
- Entry point for all user requests
- Invokes Bedrock Agents for goal interpretation
- Starts Step Functions workflows for long-running tasks
- Coordinates between services
- Handles synchronous responses to users

**Amazon Bedrock Agents (Claude 3.5 Sonnet)**:
- **Goal Decomposition**: Breaks complex goals into sub-tasks with dependencies
- **Multi-Step Reasoning**: Plans execution order, handles failures, adjusts plans
- **Vendor Negotiation**: Selects optimal vendors using Retail Tools
- **Budget Rebalancing**: Proposes alternatives when prices change
- **Cultural Context**: Understands regional variations and festival requirements
- **AI Requirement**: Cultural fuzziness and complex reasoning cannot be rule-based

**Bedrock AgentCore Gateway**:
- **Semantic Tool Discovery**: Auto-discovers relevant Retail Tools for tasks
- **External API Integration**: Manages ONDC Registry, vendor APIs, payment gateways
- **Authentication & Rate Limiting**: Handles API credentials and throttling transparently
- **Fallback Management**: Switches to alternative tools on failure
- **AI Requirement**: Semantic matching of task requirements to tool capabilities

**Bedrock Guardrails**:
- Enforces spending limits (per-transaction, daily, monthly)
- Blocks unauthorized purchases exceeding thresholds
- Detects unusual spending patterns (5+ purchases/hour)
- Requires voice confirmation for high-value transactions (>₹500)
- Logs all blocked transactions with reasoning
- **Responsible AI**: Prevents autonomous overspending

**AWS Step Functions**:
- Manages long-running workflows (multi-day price monitoring)
- Maintains state across system restarts and deployments
- Automatic retries with exponential backoff
- Audit trail of every state transition
- Coordinates Market Monitor polling cycles
- Resumes workflows from last successful state
- **Asynchronous Core**: Enables workflows spanning days/weeks

**Amazon EventBridge**:
- Captures failed ONDC vendor API calls
- Stores events for replay when vendors come online
- Triggers scheduled tasks (daily budget resets, weekly reports)
- Publishes events for household coordination
- Dead-letter queue for permanently failed events
- **Asynchronous Replay**: Ensures no lost opportunities

**Market Monitor Service (Golang on Lambda/Fargate)**:
- Polls ONDC vendor APIs every 2 minutes for active items
- Uses Golang concurrency for 500+ simultaneous vendor polls
- Updates ElastiCache Redis with latest prices
- Triggers Step Functions when Strike_Price conditions met
- Handles rate limiting with token bucket algorithm
- Scales automatically based on active Strike_Price triggers
- **High Concurrency**: Golang goroutines enable efficient polling

**Autonomous Buyer Service (Golang on Lambda)**:
- Receives Strike_Price triggers from Step Functions
- Validates against Bedrock Guardrails
- Invokes Bedrock Agent for vendor selection
- Executes ONDC order placement via AgentCore Gateway
- Handles payment gateway integration
- Sends push notifications via SNS
- Retries up to 3 times on failure
- **Autonomous Action**: Executes purchases without user intervention

**Goal Interpreter Service (Golang on Lambda)**:
- Receives transcribed text from Lambda Orchestrator
- Calls AI4Bharat IndicTrans2 for translation
- Queries OpenSearch Vector Engine for household context
- Invokes Bedrock Agent for goal decomposition
- Integrates Cultural_Calendar for festival-specific items
- Stores Purchase_Plan in RDS MySQL
- **AI Requirement**: Cultural context requires semantic understanding

**Household Coordinator Service (Golang on Lambda)**:
- Manages multi-member household state
- Detects duplicate purchase attempts using Redis locks
- Resolves conflicting preferences (most conservative wins)
- Broadcasts updates via SNS to all household members
- Maintains WebSocket connections for real-time updates
- **Family Context**: Ensures household-level coordination

**AI4Bharat Multilingual Gateway**:
- **IndicVoices**: Speech-to-text for Tamil, Hindi, code-mixed
- **IndicTrans2**: Translation preserving cultural meaning
- **IndicBERT**: Semantic embeddings for intent extraction
- Handles Hinglish/Tanglish as first-class input
- Returns confidence scores for uncertain transcriptions
- **AI Requirement**: Code-mixed speech cannot be rule-based

### Data Flow: Voice to Purchase

1. **User speaks**: "Pongal ke liye sab kuch chahiye" (Hinglish)
2. **API Gateway**: Authenticates, routes to Lambda Orchestrator
3. **Lambda Orchestrator**: Sends audio to AI4Bharat IndicVoices
4. **IndicVoices**: Transcribes to text with language detection
5. **IndicTrans2**: Translates to structured English intent
6. **Lambda Orchestrator**: Invokes Bedrock Agent with intent + household context
7. **Bedrock Agent**: 
   - Queries OpenSearch for household preferences
   - Queries Cultural_Calendar for Pongal items (Tamil Nadu region)
   - Decomposes into Purchase_Plan with sub-tasks
   - Calls Retail Tools for initial vendor search
8. **Lambda Orchestrator**: Stores Purchase_Plan in RDS, starts Step Functions workflow
9. **Step Functions**: Schedules Market Monitor polling every 2 minutes
10. **Market Monitor**: 
    - Polls ONDC vendors via AgentCore Gateway
    - Updates ElastiCache with prices
    - Detects Strike_Price trigger
11. **Step Functions**: Invokes Autonomous Buyer
12. **Autonomous Buyer**:
    - Validates with Bedrock Guardrails
    - Invokes Bedrock Agent for vendor selection
    - Places order via AgentCore Gateway → ONDC
13. **SNS**: Sends push notification to user
14. **EventBridge**: Logs audit trail to S3

## Components and Interfaces

### Asynchronous Workflow Patterns

Kutumb uses AWS Step Functions for all long-running operations. Key patterns:

**Pattern 1: Price Monitoring Workflow**
```json
{
  "Comment": "Multi-day price monitoring with Strike_Price triggers",
  "StartAt": "InitializeMonitoring",
  "States": {
    "InitializeMonitoring": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:market-monitor-init",
      "Next": "WaitForPollInterval"
    },
    "WaitForPollInterval": {
      "Type": "Wait",
      "Seconds": 120,
      "Next": "PollVendors"
    },
    "PollVendors": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:market-monitor-poll",
      "Retry": [
        {
          "ErrorEquals": ["VendorAPIError"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2.0
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["VendorAPIError"],
          "ResultPath": "$.error",
          "Next": "LogFailureToEventBridge"
        }
      ],
      "Next": "CheckStrikePrice"
    },
    "LogFailureToEventBridge": {
      "Type": "Task",
      "Resource": "arn:aws:states:::events:putEvents",
      "Parameters": {
        "Entries": [
          {
            "Source": "kutumb.market-monitor",
            "DetailType": "VendorAPIFailure",
            "Detail.$": "$.error"
          }
        ]
      },
      "Next": "WaitForPollInterval"
    },
    "CheckStrikePrice": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.priceMetStrikePrice",
          "BooleanEquals": true,
          "Next": "TriggerAutonomousBuyer"
        }
      ],
      "Default": "WaitForPollInterval"
    },
    "TriggerAutonomousBuyer": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:autonomous-buyer",
      "End": true
    }
  }
}
```

**Pattern 2: EventBridge Replay for Failed Vendor Calls**
```go
// EventBridge rule for replaying failed vendor API calls
type VendorAPIFailureEvent struct {
    VendorID    string    `json:"vendor_id"`
    ItemID      string    `json:"item_id"`
    Timestamp   time.Time `json:"timestamp"`
    ErrorReason string    `json:"error_reason"`
    RetryCount  int       `json:"retry_count"`
}

// EventBridge will replay this event every 5 minutes until vendor is online
// Maximum 24 hours of retries (288 attempts)
```

### Responsible AI Framework

**Bedrock Guardrails Configuration**:

```go
type GuardrailConfig struct {
    PerTransactionLimit Money
    DailyLimit          Money
    MonthlyLimit        Money
    VoiceConfirmThreshold Money
    UnusualPatternThreshold int // purchases per hour
    NewVendorApprovalRequired bool
}

// Default configuration
var DefaultGuardrails = GuardrailConfig{
    PerTransactionLimit: Money{Amount: 500, Currency: "INR"},
    DailyLimit:          Money{Amount: 2000, Currency: "INR"},
    MonthlyLimit:        Money{Amount: 20000, Currency: "INR"},
    VoiceConfirmThreshold: Money{Amount: 500, Currency: "INR"},
    UnusualPatternThreshold: 5,
    NewVendorApprovalRequired: true,
}
```

**Bedrock Agent Prompt for Guardrails**:
```
You are a responsible spending guardian for a household. Your role is to:
1. Enforce spending limits: per-transaction (₹{limit}), daily (₹{limit}), monthly (₹{limit})
2. Block any transaction exceeding limits without explicit user approval
3. Detect unusual patterns: >5 purchases in 1 hour, new vendors with high amounts
4. Require voice confirmation for transactions >₹500
5. Log all decisions with clear reasoning

When blocking a transaction, explain:
- Which limit was exceeded
- Current spending vs limit
- How user can approve the transaction
- Alternative options within limits
```

**AI Decision Transparency**:

Every autonomous decision includes explainability:

```go
type AutonomousDecision struct {
    DecisionID      string
    Timestamp       time.Time
    TriggerProperty string  // e.g., "Property 16: Budget Exhaustion Pauses Triggers"
    Reasoning       string  // AI-generated explanation from Bedrock
    Confidence      float64
    RequiresApproval bool
    ApprovalStatus  ApprovalStatus
    BedrockTraceID  string  // For debugging Bedrock agent reasoning
}
```

**User Control Mechanisms**:
- Pause/resume autonomous mode per goal
- Adjust Strike_Price thresholds in real-time
- Override vendor selection before purchase
- Review all pending autonomous purchases
- Set spending velocity limits (max purchases per hour)
- Export audit trail from Step Functions

### 1. Lambda Orchestrator Component

**Interface**:
```go
type LambdaOrchestrator interface {
    HandleVoiceRequest(ctx context.Context, audio AudioStream, userID string) (*GoalResponse, error)
    HandleTextRequest(ctx context.Context, text string, userID string) (*GoalResponse, error)
    StartWorkflow(ctx context.Context, goal HouseholdGoal) (*WorkflowExecution, error)
}

type GoalResponse struct {
    GoalID          string
    PurchasePlanID  string
    WorkflowARN     string
    EstimatedBudget Money
    Message         string
}

type WorkflowExecution struct {
    ExecutionARN string
    StartTime    time.Time
    Status       WorkflowStatus
}
```

**Dependencies**:
- Amazon API Gateway (receives requests)
- AI4Bharat IndicVoices API
- Amazon Bedrock Agents
- AWS Step Functions
- Amazon RDS MySQL

**Behavior**:
- Receives voice/text requests from API Gateway
- Calls IndicVoices for speech-to-text
- Invokes Bedrock Agent for goal decomposition
- Starts Step Functions workflow for long-running tasks
- Returns immediate response to user (async acknowledgment)
- Timeout: 5 seconds for synchronous response

### 2. Voice Processor Component

**Interface**:
```go
type VoiceProcessor interface {
    ProcessVoiceInput(ctx context.Context, audio AudioStream, userID string) (*TranscriptionResult, error)
    DetectLanguage(ctx context.Context, audio AudioStream) (Language, error)
}

type TranscriptionResult struct {
    Text           string
    Language       Language
    Confidence     float64
    CodeMixed      bool
    UncertainWords []string
    IndicVoicesTraceID string
}

type Language string
const (
    Tamil   Language = "ta"
    Hindi   Language = "hi"
    Hinglish Language = "hi-en"
    Tanglish Language = "ta-en"
)
```

**Dependencies**:
- AI4Bharat IndicVoices API (speech-to-text)
- AI4Bharat IndicBERT (language detection)
- Audio preprocessing library

**Behavior**:
- Streams audio to IndicVoices API
- If confidence < 70%, returns uncertain words for clarification
- Detects code-mixing patterns using IndicBERT embeddings
- Timeout: 1.5 seconds for transcription
- **AI Requirement**: Code-mixed speech requires semantic understanding

### 3. Goal Interpreter Component

**Interface**:
```go
type GoalInterpreter interface {
    InterpretGoal(ctx context.Context, text string, householdID string) (*PurchasePlan, error)
    DecomposeGoal(ctx context.Context, goal HouseholdGoal, context FamilyContext) (*PurchasePlan, error)
}

type HouseholdGoal struct {
    ID          string
    Text        string
    Language    Language
    HouseholdID string
    Budget      *Money
    CreatedBy   string
    CreatedAt   time.Time
}

type PurchasePlan struct {
    ID          string
    GoalID      string
    Items       []PlanItem
    SubTasks    []SubTask
    TotalBudget Money
    Status      PlanStatus
    BedrockTraceID string
}

type SubTask struct {
    ID           string
    Description  string
    Dependencies []string  // IDs of sub-tasks that must complete first
    Status       SubTaskStatus
    RetailTools  []string  // Tools needed for this sub-task
}

type PlanItem struct {
    Name         string
    Quantity     float64
    Unit         string
    Category     string
    StrikePrice  *Money
    Priority     ItemPriority
    Constraints  []string  // e.g., "vegetarian", "organic"
}

type ItemPriority string
const (
    Essential ItemPriority = "essential"
    Important ItemPriority = "important"
    Optional  ItemPriority = "optional"
)
```

**Dependencies**:
- Amazon Bedrock Agents (goal decomposition with multi-step reasoning)
- AWS OpenSearch Vector Engine (Family_Memory)
- Amazon S3 (S3_Vectors for product embeddings)
- Cultural_Calendar database (RDS MySQL)
- AI4Bharat IndicTrans2 (translation)

**Behavior**:
- Queries OpenSearch for household context (dietary restrictions, preferences)
- Queries S3_Vectors for product embeddings (if needed)
- Invokes Bedrock Agent with prompt: "Decompose [goal] for household with context [family_context]. Break into sub-tasks with dependencies."
- Bedrock Agent performs multi-step reasoning:
  1. Identify goal type (festival, monthly, event)
  2. Query Cultural_Calendar for region-specific items
  3. Check Family_Memory for dietary restrictions
  4. Determine sub-task dependencies (e.g., confirm guest count before ordering cake)
  5. Assign priorities based on goal type
- Enriches items with cultural context
- Validates against budget constraints
- Stores Purchase_Plan in RDS MySQL
- **AI Requirement**: Cultural context fuzziness and multi-step reasoning require Bedrock Agents

### 4. Family Memory Component

**Interface**:
```go
type FamilyMemory interface {
    GetHouseholdContext(ctx context.Context, householdID string) (*FamilyContext, error)
    UpdatePreferences(ctx context.Context, householdID string, prefs Preferences) error
    SearchSimilarGoals(ctx context.Context, goalText string, householdID string) ([]HouseholdGoal, error)
    PromoteToHotStorage(ctx context.Context, productID string) error
    DemoteToColdStorage(ctx context.Context, productID string) error
}

type FamilyContext struct {
    HouseholdID        string
    Members            []Member
    DietaryRestrictions []string
    BrandPreferences   map[string]float64  // brand -> confidence score
    ConsumptionPatterns map[string]ConsumptionRate
    Location           Location
    CulturalPreferences []string
    StorageTier        StorageTier
}

type StorageTier string
const (
    HotStorage  StorageTier = "opensearch"  // >1 access/day
    ColdStorage StorageTier = "s3"          // <1 access/day
)

type Member struct {
    ID                 string
    Name               string
    DietaryRestrictions []string
    Role               MemberRole
}

type ConsumptionRate struct {
    ItemName     string
    Quantity     float64
    Unit         string
    Period       time.Duration
    Confidence   float64
}
```

**Dependencies**:
- AWS OpenSearch Vector Engine (hot storage for frequent access)
- Amazon S3 (cold storage for infrequent access via S3_Vectors)
- AI4Bharat IndicBERT (semantic embeddings)

**Behavior**:
- Stores household context as vector embeddings
- **Hot Storage (OpenSearch)**: Household context, frequently accessed products (>1 access/day)
- **Cold Storage (S3)**: Product embeddings accessed <1 access/day (90% cost reduction)
- Uses semantic search to find similar past goals
- Updates consumption patterns based on purchase history
- Automatic promotion/demotion based on access patterns
- Replication factor: 2 for durability (OpenSearch)
- Retrieval latency: 100ms from OpenSearch, 2 seconds from S3

### 5. Bedrock AgentCore Gateway Component

**Interface**:
```go
type AgentCoreGateway interface {
    DiscoverTools(ctx context.Context, taskDescription string) ([]RetailTool, error)
    InvokeTool(ctx context.Context, toolName string, params map[string]interface{}) (*ToolResult, error)
    RegisterTool(ctx context.Context, tool RetailTool) error
}

type RetailTool struct {
    Name         string
    Description  string
    Capabilities []string
    APIEndpoint  string
    AuthMethod   AuthMethod
    RateLimit    RateLimit
}

type ToolResult struct {
    Success    bool
    Data       interface{}
    Error      string
    Latency    time.Duration
    ToolTraceID string
}

type AuthMethod struct {
    Type        string  // "api_key", "oauth2", "jwt"
    Credentials string  // Stored in AWS Secrets Manager
}

type RateLimit struct {
    RequestsPerSecond int
    BurstSize         int
}
```

**Dependencies**:
- Amazon Bedrock AgentCore Gateway
- AWS Secrets Manager (API credentials)
- ONDC Registry API
- Vendor APIs
- Payment Gateway APIs

**Behavior**:
- **Semantic Tool Discovery**: Uses Bedrock to match task requirements to tool capabilities
- Maintains registry of Retail_Tools (price comparison, vendor selection, budget optimization)
- Handles authentication transparently (retrieves credentials from Secrets Manager)
- Manages rate limiting with token bucket algorithm
- Automatic fallback to alternative tools on failure
- Caches tool metadata in ElastiCache (TTL: 1 hour)
- **AI Requirement**: Semantic matching of task to tool capabilities

### 6. Step Functions Workflow Manager Component

**Interface**:
```go
type WorkflowManager interface {
    StartWorkflow(ctx context.Context, workflowType WorkflowType, input interface{}) (*WorkflowExecution, error)
    GetWorkflowStatus(ctx context.Context, executionARN string) (*WorkflowStatus, error)
    StopWorkflow(ctx context.Context, executionARN string) error
    GetAuditTrail(ctx context.Context, executionARN string) ([]StateTransition, error)
}

type WorkflowType string
const (
    PriceMonitoring WorkflowType = "price-monitoring"
    GoalExecution   WorkflowType = "goal-execution"
    BudgetRebalance WorkflowType = "budget-rebalance"
)

type WorkflowStatus struct {
    ExecutionARN string
    Status       string  // "RUNNING", "SUCCEEDED", "FAILED", "TIMED_OUT"
    StartTime    time.Time
    EndTime      *time.Time
    CurrentState string
    Progress     float64  // 0-100%
    NextAction   string
}

type StateTransition struct {
    StateName    string
    EnteredTime  time.Time
    ExitedTime   *time.Time
    Input        interface{}
    Output       interface{}
    Error        string
}
```

**Dependencies**:
- AWS Step Functions
- Amazon DynamoDB (workflow state)
- Amazon S3 (audit logs)
- Amazon EventBridge (event publishing)

**Behavior**:
- Manages long-running workflows (multi-day price monitoring)
- Maintains state across system restarts and deployments
- Automatic retries with exponential backoff
- Publishes events to EventBridge for failed steps
- Stores audit trail in S3 (90-day retention)
- Resumes workflows from last successful state
- Timeout: 7 days maximum per workflow
- **Asynchronous Core**: Enables workflows spanning days/weeks without blocking

### 7. ONDC Gateway Component

**Interface**:
```go
type ONDCGateway interface {
    SearchItems(ctx context.Context, query ItemQuery) ([]VendorOffer, error)
    PlaceOrder(ctx context.Context, order Order) (*OrderConfirmation, error)
    TrackOrder(ctx context.Context, orderID string) (*OrderStatus, error)
    GetVendorInfo(ctx context.Context, vendorID string) (*VendorInfo, error)
}

type ItemQuery struct {
    ItemName   string
    Category   string
    Location   Location
    MaxPrice   *Money
    Quantity   float64
}

type VendorOffer struct {
    VendorID      string
    VendorName    string
    ItemName      string
    Price         Money
    Availability  bool
    DeliveryTime  time.Duration
    TrustScore    float64
    Freshness     *FreshnessIndicator
}

type Order struct {
    Items       []OrderItem
    VendorID    string
    DeliveryAddress Address
    PaymentMethod   PaymentMethod
    HouseholdID     string
}
```

**Dependencies**:
- Bedrock AgentCore Gateway (for ONDC API calls)
- ONDC protocol client library
- ElastiCache Redis (vendor catalog cache)
- Rate limiter

**Behavior**:
- Implements ONDC protocol specifications
- Routes all API calls through AgentCore Gateway
- Caches vendor catalog in Redis (TTL: 10 minutes)
- Handles multi-vendor order splitting
- Retries with exponential backoff on failures
- Failed calls captured by EventBridge for replay

### 8. Market Monitor Component

**Interface**:
```go
type MarketMonitor interface {
    StartMonitoring(ctx context.Context, item PlanItem, strikePrice Money) error
    StopMonitoring(ctx context.Context, itemID string) error
    GetCurrentPrice(ctx context.Context, itemID string, vendorID string) (*Money, error)
}

type PriceUpdate struct {
    ItemID      string
    VendorID    string
    OldPrice    Money
    NewPrice    Money
    Timestamp   time.Time
    ChangePercent float64
}
```

**Dependencies**:
- Bedrock AgentCore Gateway (for ONDC API calls)
- ElastiCache Redis (price cache)
- AWS Step Functions (workflow coordination)
- Amazon EventBridge (event publishing)

**Behavior**:
- Runs as Golang microservice on AWS Lambda (for bursty workloads) or Fargate (for sustained workloads)
- Uses Golang goroutines for concurrent polling (500+ vendors simultaneously)
- Polls ONDC vendors every 2 minutes via AgentCore Gateway
- Updates Redis cache with latest prices (TTL: 10 minutes)
- Publishes PriceUpdate events to EventBridge when change > 5%
- Triggers Step Functions when price <= Strike_Price
- Handles vendor API rate limits with token bucket algorithm
- Failed vendor calls captured by EventBridge for replay
- Scales automatically based on active Strike_Price triggers
- **High Concurrency**: Golang enables efficient polling at scale

### 9. Autonomous Buyer Component

**Interface**:
```go
type AutonomousBuyer interface {
    ExecutePurchase(ctx context.Context, trigger StrikePriceTrigger) (*PurchaseResult, error)
    ValidateConstraints(ctx context.Context, purchase Purchase) error
}

type StrikePriceTrigger struct {
    ItemID       string
    PlanID       string
    VendorID     string
    CurrentPrice Money
    StrikePrice  Money
    WorkflowExecutionARN string
}

type PurchaseResult struct {
    OrderID      string
    Success      bool
    ErrorMessage string
    Timestamp    time.Time
    BedrockTraceID string
}
```

**Dependencies**:
- Bedrock AgentCore Gateway (for ONDC and payment API calls)
- Amazon Bedrock Agents (vendor selection reasoning)
- Amazon Bedrock Guardrails (spending limit enforcement)
- Amazon RDS MySQL (transaction log)
- Amazon SNS (push notifications)

**Behavior**:
- Receives Strike_Price triggers from Step Functions
- Validates against Bedrock Guardrails (spending limits, unusual patterns)
- If transaction >₹500, requests voice confirmation via SNS
- Invokes Bedrock Agent with prompt: "Select optimal vendor from [offers] considering price, trust score, delivery time"
- Bedrock Agent performs multi-step reasoning for vendor selection
- Executes ONDC order placement via AgentCore Gateway
- Handles payment gateway integration via AgentCore Gateway
- Retries up to 3 times on failure with exponential backoff
- Failed purchases logged to EventBridge for analysis
- Sends push notification via SNS on completion
- **Autonomous Action**: Executes purchases within Guardrails constraints
- **AI Requirement**: Vendor selection requires multi-factor optimization

### 10. Negotiation Agent Component

**Interface**:
```go
type NegotiationAgent interface {
    SelectOptimalVendor(ctx context.Context, offers []VendorOffer, constraints Constraints) (*VendorOffer, error)
    RebalanceBudget(ctx context.Context, plan PurchasePlan, priceChanges []PriceUpdate) (*PurchasePlan, error)
}

type Constraints struct {
    MaxPrice       Money
    MinTrustScore  float64
    MaxDeliveryTime time.Duration
    Preferences    []string
}
```

**Dependencies**:
- Amazon Bedrock Agents (multi-step reasoning)
- Vendor Trust Score calculator
- Cultural_Calendar (for priority scoring)

**Behavior**:
- Implemented as Bedrock Agent with specialized prompts
- **Vendor Selection Prompt**: "Select best vendor from [offers] considering: price (70% weight), trust score (30% weight), delivery time, freshness. Exclude vendors with trust score < 60. Explain reasoning."
- **Budget Rebalancing Prompt**: "Budget exceeded by [amount]. Propose alternatives maintaining goal achievement. Essential items (from Cultural_Calendar) must remain. Suggest: cheaper brands, smaller quantities, or substitutes. Explain trade-offs."
- Uses Bedrock's multi-step reasoning to evaluate options
- Generates human-readable explanations for decisions
- **AI Requirement**: Multi-factor optimization and trade-off reasoning require Bedrock Agents

### 11. Household Coordinator Component

**Interface**:
```go
type HouseholdCoordinator interface {
    BroadcastUpdate(ctx context.Context, householdID string, update Update) error
    DetectConflict(ctx context.Context, purchase Purchase) (*Conflict, error)
    ResolveConflict(ctx context.Context, conflict Conflict) (*Resolution, error)
}

type Update struct {
    Type      UpdateType
    Data      interface{}
    MemberID  string
    Timestamp time.Time
}

type Conflict struct {
    Type        ConflictType
    Members     []string
    Item        PlanItem
    Description string
}
```

**Dependencies**:
- Amazon SNS (push notifications)
- Amazon RDS MySQL (household state)
- ElastiCache Redis (distributed locks)
- AWS AppSync (real-time GraphQL subscriptions)

**Behavior**:
- Maintains real-time connections via AWS AppSync GraphQL subscriptions
- Detects duplicate purchases using Redis distributed lock (60-second TTL)
- Resolves conflicts using conservative strategy (most restrictive constraint wins)
- Broadcasts updates via SNS to all household members
- Update latency: <100ms via AppSync
- **Family Context**: Ensures household-level coordination

## Data Models

### Amazon RDS MySQL Schema

**households table**:
```sql
CREATE TABLE households (
    id VARCHAR(36) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    location_lat DECIMAL(10, 8),
    location_lng DECIMAL(11, 8),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_location (location_lat, location_lng)
);
```

**members table**:
```sql
CREATE TABLE members (
    id VARCHAR(36) PRIMARY KEY,
    household_id VARCHAR(36) NOT NULL,
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(15) UNIQUE,
    role ENUM('admin', 'member') DEFAULT 'member',
    dietary_restrictions JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (household_id) REFERENCES households(id) ON DELETE CASCADE,
    INDEX idx_household (household_id)
);
```

**household_goals table**:
```sql
CREATE TABLE household_goals (
    id VARCHAR(36) PRIMARY KEY,
    household_id VARCHAR(36) NOT NULL,
    text TEXT NOT NULL,
    language VARCHAR(10),
    budget_amount DECIMAL(10, 2),
    budget_currency VARCHAR(3) DEFAULT 'INR',
    status ENUM('active', 'completed', 'cancelled') DEFAULT 'active',
    workflow_execution_arn VARCHAR(512),
    bedrock_trace_id VARCHAR(255),
    created_by VARCHAR(36),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    FOREIGN KEY (household_id) REFERENCES households(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by) REFERENCES members(id),
    INDEX idx_household_status (household_id, status),
    INDEX idx_created_at (created_at),
    INDEX idx_workflow (workflow_execution_arn)
);
```

**purchase_plans table**:
```sql
CREATE TABLE purchase_plans (
    id VARCHAR(36) PRIMARY KEY,
    goal_id VARCHAR(36) NOT NULL,
    total_budget_amount DECIMAL(10, 2),
    total_budget_currency VARCHAR(3) DEFAULT 'INR',
    spent_amount DECIMAL(10, 2) DEFAULT 0,
    status ENUM('pending', 'in_progress', 'completed', 'cancelled') DEFAULT 'pending',
    bedrock_trace_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (goal_id) REFERENCES household_goals(id) ON DELETE CASCADE,
    INDEX idx_goal (goal_id),
    INDEX idx_status (status)
);
```

**plan_items table**:
```sql
CREATE TABLE plan_items (
    id VARCHAR(36) PRIMARY KEY,
    plan_id VARCHAR(36) NOT NULL,
    name VARCHAR(255) NOT NULL,
    quantity DECIMAL(10, 3),
    unit VARCHAR(50),
    category VARCHAR(100),
    strike_price_amount DECIMAL(10, 2),
    strike_price_currency VARCHAR(3) DEFAULT 'INR',
    priority ENUM('essential', 'important', 'optional') DEFAULT 'important',
    constraints JSON,
    purchased BOOLEAN DEFAULT FALSE,
    purchased_at TIMESTAMP NULL,
    workflow_execution_arn VARCHAR(512),
    FOREIGN KEY (plan_id) REFERENCES purchase_plans(id) ON DELETE CASCADE,
    INDEX idx_plan (plan_id),
    INDEX idx_strike_price (strike_price_amount),
    INDEX idx_purchased (purchased),
    INDEX idx_workflow (workflow_execution_arn)
);
```

**sub_tasks table** (new):
```sql
CREATE TABLE sub_tasks (
    id VARCHAR(36) PRIMARY KEY,
    plan_id VARCHAR(36) NOT NULL,
    description TEXT NOT NULL,
    dependencies JSON,  -- Array of sub_task IDs
    status ENUM('pending', 'in_progress', 'completed', 'failed') DEFAULT 'pending',
    retail_tools JSON,  -- Array of tool names needed
    bedrock_trace_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    FOREIGN KEY (plan_id) REFERENCES purchase_plans(id) ON DELETE CASCADE,
    INDEX idx_plan (plan_id),
    INDEX idx_status (status)
);
```

**orders table**:
```sql
CREATE TABLE orders (
    id VARCHAR(36) PRIMARY KEY,
    plan_id VARCHAR(36) NOT NULL,
    item_id VARCHAR(36) NOT NULL,
    vendor_id VARCHAR(100) NOT NULL,
    ondc_order_id VARCHAR(255),
    amount DECIMAL(10, 2),
    currency VARCHAR(3) DEFAULT 'INR',
    status ENUM('pending', 'confirmed', 'delivered', 'failed', 'cancelled') DEFAULT 'pending',
    bedrock_trace_id VARCHAR(255),
    workflow_execution_arn VARCHAR(512),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (plan_id) REFERENCES purchase_plans(id),
    FOREIGN KEY (item_id) REFERENCES plan_items(id),
    INDEX idx_plan (plan_id),
    INDEX idx_status (status),
    INDEX idx_vendor (vendor_id),
    INDEX idx_workflow (workflow_execution_arn)
);
```

**vendor_trust_scores table**:
```sql
CREATE TABLE vendor_trust_scores (
    vendor_id VARCHAR(100) PRIMARY KEY,
    delivery_reliability DECIMAL(5, 2),
    freshness_rating DECIMAL(5, 2),
    order_accuracy DECIMAL(5, 2),
    community_rating DECIMAL(5, 2),
    overall_score DECIMAL(5, 2),
    total_orders INT DEFAULT 0,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_overall_score (overall_score)
);
```

**autonomous_decisions table** (new):
```sql
CREATE TABLE autonomous_decisions (
    id VARCHAR(36) PRIMARY KEY,
    decision_type ENUM('purchase', 'vendor_selection', 'budget_rebalance', 'guardrail_block') NOT NULL,
    trigger_property VARCHAR(255),
    reasoning TEXT,
    confidence DECIMAL(5, 4),
    requires_approval BOOLEAN DEFAULT FALSE,
    approval_status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
    bedrock_trace_id VARCHAR(255),
    household_id VARCHAR(36),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (household_id) REFERENCES households(id),
    INDEX idx_household (household_id),
    INDEX idx_approval (approval_status),
    INDEX idx_created_at (created_at)
);
```

### Amazon DynamoDB Schema

**workflow_state table**:
```json
{
  "TableName": "kutumb-workflow-state",
  "KeySchema": [
    { "AttributeName": "execution_arn", "KeyType": "HASH" },
    { "AttributeName": "timestamp", "KeyType": "RANGE" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "execution_arn", "AttributeType": "S" },
    { "AttributeName": "timestamp", "AttributeType": "N" },
    { "AttributeName": "household_id", "AttributeType": "S" },
    { "AttributeName": "status", "AttributeType": "S" }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "household-status-index",
      "KeySchema": [
        { "AttributeName": "household_id", "KeyType": "HASH" },
        { "AttributeName": "status", "KeyType": "RANGE" }
      ]
    }
  ],
  "BillingMode": "PAY_PER_REQUEST",
  "StreamSpecification": {
    "StreamEnabled": true,
    "StreamViewType": "NEW_AND_OLD_IMAGES"
  }
}
```

**Example workflow_state item**:
```json
{
  "execution_arn": "arn:aws:states:region:account:execution:price-monitoring:exec-id",
  "timestamp": 1705320000,
  "household_id": "household-123",
  "goal_id": "goal-456",
  "workflow_type": "price-monitoring",
  "status": "RUNNING",
  "current_state": "PollVendors",
  "progress": 45.5,
  "next_action": "Check strike price for item-789",
  "state_history": [
    {
      "state_name": "InitializeMonitoring",
      "entered_time": 1705319000,
      "exited_time": 1705319005,
      "input": {...},
      "output": {...}
    }
  ],
  "ttl": 1705924800
}
```

### AWS OpenSearch Vector Engine Schema

**family_context index**:
```json
{
  "mappings": {
    "properties": {
      "household_id": { "type": "keyword" },
      "context_vector": { 
        "type": "knn_vector", 
        "dimension": 768,
        "method": {
          "name": "hnsw",
          "engine": "nmslib"
        }
      },
      "dietary_restrictions": { "type": "keyword" },
      "brand_preferences": {
        "type": "nested",
        "properties": {
          "brand": { "type": "keyword" },
          "confidence": { "type": "float" }
        }
      },
      "consumption_patterns": {
        "type": "nested",
        "properties": {
          "item_name": { "type": "text" },
          "quantity": { "type": "float" },
          "unit": { "type": "keyword" },
          "period_days": { "type": "integer" },
          "confidence": { "type": "float" }
        }
      },
      "location": { "type": "geo_point" },
      "cultural_preferences": { "type": "keyword" },
      "storage_tier": { "type": "keyword" },
      "access_count": { "type": "integer" },
      "last_accessed": { "type": "date" },
      "updated_at": { "type": "date" }
    }
  }
}
```

**cultural_calendar index**:
```json
{
  "mappings": {
    "properties": {
      "event_name": { "type": "text" },
      "region": { "type": "keyword" },
      "date": { "type": "date" },
      "items": {
        "type": "nested",
        "properties": {
          "name": { "type": "text" },
          "category": { "type": "keyword" },
          "priority": { "type": "keyword" },
          "typical_quantity": { "type": "float" },
          "unit": { "type": "keyword" }
        }
      },
      "variations": {
        "type": "nested",
        "properties": {
          "region": { "type": "keyword" },
          "additional_items": { "type": "text" }
        }
      }
    }
  }
}
```

### Amazon S3 Vectors Structure

**Product Embeddings (Cold Storage)**:
```
Bucket: kutumb-product-embeddings
Key Pattern: embeddings/{category}/{product_id}.json

Example: embeddings/groceries/rice-basmati-1kg.json
{
  "product_id": "rice-basmati-1kg",
  "product_name": "Basmati Rice 1kg",
  "category": "groceries",
  "embedding": [0.123, -0.456, 0.789, ...],  // 768 dimensions
  "metadata": {
    "typical_price": 150.00,
    "vendors": ["vendor-1", "vendor-2"],
    "last_updated": "2024-01-15T10:00:00Z"
  },
  "access_count": 5,
  "last_accessed": "2024-01-10T15:30:00Z"
}
```

**Promotion/Demotion Logic**:
- Access count >30 in last 30 days → Promote to OpenSearch
- Access count <10 in last 30 days → Demote to S3
- Check frequency: Daily batch job

### ElastiCache Redis Structure

**Price Cache**:
```
Key: price:{vendor_id}:{item_name}
Value: {
  "price": 150.00,
  "currency": "INR",
  "availability": true,
  "timestamp": "2024-01-15T10:30:00Z",
  "vendor_name": "Local Grocery Store"
}
TTL: 600 seconds (10 minutes)
```

**Vendor Catalog Cache**:
```
Key: catalog:{vendor_id}
Value: {
  "vendor_id": "vendor-123",
  "vendor_name": "Local Grocery Store",
  "items": [
    {
      "item_name": "Basmati Rice 1kg",
      "price": 150.00,
      "availability": true
    }
  ],
  "last_updated": "2024-01-15T10:00:00Z"
}
TTL: 600 seconds (10 minutes)
```

**Distributed Lock for Duplicate Prevention**:
```
Key: lock:purchase:{household_id}:{item_id}
Value: {
  "member_id": "member-456",
  "locked_at": "2024-01-15T10:30:00Z"
}
TTL: 60 seconds
```

**Retail Tools Registry Cache**:
```
Key: tools:registry
Value: {
  "tools": [
    {
      "name": "price_comparison",
      "description": "Compare prices across ONDC vendors",
      "capabilities": ["price_search", "vendor_ranking"],
      "api_endpoint": "https://api.ondc.org/price-compare"
    },
    {
      "name": "vendor_selection",
      "description": "Select optimal vendor based on multiple factors",
      "capabilities": ["trust_scoring", "delivery_estimation"],
      "api_endpoint": "https://api.ondc.org/vendor-select"
    }
  ],
  "last_updated": "2024-01-15T10:00:00Z"
}
TTL: 3600 seconds (1 hour)
```

### Amazon S3 Audit Logs

**Workflow Audit Trail**:
```
Bucket: kutumb-audit-logs
Key Pattern: workflows/{year}/{month}/{day}/{execution_arn}.json

Example: workflows/2024/01/15/arn-aws-states-execution-123.json
{
  "execution_arn": "arn:aws:states:region:account:execution:price-monitoring:exec-123",
  "workflow_type": "price-monitoring",
  "household_id": "household-456",
  "goal_id": "goal-789",
  "start_time": "2024-01-15T10:00:00Z",
  "end_time": "2024-01-17T14:30:00Z",
  "status": "SUCCEEDED",
  "state_transitions": [
    {
      "state_name": "InitializeMonitoring",
      "entered_time": "2024-01-15T10:00:00Z",
      "exited_time": "2024-01-15T10:00:05Z",
      "input": {...},
      "output": {...}
    },
    {
      "state_name": "PollVendors",
      "entered_time": "2024-01-15T10:02:00Z",
      "exited_time": "2024-01-15T10:02:10Z",
      "input": {...},
      "output": {...}
    }
  ],
  "decisions": [
    {
      "decision_id": "decision-123",
      "decision_type": "purchase",
      "trigger_property": "Property 13: Strike Price Met",
      "reasoning": "Price dropped to ₹140, below strike price of ₹150",
      "confidence": 0.95,
      "bedrock_trace_id": "bedrock-trace-456"
    }
  ]
}
```

**EventBridge Replay Log**:
```
Bucket: kutumb-eventbridge-replay
Key Pattern: failed-calls/{year}/{month}/{day}/{event_id}.json

Example: failed-calls/2024/01/15/event-123.json
{
  "event_id": "event-123",
  "source": "kutumb.market-monitor",
  "detail_type": "VendorAPIFailure",
  "timestamp": "2024-01-15T10:30:00Z",
  "vendor_id": "vendor-789",
  "item_id": "item-456",
  "error_reason": "Connection timeout",
  "retry_count": 3,
  "next_retry": "2024-01-15T10:35:00Z",
  "max_retries": 288,
  "ttl": "2024-01-16T10:30:00Z"
}
```

**Retention Policy**:
- Workflow audit logs: 90 days
- EventBridge replay logs: 7 days
- Lifecycle policy: Transition to S3 Glacier after retention period


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system - essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Low Confidence Triggers Clarification

*For any* voice transcription result with confidence score below 70%, the Voice_Processor should return a clarification request containing the uncertain words, rather than proceeding with uncertain interpretation.

**Validates: Requirements 1.4, 14.1**

### Property 2: Dietary Restrictions Are Never Violated

*For any* household goal and any dietary restriction in Family_Memory, the generated Purchase_Plan should not contain any items that violate those restrictions.

**Validates: Requirements 2.2**

### Property 3: Regional Cultural Items Are Included

*For any* festival goal and region combination, the Goal_Interpreter should query Cultural_Calendar and include region-specific items in the Purchase_Plan (e.g., sugarcane for Pongal in Tamil Nadu, kites for Makar Sankranti in Gujarat).

**Validates: Requirements 2.1, 9.1, 9.3**

### Property 4: Ambiguous Goals Trigger Clarification

*For any* goal that lacks specific category information (e.g., "monthly groceries" without details), the Goal_Interpreter should return clarifying questions rather than generating a complete Purchase_Plan.

**Validates: Requirements 2.4**

### Property 5: Brand Preferences Are Prioritized

*For any* Purchase_Plan where Family_Memory contains brand preferences, those preferred brands should appear first in the item options, ordered by confidence score.

**Validates: Requirements 2.5**

### Property 6: Regional Vocabulary Maps to Standard Terms

*For any* regional vocabulary term (e.g., "saaman" in Tamil, "saman" in Hindi), the Bhashini_Translator should map it to the correct standard term consistently.

**Validates: Requirements 3.5**

### Property 7: All Vendors Are Queried for Each Item

*For any* Purchase_Plan item, the ONDC_Gateway should query all registered local vendors in the household's region for that item.

**Validates: Requirements 4.1**

### Property 8: Vendor Evaluation Includes All Required Factors

*For any* vendor comparison, the Negotiation_Agent should evaluate price, Vendor_Trust_Score, delivery time, and freshness indicators - no factor should be omitted.

**Validates: Requirements 4.2**

### Property 9: Basket Consolidation Is Optimized

*For any* set of items where one vendor can supply multiple items, the Negotiation_Agent should prefer that vendor over splitting the order (assuming price and trust score are within 10% of alternatives).

**Validates: Requirements 4.3**

### Property 10: ONDC Protocol Compliance

*For any* order placed through ONDC_Gateway, the message format should validate against ONDC protocol specifications for order creation, confirmation, and tracking.

**Validates: Requirements 4.4**

### Property 11: Out-of-Stock Triggers Alternative Selection

*For any* item where the preferred vendor is out of stock, the ONDC_Gateway should automatically select an alternative vendor based on Negotiation_Agent recommendations.

**Validates: Requirements 4.5**

### Property 12: Multi-Vendor Sourcing Maintains Goal Coherence

*For any* Household_Goal, if items are split across multiple vendors (up to 5), all items in the original Purchase_Plan should be covered - no items should be dropped.

**Validates: Requirements 4.6**

### Property 13: Strike Price Persistence Completeness

*For any* Strike_Price definition, the persisted record should include item specifications, strike price amount, validity period, and goal linkage - no required field should be null.

**Validates: Requirements 5.1, 15.3**

### Property 14: Purchase Completion Triggers Notifications

*For any* completed autonomous purchase, both SMS and in-app notifications should be sent to the household member who created the goal.

**Validates: Requirements 5.4**

### Property 15: Purchase Failure Provides Alternatives

*For any* autonomous purchase that fails after 3 retry attempts, the system should log the failure reason and provide alternative vendor options in the notification.

**Validates: Requirements 5.5, 14.3**

### Property 16: Budget Exhaustion Pauses Triggers

*For any* Household_Goal where cumulative spending reaches or exceeds the Household_Budget, all pending Strike_Price triggers for that goal should be paused.

**Validates: Requirements 5.6**

### Property 17: Exponential Backoff on Rate Limiting

*For any* vendor API that returns a rate limit error, the Market_Monitor should retry with exponentially increasing delays (1s, 2s, 4s, 8s, ...) up to a maximum of 64 seconds.

**Validates: Requirements 6.2, 14.2, 15.5**

### Property 18: Significant Price Changes Trigger Re-evaluation

*For any* price change exceeding 5% threshold, the Market_Monitor should update the Redis cache and trigger Negotiation_Agent re-evaluation of the Purchase_Plan.

**Validates: Requirements 6.3**

### Property 19: Vendor Failure Doesn't Block Other Vendors

*For any* vendor API failure, the Market_Monitor should continue polling all other vendors without blocking or delay.

**Validates: Requirements 6.4**

### Property 20: Strike Price Items Are Prioritized Under Load

*For any* high-load scenario (>80% capacity), the Market_Monitor should poll items with Strike_Price definitions before items without strike prices.

**Validates: Requirements 6.5**

### Property 21: Stale Price Data Is Excluded

*For any* price data older than 10 minutes, the Market_Monitor should mark it as stale and exclude it from autonomous purchase decisions.

**Validates: Requirements 6.6**

### Property 22: Dietary Restrictions Are Member-Associated

*For any* dietary restriction stored in Family_Memory, it should be associated with specific household members, not just the household as a whole.

**Validates: Requirements 7.1**

### Property 23: Brand Confidence Correlates with Purchase Frequency

*For any* brand preference in Family_Memory, the confidence score should increase with purchase frequency and decrease with time since last purchase.

**Validates: Requirements 7.2**

### Property 24: Preference Conflicts Surface for Clarification

*For any* conflicting preferences between household members (e.g., different Strike_Prices for the same item), the Family_Memory should return a conflict indicator to Goal_Interpreter rather than silently choosing one.

**Validates: Requirements 7.6**

### Property 25: Budget Tracking Is Accurate

*For any* Household_Goal with a budget and any sequence of purchases, the cumulative spending tracked by Kutumb_Agent should equal the sum of all purchase amounts for that goal.

**Validates: Requirements 8.1**

### Property 26: Price Increases Trigger Alternative Proposals

*For any* key item whose price increase would cause budget overrun, the Negotiation_Agent should propose alternatives (cheaper brands, smaller quantities, or substitutes).

**Validates: Requirements 8.2**

### Property 27: Alternatives Maintain Goal Achievement

*For any* alternative proposal, essential items for the goal (as defined by Cultural_Calendar and item priority) should still be present in the revised Purchase_Plan.

**Validates: Requirements 8.3**

### Property 28: Small Budget Overruns Request Approval

*For any* budget overrun between 0% and 10%, the Kutumb_Agent should send a notification requesting user approval to proceed, but not pause autonomous purchases.

**Validates: Requirements 8.4**

### Property 29: Large Budget Overruns Pause Autonomous Mode

*For any* budget overrun of 10% or more, the Kutumb_Agent should immediately pause all autonomous purchases for that goal and present rebalancing options.

**Validates: Requirements 8.5**

### Property 30: Budget Reallocation Uses Priority Scores

*For any* budget reallocation, the Negotiation_Agent should use item priority scores from Cultural_Calendar and Family_Memory to determine which items to reduce or remove.

**Validates: Requirements 8.6**

### Property 31: Upcoming Events Trigger Proactive Suggestions

*For any* cultural event in the Cultural_Calendar within 2 weeks, the Kutumb_Agent should proactively suggest a relevant Purchase_Plan to the household.

**Validates: Requirements 9.2**

### Property 32: Overlapping Cultural Events Are Merged

*For any* two or more cultural events that overlap in time (e.g., Diwali and Kali Puja), the Goal_Interpreter should merge their requirements and highlight overlapping items to avoid duplicate purchases.

**Validates: Requirements 9.4**

### Property 33: User Corrections Update Cultural Calendar

*For any* user correction to a festival shopping list (adding or removing items), the Kutumb_Agent should update the Cultural_Calendar for that festival and region.

**Validates: Requirements 9.5**

### Property 34: Vendor Trust Score Formula Is Correct

*For any* vendor, the Vendor_Trust_Score should be calculated as: (delivery_reliability × 0.4) + (freshness_rating × 0.3) + (order_accuracy × 0.2) + (community_rating × 0.1), with all inputs normalized to 0-100 scale.

**Validates: Requirements 10.1**

### Property 35: Vendor Selection Weights Trust and Price

*For any* vendor comparison, the Negotiation_Agent should weight Vendor_Trust_Score at 30% and price at 70% in the optimization function.

**Validates: Requirements 10.2**

### Property 36: Low Trust Vendors Are Excluded

*For any* vendor with Vendor_Trust_Score below 60/100, the Negotiation_Agent should exclude that vendor from autonomous purchase consideration.

**Validates: Requirements 10.3**

### Property 37: New Vendors Get Neutral Default Score

*For any* vendor with no trust data, the Kutumb_Agent should assign a default score of 70/100 and flag the vendor as "unverified" in the UI.

**Validates: Requirements 10.4**

### Property 38: Purchase Completion Prompts Feedback

*For any* completed purchase, the Kutumb_Agent should prompt the user for feedback on delivery, freshness, and accuracy within 24 hours of delivery.

**Validates: Requirements 10.5**

### Property 39: Recent Ratings Are Weighted Higher

*For any* vendor trust score calculation using community ratings, ratings from the last 30 days should be weighted 3x higher than older ratings.

**Validates: Requirements 10.6**

### Property 40: Regular Patterns Generate Consumption Rates

*For any* item purchased at regular intervals (variance < 20%), the Kutumb_Agent should calculate a Consumption_Pattern rate (quantity per time period).

**Validates: Requirements 11.1**

### Property 41: Low Stock Triggers Replenishment Suggestions

*For any* item with Consumption_Pattern data, when estimated current stock falls below 20% of typical consumption cycle, the Kutumb_Agent should suggest replenishment.

**Validates: Requirements 11.2**

### Property 42: Upcoming Events Increase Consumption Predictions

*For any* item associated with an upcoming cultural event, the Kutumb_Agent should predict increased consumption (based on historical event data) and suggest advance purchases.

**Validates: Requirements 11.3**

### Property 43: Predictive Suggestions Include Confidence

*For any* predictive replenishment suggestion, the system should include a confidence level (0-100%) and allow the user to approve, modify, or dismiss.

**Validates: Requirements 11.4**

### Property 44: Dismissed Suggestions Adjust Future Predictions

*For any* predictive suggestion that is dismissed by the user, the Kutumb_Agent should reduce the confidence of similar future predictions by 10-20%.

**Validates: Requirements 11.5**

### Property 45: Seasonal Patterns Affect Predictions

*For any* item with detected seasonal patterns (e.g., more cold drinks in summer), consumption predictions should vary by season with at least 15% difference between peak and off-peak.

**Validates: Requirements 11.6**

### Property 46: Autonomous Setup Requires Authentication

*For any* attempt to enable autonomous purchase mode, the Kutumb_Agent should require biometric or 2FA authentication before allowing the change.

**Validates: Requirements 12.1**

### Property 47: High-Value Purchases Require Voice Confirmation

*For any* autonomous purchase with transaction amount above ₹500, the Kutumb_Agent should request voice confirmation from the user before executing the purchase, with a 5-minute timeout.

**Validates: Requirements 12.2**

### Property 48: Per-Transaction Limits Are Enforced

*For any* autonomous purchase, the transaction amount should not exceed the user-configured per-transaction limit (default ₹500, max ₹5000).

**Validates: Requirements 12.3**

### Property 49: Daily Spending Limits Are Enforced

*For any* day, the sum of all autonomous purchases should not exceed the user-configured daily limit (default ₹2000).

**Validates: Requirements 12.4**

### Property 50: Limit Violations Request Approval

*For any* transaction that would exceed per-transaction or daily limits, the Autonomous_Buyer should request explicit user approval via push notification with 5-minute timeout.

**Validates: Requirements 12.5**

### Property 51: Suspicious Activity Pauses Autonomous Mode

*For any* suspicious activity pattern (e.g., 5+ purchases in 1 hour, or purchases from new vendors exceeding ₹1000), the Kutumb_Agent should pause autonomous mode and alert the user.

**Validates: Requirements 12.7**

### Property 52: Autonomous Decisions Include Transparency

*For any* autonomous decision (purchase, vendor selection, budget reallocation), the Kutumb_Agent should log the decision with AI-generated reasoning, confidence score, and triggering property for user review.

**Validates: Requirements 12.8**

### Property 52: Autonomous Decisions Include Transparency

*For any* autonomous decision (purchase, vendor selection, budget reallocation), the Kutumb_Agent should log the decision with AI-generated reasoning, confidence score, and triggering property for user review.

**Validates: Requirements 12.8**

### Property 53: Unparseable Intent Triggers Language-Matched Clarification

*For any* input where Bhashini_Translator cannot parse intent with confidence >50%, the Kutumb_Agent should ask clarifying questions in the same language as the original input.

**Validates: Requirements 14.4**

### Property 54: Unexpected Errors Are Logged and User-Friendly

*For any* unexpected system error, the Kutumb_Agent should log the full stack trace for debugging AND display a user-friendly error message in the user's preferred language.

**Validates: Requirements 14.5**

### Property 55: System Restart Restores Active State

*For any* system restart, all active Household_Goals, Strike_Price triggers, and pending Purchase_Plans should be restored from MySQL within 10 seconds.

**Validates: Requirements 15.4**

### Property 56: Data Inconsistency Triggers Reconciliation

*For any* detected inconsistency between MySQL and OpenSearch (e.g., goal exists in MySQL but not in OpenSearch), the Kutumb_Agent should trigger a reconciliation job and alert the operations team.

**Validates: Requirements 15.6**

### Property 57: Household Goals Are Visible to All Members

*For any* Household_Goal created by one member, all other authorized members of that household should see the goal in their interface within 1 second.

**Validates: Requirements 16.1**

### Property 58: Item Additions Notify All Members

*For any* item added to a Purchase_Plan by one member, real-time notifications should be sent to all other household members.

**Validates: Requirements 16.2**

### Property 59: Simultaneous Purchases Are Detected

*For any* two household members attempting to purchase the same item within 60 seconds, the Kutumb_Agent should detect the conflict using distributed locks and request confirmation from both members.

**Validates: Requirements 16.3**

### Property 60: Offline Purchases Update Plans and Memory

*For any* item marked as "already purchased offline" by a member, the item should be removed from all active Purchase_Plans AND the purchase should be recorded in Family_Memory for consumption pattern tracking.

**Validates: Requirements 16.4**

### Property 61: Conflicting Preferences Use Conservative Constraint

*For any* conflicting preferences between household members (e.g., Member A sets Strike_Price at ₹100, Member B sets it at ₹80 for the same item), the Kutumb_Agent should use the most conservative constraint (₹80 in this case).

**Validates: Requirements 16.5**

### Property 62: New Members Trigger Preference Collection

*For any* new member added to a household, the Kutumb_Agent should immediately request their dietary restrictions, brand preferences, and consumption patterns to update Family_Memory.

**Validates: Requirements 16.6**

### Property 63: Workflow Resumes After System Restart

*For any* active Step Functions workflow, if the system restarts or is redeployed, the workflow should resume from the last successful state within 30 seconds.

**Validates: Requirements 17.3**

### Property 64: Failed Vendor Calls Are Captured for Replay

*For any* vendor API call that fails, EventBridge should capture the failed call with all parameters and schedule it for replay when the vendor is online.

**Validates: Requirements 17.2**

### Property 65: Workflows Exceeding 7 Days Notify User

*For any* workflow that has been running for more than 7 days without completion, the Kutumb_Agent should notify the user and request guidance on whether to continue or cancel.

**Validates: Requirements 17.5**

### Property 66: Complex Goals Are Decomposed into Sub-Tasks

*For any* complex household goal (e.g., "Plan my daughter's birthday party"), the Bedrock_Agent should decompose it into multiple sub-tasks with clear descriptions and dependencies.

**Validates: Requirements 18.1**

### Property 67: Sub-Task Execution Respects Dependencies

*For any* sub-task with dependencies, the Bedrock_Agent should not execute it until all dependent sub-tasks have completed successfully.

**Validates: Requirements 18.2**

### Property 68: Sub-Task Failures Trigger Alternative Planning

*For any* sub-task that fails, the Bedrock_Agent should reason about alternatives and adjust the plan without requiring user intervention (unless no alternatives exist).

**Validates: Requirements 18.3**

### Property 69: Bedrock Agent Calls Appropriate Retail Tools

*For any* sub-task requiring external capabilities (price comparison, vendor selection), the Bedrock_Agent should call the appropriate Retail_Tools through AgentCore Gateway.

**Validates: Requirements 18.4**

### Property 70: AI Decisions Include Human-Readable Explanations

*For any* decision made by Bedrock_Agent, the system should generate and store a human-readable explanation of the reasoning process.

**Validates: Requirements 18.5**

### Property 71: Tool Discovery Selects Correct Tool

*For any* task requiring specific capabilities, the Bedrock_AgentCore_Gateway should discover and select a Retail_Tool that matches those capabilities with at least 90% accuracy.

**Validates: Requirements 19.5**

### Property 72: Tool Failures Trigger Automatic Fallback

*For any* Retail_Tool that fails during execution, the Bedrock_AgentCore_Gateway should automatically fall back to an alternative tool without user intervention.

**Validates: Requirements 19.4**

### Property 73: New Tools Are Available Within 1 Minute

*For any* new Retail_Tool registered in the system, the Bedrock_AgentCore_Gateway should make it discoverable to all agents within 1 minute.

**Validates: Requirements 19.3**

### Property 74: Frequently Accessed Products Promoted to Hot Storage

*For any* product embedding accessed more than once per day for 7 consecutive days, the system should promote it from S3_Vectors to OpenSearch Vector Engine.

**Validates: Requirements 20.5**

### Property 75: Infrequently Accessed Products Demoted to Cold Storage

*For any* product embedding accessed less than once per day for 30 consecutive days, the system should demote it from OpenSearch to S3_Vectors.

**Validates: Requirements 20.6**

### Property 76: S3 Vector Retrieval Completes Within 2 Seconds

*For any* product embedding stored in S3_Vectors, retrieval should complete within 2 seconds.

**Validates: Requirements 20.3**

### Property 77: Storage Cost Reduction Achieves 90%

*For any* system deployment with >1M product embeddings, using S3_Vectors for cold storage should achieve at least 90% cost reduction compared to storing all embeddings in OpenSearch.

**Validates: Requirements 20.4**

### Property 78: Bedrock Guardrails Enforce All Spending Limits

*For any* autonomous purchase attempt, Bedrock_Guardrails should validate against all configured limits (per-transaction, daily, monthly) and block any transaction exceeding those limits.

**Validates: Requirements 21.1**

### Property 79: Limit Violations Require Voice Confirmation

*For any* purchase that would exceed configured limits, Bedrock_Guardrails should block the transaction and request voice confirmation from the user.

**Validates: Requirements 21.2**

### Property 80: Unusual Spending Patterns Pause Autonomous Mode

*For any* unusual spending pattern detected (e.g., 5+ purchases in 1 hour), Bedrock_Guardrails should pause autonomous mode and alert the user.

**Validates: Requirements 21.3**

### Property 81: New Vendors Require Explicit Approval

*For any* autonomous purchase from a vendor the household has never used before, Bedrock_Guardrails should require explicit user approval for the first purchase.

**Validates: Requirements 21.4**

### Property 82: Guardrail Blocks Are Logged with Reasoning

*For any* transaction blocked by Bedrock_Guardrails, the system should log the reason and present it to the user in their preferred language.

**Validates: Requirements 21.5**

### Property 83: Market Monitor Polls 500 Vendors Within 30 Seconds

*For any* poll cycle with up to 500 active vendors, the Market_Monitor should complete the full cycle within 30 seconds using Golang concurrency.

**Validates: Requirements 22.4**

### Property 84: Vendor Rate Limits Are Respected

*For any* vendor API with rate limits, the Market_Monitor should respect those limits using token bucket algorithm and never exceed them.

**Validates: Requirements 22.2**

### Property 85: Slow Vendor APIs Timeout Without Blocking

*For any* vendor API that takes longer than 5 seconds to respond, the Market_Monitor should timeout and continue polling other vendors without blocking.

**Validates: Requirements 22.5**

### Property 86: API Gateway Authenticates All Requests

*For any* incoming request to API_Gateway, the system should authenticate the user using JWT tokens before routing to Lambda_Orchestrator.

**Validates: Requirements 23.1**

### Property 87: API Gateway Routes Requests Within 100ms

*For any* authenticated request, API_Gateway should route it to Lambda_Orchestrator within 100 milliseconds.

**Validates: Requirements 23.2**

### Property 88: Rate Limiting Throttles Excessive Requests

*For any* user making more than 10 requests per second, API_Gateway should throttle additional requests and return 429 status.

**Validates: Requirements 23.3**

### Property 89: Workflow Audit Trail Logs All State Transitions

*For any* Step Functions workflow execution, the system should log every state transition with timestamp, input data, and output data.

**Validates: Requirements 24.1**

### Property 90: Completed Workflows Generate Human-Readable Summary

*For any* workflow that completes (successfully or with failure), the system should generate a human-readable summary of all actions taken.

**Validates: Requirements 24.2**

### Property 91: Workflow History Retrieval Within 1 Second

*For any* user request for workflow history, the system should retrieve and display it within 1 second.

**Validates: Requirements 24.3**

### Property 92: Audit Logs Retained for 90 Days

*For any* workflow audit log, the system should retain it in S3 for at least 90 days before archiving to Glacier.

**Validates: Requirements 24.4**

### Property 93: Failed Workflows Include Detailed Error Information

*For any* workflow that fails, the audit trail should include detailed error information and the exact state where failure occurred.

**Validates: Requirements 24.5**

## Error Handling

### Voice Processing Errors

**Low Confidence Transcription**:
- Threshold: confidence < 70%
- Action: Return uncertain words to user, request clarification
- Retry: Allow up to 3 retries before suggesting text input fallback

**Language Detection Failure**:
- Threshold: No language detected with confidence > 50%
- Action: Prompt user to select language manually
- Fallback: Default to household's primary language from profile

**AI4Bharat API Timeout**:
- Timeout: 3 seconds
- Action: Retry once, then fall back to text input
- User Message: "Voice processing is slow. Would you like to type instead?"

### Asynchronous Workflow Errors

**Step Functions Workflow Timeout**:
- Timeout: 7 days maximum per workflow
- Action: Notify user, request guidance to continue or cancel
- Cleanup: Archive workflow state to S3, mark as timed out in DynamoDB

**Workflow State Corruption**:
- Detection: Checksum validation on state transitions
- Action: Attempt recovery from last known good state
- Fallback: Restart workflow from beginning with user notification
- Alert: Notify operations team via CloudWatch Alarms

**DynamoDB Write Failure**:
- Retry Strategy: Exponential backoff (1s, 2s, 4s, 8s)
- Max Retries: 5 attempts
- Action: If all fail, log to CloudWatch and alert operations
- User Impact: Workflow continues, state logged to S3 as backup

**EventBridge Replay Exhaustion**:
- Max Retries: 288 attempts (24 hours at 5-minute intervals)
- Action: After exhaustion, log to dead-letter queue
- Notification: Alert user that vendor is persistently unavailable
- Alternative: Suggest switching to different vendor

### Bedrock Agent Errors

**Bedrock API Timeout**:
- Timeout: 30 seconds for agent invocation
- Retry Strategy: Exponential backoff (2s, 4s, 8s)
- Max Retries: 3 attempts
- Fallback: Use rule-based decomposition for simple goals
- User Message: "AI processing is slow. Using simplified planning."

**Bedrock Guardrails Block**:
- Action: Log block reason with Bedrock trace ID
- Notification: Send push notification with clear explanation
- User Options: Adjust limits, approve override, or cancel
- Timeout: 5 minutes for user response, default to cancel

**Agent Reasoning Failure**:
- Detection: Confidence score < 50% or invalid output format
- Action: Request user clarification on goal
- Fallback: Break goal into smaller sub-goals
- Log: Store failure for model improvement

**AgentCore Gateway Tool Discovery Failure**:
- Threshold: No tools found matching task requirements
- Action: Use default ONDC search tool
- Notification: Log to CloudWatch for tool registry review
- User Impact: Minimal (fallback tool provides basic functionality)

### ONDC Integration Errors

**Vendor API Failure**:
- Retry Strategy: Exponential backoff (1s, 2s, 4s, 8s, 16s, 32s, 64s max)
- Max Retries: 7 attempts
- EventBridge: Capture failed call for replay
- Action: Continue with other vendors, log failure
- User Notification: Only if all vendors fail

**Order Placement Failure**:
- Retry Strategy: 3 immediate retries
- Action: If all fail, notify user with error details and alternative vendors
- Rollback: Mark item as unpurchased, restore budget
- EventBridge: Log for analysis and potential replay

**Price Data Staleness**:
- Threshold: >10 minutes old
- Action: Mark as stale, exclude from autonomous decisions
- Trigger: Force refresh from vendor API via Market Monitor
- Cache: Update Redis with fresh data

**ONDC Protocol Violation**:
- Detection: Response doesn't match ONDC schema
- Action: Log violation with vendor ID and response
- Notification: Alert operations team for vendor review
- Fallback: Exclude vendor from future queries for 24 hours

### Budget and Constraint Violations

**Budget Overrun <10%**:
- Action: Send notification requesting approval
- Timeout: 5 minutes for user response
- Default: If no response, do not proceed
- Log: Store decision in autonomous_decisions table

**Budget Overrun ≥10%**:
- Action: Immediately pause autonomous purchases
- Notification: Present rebalancing options via Bedrock Agent
- Require: Explicit user action to resume
- Workflow: Pause Step Functions execution until user responds

**Transaction Limit Exceeded**:
- Action: Request explicit approval via push notification
- Timeout: 5 minutes
- Default: If no response, cancel purchase
- Guardrails: Bedrock Guardrails enforces block

**Daily Limit Exceeded**:
- Action: Pause autonomous purchases for remainder of day
- Notification: Alert user with spending summary
- Resume: Automatically at midnight (household timezone)
- Workflow: Pause all active price monitoring workflows

### Data Persistence Errors

**RDS MySQL Write Failure**:
- Retry Strategy: Exponential backoff (1s, 2s, 4s)
- Max Retries: 3 attempts
- Action: If all fail, notify user and queue for retry
- Critical Data: Goals, purchases, budgets
- Backup: Write to S3 as fallback

**OpenSearch Write Failure**:
- Retry Strategy: Exponential backoff (1s, 2s, 4s)
- Max Retries: 3 attempts
- Action: If all fail, log error and continue (non-critical)
- Reconciliation: Trigger reconciliation job after 1 hour
- Fallback: Use S3 Vectors for reads

**S3 Write Failure**:
- Retry Strategy: Exponential backoff (1s, 2s, 4s, 8s)
- Max Retries: 5 attempts
- Action: If all fail, alert operations team
- Impact: Audit logs may be incomplete
- Mitigation: CloudWatch Logs as backup

**Data Inconsistency Detection**:
- Check Frequency: Every 6 hours via scheduled Lambda
- Action: Trigger reconciliation job
- Alert: Notify operations team via PagerDuty
- User Impact: None (transparent reconciliation)
- Reconciliation: Compare RDS, OpenSearch, DynamoDB states

### Household Coordination Errors

**Duplicate Purchase Detection**:
- Lock Timeout: 60 seconds in Redis
- Action: Request confirmation from both members
- Resolution: First to confirm wins, second is notified
- Fallback: If lock acquisition fails, use DynamoDB conditional writes

**AppSync Connection Loss**:
- Retry Strategy: Immediate reconnection with exponential backoff
- Max Retries: 10 attempts
- Fallback: Poll for updates every 5 seconds via API Gateway
- User Notification: "Real-time updates paused. Refreshing..."

**Conflicting Preferences**:
- Resolution Strategy: Use most conservative constraint
- Notification: Inform all members of the applied constraint
- Override: Allow household admin to set explicit preference
- Log: Store conflict resolution in autonomous_decisions table

### High-Concurrency Errors

**Lambda Throttling**:
- Detection: TooManyRequestsException from Lambda
- Action: Queue requests in SQS for retry
- Backoff: Exponential backoff (1s, 2s, 4s, 8s)
- Scaling: Request Lambda concurrency limit increase

**ElastiCache Connection Pool Exhaustion**:
- Detection: Connection timeout errors
- Action: Implement connection pooling with max size
- Fallback: Direct database queries (slower but functional)
- Alert: CloudWatch alarm for connection pool metrics

**DynamoDB Throttling**:
- Detection: ProvisionedThroughputExceededException
- Action: Exponential backoff with jitter
- Scaling: DynamoDB auto-scaling adjusts capacity
- Fallback: Write to S3, reconcile later

## Testing Strategy

### Dual Testing Approach

Kutumb requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Example: Test that a specific Pongal goal generates expected items for Tamil Nadu
- Example: Test that Strike_Price trigger with exact price match executes purchase
- Example: Test ONDC protocol message format for a sample order
- Example: Test Step Functions workflow state transitions
- Example: Test Bedrock Agent prompt responses for known inputs
- Edge Case: Test empty voice input handling
- Edge Case: Test budget exactly at limit
- Edge Case: Test workflow timeout at 7 days
- Integration: Test end-to-end flow from voice input to purchase
- Integration: Test EventBridge replay mechanism
- Integration: Test S3 Vectors promotion/demotion logic

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random household goals, dietary restrictions, budgets
- Generate random price changes, vendor responses, cultural events
- Generate random workflow states and transitions
- Generate random Bedrock Agent responses
- Verify properties hold for all generated inputs
- Minimum 100 iterations per property test

### Property-Based Testing Configuration

**Testing Library**: Use `gopter` for Golang property-based testing

**Test Configuration**:
```go
parameters := gopter.DefaultTestParameters()
parameters.MinSuccessfulTests = 100
parameters.MaxSize = 50
parameters.Workers = 4  // Parallel test execution
```

**Generator Strategy**:
- Household goals: Random festival names + regions
- Dietary restrictions: Random combinations of vegetarian, vegan, Jain, halal, allergies
- Prices: Random values between ₹10 and ₹10,000
- Consumption patterns: Random quantities and time periods
- Cultural events: Random dates within next 90 days
- Workflow states: Random state transitions and execution times
- Bedrock responses: Mock responses with varying confidence scores
- Vendor availability: Random online/offline patterns

**Test Tagging**:
Each property test must include a comment tag:
```go
// Feature: kutumb, Property 2: Dietary Restrictions Are Never Violated
func TestDietaryRestrictionsNeverViolated(t *testing.T) {
    // property test implementation
}
```

### Unit Test Balance

- Focus unit tests on specific examples that demonstrate correct behavior
- Use property tests for comprehensive input coverage
- Unit tests should cover:
  - Specific cultural festivals (Pongal, Diwali, Eid, Christmas)
  - Specific dietary restrictions (vegetarian, Jain, halal)
  - Integration between components (Voice → Goal → ONDC → Purchase)
  - Asynchronous workflows (Step Functions state transitions)
  - Bedrock Agent reasoning (goal decomposition, vendor selection)
  - EventBridge replay mechanism
  - S3 Vectors promotion/demotion
  - Error conditions (API failures, timeouts, invalid input)
  - Edge cases (empty input, zero budget, single vendor)

### Testing Priorities

**Critical Path (Must Have 100% Coverage)**:
1. Dietary restriction enforcement (Property 2)
2. Budget tracking and enforcement (Properties 25, 28, 29)
3. Strike price execution (Properties 13, 16)
4. ONDC protocol compliance (Property 10)
5. Household coordination (Properties 57, 59)
6. Bedrock Guardrails enforcement (Properties 78, 79, 80)
7. Workflow state persistence (Properties 63, 89)
8. EventBridge replay (Property 64)

**High Priority (Must Have >90% Coverage)**:
1. Cultural context awareness (Properties 3, 31, 32)
2. Vendor trust scoring (Properties 34, 35, 36)
3. Autonomous purchase limits (Properties 47, 48, 49)
4. Error handling and retries (Properties 17, 52)
5. Bedrock Agent reasoning (Properties 66, 67, 68, 69)
6. AgentCore Gateway tool discovery (Properties 71, 72, 73)
7. S3 Vectors cost optimization (Properties 74, 75, 76, 77)
8. API Gateway authentication and routing (Properties 86, 87, 88)

**Medium Priority (Must Have >80% Coverage)**:
1. Predictive replenishment (Properties 40, 41, 42)
2. Brand preferences (Properties 5, 23)
3. Market monitoring (Properties 18, 19, 20, 21)
4. Workflow audit trail (Properties 89, 90, 91, 92, 93)

### Asynchronous Testing Patterns

**Step Functions Workflow Testing**:
```go
func TestPriceMonitoringWorkflow(t *testing.T) {
    // Create mock Step Functions execution
    mockSFN := &mockStepFunctions{}
    
    // Start workflow
    execARN, err := startPriceMonitoringWorkflow(ctx, goal)
    require.NoError(t, err)
    
    // Simulate state transitions
    mockSFN.TransitionTo("InitializeMonitoring")
    mockSFN.TransitionTo("WaitForPollInterval")
    mockSFN.TransitionTo("PollVendors")
    
    // Verify state is persisted in DynamoDB
    state, err := getWorkflowState(ctx, execARN)
    require.NoError(t, err)
    assert.Equal(t, "PollVendors", state.CurrentState)
    
    // Simulate system restart
    mockSFN.Restart()
    
    // Verify workflow resumes from last state
    state, err = getWorkflowState(ctx, execARN)
    require.NoError(t, err)
    assert.Equal(t, "PollVendors", state.CurrentState)
}
```

**EventBridge Replay Testing**:
```go
func TestEventBridgeReplay(t *testing.T) {
    // Simulate vendor API failure
    mockVendor := &mockVendorAPI{available: false}
    
    // Attempt to poll vendor
    err := marketMonitor.PollVendor(ctx, vendorID)
    require.Error(t, err)
    
    // Verify event captured in EventBridge
    events := mockEventBridge.GetEvents("kutumb.market-monitor", "VendorAPIFailure")
    assert.Len(t, events, 1)
    
    // Simulate vendor coming online
    mockVendor.available = true
    
    // Trigger replay
    mockEventBridge.ReplayEvents()
    
    // Verify successful retry
    price, err := marketMonitor.GetCurrentPrice(ctx, itemID, vendorID)
    require.NoError(t, err)
    assert.NotNil(t, price)
}
```

**Bedrock Agent Mocking**:
```go
func TestBedrockAgentGoalDecomposition(t *testing.T) {
    // Mock Bedrock Agent response
    mockBedrock := &mockBedrockAgent{
        responses: map[string]interface{}{
            "decompose_goal": PurchasePlan{
                Items: []PlanItem{
                    {Name: "Rice", Quantity: 5, Unit: "kg", Priority: Essential},
                    {Name: "Jaggery", Quantity: 2, Unit: "kg", Priority: Essential},
                },
                SubTasks: []SubTask{
                    {Description: "Search for rice vendors", Dependencies: []string{}},
                    {Description: "Search for jaggery vendors", Dependencies: []string{}},
                },
            },
        },
    }
    
    // Test goal decomposition
    plan, err := goalInterpreter.DecomposeGoal(ctx, goal, familyContext)
    require.NoError(t, err)
    assert.Len(t, plan.Items, 2)
    assert.Len(t, plan.SubTasks, 2)
}
```

### Integration Testing

**End-to-End Scenarios**:
1. Voice input (Hinglish) → Goal decomposition → ONDC search → Strike price setup → Price drop → Autonomous purchase → Notification
2. Multi-member household → Simultaneous purchase attempt → Conflict detection → Resolution
3. Budget overrun → Bedrock Agent rebalancing → User approval → Rebalanced purchase
4. Cultural event approaching → Proactive suggestion → User modification → Purchase execution
5. Vendor API failure → EventBridge capture → Vendor comes online → Replay → Successful purchase
6. Long-running workflow → System restart → Workflow resumes → Completion
7. Complex goal → Bedrock Agent decomposition → Sub-task execution with dependencies → Goal completion

**External System Mocking**:
- Mock AI4Bharat APIs (IndicVoices, IndicTrans2, IndicBERT) with realistic latencies
- Mock ONDC vendor responses with various scenarios (success, out of stock, price changes, failures)
- Mock payment gateway with success/failure scenarios
- Mock AWS Bedrock Agent responses for goal decomposition and negotiation
- Mock Step Functions with state transition simulation
- Mock EventBridge with replay mechanism
- Mock S3 for audit logs and vector storage

**Performance Testing**:
- Load test Market_Monitor with 1000+ concurrent price polls
- Load test Step Functions with 10,000+ concurrent workflows
- Stress test Household_Coordinator with 10+ simultaneous members
- Latency test end-to-end voice processing (<4 seconds target)
- Latency test API Gateway routing (<100ms target)
- Database performance test with 100,000+ goals and 1,000,000+ purchases
- S3 Vectors retrieval latency test (<2 seconds target)
- Bedrock Agent invocation latency test (<30 seconds target)

**Chaos Engineering**:
- Random Lambda function failures
- Random DynamoDB throttling
- Random vendor API timeouts
- Random network partitions
- Random Step Functions state corruption
- Verify system resilience and recovery
