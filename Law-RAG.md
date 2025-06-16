## Working page to design a simple, light weight RAG

# What is the data set ? 
- California laws and case laws related to vacating default judgement ( UD) 

# What is the choice of vector DB ? 

There are several choices of vector DB available such as...
- Chroma DB v
- Embedding 

Our choice of Vector DB for this law RAG is... 

# RAG Approach 

## 1. RAG using Vector DB

*Content to be added*

## 2. Graphiti RAG

#### Important Components

**Episodes:** Episodes are individual data ingestion events where each legal document becomes one episode in Graphiti.

**Nodes:** Legal entities extracted from episodes (CCP 473(b), Manson case, tenant, 180 days, reasonable neglect)

**Edges:** Relationships between entities (Manson case interprets CCP 473(b), Due Process requires proper notice)

**Creation:** Episodes are processed by LLM to automatically extract entities (nodes) and identify relationships (edges) that form the knowledge graph.

### Upload Process

#### 1. Put text data → Episodes
- **Example:** CCP Section 473(b) full statute text becomes Episode 1
- Each legal document becomes one episode in Graphiti

#### 2. Auto-extract entities & relationships
- **Entities:** CCP 473(b), Manson case, tenant, landlord, 180 days, reasonable neglect, due process violation
- **Relationships:** Manson case interprets CCP 473(b), Due Process requires proper notice, improper service leads to relief

#### 3. Store in Graphiti knowledge graph
- Legal authorities become connected nodes
- Citations and interpretations become edges
- Flowchart decision logic preserved as graph pathways

### RAG Process

#### 1. User asks question
- "Can tenant get relief after 2 years?"
- "What if tenant wasn't properly served?"
- "When does Manson override apply?"

#### 2. Search the connected graph
- Finds relevant nodes and edges
- Retrieved episodes are passed to LLM for reasoning

#### 3. Return complete legal reasoning
- Direct answer with supporting authorities
- Full citation chain from Constitution → Statute → Case law
- Procedural requirements and deadlines from flowchart logic

┌─────────────────────────────────────────────────────────────────┐
│                          UPLOAD LAYER                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Raw Text    →    Convert to    →    Nodes, Entities,          │
│              │     Episodes     │     Relationships             │
│              │                  │                               │
│  • Legal     │  • Process with  │  • Entities extracted        │
│    Documents │    LLM          │  • Relationships identified   │
│  • Statutes  │  • Extract       │  • Stored in Neo4j           │
│  • Case Law  │    semantic      │    knowledge graph           │
│              │    information   │                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                           RAG LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  User Asks    →    Identify     →    Pass to LLM              │
│  Question     │    Relevant     │    for Reasoning             │
│               │    Nodes &      │    & Final Answer            │
│               │    Edges        │                              │
│  • "Can       │                 │  • Retrieves context         │
│    tenant     │  • Search       │  • Applies legal reasoning   │
│    get        │    knowledge    │  • Returns complete answer   │
│    relief?"   │    graph        │    with citations            │
│               │  • Find         │                              │
│               │    relevant     │                              │
│               │    entities &   │                              │
│               │    relationships│                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

## 3. Hybrid Approach

*Content to be added*

# What if we store our data in a MongoDB as well in addition to vector DB ? 

# Graph DB
- Neo4J

# Workflow Tools
- https://dify.ai/ 
- Langflow 

# Dependencies
https://github.com/pydantic/pydantic-ai 
