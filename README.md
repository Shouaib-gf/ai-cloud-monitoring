# AI Cloud Monitoring & MLOps on AWS

An end-to-end cloud monitoring and machine learning project built on **AWS EC2**, combining infrastructure monitoring, predictive analytics, model tracking, and CI/CD automation.

The project monitors EC2 resource utilization and uses a Machine Learning model to forecast CPU usage over the next five minutes.

## Project Overview

Traditional infrastructure monitoring focuses on identifying problems after they happen. This project introduces a predictive monitoring approach by combining Prometheus metrics with a Machine Learning model.

The system collects infrastructure metrics, visualizes resource utilization, predicts future CPU usage, and exposes prediction results through a REST API.

## Architecture

```text
                    AWS EC2 Instance
                    Ubuntu 24.04
                          |
          +---------------+----------------+
          |               |                |
     Node Exporter    Prometheus         Docker
          |               |                |
          +---------------+----------------+
                          |
                    Metrics Collection
                          |
              +-----------+-----------+
              |                       |
           Grafana                 MLflow
          Dashboard             Model Registry
              |                       |
              |                 Random Forest
              |                  Regression
              |                       |
              +-----------+-----------+
                          |
                      FastAPI
                    Prediction API
                          |
                    Jenkins CI/CD
```

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu 24.04 | Operating system |
| Docker | Containerization |
| Prometheus | Metrics collection and monitoring |
| Node Exporter | Linux system metrics |
| Grafana | Monitoring dashboards |
| Python | Machine Learning and automation |
| Scikit-learn | Predictive model |
| MLflow | Experiment tracking and model registry |
| FastAPI | Prediction REST API |
| Jenkins | CI/CD pipeline |
| Git & GitHub | Version control |

## Key Features

### 1. Infrastructure Monitoring

- Collects CPU, memory, and disk utilization metrics.
- Uses Prometheus for time-series monitoring.
- Uses Node Exporter to expose Linux system metrics.
- Visualizes infrastructure performance through Grafana.

### 2. Machine Learning Prediction

- Uses a Random Forest Regressor to forecast CPU utilization.
- Predicts CPU usage over a five-minute horizon.
- Evaluates model performance using:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R² Score
- Compares the model against a persistence baseline.

### 3. MLflow Model Management

- Tracks Machine Learning experiments.
- Logs model parameters and evaluation metrics.
- Registers the trained model as `cpu-forecaster`.
- Uses the `production` alias to identify the deployed model version.

### 4. REST API

The FastAPI application exposes prediction and health-check endpoints.

**Health check**

```http
GET /health
```

Returns API health, model availability, model version, and Prometheus connectivity.

**Live prediction**

```http
GET /predict-live
```

Returns current CPU metrics and the predicted CPU utilization.

### 5. CI/CD with Jenkins

The Jenkins pipeline automates several project validation and deployment steps, including:

- Source code checkout
- Python environment preparation
- Automated tests
- Monitoring checks
- MLflow model registry validation
- Docker image build
- API deployment
- API smoke tests

## Project Structure

```text
ai-cloud-monitoring/
│
├── api/
│   ├── main.py
│   └── requirements.txt
│
├── deploy/
│   ├── mlflow.service
│   └── prometheus.yml
│
├── mlops/
│   ├── load/
│   │   └── generate_load.sh
│   ├── reference/
│   ├── run_pipeline.py
│   └── src/
│       ├── analyze_data.py
│       ├── create_features.py
│       ├── evaluate_model.py
│       ├── export_metrics.py
│       ├── export_reference.py
│       ├── features.py
│       ├── fetch_production_model.py
│       ├── prepare_data.py
│       ├── train.py
│       └── train_reference.py
│
├── Dockerfile
├── Jenkinsfile
├── requirements.txt
├── requirements-mlops.txt
└── README.md
```

## Machine Learning Results

The reference training experiment produced the following results:

| Metric | Random Forest |
|---|---:|
| MAE | 9.46 |
| RMSE | 13.11 |
| R² | 0.699 |

The persistence baseline produced an MAE of 22.29.

These results are from a reference experiment and may vary depending on the dataset and training configuration.

## API Example

Health check:

```bash
curl http://localhost:8000/health
```

Live prediction:

```bash
curl http://localhost:8000/predict-live
```

Example response:

```json
{
  "cpu_usage_percent": 41.79,
  "cpu_change_1m": 3.34,
  "cpu_change_5m": 13.78,
  "predicted_cpu_usage_percent": 54.3,
  "prediction_horizon": "5 minutes",
  "model_version": "1"
}
```

Values are illustrative examples from a successful test, not fixed outputs.

## Deployment Environment

The project was deployed on:

- AWS EC2
- Instance type: `t3.large`
- Operating system: Ubuntu 24.04
- Storage: 30 GB gp3

Monitoring and management interfaces were accessed through SSH tunnels rather than exposed publicly.

## Current Project Status

Implemented and validated:

- AWS EC2 infrastructure
- Prometheus monitoring
- Node Exporter metrics collection
- Grafana dashboards
- MLflow experiment tracking and model registry
- Random Forest CPU prediction
- FastAPI health and prediction endpoints
- Jenkins CI/CD pipeline
- Docker-based API deployment

**Work in progress:** Fully automated model retraining and continuous model lifecycle management.

## Future Improvements

- Automate scheduled model retraining.
- Add prediction accuracy monitoring.
- Implement model drift detection.
- Add alerting for abnormal resource utilization.
- Improve model evaluation with additional datasets.
- Introduce infrastructure provisioning with Terraform.

## Author

**Chouaib**

Cloud Engineering | AWS | DevOps | MLOps | Machine Learning

## License

This project is available for educational and portfolio purposes. Add a license file if you intend to grant specific reuse permissions.
