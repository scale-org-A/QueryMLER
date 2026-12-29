# QueryMLER - Query-driven Machine Learning Enhanced Data Integration

QueryMLER is a high-performance data tool designed to find and link matching records across different datasets. It handles deduplication and entity linking automatically while you run your queries, making it easier to work with messy information.

Built within the ExtremeXP project to help organizations manage large-scale data, QueryMLER enables analysts and data engineers to:

- Resolve entities in real-time across heterogeneous and multi-source datasets.
- Leverage attention-based language models to achieve high-precision matching.
- Accelerate deduplication workflows by up to 10x using optimized meta-blocking techniques.
- Optimize resource allocation through the use of clean, unified datasets for critical decision-making.

The tool is focused on providing a "single source of truth," helping users turn fragmented records into a clear and reliable picture for better planning and response.


## Architecture

QueryMLER consists of three main components, each running as a separate service:

- **Java Query Engine (`api`)**  
  Handles SQL-like queries and orchestrates the data integration workflow, including blocking, candidate generation, and result merging.

- **Python BERT Service (`bert`)**  
  Provides a REST API for training and inference using attention-based language models (e.g., DistilBERT, TinyBERT) to match and deduplicate entities.

- **Python Arrow Flight Server (`llm`)**  
  Optimizes high-throughput data exchange and batch processing for large-scale entity resolution tasks.

The typical workflow is:
1. The user submits a query to the Java engine.
2. The engine identifies potential duplicates and sends candidate pairs to the BERT service for ML-based matching.
3. Cleaned and integrated results are returned to the user, providing a unified dataset.

<img width="1168" height="672" alt="fea46b43-1" src="https://github.com/user-attachments/assets/8ab1cbb6-f566-4141-a345-b440b300dcc1" />

---

## Usage

### Start Docker Services

```bash
docker-compose up -d
```

This starts three services:
- **api** (port 8080) - Java query engine
- **bert** (port 5000) - Python Flask API for model training and inference
- **llm** - Python Arrow Flight server for BERT processing

### Upload Dataset

```powershell
$uploadPayload = @{
    filename = "publications.csv"
    data = "id,title,authors,venue,year`n1,Paper Title,Author Name,Conference,2023"
    temporary = $true
    cleanup_hours = 12
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:5000/upload-dataset" -Method POST -ContentType "application/json" -Body $uploadPayload
```

Or upload ground truth:

```powershell
$groundTruthPayload = @{
    filename = "ground_truth_publications.csv"
    data = "id1;id2`n1;2`n3;4"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:5000/upload-dataset" -Method POST -ContentType "application/json" -Body $groundTruthPayload
```

### Train Model

```powershell
$trainPayload = @{
    dataset_name = "publications"
    query = "SELECT DEDUP * FROM publications WHERE MOD(id, 1000) = 0"
    ground_truth = "/data/ground_truth_publications.csv"
    ground_truth_delimiter = ";"
    csv_delimiter = ">"
    model = "prajjwal1/bert-tiny"
    epochs = 1
    batch_size = 128
    learning_rate = 0.00005
    max_seq_length = 128
    evaluation_metric = "f1_score"
    class_weights = @(1.0, 5.0)
    model_name = "/app/models/my_distilbert_model"
    tokenizer_name = "/app/models/my_distilbert_tokenizer"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:5000/train" -Method POST -ContentType "application/json" -Body $trainPayload -TimeoutSec 600
```

### Run Inference (BERT)

```powershell
$inferencePayload = @{
    dataset_name = "publications"
    query = "SELECT DEDUP * FROM publications WHERE MOD(id, 1000) = 0"
    csv_delimiter = ">"
    model_name = "/app/models/my_distilbert_model"
    tokenizer_name = "/app/models/my_distilbert_tokenizer"
    batch_size = 128
    max_seq_length = 128
    confidence_threshold = 0.5
    output_format = "pairs"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:5000/inference" -Method POST -ContentType "application/json" -Body $inferencePayload -TimeoutSec 300
```

### Run Inference (Jaccard - No Training Required)

```powershell
$jaccardPayload = @{
    dataset_name = "publications"
    query = "SELECT DEDUP * FROM publications WHERE MOD(id, 1000) = 0"
    csv_delimiter = ">"
    jaccard_threshold = 0.5
    output_format = "pairs"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:5000/inference_jaccard" -Method POST -ContentType "application/json" -Body $jaccardPayload -TimeoutSec 300
```

### API Documentation

Full API documentation is available in `QueryMLER_-_API_Specifications.yaml` (OpenAPI 3.0 format).
