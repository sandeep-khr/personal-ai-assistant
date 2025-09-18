# personal-ai-assistant
A personalized AI assistant powered by LLM, designed to mimic an individual's style and knowledge using custom data and RAG

# Installation and Setup
## Step 1
Python ecosystem and project installation
- pyenv (wsl)
- python
- poetry (Poe the Poet) using pipx

## Step 2
MLOps and LLMOps tooling

### Final command to run application locally and see preview
- Docker 27.1.1 (or higher)
- Filled .env with API Keys
- Run poetrypoelocal-infrastructure-up to locally run ZenML (http://127.0.0.1:8237/) and the MongoDB and Qdrant databases.
- easy pissy 3 steps

- Buy ZenML to deploy there on cloud which is too costly

# MLOPS Tools

## Hugging Face: model registry
A model registry is a centralized repository that manages ML models throughout their lifecycle.
It stores models along with their metadata, version history, and performance metrics, serving
as a single source of truth. It helps in deployment process as it integrates with CI/CD pipelines.

- TwinLlama 3.1 8B (after fine-tuning): https://huggingface.co/mlabonne/TwinLlama3.1-8B
- TwinLlama 3.1 8B DPO (after preference alignment): https://huggingface.co/mlabonne/TwinLlama-3.1-8B-DPO

For a quick demo, GO to:
• TwinLlama 3.1 8B: https://huggingface.co/spaces/mlabonne/TwinLlama-3.1-8B
• TwinLlama 3.1 8B DPO: https://huggingface.co/spaces/mlabonne/TwinLlama-3.1-8B-DPO

## ZenML: orchestrator, artifacts, and metadata
ZenML acts as the bridge between ML and MLOps. It offers multiple MLOps features thatmake ML pipeline traceability, reproducibility, deployment, and maintainability easier.
At its core, it is designed to create reproducible workflows in machine learning.

ZenML has concept of a stack, which allows to run ZenML on multiple infrastructure options.
A stack will enable you to connect ZenML to different cloud services, such as:
    • An orchestrator and compute engine (for example, AWS SageMaker or Vertex AI)
    • Remote storage (for instance, AWS S3 or Google Cloud Storage buckets)
    • A container registry (for example, Docker Registry or AWS ECR)

    - On Cloud side this projetc uses SageMaker as our orchestrator and compute
    - S3 as our remote storage used to store and track artifacts
    - ECR as our container registry

### Orchestrator
An orchestrator is a system that automates, schedules, and coordinates all your ML pipelines. It ensures that each pipeline—such as data ingestion, preprocessing, model training, and deployment—executes in the correct order and handles dependencies efficiently.

How does ZenML work as an orchestrator? It works with pipelines and steps.
A function becomes a ZenML pipeline by being decorated with @pipeline, and a step when decorated with @step

### Artifacts and metadata
ZenML transforms any step output into an artifact. In MLOps, an artifact is any file or files produced during
the machine learning lifecycle, such as datasets, trained models, checkpoints, or logs

### Comet ML: experiment tracker
An experiment tracking tool allows you to log all the necessary information, such as metrics and visual representations
of your model predictions, to compare all your experiments and quickly select the best model. 
It also logs out-of-the-box system metrics such as GPU, CPU, or memory utilization. This project use online version for frer

### Opik: prompt monitoring
Opik, an open-source tool made by Comet, as prompt monitoring tool
Other options offering similar features are Langfuse (open source), Galileo (not open source, rungalileo.io), and LangSmith (not open source)

### Databases for storing unstructured and vector data
- MongoDB: NoSQL database
- Qdrant: vector database (alternatives: Redis, Weaviate, Pinecone, Chroma, and pgvector)

## AWS (Optional)
### requirements:
- AWS access key
- AWS CLI
- SageMaker
    - Alternative (Bedrock: serverless solution for deploying LLMs. It provides pre-trained models, which you access directly through API calls.
    - SageMaker provides a comprehensive platform for building, training, and deployingmachine learning models.)
