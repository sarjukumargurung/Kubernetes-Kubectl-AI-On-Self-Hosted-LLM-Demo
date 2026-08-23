# Kubernetes-Kubectl-AI-On-Self-Hosted-LLM-Demo
Kubernetes Kubectl AI On Self-Hosted LLM Backend (llama3) Demo

:white_check_mark: kubectl-ai orchestrates an automated loop between your natural language input, the AI model, and your local kind cluster running on macOS
 
:white_check_mark: kubectl-ai acts as an intelligent interface, translating user intent into precise Kubernetes operations, making Kubernetes management more accessible and efficient

:white_check_mark: Ollama is a software tool used to run AI models, while Llama 3 is an open-source AI model created by Meta

▶️ To run kubectl-ai with a local kind (Kubernetes in Docker) cluster on macOS, you need to install the dependencies, configure your local cluster, and set up your preferred AI backend

### Architecture / Workflow

<img width="1389" height="890" alt="image" src="https://github.com/user-attachments/assets/46f8265c-dea9-45b3-bcd0-945acdb95cfc" />


### Prerequisites & Tools Installation
You will need Docker, kind, kubectl, and the kubectl-ai plugin.

### 1.Install core tools via Homebrew

```
brew install docker kind kubectl
```

### 2.Install kubectl-ai

```
brew install kubectl-ai
```

### 3.Create the Local kind Cluster

Ensure Docker Desktop or OrbStack is running on your Mac before executing this. For macOS, ensure Docker has a minimum of 6GB RAM (8GB recommended) allocated in its settings to avoid cluster crashes.

```
kind create cluster --name ai-test
```

### 4.Verify your context

```
kubectl cluster-info --context kind-ai-test
```

### 5.Configure the AI Backend

You can use Ollama to process your data without sending anything to the cloud:

#### 1) Install Ollama
```
brew install ollama
```

#### 2) Start the service and pull a model

```
ollama run llama3
```

#### 3) Export the local environment variables:

```
export AI_PROVIDER=ollama
export AI_MODEL=llama3
export AI_ENDPOINT=http://localhost:11434/v1
```

#### Create the configuration file

```
nano ~/.kubectl-ai.yaml
```
```
provider: ollama
model: llama3
endpoint: http://localhost:11434/v1
```

```
chmod 600 ~/.kubectl-ai.yaml
```

Notes: 
Persistent Configuration File Setup kubectl-ai looks for a configuration file named .kubectl-ai.yaml in your user's home directory

kubectl-ai will automatically read these settings every time you use it based on your preferred AI provider.

### 6.Interacting with your kind Cluster
kubectl-ai features an agentic workflow that translates natural English into cluster commands, but pauses for your approval before making

#### Generate and Apply Manifests

```
kubectl-ai "Create an Nginx deployment with 3 replicas and expose it as a NodePort service"
```

#### Interactive Mode:Type kubectl-ai alone to open a persistent conversational terminal session

```
kubectl-ai
> scale deployment nginx-deployment to 5 replicas
```
#### Troubleshoot Errors:Pipe logs or configuration directly to the AI for analysis

```
kubectl logs deployment/nginx | kubectl-ai "Explain what error is occurring and how to fix it"
```



