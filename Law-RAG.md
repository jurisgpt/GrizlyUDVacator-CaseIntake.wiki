## Working page to design a simple, light weight RAG

# What is the data set ? 
- California laws and case laws related to vacating default judgement ( UD) and some actual cases for reference- 
   
   Manson, Iver & York v. Black (2009)  -> https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=473

   Peralta v. Heights Med. Ctr. (1988) -> https://caselaw.findlaw.com/court/us-supreme-court/485/80.html

   Anastos v. Lee (2004) -> https://caselaw.findlaw.com/court/ca-court-of-appeal/1259215.html

   CCP § 473(b) -> https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=473

   CCP § 473.5 -> https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=473.5

   CCP § 415.20 -> [https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CCP&sectionNum=415.20\]

   Due process clause – U.S. Const. Amend. XIV -> https://constitution.congress.gov/browse/essay/amdt14-S1-3/ALDE_00013743/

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

```mermaid
flowchart TB
    subgraph UL [" UPLOAD LAYER "]
        direction LR
        A[Raw Text<br/>• Legal Documents<br/>• Statutes<br/>• Case Law] --> B[Convert to Episodes<br/>• Process with LLM<br/>• Extract semantic information]
        B --> C[Nodes, Entities, Relationships<br/>• Entities extracted<br/>• Relationships identified<br/>• Stored in Neo4j knowledge graph]
    end
    
    subgraph RL [" RAG LAYER "]
        direction LR
        D[User Asks Question<br/>• Can tenant get relief after 2 years?<br/>• What if tenant wasn't properly served?<br/>• When does Manson override apply?] --> E[Identify Relevant Nodes & Edges<br/>• Search knowledge graph<br/>• Find relevant entities & relationships]
        E --> F[Pass to LLM for Reasoning & Final Answer<br/>• Retrieves context<br/>• Applies legal reasoning<br/>• Returns complete answer with citations]
    end
    
    UL --> RL
    
    style UL fill:#e1f5fe,color:#000000
    style RL fill:#f3e5f5,color:#000000
    style A fill:#bbdefb,color:#000000
    style B fill:#bbdefb,color:#000000
    style C fill:#bbdefb,color:#000000
    style D fill:#e1bee7,color:#000000
    style E fill:#e1bee7,color:#000000
    style F fill:#e1bee7,color:#000000

```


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
