# Requirements Document: Kutumb - Autonomous Agentic Marketplace Adapter

## Introduction

Kutumb (meaning "family") is an **Asynchronous Agentic Retail Framework** that transforms how Indian households shop on ONDC through autonomous intelligence loops. Unlike recommendation engines that suggest products, Kutumb acts as a household's autonomous purchasing agent - understanding family goals in natural language (Hinglish/Tanglish), negotiating across vendors through multi-step reasoning, and executing purchases when conditions align.

The system is built on AWS serverless architecture with Amazon Bedrock Agents (Claude 3.5 Sonnet) providing agentic reasoning, AI4Bharat (IndicTrans2/IndicVoices) handling multilingual voice interaction, and Golang microservices managing high-concurrency marketplace polling. AWS Step Functions orchestrate long-running asynchronous workflows with retry and audit capabilities, while Amazon EventBridge enables replay of failed API calls when vendors come online.

Key architectural innovations include:
- **Asynchronous Intelligence Loop**: Continuous monitoring and autonomous action without blocking user interaction
- **Semantic Tool Discovery**: Bedrock AgentCore Gateway auto-discovers optimal retail tools for complex tasks
- **Stateful Workflows**: AWS Step Functions manage multi-day price negotiation and vendor coordination
- **Cost-Optimized Memory**: S3 Vectors for 90% cost reduction on product embeddings vs traditional vector databases
- **Responsible AI Gates**: Bedrock Guardrails prevent purchases over limits without voice confirmation

## Glossary

- **Kutumb_Agent**: The autonomous household purchasing agent powered by AWS Bedrock Agents
- **ONDC_Network**: Open Network for Digital Commerce - India's decentralized marketplace protocol
- **Voice_Processor**: Multilingual voice interface using AI4Bharat (IndicTrans2/IndicVoices) supporting Tamil, Hindi, and code-mixed input
- **Goal_Interpreter**: AI component using Amazon Bedrock Agents (Claude 3.5 Sonnet) that translates household goals into actionable purchase plans
- **Autonomous_Buyer**: Component that executes purchases when market conditions meet household criteria
- **Bhashini_Translator**: AI4Bharat's translation engine (IndicTrans2) for Indic languages
- **Family_Memory**: Vector-embedded household context in AWS OpenSearch Vector Engine (preferences, restrictions, history)
- **ONDC_Gateway**: AWS Bedrock AgentCore Gateway for ONDC protocol interactions and external API calls
- **Strike_Price**: Household-defined maximum acceptable price for autonomous purchase
- **Household_Goal**: Family-level shopping objective (e.g., "Pongal saaman ellam vaanganum" - Buy all Pongal items)
- **Purchase_Plan**: Decomposed shopping list with items, quantities, vendors, and price targets
- **Code_Mixed_Speech**: Natural Hinglish/Tanglish conversational input
- **Market_Monitor**: High-frequency Golang microservice polling ONDC vendors for real-time price drops
- **Vendor_Trust_Score**: Composite metric: delivery reliability + freshness + past satisfaction + community ratings
- **Household_Budget**: Family spending envelope for a goal or time period
- **Cultural_Calendar**: Regional festival and event database for predictive shopping
- **Negotiation_Agent**: AWS Bedrock agent that optimizes vendor selection and pricing through multi-step reasoning
- **Consumption_Pattern**: Learned household usage rates for predictive replenishment
- **Lambda_Orchestrator**: Golang-based AWS Lambda function coordinating asynchronous workflows
- **Step_Functions_Workflow**: AWS Step Functions managing long-running tasks with retry and audit capabilities
- **S3_Vectors**: Low-cost, high-scale product embeddings storage in Amazon S3
- **Bedrock_Guardrails**: Amazon Bedrock Guardrails preventing purchases over limits without voice confirmation
- **EventBridge_Replay**: Amazon EventBridge capturing failed API calls for replay when vendor is online
- **Semantic_Tool_Discovery**: Bedrock AgentCore Gateway auto-discovering best retail tools for tasks
- **API_Gateway**: Amazon API Gateway receiving voice requests and routing to Lambda Orchestrator
- **Retail_Tools**: Specialized tools called by Bedrock Agents for specific retail operations (price comparison, vendor selection, budget optimization)

## Requirements

### Requirement 1: Natural Language Goal Understanding

**User Story:** As an Indian household member, I want to speak my shopping needs naturally in my language (including code-mixed), so that I don't have to translate my thoughts into formal commands.

#### Acceptance Criteria

1. WHEN a user speaks a Household_Goal in Tamil, THE Voice_Processor SHALL capture and transcribe it within 1.5 seconds
2. WHEN a user speaks a Household_Goal in Hindi, THE Voice_Processor SHALL capture and transcribe it within 1.5 seconds
3. WHEN a user speaks in Code_Mixed_Speech (e.g., "Pongal ke liye sab kuch chahiye" or "Weekend party-ku groceries vaanganum"), THE Voice_Processor SHALL extract intent with 80% accuracy
4. WHEN transcription confidence is below 70%, THE Voice_Processor SHALL request clarification with specific uncertain words highlighted
5. WHEN background noise interferes, THE Voice_Processor SHALL filter noise and request retry only if speech is unintelligible

### Requirement 2: Context-Aware Goal Decomposition

**User Story:** As a household member, I want the system to understand what "Pongal shopping" or "monthly ration" means for MY family specifically, so that the list matches our actual needs and traditions.

#### Acceptance Criteria

1. WHEN a user states a cultural goal (e.g., "Pongal saaman"), THE Goal_Interpreter SHALL generate a Purchase_Plan with region-specific items (e.g., sugarcane for Tamil Nadu, til-gur for Maharashtra)
2. WHEN decomposing a goal, THE Goal_Interpreter SHALL query Family_Memory for dietary restrictions and exclude incompatible items (e.g., no onion/garlic for Jain families)
3. WHEN generating quantities, THE Goal_Interpreter SHALL use Consumption_Pattern data to estimate realistic amounts based on household size
4. WHEN a goal is ambiguous (e.g., "monthly groceries"), THE Goal_Interpreter SHALL ask clarifying questions about specific categories before generating the full plan
5. WHEN Family_Memory contains brand loyalty data, THE Goal_Interpreter SHALL prioritize those brands in the Purchase_Plan
6. WHEN goal decomposition accuracy is measured against common festivals, THE Goal_Interpreter SHALL achieve 85% item-level accuracy

### Requirement 3: Indic Language Intelligence

**User Story:** As a multilingual Indian user, I want to speak naturally mixing languages as I do in daily life, so that I don't have to consciously switch between languages.

#### Acceptance Criteria

1. THE Bhashini_Translator SHALL process Tamil, Hindi, Hinglish, and Tanglish with equal priority
2. WHEN processing Code_Mixed_Speech, THE Bhashini_Translator SHALL use IndicBERT embeddings to preserve semantic meaning across language switches
3. WHEN translating between Indic languages, THE Bhashini_Translator SHALL use IndicTrans2 models
4. WHEN intent extraction accuracy is measured on code-mixed test sets, THE Bhashini_Translator SHALL achieve 80% F1 score
5. WHEN regional vocabulary is encountered (e.g., "saaman" in Tamil, "saman" in Hindi), THE Bhashini_Translator SHALL correctly map to standard terms
6. WHEN translation latency is measured, THE Bhashini_Translator SHALL complete processing within 1 second for utterances under 20 words

### Requirement 4: Hyper-Local ONDC Orchestration

**User Story:** As a household, I want the system to find the best combination of local vendors for my shopping list, so that I get fresh products, good prices, and reliable delivery.

#### Acceptance Criteria

1. WHEN a Purchase_Plan is generated, THE ONDC_Gateway SHALL query ONDC_Network for each item across all registered local vendors
2. WHEN comparing vendor options, THE Negotiation_Agent SHALL evaluate price, Vendor_Trust_Score, delivery time, and item freshness indicators
3. WHEN multiple items can be sourced from one vendor, THE Negotiation_Agent SHALL optimize for basket consolidation to reduce delivery costs
4. WHEN placing orders, THE ONDC_Gateway SHALL use ONDC protocol specifications for order creation, confirmation, and tracking
5. WHEN a preferred vendor is out of stock, THE ONDC_Gateway SHALL automatically select the next best vendor based on Negotiation_Agent recommendations
6. WHEN sourcing a single Household_Goal, THE ONDC_Gateway SHALL support split orders across up to 5 vendors while maintaining goal coherence

### Requirement 5: Autonomous Strike Price Execution

**User Story:** As a busy household member, I want the system to automatically buy items when they hit my target price, so that I capture deals without constant monitoring.

#### Acceptance Criteria

1. WHEN a user defines a Strike_Price for an item in a Purchase_Plan, THE Kutumb_Agent SHALL persist it with item specifications and validity period
2. WHEN the Market_Monitor detects a price at or below Strike_Price, THE Autonomous_Buyer SHALL execute purchase within 30 seconds
3. WHEN executing autonomous purchases, THE Autonomous_Buyer SHALL achieve 90% success rate (measured as completed orders / attempted purchases)
4. WHEN a purchase completes, THE Autonomous_Buyer SHALL send real-time notification via SMS and in-app alert
5. WHEN a purchase fails after 3 retry attempts, THE Autonomous_Buyer SHALL log failure reason and notify user with alternative vendor options
6. WHEN Household_Budget for a goal is exhausted, THE Autonomous_Buyer SHALL pause all pending Strike_Price triggers for that goal

### Requirement 6: High-Frequency Market Monitoring

**User Story:** As a price-conscious household, I want the system to track prices continuously across vendors, so that I never miss a good deal.

#### Acceptance Criteria

1. THE Market_Monitor SHALL poll ONDC_Network prices for active Strike_Price items every 2 minutes
2. WHEN polling vendor APIs, THE Market_Monitor SHALL handle rate limits gracefully using exponential backoff
3. WHEN a price change exceeds 5% threshold, THE Market_Monitor SHALL update the price cache and trigger Negotiation_Agent re-evaluation
4. WHEN a vendor API fails, THE Market_Monitor SHALL continue polling other vendors without blocking
5. WHEN system load is high, THE Market_Monitor SHALL prioritize items with Strike_Price definitions and imminent expiry dates
6. WHEN price data is stale (>10 minutes), THE Market_Monitor SHALL mark it as outdated and exclude from autonomous purchase decisions

### Requirement 7: Household Memory and Learning

**User Story:** As a family, I want the system to learn and remember our unique preferences over time, so that suggestions become more accurate with each interaction.

#### Acceptance Criteria

1. THE Family_Memory SHALL store dietary restrictions (vegetarian, Jain, halal, allergies) with household member associations
2. THE Family_Memory SHALL maintain brand preferences with confidence scores based on purchase frequency
3. THE Family_Memory SHALL use vector embeddings in AWS OpenSearch to enable semantic search across household context
4. WHEN storing new preferences, THE Family_Memory SHALL persist data with encryption at rest
5. WHEN retrieving household context for goal decomposition, THE Family_Memory SHALL return results within 300 milliseconds
6. WHEN preferences conflict (e.g., one member vegetarian, another not), THE Family_Memory SHALL surface the conflict to Goal_Interpreter for user clarification

### Requirement 8: Intelligent Budget Rebalancing

**User Story:** As a budget-conscious household, I want the system to help me achieve my shopping goal even when prices fluctuate, so that I don't abandon the goal or overspend.

#### Acceptance Criteria

1. WHEN a user sets a Household_Budget for a goal, THE Kutumb_Agent SHALL track cumulative spending in real-time
2. WHEN a key item's price increases beyond allocated budget, THE Negotiation_Agent SHALL propose alternatives: cheaper brands, smaller quantities, or substitute items
3. WHEN proposing alternatives, THE Negotiation_Agent SHALL maintain goal achievement (e.g., if goal is "Pongal celebration", don't drop essential items like rice or jaggery)
4. WHEN budget is exceeded by <10%, THE Kutumb_Agent SHALL notify user and request approval to proceed
5. WHEN budget is exceeded by ≥10%, THE Kutumb_Agent SHALL pause autonomous purchases and present rebalancing options
6. WHEN reallocating budget, THE Negotiation_Agent SHALL use item priority scores (essential vs. optional) from Cultural_Calendar and Family_Memory

### Requirement 9: Cultural Intelligence and Regional Adaptation

**User Story:** As a family celebrating regional festivals, I want the system to understand the nuances of MY tradition, so that shopping lists feel authentic and complete.

#### Acceptance Criteria

1. WHEN decomposing a festival goal, THE Goal_Interpreter SHALL query Cultural_Calendar for region-specific variations (e.g., Pongal in TN includes sugarcane, Makar Sankranti in Gujarat includes kites)
2. WHEN a cultural event is within 2 weeks, THE Kutumb_Agent SHALL proactively suggest relevant Purchase_Plans based on household location and past behavior
3. WHEN generating festival shopping lists, THE Goal_Interpreter SHALL include both mandatory items (e.g., rice for Pongal) and regional customs (e.g., kolam powder in Tamil Nadu)
4. WHEN multiple cultural contexts apply (e.g., pan-Indian Diwali + regional Kali Puja), THE Goal_Interpreter SHALL merge requirements and highlight overlaps
5. WHEN Cultural_Calendar data is missing for a user's specific tradition, THE Kutumb_Agent SHALL learn from user corrections and update the calendar

### Requirement 10: Community-Informed Vendor Trust

**User Story:** As a quality-conscious shopper, I want the system to learn from the community's experience with vendors, so that I avoid unreliable sellers and get fresh products.

#### Acceptance Criteria

1. THE Kutumb_Agent SHALL calculate Vendor_Trust_Score using: on-time delivery rate (40%), product freshness ratings (30%), order accuracy (20%), and community ratings (10%)
2. WHEN comparing vendors for an item, THE Negotiation_Agent SHALL weight Vendor_Trust_Score at 30% and price at 70% in optimization
3. WHEN a vendor's trust score drops below 60/100, THE Negotiation_Agent SHALL exclude that vendor from autonomous purchases
4. WHEN no vendor trust data exists (new vendor), THE Kutumb_Agent SHALL use a neutral score of 70/100 and flag as "unverified"
5. WHEN a purchase completes, THE Kutumb_Agent SHALL prompt user for feedback and update Vendor_Trust_Score within 24 hours
6. WHEN aggregating community ratings, THE Kutumb_Agent SHALL weight recent ratings (last 30 days) 3x higher than older ratings

### Requirement 11: Predictive Household Replenishment

**User Story:** As a household, I want the system to anticipate when we'll run out of essentials, so that we never face stockouts of daily necessities.

#### Acceptance Criteria

1. WHEN purchase history shows regular consumption patterns, THE Kutumb_Agent SHALL calculate Consumption_Pattern rates (e.g., 1kg rice every 5 days)
2. WHEN current stock level falls below 20% of typical consumption cycle, THE Kutumb_Agent SHALL proactively suggest replenishment
3. WHEN Cultural_Calendar shows an upcoming event, THE Kutumb_Agent SHALL predict increased consumption and suggest advance purchases (e.g., extra milk before Diwali)
4. WHEN making predictive suggestions, THE Kutumb_Agent SHALL present confidence level and allow user to approve, modify, or dismiss
5. WHEN a predictive suggestion is dismissed, THE Kutumb_Agent SHALL learn from the correction and adjust future predictions
6. WHEN seasonal patterns are detected (e.g., more cold drinks in summer), THE Kutumb_Agent SHALL incorporate seasonality into predictions

### Requirement 12: Secure Autonomous Transaction Framework

**User Story:** As a household, I want to trust the system with autonomous purchases while maintaining control, so that I feel safe enabling automation.

#### Acceptance Criteria

1. WHEN setting up autonomous purchases, THE Kutumb_Agent SHALL require biometric or 2FA authentication
2. WHEN executing autonomous purchases above ₹500, THE Kutumb_Agent SHALL request voice confirmation before proceeding
3. WHEN executing autonomous purchases, THE Kutumb_Agent SHALL enforce per-transaction limits (default: ₹500, user-configurable up to ₹5000)
4. WHEN executing autonomous purchases, THE Kutumb_Agent SHALL enforce daily spending limits (default: ₹2000, user-configurable)
5. WHEN a transaction would exceed limits, THE Autonomous_Buyer SHALL request explicit user approval via push notification with 5-minute timeout
6. WHEN storing payment credentials, THE Kutumb_Agent SHALL use PCI DSS compliant tokenization with AWS KMS encryption
7. WHEN suspicious activity is detected (e.g., 5+ purchases in 1 hour), THE Kutumb_Agent SHALL pause autonomous mode and alert user
8. WHEN making any autonomous decision, THE Kutumb_Agent SHALL log the decision with AI-generated reasoning and confidence score for transparency

### Requirement 13: Real-Time Responsiveness

**User Story:** As a user, I want the system to respond instantly to my voice commands, so that the interaction feels natural like talking to a family member.

#### Acceptance Criteria

1. WHEN processing voice input, THE Kutumb_Agent SHALL complete end-to-end flow (voice → Purchase_Plan) within 4 seconds for goals with <10 items
2. WHEN translating Code_Mixed_Speech, THE Bhashini_Translator SHALL complete processing within 1 second
3. WHEN searching ONDC_Network, TAdapter SHALL return initial results within 3 seconds
4. WHEN retrieving family context, THE Family_Context_Store SHALL return results within 500 milliseconds
5. WHEN the system is under high load, THE Kutumb_System SHALL maintain response times within acceptable thresholds

### Requirement 14: Graceful Failure Handling

**User Story:** As a user, I want clear communication when things go wrong, so that I know what happened and what to do next.

#### Acceptance Criteria

1. WHEN voice transcription confidence is <70%, THE Voice_Processor SHALL highlight uncertain words and ask "Did you mean [interpretation]?"
2. WHEN ONDC_Gateway fails to connect, THE Kutumb_Agent SHALL retry with exponential backoff (1s, 2s, 4s) and notify user after 3 failures
3. WHEN an autonomous purchase fails, THE Autonomous_Buyer SHALL log detailed error (payment failure, out of stock, vendor timeout) and suggest next action
4. WHEN Bhashini_Translator cannot parse intent, THE Kutumb_Agent SHALL ask clarifying questions in the user's input language
5. WHEN an unexpected system error occurs, THE Kutumb_Agent SHALL log stack trace for debugging, display user-friendly message in user's language, and offer manual fallback option

### Requirement 15: Durable State Management

**User Story:** As a user, I want my shopping goals and preferences to persist reliably, so that I don't lose information during system restarts or failures.

#### Acceptance Criteria

1. WHEN a Household_Goal is created, THE Kutumb_Agent SHALL persist it to MySQL with ACID guarantees
2. WHEN Family_Memory is updated, THE changes SHALL be persisted to AWS OpenSearch with replication factor of 2
3. WHEN Strike_Price definitions are set, THE Kutumb_Agent SHALL persist them wwith associated items
4. WHEN the system restarts, THE Kutumb_System SHALL restore all active Shopping_Goals and Strike_Price definitions
5. WHEN data persistence fails, THE Kutumb_System SHALL notify the user and attempt recovery


### Requirement 16: Shared Household Coordination

**User Story:** As a multi-member household, I want all family members to see and coordinate on shopping goals, so that we avoid duplicate purchases and ensure everyone's needs are met.

#### Acceptance Criteria

1. WHEN a Household_Goal is created by any member, THE Kutumb_Agent SHALL make it visible to all authorized household members
2. WHEN one member adds an item to a Purchase_Plan, THE Kutumb_Agent SHALL notify other members in real-time
3. WHEN two members simultaneously try to purchase the same item, THE Kutumb_Agent SHALL detect the conflict and confirm with both members before proceeding
4. WHEN a member marks an item as "already purchased offline", THE Kutumb_Agent SHALL remove it from active Purchase_Plans and update Family_Memory
5. WHEN household members have conflicting preferences (e.g., different Strike_Prices for same item), THE Kutumb_Agent SHALL use the most conservative constraint
6. WHEN a new member joins the household, THE Kutumb_Agent SHALL request their dietary restrictions and preferences to update Family_Memory

### Requirement 17: Asynchronous Workflow Orchestration

**User Story:** As a household, I want the system to manage long-running shopping tasks (multi-day price monitoring, vendor negotiations) without requiring my constant attention, so that I can set goals and let the system work autonomously.

#### Acceptance Criteria

1. WHEN a Household_Goal requires multi-day price monitoring, THE Step_Functions_Workflow SHALL manage the workflow with automatic retries and state persistence
2. WHEN a vendor API call fails, THE EventBridge_Replay SHALL capture the failed call and replay it when the vendor is online
3. WHEN a workflow is interrupted (system restart, deployment), THE Step_Functions_Workflow SHALL resume from the last successful state within 30 seconds
4. WHEN multiple workflows are active for one household, THE Lambda_Orchestrator SHALL coordinate them without conflicts
5. WHEN a workflow exceeds 7 days without completion, THE Kutumb_Agent SHALL notify the user and request guidance
6. WHEN workflow state is queried, THE Step_Functions_Workflow SHALL return current status, progress percentage, and next scheduled action within 500 milliseconds

### Requirement 18: Agentic Multi-Step Reasoning

**User Story:** As a household, I want the system to break down complex shopping goals into sub-tasks and reason through them intelligently, so that I don't have to micromanage the process.

#### Acceptance Criteria

1. WHEN a complex Household_Goal is received (e.g., "Plan and buy everything for my daughter's birthday party next week"), THE Bedrock_Agent SHALL decompose it into sub-tasks (decorations, food, cake, return gifts)
2. WHEN executing sub-tasks, THE Bedrock_Agent SHALL determine optimal execution order based on dependencies (e.g., confirm guest count before ordering cake)
3. WHEN a sub-task fails, THE Bedrock_Agent SHALL reason about alternatives and adjust the plan without user intervention
4. WHEN making decisions, THE Bedrock_Agent SHALL call appropriate Retail_Tools (price comparison, vendor selection, budget optimization)
5. WHEN reasoning through a goal, THE Bedrock_Agent SHALL generate human-readable explanations for each decision
6. WHEN sub-task completion is measured, THE Bedrock_Agent SHALL achieve 85% success rate on complex multi-step goals

### Requirement 19: Semantic Tool Discovery

**User Story:** As a user, I want the system to automatically find and use the best tools for my shopping needs, so that I get optimal results without configuring anything.

#### Acceptance Criteria

1. WHEN a Household_Goal requires specific capabilities (e.g., bulk ordering, subscription management), THE Bedrock_AgentCore_Gateway SHALL discover relevant Retail_Tools from the registry
2. WHEN multiple tools can perform a task, THE Bedrock_AgentCore_Gateway SHALL select the optimal tool based on task requirements and tool capabilities
3. WHEN a new Retail_Tool is registered, THE Bedrock_AgentCore_Gateway SHALL make it available to all agents within 1 minute
4. WHEN a tool fails, THE Bedrock_AgentCore_Gateway SHALL automatically fall back to alternative tools
5. WHEN tool discovery is measured, THE Bedrock_AgentCore_Gateway SHALL select the correct tool for a task with 90% accuracy
6. WHEN calling external APIs through tools, THE Bedrock_AgentCore_Gateway SHALL handle authentication, rate limiting, and retries transparently

### Requirement 20: Cost-Optimized Vector Storage

**User Story:** As a system operator, I want to store millions of product embeddings cost-effectively, so that the system can scale to serve many households without excessive infrastructure costs.

#### Acceptance Criteria

1. WHEN storing product embeddings, THE Kutumb_Agent SHALL use S3_Vectors for products accessed less than once per day
2. WHEN storing household context embeddings, THE Kutumb_Agent SHALL use OpenSearch Vector Engine for frequently accessed data (>1 access per day)
3. WHEN retrieving embeddings from S3_Vectors, THE Kutumb_Agent SHALL complete retrieval within 2 seconds
4. WHEN storage costs are measured, THE S3_Vectors approach SHALL achieve 90% cost reduction compared to storing all embeddings in OpenSearch
5. WHEN a product becomes frequently accessed (>1 access per day for 7 days), THE Kutumb_Agent SHALL promote it from S3_Vectors to OpenSearch
6. WHEN a product becomes infrequently accessed (<1 access per day for 30 days), THE Kutumb_Agent SHALL demote it from OpenSearch to S3_Vectors

### Requirement 21: Responsible AI Guardrails

**User Story:** As a household, I want strong safeguards on autonomous spending, so that I can trust the system to act responsibly within my constraints.

#### Acceptance Criteria

1. WHEN autonomous purchase mode is enabled, THE Bedrock_Guardrails SHALL enforce all configured spending limits (per-transaction, daily, monthly)
2. WHEN a purchase would exceed limits, THE Bedrock_Guardrails SHALL block the transaction and request voice confirmation
3. WHEN detecting unusual spending patterns (e.g., 5+ purchases in 1 hour), THE Bedrock_Guardrails SHALL pause autonomous mode and alert the user
4. WHEN a new vendor is selected for autonomous purchase, THE Bedrock_Guardrails SHALL require explicit user approval for the first purchase
5. WHEN guardrails block a transaction, THE Kutumb_Agent SHALL log the reason and present it to the user in their preferred language
6. WHEN guardrail effectiveness is measured, THE Bedrock_Guardrails SHALL prevent 100% of unauthorized transactions exceeding configured limits

### Requirement 22: High-Concurrency Marketplace Polling

**User Story:** As a household with many active Strike_Price triggers, I want the system to monitor prices efficiently across hundreds of vendors, so that I never miss a deal due to system limitations.

#### Acceptance Criteria

1. WHEN monitoring prices, THE Market_Monitor SHALL use Golang concurrency to poll up to 500 vendors simultaneously
2. WHEN vendor APIs have rate limits, THE Market_Monitor SHALL respect them using token bucket algorithm
3. WHEN system load is high (>80% CPU), THE Market_Monitor SHALL prioritize Strike_Price items with imminent expiry
4. WHEN polling latency is measured, THE Market_Monitor SHALL complete a full poll cycle of 500 vendors within 30 seconds
5. WHEN a vendor API is slow (>5 seconds response time), THE Market_Monitor SHALL timeout and continue with other vendors
6. WHEN running on AWS Lambda, THE Market_Monitor SHALL scale automatically to handle up to 10,000 concurrent Strike_Price triggers

### Requirement 23: API Gateway Request Routing

**User Story:** As a user, I want my voice requests to be processed quickly and securely, so that the interaction feels responsive and safe.

#### Acceptance Criteria

1. WHEN a voice request is received, THE API_Gateway SHALL authenticate the user using JWT tokens
2. WHEN authentication succeeds, THE API_Gateway SHALL route the request to Lambda_Orchestrator within 100 milliseconds
3. WHEN request rate exceeds limits (>10 requests per second per user), THE API_Gateway SHALL throttle requests and return 429 status
4. WHEN a request is malformed, THE API_Gateway SHALL return a descriptive error in the user's preferred language
5. WHEN API_Gateway latency is measured, THE p99 latency SHALL be below 200 milliseconds
6. WHEN handling CORS requests from mobile apps, THE API_Gateway SHALL include appropriate headers for cross-origin access

### Requirement 24: Stateful Workflow Audit Trail

**User Story:** As a household, I want to see the complete history of how the system made decisions and executed purchases, so that I can trust and understand its actions.

#### Acceptance Criteria

1. WHEN a Step_Functions_Workflow executes, THE Kutumb_Agent SHALL log every state transition with timestamp and input/output data
2. WHEN a workflow completes, THE Kutumb_Agent SHALL generate a human-readable summary of all actions taken
3. WHEN a user requests workflow history, THE Kutumb_Agent SHALL retrieve and display it within 1 second
4. WHEN audit logs are stored, THE Kutumb_Agent SHALL retain them for at least 90 days
5. WHEN a workflow fails, THE audit trail SHALL include detailed error information and the exact state where failure occurred
6. WHEN compliance is required, THE audit trail SHALL be exportable in JSON format with all decision reasoning included
