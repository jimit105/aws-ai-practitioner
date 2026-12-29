# AWS Certified AI Practitioner (AIF-C01) Study Guide

Built from the official web exam guide, last revised **October 29, 2026**, and AWS documentation read on December 29, 2026.

> **Personal, unofficial study aid.** Not published or endorsed by AWS. The practice questions are original, not real exam questions. Check the official AWS pages before you rely on a detail. See also the [slideshow](https://jimit105.github.io/aws-ai-practitioner/slideshow.html) and [cram sheet](https://jimit105.github.io/aws-ai-practitioner/cram-sheet.html).

## 0. Exam facts

| Item | Detail |
|---|---|
| Questions | 65 total: 50 scored, 15 unscored (not marked as such) |
| Time and cost | 90 minutes, 100 USD |
| Passing score | 700 on a 100–1,000 scale. Only the overall score matters; you can be weak in one domain |
| Question types | Multiple choice (1 of 4) and multiple response (2 or more of 5 or more) |
| Guessing | No penalty. Answer everything |
| Validity | 3 years |

| Domain | Weight | About how many of 50 |
|---|---|---|
| 1. Fundamentals of AI and ML | 20% | 10 |
| 2. Fundamentals of GenAI | 24% | 12 |
| 3. Applications of Foundation Models | 28% | 14 |
| 4. Guidelines for Responsible AI | 14% | 7 |
| 5. Security, Compliance, and Governance | 14% | 7 |

**How to use this guide:** study Domains 2 and 3 first (52% of the score), then 1, 4 and 5. Review the "Quick recall" table, then try the practice questions. Items marked *recognize* are not named in the exam guide but help with practice tests.

**Not tested:** writing model code, feature engineering, hyperparameter tuning, building pipelines, statistical analysis, implementing security controls or governance frameworks. You need to know *what* to use and *why*, not how to build it.

**Watch out for old material.** A PDF guide (v1.4) still appears in search results. It lacks agentic AI, AgentCore, Kiro and Strands Agents, and lists ordering, matching and case-study questions that the current guide does not. AWS says guide changes reach the exam about one month after publication.

---

## Domain 1: Fundamentals of AI and ML (20%)

### 1.1 Basic concepts and terminology

**How the terms nest:** AI ⊃ ML ⊃ deep learning ⊃ GenAI (today's GenAI is built on deep learning). Agentic AI is a way of *using* GenAI models, not a deeper layer.

| Term | Meaning |
|---|---|
| **AI** | Systems that do tasks normally needing human intelligence. Includes hand-written rules |
| **ML** | Systems that learn patterns from data instead of following explicit rules |
| **Deep learning** | ML using neural networks with many layers. Suits images, audio and text; needs more data and compute; hard to interpret |
| **GenAI** | Models that create new content: text, images, audio, video, code |
| **Agentic AI** | Systems that pursue a goal by planning, calling tools and acting over several steps with limited supervision |
| **Neural network** | Layers of connected nodes with weights: input, hidden, output |
| **Computer vision** | Understanding images and video |
| **Natural language processing (NLP)** | Understanding and producing human language |
| **Large language model (LLM)** | A very large, transformer-based language model |
| **Algorithm** | The learning procedure |
| **Model** | What the algorithm produces after training on data |
| **Training** | Learning the model's parameters from data |
| **Inference** | Using a trained model on new data |
| **Bias** | Systematic error or unfair skew in data or results |
| **Fairness** | Outcomes that do not disadvantage particular groups |
| **Fit** | How well a model captures patterns that carry over to new data (see 4.1) |

**Parameter vs. hyperparameter:** parameters (weights) are learned in training. Hyperparameters (learning rate, epochs, batch size) are set before training.

**Inference types** (SageMaker AI options)

| Type | Use when | Limits and cost |
|---|---|---|
| **Real-time** | Low latency, steady traffic | Always-on endpoint; up to 25 MB; 60 seconds |
| **Serverless** | Intermittent or unpredictable traffic; cold starts are acceptable | Pay per use; up to 4 MB; 60 seconds |
| **Asynchronous** | Large payloads or long processing, near real time | Queued; up to 1 GB; 1 hour; scales to zero |
| **Batch transform** | Whole dataset at once, no endpoint needed | Offline; GBs of data; can run for days |

**Data types**

- **Labeled** data has the right answer attached (supervised learning). **Unlabeled** data does not.
- **Structured:** tabular rows and columns; time series (values ordered by time). **Unstructured:** text, images, audio, video. **Semi-structured:** JSON, XML.

**Learning types**

| Type | Data | Examples |
|---|---|---|
| **Supervised** | Labeled | Classification, regression |
| **Unsupervised** | Unlabeled | Clustering, anomaly detection, dimensionality reduction |
| **Semi-supervised** | A few labels, many unlabeled | Extending costly labels |
| **Self-supervised** | Labels come from the data itself | Pre-training an LLM (predict the next token) |
| **Reinforcement learning** | Rewards and penalties from an environment | Robotics, games, route optimization |

**Compare the terms**

| | How it works | Output | Example |
|---|---|---|---|
| **AI (rules)** | Hand-written logic | Fixed decision | Chess rules engine |
| **ML** | Learns from (often tabular) data | Prediction or group | Loan default score |
| **Deep learning** | Learns features by itself through many layers | Prediction from complex data | Tumor detection in scans |
| **GenAI** | Learns data patterns, then generates | New content | Draft an email |
| **Agentic AI** | Model plans and uses tools in a loop | Completed task | Rebook a cancelled flight |

**Algorithms to recognize** (know the use, not the math)

| Algorithm | Used for |
|---|---|
| **Linear regression** | Predicting a number |
| **Logistic regression** | Yes/no classification (despite its name) |
| **Decision tree, random forest, XGBoost** | Classification or regression on tabular data. One tree is easy to explain; many combined trees are more accurate |
| **k-nearest neighbors (k-NN)** | Classifying by the most similar examples |
| **k-means** | Clustering into *k* groups |
| **PCA** | Reducing the number of features (dimensionality reduction) |

**Neural network types to recognize**

| Type | Best for |
|---|---|
| **CNN** (convolutional) | Images |
| **RNN / LSTM** (recurrent) | Sequences and time series; largely replaced by transformers for language |
| **Transformer** | Language, and now most generative models |
| **GAN** (generative adversarial) | Generating data: a *generator* competes with a *discriminator* |
| **VAE** (variational autoencoder) | Generating variations by compressing and rebuilding data |
| **Diffusion** | High-quality image and video generation |

**Reinforcement learning words:** an **agent** takes an **action** in an **environment**, moves to a new **state**, and gets a **reward**. Its learned strategy is the **policy**.

### 1.2 Practical use cases

**AI/ML adds value when** you need to support human decisions, scale a task, automate repetitive work, or find patterns too complex for rules.

**Real-world applications:** computer vision (quality inspection), NLP (document analysis), speech recognition (captions), recommendation systems, fraud detection, forecasting, knowledge bases (company Q&A), agentic AI (automated case handling).

**Do not use AI/ML when**

- You need an exact, deterministic answer (tax calculation): use code or rules.
- The cost is higher than the benefit.
- There is not enough good data.
- Decisions must be fully explainable and no model can meet that need.

**Pick the technique**

| Technique | Output | Example |
|---|---|---|
| **Regression** | A number | House price, demand |
| **Binary classification** | One of two classes | Fraud or not |
| **Multi-class classification** | One of many classes | Ticket category |
| **Clustering** | Groups with no predefined labels | Customer segments |
| **Anomaly detection** | Unusual items | Equipment faults |
| **Time-series forecasting** | Future values | Next month's sales |
| **Recommendation** | Ranked items | Products, videos |

**AWS managed AI services** (pre-trained, called by API, no ML skill needed)

| Service | What it does | Clue in the question |
|---|---|---|
| **Amazon Comprehend** | NLP: sentiment, entities, key phrases, language, PII | "Sentiment of reviews" |
| **Amazon Transcribe** | Speech → text | "Call recordings to text", captions |
| **Amazon Polly** | Text → speech | "Read articles aloud" |
| **Amazon Translate** | Language translation | "Localize content" |
| **Amazon Lex** | Voice and text chatbots (intents, slots) | "Conversational interface" |
| **Amazon Rekognition** | Image and video analysis: objects, faces, unsafe content | "Moderate uploaded photos" |
| **Amazon Textract** | Text, forms, tables from scans | "Extract fields from invoices" |
| **Amazon Personalize** | Real-time recommendations | "Customers also viewed" |
| **Amazon SageMaker AI** | Build, train and deploy your own models | "Custom model", "full control" |

**Useful details**

- **Lex:** an *intent* is the user's goal ("book a hotel"); a *slot* is a detail needed to do it (date, city). Lex often calls Lambda to complete the task.
- **Transcribe:** real-time or batch; can separate speakers, use custom vocabulary and redact PII.
- **Comprehend:** pre-trained, or custom classification and entity recognition trained on your labels.
- **Textract vs. Rekognition:** Textract reads *documents* (forms, tables). Rekognition understands *photos and video*.
- **Combine services:** call recording → Transcribe → Comprehend (sentiment). Foreign-language article → Translate → Polly (audio).
- **Bedrock or an AI service?** A managed AI service is usually simplest for one standard task. Use Bedrock for flexible or generative tasks.

**Traditional ML or a foundation model?**

| Traditional ML | Foundation model |
|---|---|
| Structured data, one narrow prediction | Unstructured data, content generation, many tasks |
| Explainability or regulation matters (loans) | Flexible language ability matters |
| Low cost and very low latency | Little labeled data and quick start |
| Consistent outputs | Some variation is acceptable |

### 1.3 The AI/ML development lifecycle

**Pipeline stages and matching AWS tools**

| Stage | What happens | AWS |
|---|---|---|
| 1. Business problem | Define the goal and success metric; decide if ML fits | |
| 2. Collect data | Gather and store | Amazon S3, AWS Glue, Lake Formation, Redshift |
| 3. Explore and prepare | Analyze (EDA), clean, label | Glue DataBrew (no code), SageMaker Data Wrangler (in Canvas), Amazon EMR |
| 4. Feature engineering | Create and select useful inputs | SageMaker Feature Store (share and reuse features) |
| 5. Train and tune | Fit the model, adjust hyperparameters | SageMaker AI training, JumpStart |
| 6. Evaluate | Test on unseen data | SageMaker AI, managed MLflow (track experiments) |
| 7. Deploy | Serve predictions | SageMaker AI endpoints, Amazon Bedrock |
| 8. Monitor | Watch for drift; retrain | Amazon CloudWatch |

- **Data split:** training set (learn), validation set (tune), test set (final unbiased check).
- **SageMaker Canvas:** build models with no code. **Model Registry:** catalog, version and approve models. **Pipelines:** automate ML workflows.
- **Amazon Quick:** AI assistant plus business intelligence for business users. **Kiro:** AI-powered development environment.

**Where models come from:** open source pre-trained models (fast, cheap), commercial FMs by API, or a custom model you train (most control, highest cost).

**Ways to run a model in production**

| Managed API (Amazon Bedrock) | Self-hosted (SageMaker AI, EC2, ECS, EKS) |
|---|---|
| No infrastructure, pay per token | You manage instances and scaling |
| Less control | Full control of model and environment |

**MLOps ideas**

- **Experimentation:** track runs, data and parameters so you can compare them.
- **Repeatable processes:** automated, versioned pipelines (CI/CD for data, code and models).
- **Scalable systems:** handle growth in data and traffic.
- **Technical debt:** avoid one-off scripts and undocumented models.
- **Production readiness:** testing, approval, rollback, security.
- **Monitoring and retraining:** **data drift** = inputs change; **concept drift** = the link between input and output changes. Both reduce accuracy and trigger retraining.

**Hyperparameters to recognize**

| Hyperparameter | Too low | Too high |
|---|---|---|
| **Learning rate** (step size) | Slow training | Unstable, misses the best result |
| **Epochs** (passes over the data) | Underfitting | Overfitting |
| **Batch size** (examples per update) | Slow, noisy | Needs more memory |

**Safe release methods:** **A/B test** (split users between versions), **canary** (small share of traffic first), **shadow** (new model runs silently beside the old one), **blue/green** (switch between two environments, easy rollback).

**Model metrics (classification)**

| Metric | Formula | Use when |
|---|---|---|
| **Accuracy** | (TP + TN) / all | Classes are balanced |
| **Precision** | TP / (TP + FP) | **False positives** are costly (good email sent to spam) |
| **Recall** | TP / (TP + FN) | **False negatives** are costly (missed cancer, missed fraud) |
| **F1** | 2 × P × R / (P + R) | Classes are imbalanced; you need both |
| **AUC-ROC** | Area under the curve; 1 = perfect, 0.5 = random | Comparing classifiers across thresholds |

*Example:* TP 40, FP 10, FN 20, TN 30 → accuracy 70%, precision 80%, recall 67%, F1 73%.

- **Confusion matrix:** the table of TP, FP, FN and TN.
- **Regression metrics:** MAE, MSE, RMSE (lower is better); R² (closer to 1 is better).
- **Trap:** 99% accuracy means nothing if only 1% of cases are fraud and the model never flags any.

**Business metrics:** cost per user, development cost, customer feedback, ROI.

---

## Domain 2: Fundamentals of GenAI (24%)

### 2.1 Basic concepts

| Term | Meaning |
|---|---|
| **Token** | The unit a model reads and writes: a word, part of a word, or punctuation |
| **Context window** | Maximum tokens the model can consider at once |
| **Chunking** | Splitting documents into smaller pieces before embedding |
| **Embedding** | A numeric vector that captures meaning; similar meanings sit close together |
| **Vector** | A list of numbers; stored in a vector database for similarity search |
| **Prompt engineering** | Writing inputs that get better outputs |
| **Transformer** | Architecture behind LLMs; **self-attention** weighs how words relate to each other |
| **Foundation model (FM)** | Large model pre-trained on broad data, adaptable to many tasks |
| **Multimodal model** | Handles more than one data type (text and images) |
| **Diffusion model** | Generates images by starting from noise and removing it step by step |

**How an LLM answers:** text → tokens → embeddings → transformer layers (self-attention) → probability for each possible next token → pick one → repeat until done. This is why output varies and why long answers take longer.

- **Embedding similarity** is often measured with *cosine similarity*. "Car" and "automobile" are close; "car" and "banana" are not. This powers semantic search.
- **Embedding models** output vectors, not text. RAG uses both an embedding model and a text model.
- **Open-weight models** can be downloaded and hosted by you. **Proprietary models** are used through an API.

**Use cases:** image, video and audio generation; summarization; AI assistants; translation; code generation; customer service agents; search; recommendations.

**FM lifecycle:** data selection → model selection → pre-training → fine-tuning → evaluation → deployment → feedback (and repeat).

**Token-based pricing**

- You pay for **input tokens + output tokens**. Output tokens usually cost more.
- Longer prompts, chat history and retrieved documents all raise cost and latency.
- *Example with made-up prices ($3 per million input, $15 per million output):* 10,000 requests × 1,500 input and 500 output tokens = $45 + $75 = **$120**. Output is a quarter of the tokens but most of the cost.
- **Cut cost with:** shorter prompts, a cap on output length, a smaller model, prompt caching, batch inference.

**Context engineering:** choosing and managing *everything* the model sees: system instructions, retrieved documents, chat history, memory, tool definitions and results. Prompt engineering is about wording one prompt; context engineering is about supplying the right information at the right time within the context window. Too much irrelevant context raises cost and lowers quality.

**Context engineering techniques:** retrieve only what is relevant, summarize or trim old history, store facts in memory and load them when needed, offer only the tools the task needs, and put stable content first so prompt caching works.

**Agentic AI concepts**

- **Agent = model + instructions + tools + memory**, running in a loop: reason → act → observe → repeat.
- **Tool use (function calling):** the model asks for an API, database or code call, and the application runs it.
- **Model Context Protocol (MCP):** an open standard for connecting agents to external tools and data. Build one connector and reuse it, instead of custom code for each integration.
- **Agent2Agent (A2A):** a protocol for agents to talk to *each other*. MCP connects agents to *tools*.
- **Memory:** short-term = current session; long-term = kept across sessions (preferences, facts).
- **Workflow orchestration:** controlling the order of steps, retries, parallel work and human approvals.

| Multi-agent pattern | How it works |
|---|---|
| **Supervisor / agents as tools** | One orchestrator delegates to specialist agents |
| **Workflow (sequential)** | Fixed order; each output feeds the next step |
| **Graph** | Agents are nodes on defined paths; can branch, loop or run in parallel |
| **Swarm** | Peer agents hand tasks to each other on their own |

**MCP parts:** the **host** (AI application) runs an MCP **client**, which connects to an MCP **server**. The server offers **tools** (actions), **resources** (data) and **prompts** (templates).

**Chatbot, workflow or agent?**

| | Who decides the steps? | Use when |
|---|---|---|
| **Chatbot / RAG** | No multi-step action | Answering questions |
| **Workflow** | You, in advance | Steps are known and must be predictable |
| **Agent** | The model, as it goes | Steps vary by request |

*Agent example:* "Refund my late order" → look up the order (tool) → read the policy (knowledge base) → check the amount against the limit (policy) → issue the refund (tool) → confirm. Large refunds go to a person (**human in the loop**).

**Communication patterns:** direct messages or handoffs, shared memory or state, or everything routed through an orchestrator.

**Use one agent** for a simple task. Several agents add specialization, but also cost, latency and complexity.

### 2.2 Capabilities and limitations

**Advantages:** adaptable to many tasks, responsive, conversational, creates content, quick to start.

| Limitation | Meaning | How to reduce it |
|---|---|---|
| **Hallucination** | Confident but false output | RAG, grounding checks, human review |
| **Nondeterminism** | Same prompt, different output | Lower temperature |
| **Low interpretability** | Hard to explain why it answered that way | Citations, simpler models, documentation |
| **Inaccuracy, stale knowledge** | Training data has a cutoff date | RAG, tools |
| **Bias, toxicity** | Learned from training data | Guardrails, evaluation, better data |

**Choosing a GenAI model:** model type and modality, performance needs, capabilities (languages, reasoning, tool use), constraints (context window, Region), compliance and licensing, cost, latency, complexity. Pick the **smallest model that meets the need**.

**Business value metrics:** cross-domain performance, ROI, efficiency, conversion rate, average revenue per user, accuracy, customer lifetime value.

### 2.3 AWS services for GenAI

| Service | What it is | Choose it when |
|---|---|---|
| **Amazon Bedrock** | Managed, serverless access to FMs from several providers through an API | You want to build GenAI apps without managing infrastructure |
| **Amazon Nova** | Amazon's own FM family, used through Bedrock: text and multimodal, image and video, speech, embeddings | You want low-cost Amazon models |
| **Amazon SageMaker AI** | Full ML platform | You need to train, deeply customize or host models |
| **SageMaker JumpStart** | Hub of pre-trained models and solution templates | You want to deploy or tune an open model quickly in SageMaker AI |
| **Amazon Bedrock AgentCore** | Platform to deploy and run agents securely at scale; any framework, any model | You are taking agents to production |
| **Strands Agents** | Open source SDK for building agents in code | Developers are writing an agent |
| **Kiro** | AI development environment: specs, steering rules, hooks | Developers want AI help building software |
| **Amazon Quick** | AI assistant for business users: dashboards (Quick Sight, formerly QuickSight), research, automation, connected company data | Business users want answers without code |
| **AWS Transform** | Agentic AI for migrating and modernizing workloads (mainframe, VMware, .NET) | Legacy modernization |

**Bedrock features**

| Feature | Job |
|---|---|
| **Playground** | Try models in the console without code |
| **Knowledge Bases** | Managed RAG |
| **Guardrails** | Safety filters |
| **Model Evaluation** | Compare models and RAG systems |
| **Prompt Management** | Store, version and test prompts |
| **Flows** | Link prompts, models and AWS services in a visual workflow |
| **Customization, Custom Model Import** | Tune a model, or bring your own |
| **Bedrock Marketplace** | More models beyond the main catalog |

*Bedrock Agents is now "Agents Classic" and closed to new customers. For new agents, AWS points to AgentCore with Strands Agents. Older practice questions may still mention it.*

**Amazon Nova models**

| Model | Input → output |
|---|---|
| **Micro** | Text → text; lowest latency and cost |
| **Lite, Pro, Premier** | Text, images, video → text; rising capability and cost |
| **Nova 2 Lite** | Newer low-cost reasoning model; text, images, video, documents → text |
| **Canvas** | Text or image → **image** |
| **Reel** | Text or image → **video** |
| **Sonic** (and Nova 2 Sonic) | **Speech** and text → speech and text |
| **Multimodal Embeddings** | Text, images, video, audio → vectors |

**Developer and business tools in more detail**

- **Kiro:** *specs* turn an idea into requirements, design and task files; *steering* files hold project standards; *hooks* run actions automatically on events (such as tests after a file change). Supports MCP.
- **Strands Agents:** you supply a model, a prompt and tools, and the SDK runs the agent loop. Supports MCP and the multi-agent patterns above. Can be hosted on AgentCore Runtime.
- **Amazon Quick:** *Quick Sight* (dashboards), *Quick Research* (cited reports), *Quick Flows* (simple task automation), *Quick Automate* (complex business processes), *Quick Index* (company knowledge).
- **AWS Transform:** AI agents that assess, plan and carry out migration of mainframe, VMware and .NET workloads.

**Pick the service**

| Scenario | Answer |
|---|---|
| Analyst asks sales questions in plain English and wants a chart | Amazon Quick |
| Developer wants AI to plan and write a feature | Kiro |
| Team writes an agent in Python | Strands Agents |
| That agent needs secure hosting, memory and monitoring | Bedrock AgentCore |
| Company moves mainframe code to AWS | AWS Transform |
| Data scientists fine-tune an open model and control the instances | SageMaker AI with JumpStart |
| Startup adds a chat feature by API, with no servers | Amazon Bedrock |

*AWS's own documentation now says "AWS Quick"; the exam guide still says "Amazon Quick".*

**AgentCore parts to know**

| Part | Job |
|---|---|
| **Runtime** | Serverless, isolated sessions that run agents |
| **Memory** | Short-term and long-term memory |
| **Gateway** | Turns APIs and Lambda functions into MCP tools |
| **Identity** | Authentication and credentials for agents |
| **Policy** | Deterministic rules on which tool calls are allowed |
| **Browser, Code Interpreter** | Safe web browsing and code execution |
| **Observability, Evaluations** | Trace, monitor and score agents |

**Why build GenAI on AWS:** accessible, lower barrier to entry, efficient, cost-effective, fast to market, supports business goals. **Infrastructure benefits:** security, compliance, shared responsibility, safety features. AWS also offers its own chips: **Trainium** (training) and **Inferentia** (inference). AWS designed them to lower the cost of AI workloads; actual savings depend on the workload.

**Bedrock cost options**

| Option | Best for | Trade-off |
|---|---|---|
| **On-demand, Standard tier** | Everyday or variable traffic | Default; pay per token |
| **Priority tier** | Customer-facing, latency-sensitive | Costs more, no commitment |
| **Flex tier** | Work that can wait | Discounted, slower |
| **Reserved tier** | Mission-critical steady load | 1- or 3-month commitment |
| **Batch inference** | Large offline jobs | About 50% cheaper for supported models; results go to S3, not real time |
| **Provisioned Throughput** | Guaranteed capacity; many custom models | Billed hourly even when idle; longer commitment is cheaper |
| **Prompt caching** | Long, repeated prompt prefixes | Lower cost and latency on supported models |

- **Custom models** add training, monthly storage and hosting costs. Many need Provisioned Throughput, though some now support on-demand.
- **Cross-Region inference** spreads requests over Regions for higher throughput. *Geographic* profiles stay inside an area such as the EU (data residency). *Global* profiles use any commercial Region and cost about 10% less.
- **Regional coverage:** not every model is in every Region. Redundancy and availability improve with more Regions, but so do cost and complexity.

---

## Domain 3: Applications of Foundation Models (28%)

### 3.1 Design considerations

**FM selection criteria:** cost, modality, latency, languages, model size, complexity, customization options, input and output length, prompt caching support.

**Inference parameters**

| Parameter | Low value | High value |
|---|---|---|
| **Temperature** | Focused, repeatable | Creative, varied |
| **Top P** | Smaller share of likely tokens considered | More variety |
| **Top K** | Fewer candidate tokens | More candidates |
| **Max tokens** | Shorter and cheaper; may cut off | Longer and costlier |
| **Stop sequences** | Text that ends generation when it appears | |

Factual Q&A → low temperature. Brainstorming → high temperature. These settings do **not** retrain the model.

**Retrieval Augmented Generation (RAG)**

1. *Prepare:* documents → chunk → embed → store in a vector database.
2. *Answer:* question → embed → find similar chunks → add them to the prompt → generate an answer with sources.

- **Why:** current and private data, fewer hallucinations, citations, no retraining. **Used for:** support bots, policy and legal search, product Q&A.
- **Amazon Bedrock Knowledge Bases** is managed RAG: ingestion, chunking, embedding, retrieval and citations. Managed type: AWS runs everything. Customer-managed type: you choose and run the vector store.
- **Chunking choices:** fixed-size, hierarchical (small chunks matched, larger parent returned), semantic (split by meaning). Too small loses context; too large adds noise.

**Ways to improve RAG:** clean source documents, better chunk size with some **overlap**, **metadata filters** (such as department or date), **hybrid search** (keyword + semantic), **reranking** (reorder results by relevance), and retrieving fewer but better chunks.

**RAG failure clues:** wrong documents found → fix retrieval (chunking, embeddings, filters). Right documents but wrong answer → fix the prompt, model or grounding check.

**RAG costs:** embedding the documents, vector storage, and extra input tokens on every request.

**Vector storage on AWS**

| Service | Clue |
|---|---|
| **Amazon OpenSearch Service** | Large-scale, fast similarity search plus keyword search |
| **Amazon Aurora PostgreSQL, Amazon RDS for PostgreSQL** | Already relational; uses the `pgvector` extension |
| **Amazon Neptune** (Analytics) | Graph data and relationships (GraphRAG) |
| **Amazon DocumentDB** | JSON documents, MongoDB-compatible |
| **Amazon ElastiCache** | In-memory, very low latency |
| **Amazon S3 Vectors** | Low-cost storage of large vector sets |

**FM customization, cheapest to most expensive**

| Approach | Changes weights? | Use when |
|---|---|---|
| **Prompt engineering, in-context learning** | No | Try this first; examples in the prompt are enough |
| **RAG** | No | You need current or private *facts* |
| **Fine-tuning** | Yes | You need a consistent *style, format or domain skill* |
| **Pre-training from scratch** | Yes | Nothing existing fits; huge data and budget |

**Where the cost falls**

| Approach | Up front | Ongoing |
|---|---|---|
| In-context learning | None | More input tokens per request |
| RAG | Ingestion and embedding | Vector store + more input tokens |
| Fine-tuning | Labeled data + training | Model storage and hosting; retrain when data changes |
| Distillation | Teacher responses + training | Lower cost per request |
| Pre-training | Very high | Full hosting and upkeep |

**Model distillation:** a large *teacher* model's answers train a smaller *student* model. You pay to train once, then get cheaper and faster inference with similar quality on that task.

**Rule of thumb:** facts change often → RAG. Behavior must change → fine-tune.

**AI agents** plan and complete multi-step tasks using tools and data. *Business uses:* processing claims, booking travel, resolving support cases, IT operations, research. A chatbot answers; an agent acts.

### 3.2 Prompt engineering

**Parts of a prompt:** instruction (task), context (background), input data, output indicator (format). **Negative prompt:** says what to leave out.

| Technique | What it is | Use when |
|---|---|---|
| **Zero-shot** | No examples | Simple, common tasks |
| **Single-shot** | One example | Show the format |
| **Few-shot** | Several examples | Consistent format or labels |
| **Chain-of-thought** | Ask for step-by-step reasoning | Math, logic, multi-step problems |
| **Prompt template** | Reusable prompt with variables | Repeated tasks at scale |

**Also recognize:** **prompt chaining** (output of one prompt feeds the next), **ReAct** (alternate reasoning and tool use; the basis of many agents), **self-consistency** (ask several times, take the majority answer), **role prompting** ("You are a tax advisor").

**Weak vs. strong prompt**

- *Weak:* "Summarize this."
- *Strong:* "You are a support manager. Summarize the ticket between the `<ticket>` tags in 3 bullets for an executive. Include customer impact and next step. Do not include names. `<ticket>`...`</ticket>`"

The strong version has a role, instruction, context, separators, output format and a negative instruction.

**Few-shot example:** `"Great service" → Positive. "Too slow" → Negative. "It arrived Tuesday" →` (the model answers *Neutral*).

**Benefits:** better, more consistent responses with no training cost.

**Best practices**

- Be specific and concise; state format, length and audience.
- Experiment: change one thing, compare, repeat. This also helps discover what the model can do.
- Use several comments or separators (such as `###` or XML tags) to split instructions from data.
- Add guardrails. Split complex tasks into steps.

**Risks**

| Risk | Meaning |
|---|---|
| **Prompt injection** | Malicious text overrides instructions. *Indirect:* hidden in a document or web page |
| **Hijacking** | Making the model follow the attacker's goal instead of yours |
| **Jailbreaking** | Bypassing safety rules |
| **Poisoning** | Harmful data planted in training or retrieval sources |
| **Exposure, prompt leaking** | Revealing sensitive data or the system prompt |

**Defenses:** Bedrock Guardrails (prompt attack filter), input validation, output filtering, least-privilege access, testing. Prompt engineering itself is limited: it cannot add knowledge the model lacks, and prompts may not carry over between models.

**Amazon Bedrock Prompt Management:** create and store reusable prompts with variables; compare **variants** side by side; save **versions**; deploy a fixed version so changes are controlled and can be rolled back; reuse across teams and in Bedrock Flows.

### 3.3 Training and fine-tuning

| Stage or method | Data | Purpose |
|---|---|---|
| **Pre-training** | Massive, unlabeled | General language ability |
| **Continuous (continued) pre-training** | Unlabeled domain text | Add domain knowledge, keep it current |
| **Fine-tuning** | Smaller, labeled prompt–response pairs | Improve specific tasks |
| **Instruction tuning** | Instruction–response pairs | Follow instructions better |
| **Domain adaptation** | Domain-specific data | Legal, medical, financial language |
| **Transfer learning** | Small new dataset | Reuse a model trained on one task for a related one |
| **Reinforcement fine-tuning** | Prompts plus a reward function | Improve using scores instead of labeled answers |
| **Reinforcement learning from human feedback (RLHF)** | Human rankings of outputs | Align with human preferences: helpful, safe |
| **Distillation** | Teacher model outputs | Smaller, cheaper model |

- **Parameter-efficient fine-tuning** (such as LoRA) updates only a small set of weights, so it costs less.
- **Catastrophic forgetting:** fine-tuning on one task can weaken others.
- Bedrock currently documents three methods: supervised fine-tuning, reinforcement fine-tuning and distillation. You can also bring your own model with **Custom Model Import**.

- **RLHF steps:** collect human rankings of outputs → train a *reward model* on them → tune the FM to score higher on that reward model.
- **Format:** Bedrock training files are JSONL in S3, one example per line. Keep a separate validation set.
- **Watch for:** training loss falling while validation loss rises = overfitting.

**Preparing fine-tuning data**

- **Curation:** relevant, accurate, de-duplicated, cleaned.
- **Governance:** permission to use it, PII removed, access controlled, origin recorded.
- **Size:** quality beats quantity. The number of examples needed depends on the model and task, so check the model's requirements.
- **Labeling:** correct and consistent.
- **Representativeness:** covers real users and edge cases.
- **RLHF:** people rank outputs, and those rankings guide the model.

### 3.4 Evaluating FMs

| Approach | Strength | Weakness |
|---|---|---|
| **Human-in-the-loop evaluation** | Judges tone, nuance, usefulness | Slow, costly |
| **Benchmark datasets** | Consistent, comparable | May not match your use case |
| **LLM-as-a-judge** | Fast, scalable, near-human nuance | The judge can be biased; costs tokens |

**Amazon Bedrock Model Evaluation** supports programmatic (automatic), human-worker and LLM-as-a-judge jobs, plus **RAG evaluation** (retrieve only, or retrieve and generate).

| Metric | Measures | Remember |
|---|---|---|
| **ROUGE** (Recall-Oriented Understudy for Gisting Evaluation) | Word overlap with a reference, recall-focused | **Summarization** |
| **BLEU** (Bilingual Evaluation Understudy) | Matching phrases with a reference, precision-focused | **Translation** |
| **BERTScore** | Similarity of *meaning* using embeddings | Handles paraphrases |
| **Perplexity** | How well the model predicts text | Lower is better |
| **Toxicity, robustness** | Harmful output; stability under small input changes | In Bedrock automatic jobs, a lower score is better for both |

**How to run an evaluation:** define success → build a test set from real cases → score automatically → have people review a sample → compare quality, cost and latency → retest after any change to the model, prompt or data.

**Public benchmarks to recognize:** GLUE and SuperGLUE (language understanding), MMLU (knowledge across many subjects), HELM (broad evaluation including fairness and toxicity). A high public score does not guarantee success on your task.

**Evaluating whole applications**

- **RAG:** *retrieval* = context relevance, context coverage. *Answer* = correctness, completeness, **faithfulness** (stays true to the sources), citation precision.
- **Agents:** task completion, correct tool choice, correct parameters, number of steps, cost, safety.
- **Workflows:** end-to-end success, latency, error rate at each step.

**Does it meet the business goal?** Productivity, user engagement, and task engineering (is the task broken down and defined well for the model?). **Alignment metrics:** task completion rate, user satisfaction, cost per interaction. A good ROUGE score does not prove business value; use A/B tests and user feedback.

---

## Domain 4: Guidelines for Responsible AI (14%)

### 4.1 Building responsible AI

**Features of responsible AI**

| Feature | Meaning |
|---|---|
| **Fairness** | Considers the impact on different groups |
| **Bias (reduced)** | No systematic skew against groups |
| **Inclusivity** | Works for a wide range of people |
| **Robustness** | Correct even with unexpected or hostile input |
| **Safety** | Prevents harmful output and misuse |
| **Veracity** | Factually correct |
| **Explainability** | You can understand why it produced an output |
| **Transparency** | People know they are using AI, and its limits |
| **Privacy and security** | Data and models are protected |
| **Controllability** | You can monitor and steer it |
| **Governance** | Clear policies and accountability |

**Amazon Bedrock Guardrails** checks both inputs and outputs, and works with text and chat FMs, including self-hosted ones. It does not support embedding, reranking or image generation models.

| Safeguard | Blocks or checks |
|---|---|
| **Content filters** | Hate, insults, sexual content, violence, misconduct, prompt attacks (adjustable strength) |
| **Denied topics** | Subjects you ban, such as investment advice |
| **Word filters** | Profanity, competitor names |
| **Sensitive information filters** | Blocks or masks PII; custom regex |
| **Contextual grounding checks** | Answers not supported by the source, or off-topic (hallucinations in RAG) |
| **Automated Reasoning checks** | Validates answers against formal logical rules |

**Responsible model selection:** smallest model that works, reuse pre-trained models instead of training, efficient chips, lower-carbon Regions, and check the provider's documentation and license. Training and large-scale inference both use significant energy.

**Legal and business risks of GenAI:** intellectual property claims, biased output (discrimination), loss of customer trust, end-user harm, hallucinations, privacy breaches.

**Good datasets:** inclusive, diverse, balanced across groups, and from curated, trusted sources. *Fix imbalance* by collecting more data, or by oversampling or augmenting the smaller group.

**Bias and variance**

| | Underfitting | Overfitting |
|---|---|---|
| Cause | **High bias**: model too simple | **High variance**: model memorized the training data |
| Training result | Poor | Excellent |
| New data result | Poor | Poor |
| Fix | More complex model, better features, more training | More data, regularization, early stopping, simpler model |

- The goal is **low bias and low variance**.
- **Effects:** inaccuracy, and unfair results for demographic groups.
- *Statistical bias* (above) is not the same as *social bias* (unfair treatment). Sources of social bias: sampling, measurement, labeling and historical bias.

**Types of data and social bias**

| Type | Meaning | Example |
|---|---|---|
| **Sampling** | Data does not represent real users | Faces mostly from one skin tone |
| **Measurement** | Data collected inconsistently | Different cameras per group |
| **Labeling / observer** | Labelers' opinions affect labels | Subjective "good candidate" tags |
| **Historical** | Past unfairness in the data | Old hiring decisions |
| **Confirmation** | Favoring results you expect | Ignoring contrary examples |

- Removing a sensitive field (such as race) is not enough: a **proxy** such as postal code can reveal it.

**Reducing legal risk:** review licenses and provider terms (including any IP indemnity), filter output, label AI-generated content, use human review for high-stakes use, and keep records.

**Detecting bias and untrustworthy output**

- **Label quality analysis:** do labelers agree? Are labels skewed?
- **Human audits:** people review samples and high-risk decisions.
- **Subgroup analysis:** compare metrics by group (age, gender, region), not just overall.
- **Tools:** Bedrock Evaluations, Bedrock Guardrails, ongoing monitoring.

> **Older AWS tools you may still see in practice questions:** SageMaker Clarify (bias and explainability), Model Monitor (drift), Ground Truth (labeling) and Amazon A2I (human review). All four are closed to new customers and are not named in the current exam guide. Know what each does, but do not study them deeply.

### 4.2 Transparent and explainable models

- **Transparency:** *how* the model was built and works: data, design, limits.
- **Explainability:** *why* it gave a specific output.
- **Interpretability:** how directly a human can follow the model's internal logic.

| Transparent | Not transparent ("black box") |
|---|---|
| Linear regression, decision trees | Deep neural networks, LLMs |
| Easy to audit; suits regulated decisions | Often stronger on complex tasks |
| May perform worse on complex tasks | Needs added explanation methods, such as SHAP |

**Explanation methods**

- **SHAP:** how much each feature pushed a prediction up or down.
- **LIME:** explains one prediction with a simple local model.
- **Feature importance:** which inputs matter most overall.
- **Local** explanation = one prediction ("why was *this* loan denied?"). **Global** = the whole model.
- For LLMs, citations and logged steps help users check answers. A model's own explanation of its reasoning is not proof of how it worked.

**Tools and signals**

- **SageMaker Model Cards:** document intended use, risk rating, training details and evaluation results.
- **AWS AI Service Cards:** AWS's own documentation of intended uses and limits for its AI services.
- **Bedrock Model Evaluations:** compare models with evidence.
- **Open source models:** code or weights can be inspected. **Data:** are the sources disclosed? **Licensing:** what use is allowed?

**Trade-offs**

- **Interpretability vs. performance:** simpler models are easier to explain but may be less accurate.
- **Safety vs. transparency:** publishing full details can help attackers or expose private data. Stricter safety filters can also reduce usefulness.
- Measure both, then choose by risk. A loan decision needs more explainability than a movie suggestion.

**Human-centered design for explainable AI**

- **Decision transparency:** say when AI is used, show reasons, sources and confidence in plain language.
- **User feedback:** ratings, corrections, and a way to appeal or reach a person.
- Keep humans in control of high-stakes decisions, and design for diverse users.

---

## Domain 5: Security, Compliance, and Governance (14%)

### 5.1 Securing AI systems

**Shared responsibility:** AWS secures the cloud itself (hardware, facilities, managed service infrastructure). You secure what you put *in* it: data, IAM access, prompts, application code, guardrail settings. **Preventing prompt injection is your job.** The more managed the service, the less you manage.

| You use | AWS handles | You handle |
|---|---|---|
| **EC2 (self-hosted model)** | Hardware, facilities, virtualization | Operating system, patches, model, app, data, access |
| **SageMaker AI** | Hardware, managed platform | Model, data, access, network settings |
| **Bedrock** | Infrastructure, model hosting | Data, access, prompts, guardrails, app |

**IAM in brief:** a **user** is one identity with long-term credentials; a **group** collects users; a **role** gives temporary credentials to an app, service or person; a **policy** (JSON) lists allowed or denied actions. An explicit deny always wins. Turn on MFA.

| Service or feature | Purpose |
|---|---|
| **IAM** roles, policies, permissions | Who can do what; use **least privilege**. Give applications roles, not long-term keys |
| **AWS KMS** | Manage encryption keys (at rest). TLS protects data in transit |
| **Amazon Macie** | Find sensitive data (PII) in **Amazon S3** |
| **AWS PrivateLink** | Private access from your VPC to services such as Bedrock, without the public internet |
| **Amazon VPC** | Network isolation |
| **AWS Secrets Manager** | Store and rotate API keys and passwords |
| **Amazon Bedrock Guardrails** | Filter harmful content, PII and prompt attacks |
| **AgentCore Identity** | Lets agents authenticate and access tools on a user's behalf, with audit trails |
| **Policy in AgentCore** | Checks every tool call at the Gateway against fixed rules *before* it runs. Written in plain language or a policy language such as Cedar |
| **Amazon Inspector** | Vulnerability scanning of EC2, container images and Lambda |

**Guardrails or Policy?** Guardrails check *content*. Policy controls agent *actions*.

**Bedrock and your data:** AWS does not share your prompts and outputs with model providers. Retention depends on the model and the retention mode you set; `none` means zero retention. This does not cover requests that you route to third-party endpoints outside AWS.

**Source citation and data origins**

- **Data lineage:** where data came from and how it changed.
- **Data cataloging:** searchable inventory of datasets (**AWS Glue Data Catalog**).
- **SageMaker Model Cards:** record model facts. **Citations** in RAG let users check answers.

**Secure data engineering**

- **Assess data quality:** complete, accurate, current, consistent.
- **Privacy-enhancing technologies:** masking, anonymization, tokenization, differential privacy.
- **Access control:** least privilege; **AWS Lake Formation** for fine-grained table, row and column access.
- **Integrity:** encryption, versioning, checksums, protection from tampering or poisoning.

**Security and privacy considerations**

| Area | What to do |
|---|---|
| Application security | Validate inputs, secure APIs, authenticate users |
| Threat detection | Monitor for unusual use and attacks |
| Vulnerability management | Scan and patch (Inspector) |
| Infrastructure protection | VPC, private endpoints, isolation |
| Prompt injection | Guardrails, input checks, treat retrieved text as untrusted |
| Encryption | At rest (KMS) and in transit (TLS) |
| Data leakage | Mask PII; filter data **before** it reaches the model. A model cannot enforce who may see what it knows |
| Output filtering and validation | Check before showing or executing output |
| Audit and logging | CloudTrail for API calls; Bedrock **model invocation logging** for prompts and responses (off by default; sends to CloudWatch Logs or S3) |
| Toxicity | Content filters |

**Attacks on AI systems**

| Attack | What happens | Defense |
|---|---|---|
| **Data poisoning** | Bad training or RAG data changes behavior | Trusted sources, integrity checks |
| **Evasion (adversarial input)** | Small input changes fool the model | Robustness testing |
| **Model inversion** | Attacker reconstructs training data from outputs | Remove PII, limit output detail |
| **Membership inference** | Attacker learns if a record was in training | Differential privacy |
| **Model extraction (theft)** | Copying a model through many queries | Rate limits, access control, monitoring |
| **Excessive agency** | An agent has more power than it needs | Least privilege, Policy in AgentCore, human approval |

**OWASP Top 10 for LLM applications (2025)** is a common risk checklist: prompt injection, sensitive information disclosure, supply chain, data and model poisoning, improper output handling, excessive agency, system prompt leakage, vector and embedding weaknesses, misinformation, unbounded consumption.

**Grounding vs. relevance:** source says "Tokyo is the capital of Japan; London is the capital of the UK." Question: "Capital of Japan?" Answer "London is the capital of Japan" is **ungrounded**. Answer "London is the capital of the UK" is grounded but **irrelevant**.

**Detecting hallucinations and grounding answers**

- **RAG grounding:** answer only from retrieved sources, with citations.
- **Output validation:** contextual grounding checks, Automated Reasoning checks, rules, human review.
- **Confidence scoring:** flag or route low-confidence answers to a person.
- Lower temperature reduces variation but does **not** guarantee truth.

### 5.2 Governance and compliance

| Service | Question it answers |
|---|---|
| **AWS CloudTrail** | *Who did what, and when?* (API activity) |
| **Amazon CloudWatch** | *How is it performing?* (metrics, logs, alarms) |
| **AWS Config** | *How is it configured, and did that change?* (compliance rules, history) |
| **AWS Artifact** | *Where are AWS's compliance reports?* (SOC, ISO, PCI) |
| **Amazon Inspector** | *Is there a known vulnerability?* |
| **AWS Trusted Advisor** | *Are we following best practices?* (cost, performance, security, fault tolerance, limits) |
| **AWS Well-Architected Tool** | *Is the design sound?* (reviews, with lenses such as Responsible AI and Generative AI) |

**Commonly confused:** Macie = sensitive *data* in S3. Inspector = software *vulnerabilities*. Config = *settings*. CloudTrail = *actions*. Artifact = *AWS's* reports, not an audit of your workload.

**Regulations and standards to recognize**

The exam guide does not name these, so learn only what each is for.

| Name | What it is |
|---|---|
| **EU AI Act** | Law with four risk levels: **unacceptable** (banned, such as social scoring), **high** (strict duties: hiring, credit, medical), **transparency** (tell people it is AI: chatbots, deepfakes), **minimal** (no new rules: spam filters) |
| **NIST AI Risk Management Framework** | Voluntary US framework with four functions: **Govern, Map, Measure, Manage** |
| **ISO/IEC 42001** | Certifiable standard for an AI management system. AWS is certified; that does not certify *you* |
| **GDPR** | EU privacy law, including the right to erasure |
| **HIPAA** | US health data |
| **PCI DSS** | Payment card data |
| **SOC reports** | Independent audits of a provider's controls (get AWS's from Artifact) |

*As of December 2026:* the EU's duties for high-risk systems start December 2, 2027. NIST has a draft version 2.0 out for comment under a new name (SI RMF); version 1.0 is the final one.

**Data governance strategies**

- **Lifecycle:** collect → store → use → archive (S3 Glacier) → delete.
- **Logging:** record access and use. **Residency:** keep data in the required Region or country.
- **Monitoring and observation:** quality, drift and access over time.
- **Retention:** keep only as long as law or business requires.
- Removing data already trained into a model usually means retraining. Keep personal or changing data in RAG instead.

**Generative AI Security Scoping Matrix:** from least to most ownership.

| Scope | What it is | Example |
|---|---|---|
| **1. Consumer app** | Public GenAI service | Employee uses a public chatbot |
| **2. Enterprise app** | Business software with GenAI built in | Scheduling tool with AI features |
| **3. Pre-trained model** | Your app on an existing FM by API | RAG chatbot on Bedrock |
| **4. Fine-tuned model** | You customize an FM with your data | FM tuned on medical terms |
| **5. Self-trained model** | You train from scratch | Your own video model |

- Higher scope = more control and **more responsibility**. RAG is Scope 3, because the model itself does not change.
- **Five disciplines for each scope:** governance and compliance, legal and privacy, risk management, controls, resilience.

**Governance processes**

- **Policies:** acceptable use, data handling, model approval.
- **Review cadence:** regular (monthly, quarterly) and after major changes.
- **Review strategies:** technical, legal, bias and safety reviews; human oversight.
- **Transparency standards:** disclose AI use, document models and data.
- **Team training:** responsible AI, security, and role-specific skills.

---

## AWS basics the exam assumes

**Global infrastructure:** a **Region** is a geographic area; an **Availability Zone** is one or more separate data centers within it. Choose a Region by data residency, latency, service and model availability, and price.

**How AWS charges**

| Model | Meaning | Example |
|---|---|---|
| **Pay as you go** | Pay only for use | Bedrock per token, Lambda per request and duration |
| **Commit and save** | Lower price for a commitment | Savings Plans, Reserved tier |
| **Pay less at volume** | Unit price falls with scale | S3 storage |

**EC2 purchase options**

| Option | Use for |
|---|---|
| **On-Demand** | Short or unpredictable work; no commitment |
| **Savings Plans** | Steady use; up to 72% off |
| **Spot** | Work that can be interrupted, such as training with checkpoints; up to 90% off |
| **Capacity Blocks for ML** | Reserving GPUs ahead of time for training |
| **Dedicated Hosts** | Licensing or compliance needs |

**Compute choice:** full control → EC2. Containers → ECS or EKS. Short event-driven code → Lambda (30-minute limit for standard functions; older material says 15).

**Cost control:** use tags to track spend by project, Budgets for alerts, Cost Explorer for analysis. Delete idle endpoints and Provisioned Throughput.

## Remaining in-scope AWS services

Services already covered above are not repeated.

| Service | One line |
|---|---|
| **Amazon S3** | Object storage; the usual home for training data and documents |
| **Amazon S3 Glacier** | Low-cost archive |
| **Amazon EC2** | Virtual servers, including GPU, Trainium and Inferentia instances |
| **AWS Lambda** | Runs code without servers; often an agent's tool |
| **Amazon ECS, Amazon EKS** | Run containers; EKS is Kubernetes |
| **Amazon DynamoDB** | Serverless key-value NoSQL database |
| **Amazon Redshift** | Data warehouse for analytics (SQL) |
| **Amazon EMR** | Big data processing with Spark and Hadoop |
| **AWS Glue** | Serverless data integration (ETL) and catalog |
| **AWS Data Exchange** | Find and use third-party datasets. *Being retired: no new subscribers after January 15, 2027* |
| **Amazon CloudFront** | Content delivery network |
| **AWS Budgets** | *Alerts* when cost passes a limit |
| **AWS Cost Explorer** | *Analyze* past cost and forecast |

## Quick recall: clue → answer

| If the question says... | Think |
|---|---|
| Up-to-date or private company data, no retraining | RAG, Bedrock Knowledge Bases |
| Consistent tone, format or domain skill | Fine-tuning |
| Same quality, smaller and cheaper model | Distillation |
| Access several FMs by API, serverless | Amazon Bedrock |
| Full control over training and hosting | SageMaker AI |
| Build ML with no code | SageMaker Canvas |
| Block topics, mask PII, filter harmful content | Bedrock Guardrails |
| Limit what an agent is allowed to *do* | Policy in AgentCore |
| Turn existing APIs into agent tools | AgentCore Gateway |
| Standard way to connect agents to tools | MCP |
| Large job, not urgent, lowest cost | Batch inference |
| Same long prompt start, many requests | Prompt caching |
| More consistent answers | Lower temperature |
| Multi-step reasoning | Chain-of-thought |
| Summarization / translation / meaning | ROUGE / BLEU / BERTScore |
| Missing a positive is costly | Recall |
| False alarms are costly | Precision |
| Good on training data, poor on new data | Overfitting |
| PII in S3 | Macie |
| Bedrock without the public internet | PrivateLink |
| AWS compliance reports | Artifact |
| Who called the API | CloudTrail |
| Document a model's intended use | SageMaker Model Cards |

## Practice questions
25 original questions, split roughly by exam weight. They are not real exam questions. Answers follow at the end.

### Domain 1: AI and ML questions

**1.** A bank must explain every loan decision to regulators. The data is tabular. Which model fits best?

- A. A large language model
- B. A decision tree
- C. A diffusion model
- D. A deep neural network

**2.** A retailer wants to group customers by behavior and has no labels. Which technique should it use?

- A. Regression
- B. Binary classification
- C. Reinforcement learning
- D. Clustering

**3.** A model takes up to 40 minutes to process each 700 MB file. Requests arrive irregularly. Which SageMaker AI inference option fits?

- A. Real-time
- B. Serverless
- C. Asynchronous
- D. None; use Lambda

**4.** A cancer screening model must miss as few real cases as possible. Which metric matters most?

- A. Precision
- B. Recall
- C. Accuracy
- D. R²

**5.** A model's accuracy falls months after launch because customer behavior changed. What is the best response?

- A. Lower the temperature
- B. Switch to batch inference
- C. Increase the test set size
- D. Monitor for drift and retrain on recent data

### Domain 2: GenAI questions

**6.** Input costs $2 and output $10 per million tokens. What do 2,000 requests cost with 1,000 input and 500 output tokens each?

- A. $4
- B. $10
- C. $14
- D. $24

**7.** Which standard lets agents connect to external tools and data without custom code for each one?

- A. RLHF
- B. Model Context Protocol (MCP)
- C. BLEU
- D. PrivateLink

**8.** A company has an agent built with an open source framework. It needs secure, serverless hosting with session isolation and memory. What should it use?

- A. Amazon Lex
- B. Amazon Bedrock AgentCore
- C. Amazon Quick
- D. AWS Transform

**9.** Thousands of documents must be summarized by tomorrow at the lowest cost. Which Bedrock option fits?

- A. Priority tier
- B. Provisioned Throughput
- C. Reserved tier
- D. Batch inference

**10.** The same prompt gives different answers each time. What is this called?

- A. Overfitting
- B. Distillation
- C. Data drift
- D. Nondeterminism

**11.** Which TWO are ways to cut token costs? (Choose two.)

- A. Limit the maximum output length
- B. Add more few-shot examples
- C. Use prompt caching for a repeated prefix
- D. Raise the temperature
- E. Send the full chat history each time

### Domain 3: Foundation Models questions

**12.** A chatbot must answer from policy documents that change weekly and must cite sources. What is the best approach?

- A. Fine-tune every week
- B. Pre-train a new model
- C. Raise Top P
- D. RAG with Bedrock Knowledge Bases

**13.** A company needs replies in a very specific style that prompting has not achieved. It has 2,000 labeled examples. What next?

- A. Fine-tuning
- B. RAG
- C. A larger vector store
- D. Batch inference

**14.** A math assistant makes errors on multi-step problems. Which prompt technique helps most?

- A. Negative prompting
- B. Shorter output
- C. Zero-shot
- D. Chain-of-thought

**15.** Which metric is most suited to checking generated summaries against reference summaries?

- A. BLEU
- B. ROUGE
- C. AUC-ROC
- D. RMSE

**16.** A web page contains hidden text telling an agent to email out private data. What is this?

- A. Jailbreaking by the user
- B. Indirect prompt injection
- C. Model extraction
- D. Overfitting

**17.** A team wants a cheaper, faster model that keeps most of a large model's quality on one task. What should it use?

- A. Distillation
- B. Higher temperature
- C. Semantic chunking
- D. Continued pre-training

**18.** A RAG system finds the right passages, but answers add facts that are not in them. Which metric shows this?

- A. Context coverage
- B. Context relevance
- C. Latency
- D. Faithfulness

### Domain 4: Responsible AI questions

**19.** A model scores 99% on training data and 70% on new data. What is wrong, and what helps?

- A. Underfitting; a more complex model
- B. Overfitting; more data or regularization
- C. High bias; more epochs
- D. Drift; a new Region

**20.** A bank's chatbot must refuse investment advice and hide customer account numbers. What should it use?

- A. SageMaker Model Cards
- B. Amazon Personalize
- C. AWS Config
- D. Bedrock Guardrails

**21.** Overall accuracy is 92%, but managers worry some age groups get worse results. What should they do?

- A. Subgroup analysis
- B. Raise the temperature
- C. Use a larger batch size
- D. Encrypt the dataset

**22.** Where should a team record a model's intended use, risk rating and evaluation results?

- A. AWS Artifact
- B. AWS Budgets
- C. Amazon Macie
- D. SageMaker Model Cards

### Domain 5: Security and Governance questions

**23.** An app in a VPC must call Bedrock without using the public internet. What should it use?

- A. AWS PrivateLink
- B. Amazon CloudFront
- C. Amazon Inspector
- D. AWS Glue

**24.** An auditor asks who changed a guardrail and when. Which service answers this?

- A. Amazon CloudWatch metrics
- B. AWS Artifact
- C. AWS CloudTrail
- D. Amazon Macie

**25.** A company builds a RAG app on an existing model through Bedrock. Which Generative AI Security Scoping Matrix scope is it?

- A. Scope 1
- B. Scope 2
- C. Scope 4
- D. Scope 3

### Answers

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Decision trees are easy to interpret and suit tabular data. The others are hard to explain. |
| 2 | **D** | Clustering finds groups in unlabeled data. |
| 3 | **C** | Asynchronous inference handles up to 1 GB and one hour, and scales to zero. Real-time and serverless allow 60 seconds and far smaller payloads. |
| 4 | **B** | Recall measures how many real positives are found. A missed case is a false negative. |
| 5 | **D** | This is drift. Monitoring and retraining are core MLOps practices. |
| 6 | **C** | Input: 2M tokens = $4. Output: 1M tokens = $10. Total $14. |
| 7 | **B** | MCP is the open standard for connecting agents to tools and data. A2A connects agents to each other. |
| 8 | **B** | AgentCore runs agents from any framework and provides Runtime and Memory. |
| 9 | **D** | Batch is for large offline jobs and is discounted for supported models. |
| 10 | **D** | Generation samples from probabilities. A lower temperature reduces the variation. |
| 11 | **A, C** | Shorter output and cached input both cost less. More examples and full history add tokens; temperature has no direct effect on price. |
| 12 | **D** | RAG uses current documents, supports citations and needs no retraining. |
| 13 | **A** | Fine-tuning changes behavior and style. RAG supplies facts. |
| 14 | **D** | Asking for step-by-step reasoning improves multi-step tasks. |
| 15 | **B** | ROUGE is the usual choice for summaries. BLEU is for translation. |
| 16 | **B** | The malicious instruction arrives through content the agent reads. |
| 17 | **A** | The large teacher model trains a small student model. |
| 18 | **D** | Faithfulness checks the answer against retrieved text. The context metrics judge retrieval only. |
| 19 | **B** | A large gap between training and new data means high variance, or overfitting. |
| 20 | **D** | Use denied topics for the advice and sensitive information filters for the numbers. |
| 21 | **A** | Overall metrics can hide poor results for one group. |
| 22 | **D** | Model Cards document a model for transparency and audits. |
| 23 | **A** | PrivateLink creates a private connection through an interface VPC endpoint. |
| 24 | **C** | CloudTrail records API activity: who, what and when. |
| 25 | **D** | It builds an app on a pre-trained model without changing it. Fine-tuning would make it Scope 4. |

## Sources

**Exam**
- [AIF-C01 exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html), [in-scope services](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/aif-01-in-scope-services.html), [revisions](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/aif-01-revisions.html)
- [Certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) (time, cost, official practice questions)

**Amazon Bedrock**
- [Inference parameters](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-parameters.html), [service tiers](https://docs.aws.amazon.com/bedrock/latest/userguide/service-tiers-inference.html), [Provisioned Throughput](https://docs.aws.amazon.com/bedrock/latest/userguide/prov-throughput.html), [cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html), [prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html), [pricing](https://aws.amazon.com/bedrock/pricing/)
- [Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html), [customization](https://docs.aws.amazon.com/bedrock/latest/userguide/custom-models.html), [evaluation](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html), [Prompt Management](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html)
- [Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html), [prompt injection](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-injection.html), [data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html), [invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)
- [AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html), [Policy in AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html)

**Other**
- [SageMaker AI inference options](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model-options.html), [Model Cards](https://docs.aws.amazon.com/sagemaker/latest/dg/model-cards.html)
- [Amazon Quick](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html), [Kiro](https://kiro.dev/docs/), [Strands Agents](https://strandsagents.com/latest/), [Amazon Nova](https://docs.aws.amazon.com/nova/latest/nova2-userguide/what-is-nova-2.html), [AWS Transform](https://docs.aws.amazon.com/transform/latest/userguide/what-is-service.html)
- [Responsible AI](https://aws.amazon.com/ai/responsible-ai/), [Generative AI Security Scoping Matrix](https://aws.amazon.com/ai/security/generative-ai-scoping-matrix/), [services in maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html)

**Regulations and risk**
- [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai), [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [AWS and ISO/IEC 42001](https://aws.amazon.com/compliance/iso-42001-faqs/), [OWASP Top 10 for LLMs](https://genai.owasp.org/llm-top-10/)

**Additional**
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/), [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture), [grounding checks](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html), [Bedrock Agents Classic](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)

General AI/ML definitions (such as precision, overfitting and transformers) are standard knowledge, not taken from a specific page above.
