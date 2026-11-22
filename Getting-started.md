# Getting Started
## last updated 22.11.2026

This wiki guide explains how to set up the repo, run the tets, train the vial classifier, start the API, and run the automated smoke pipeline.
(only availabe smoke pipeline for now 22.11.2026)

## Prerequisites

- Python 3.13
- Git
- DVC if you need to pull the original dataset
- Docker and Go 1.x if you want to run Dagger locally

Check the Python version:

```bash
python3 --version
```

## 1. Create a virtual environment

From the repository root:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

The editable install provides the `vial-pipeline` command and development dependencies.

## 2. Run the tests

```bash
vial-pipeline test
```

The same test suite can also be run directly:

```bash
python -m pytest -q
```

## 3. Prepare data

The repository already contains metadata and test data. The metadata for training images is at `data/images/metadata.csv`.

To download the configured training and test images from the object store:

```bash
vial-pipeline acquire
```

This writes downloaded files under `data/images/raw/` and `data/test/`.

If the data is tracked by DVC, use the project’s DVC remote setup and pull it with:

```bash
dvc pull
```

## 4. Train a model

### Quick smoke training

Smoke training creates a small synthetic dataset and trains for one epoch. It is useful for local validation and does not require network downloads:

```bash
vial-pipeline train --mode smoke
```

### Full training

Download the real data first, then run:

```bash
vial-pipeline acquire
vial-pipeline train --mode full
```

Training writes model and reporting artifacts to `artifacts/`, including:

- `vial_cnn_model.pth`
- `model_results.json`
- `drift_baseline_stats.json`
- `class_names.json`
- `image_statistics.json`

Before training, you can confirm the environment configuration and generated paths with the settings in `src/vial_classifier/config.py`.

## 5. Validate the artifact

```bash
vial-pipeline validate
```

The validation command checks the model artifacts in the configured artifact directory.

## 6. Start the model API locally

Install the serving dependencies:

```bash
python -m pip install -e ".[serve]"
```

Smoke or full training must be completed first because the API loads artifacts from `artifacts/`. Start the server:

```bash
uvicorn vial_classifier.api:app --host 0.0.0.0 --port 5001
```

Check the service:

```bash
curl http://localhost:5001/health
```

Send an image to the prediction endpoint:

```bash
curl -X POST --data-binary @path/to/image.jpg http://localhost:5001/invocations
```

Available API routes:

- `GET /health`
- `POST /invocations`
- `GET /drift`

## 7. Run the Dagger smoke pipeline

The Dagger workflow is the closest match to the pull-request smoke check. Docker must be running first.

```bash
cd dagger
go run .
```

The pipeline:

1. Creates a Python 3.13 container.
2. Installs development and serving dependencies.
3. Runs the test suite.
4. Runs smoke training.
5. Validates the generated artifacts.
6. Starts the API and checks `/health`.
7. Exports the smoke artifacts to `../artifacts/`.

The GitHub workflow at `.github/workflows/dagger-smoke.yml` runs the same pipeline for pull requests and pushes to `main`.

## 8. Build the serving Docker image

The Dockerfile packages the model from `models/model/vial_cnn_model.pth` with the app in `app/main.py`:

```bash
docker build -f docker/Dockerfile.model-serve -t vial-model-serve .
docker run --rm -p 5001:5001 vial-model-serve
```

Then open `http://localhost:5001/health` or call:

```bash
curl http://localhost:5001/model-info
```

## Configuration

Training settings are defined in `src/vial_classifier/config.py`. Common overrides are available through environment variables:

```bash
export VIAL_NUM_EPOCHS=5
export VIAL_BATCH_SIZE=32
export VIAL_LEARNING_RATE=0.0003
export VIAL_RANDOM_STATE=42
export VIAL_ARTIFACT_DIR=./artifacts
export VIAL_MLFLOW_STATE_DIR=./mlflow-state
export VIAL_EXPERIMENT_NAME=vial_image_classification
export VIAL_MODEL_NAME=cnn_model
```


## Repository layout

- `src/vial_classifier/` - training, data, artifact, CLI, and API code
- `tests/` - automated tests
- `data/` - metadata and image data
- `artifacts/` - generated model and reporting artifacts
- `mlflow-state/` - local MLflow state
- `notebooks/` - exploration and deployment notebooks
- `dagger/` - containerized smoke pipeline
- `.github/workflows/` - pull-request and push automation
- `docker/` - model-serving Dockerfile
- `infra/` - Azure and DigitalOcean deployment specifications
- `cookiecutter-template/` - reusable project template
