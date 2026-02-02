Policy-Insight-Engine (Corporate Compliance RAG)
A specialized Vertical AI system designed for corporate compliance and legal policy analysis. This engine uses Retrieval-Augmented Generation (RAG) to provide factual answers based strictly on provided documentation, ensuring zero hallucinations.

🚀 Key Features
100% Local Execution: Uses GPT4All and HuggingFace Embeddings. No API keys or internet connection required after setup.

Vertical Accuracy: Tuned with a temperature=0 setting and a minimalist prompt template for deterministic, factual responses.

Semantic Search: Powered by ChromaDB, allowing users to ask questions in natural language (e.g., "How much for home office?") even if keywords don't match.

🛠️ Technical Stack
Orchestration: LangChain

Brain (LLM): Orca-Mini-3B (via GPT4All)

Embeddings: all-MiniLM-L6-v2 (HuggingFace)

Vector Store: ChromaDB

📦 1. Installation & Setup
First, set up your environment and install the 2026-compliant libraries.

Bash
# Setup Virtual Environment
python -m venv venv
source venv/bin/activate  # Mac/Linux

# Install Dependencies
pip install -U langchain-huggingface langchain-community chromadb langchain-classic sentence-transformers gpt4all
🧩 Core Implementation (Steps 2, 3, 4)
2. The Data (The "Vertical")

We define high-quality, specific policy data. This system is restricted to these specific facts to ensure compliance.

Python
compliance_docs = [
    "Section 1.1: Employees are eligible for a $500 annual home-office equipment credit.",
    "Section 1.2: Remote work requests require written approval from a Department Head.",
    "Section 2.1: Data privacy protocols must be followed when accessing VPN from public Wi-Fi.",
    "Section 3.4: The company provides a 4% 401k match after 6 months of employment."
]
3. Semantic Search (The Librarian)

Text is converted into mathematical vectors using HuggingFace Embeddings. These are stored in ChromaDB, allowing the system to find answers based on meaning.

Python
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_community.vectorstores import Chroma

# Local, free embedding model
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")

# Build the vector database
vectorstore = Chroma.from_texts(
    texts=compliance_docs, 
    embedding=embeddings
)
4. Logic & Guardrails (The Instruction)

We use a Minimalist Prompt Template to force the AI to stay within the provided context.

Python
from langchain_classic.chains import RetrievalQA
from langchain_core.prompts import PromptTemplate

# Instructions for the local model
minimal_template = """You are a policy assistant. Answer the question using ONLY the context provided below.

CONTEXT:
{context}

QUESTION: {question}

ANSWER:"""

MINIMAL_PROMPT = PromptTemplate(
    input_variables=["context", "question"],
    template=minimal_template,
)

# Setup the Retrieval Chain
qa_chain = RetrievalQA.from_chain_type(
    llm=llm, # Initialized via GPT4All
    chain_type="stuff",
    retriever=vectorstore.as_retriever(search_kwargs={"k": 1}),
    chain_type_kwargs={"prompt": MINIMAL_PROMPT},
    return_source_documents=True
)
🚀 Usage
Once the chain is initialized, you can query the system offline.

Python
# 1. Ask a question
query = "How much can I spend on home office equipment?"

# 2. Get the grounded response
response = qa_chain.invoke(query)

# 3. View the factual result and source
print(f"ANSWER: {response['result']}")
print(f"SOURCE: {response['source_documents'][0].page_content}")