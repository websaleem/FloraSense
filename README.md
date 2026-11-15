# FloraSense

AI-powered flower species identification built with PyTorch and FastAPI, deployed on AWS Lambda as a container image.

FloraSense uses deep learning models trained on the [102 Category Flower Dataset](https://s3.amazonaws.com/content.udacity-data.com/nd089/flower_data.tar.gz) to identify flower species from photographs. Upload a flower image and get instant top-K predictions with confidence scores.

This project was completed as part of RMIT's AI Programming with Python Nanodegree (conducted by Udacity).

## Project Structure

```
backend/lambda/     FastAPI handler, shared model utilities, Dockerfile
training/           Training, CLI prediction, and evaluation scripts
website/            Static web UI (S3 + CloudFront)
mobile/             Android app (Expo / React Native)
infra/              CloudFormation templates
scripts/            Deployment scripts
tests/              Pytest suite
checkpoints/        Trained model weights (gitignored)
assets/             Images used in the notebook and docs
data/flowers/       Training dataset (gitignored)
```

`backend/lambda/model_utils.py` is the single source of truth for architecture
construction, checkpoint resolution, preprocessing, and inference — it ships
inside the Lambda image, and the training scripts import it from there via
`training/_paths.py` rather than keeping a second copy.

## Table Of Contents

- [Project Structure](#project-structure)
- [Supported Models](#supported-models)
- [Training](#training)
- [CLI Prediction](#cli-prediction)
- [Testing](#testing)
- [AWS Deployment](#aws-deployment)
- [Android App](#android-app)
- [Web Front End](#web-front-end)
- [Continuous Integration](#continuous-integration)
- [API Endpoints](#api-endpoints)
- [Architecture](#architecture)
- [Model Checkpoints](#model-checkpoints)
- [Dependencies](#dependencies)

## Supported Models

| Architecture | Description |
|-------------|-------------|
| `vgg16` | VGG-16 (default) — good accuracy, larger model |
| `densenet121` | DenseNet-121 — compact, efficient |
| `efficientnet_b0` | EfficientNet-B0 — best accuracy/size ratio |

## Training

Train a model on the flower dataset locally before deploying:

```bash
# Install dependencies
pip3 install -r requirements-dev.txt

# Train with default settings (VGG16, 5 epochs)
python training/train.py --gpu

# Train with a specific architecture
python training/train.py --arch densenet121 --epochs 10 --gpu

# Point at a dataset somewhere other than data/flowers
python training/train.py /path/to/dataset --arch efficientnet_b0 --gpu
```

### Training Options
```
usage: train.py [-h] [--arch ARCH] [--learning_rate LEARNING_RATE]
                [--dropout DROPOUT] [--hidden_layers HIDDEN_LAYERS]
                [--epochs EPOCHS] [--gpu]
                [data_dir]

positional arguments:
  data_dir              Directory of the dataset (default: data/flowers)

options:
  -h, --help            show this help message and exit
  --arch ARCH           Choose the model architecture from ["vgg16", "densenet121", "efficientnet_b0"]
  --learning_rate LEARNING_RATE
                        Learning rate (default: 0.001)
  --dropout DROPOUT     Dropout probability in the classifier head (default: 0.2)
  --hidden_layers HIDDEN_LAYERS
                        Number of hidden layers (default: 4096)
  --epochs EPOCHS       epochs to run
  --gpu                 Use gpu if available
```

## CLI Prediction

Run predictions from the command line:

```bash
python training/predict.py path/to/flower.jpg --arch vgg16 --top_k 5 --gpu
```

### Prediction Options
```
usage: predict.py [-h] [--arch ARCH] [--top_k TOP_K]
                  [--category_names CATEGORY_NAMES] [--gpu]
                  image_path

positional arguments:
  image_path            Path to test image flower.

options:
  -h, --help            show this help message and exit
  --arch ARCH           Choose the model architecture from ["vgg16", "densenet121", "efficientnet_b0"]
  --top_k TOP_K         Returns top K predictions
  --category_names CATEGORY_NAMES
                        Path of JSON file having class name mapping.
  --gpu                 Use gpu if available
```

## Testing

The suite covers checkpoint resolution, image preprocessing, inference, and
every API route. It uses a small stand-in model rather than a trained
checkpoint, so it runs in seconds and needs no model artefacts:

```bash
pip3 install -r requirements-dev.txt
pytest tests/ -v
```

To measure real accuracy on the held-out test set (requires the dataset and at
least one trained checkpoint):

```bash
python training/test.py --gpu                  # every trained architecture
python training/test-multi-model.py flower.jpg # all models, one image, side by side
```

Both skip architectures that have no checkpoint rather than failing.

## AWS Deployment

FloraSense is deployed to AWS Lambda as a container image using CloudFormation.

### Prerequisites

- **AWS CLI** configured with appropriate permissions
- **Docker** installed and running
- A **trained model checkpoint** in `checkpoints/`. `scripts/deploy-backend.sh` picks the first
  of `checkpoint_{arch}_best.pth`, `checkpoint_{arch}_latest.pth`, or
  `checkpoint_{arch}.pth`, and bakes exactly that file into the image.

### Deploy

A single command deploys the entire stack:

```bash
./scripts/deploy-backend.sh
```

This will:
1. Deploy/update the CloudFormation stack — on a first deploy only the ECR repository, since the function cannot exist before its image does
2. Authenticate Docker with ECR
3. Build the Docker image (with your model checkpoint baked in) and push it to ECR
4. Deploy the stack again with the function enabled (IAM, Lambda, Function URL) on the new image
5. Print the live Function URL

Set `DEV_DISTRIBUTION_ID` / `PROD_DISTRIBUTION_ID` in the environment to grant those
CloudFront distributions permission to invoke the Function URL; left unset, the
stack keeps whatever it already holds.

### Customisation

Edit the CloudFormation parameters in `scripts/deploy-backend.sh` or override them directly:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `AppName` | `florasense` | Resource naming prefix |
| `ImageTag` | `latest` | Docker image tag |
| `MemorySize` | `3008` | Lambda memory in MB (512, 1024, 2048, 3008). It also sets the CPU share: at 2048 the cold start did not fit in Lambda's init budget |
| `Timeout` | `60` | Lambda timeout in seconds |
| `MaxConcurrency` | `5` | Reserved concurrency for the function — the ceiling on parallel invocations, and so on spend |
| `Arch` | `efficientnet_b0` | Model architecture to load |
| `DeployFunction` | `true` | Set to `false` to create only the ECR repository. `scripts/deploy-backend.sh` manages this automatically |
| `DevDistributionId` | *(empty)* | CloudFront distribution allowed to invoke the Function URL (dev) |
| `ProdDistributionId` | *(empty)* | CloudFront distribution allowed to invoke the Function URL (prod) |

Deploy a different architecture by setting `ARCH` in the environment:

```bash
ARCH=vgg16 ./scripts/deploy-backend.sh
```

> **Note:** VGG16 is memory-intensive. `MemorySize` already defaults to its maximum of `3008`; do not lower it when deploying VGG16.

### Tear Down

Remove all AWS resources:

```bash
aws cloudformation delete-stack --stack-name florasense-stack --region ap-southeast-2
```

Then delete the ECR images manually if needed:

```bash
aws ecr delete-repository --repository-name florasense --region ap-southeast-2 --force
```

## Android App

An Expo / React Native client lives in `mobile/`. It photographs a flower and
shows the same top-five species the website returns, keeping a local history on
the device. Photos are resized on the phone and deleted server-side after
classification, exactly as on the web.

```bash
cd mobile
npm install --legacy-peer-deps
cp .env.example .env          # set EXPO_PUBLIC_API_BASE_URL
npx expo run:android
```

Release builds run through CodeBuild (`mobile/buildspec.yml`) with the pipeline
in `infra/mobile-ci-cd.yaml`, which triggers only on changes under `mobile/`.
See [mobile/README.md](mobile/README.md) for the signing and SSM setup.

## Web Front End

The page is served from S3 behind CloudFront, not by the Lambda. CloudFront
routes `/predict*` and `/health` to the Function URL as a second origin, so the
page and the API share one domain: the page's `fetch('/predict')` is same-origin
and no CORS configuration exists to drift. The page is also edge-cached, so a
cold Lambda no longer delays *seeing* the app — only the first prediction pays
the cold start.

Publish the page and wire up the distribution:

```bash
./scripts/deploy-web.sh --bucket dev.florasense.websaleem.com \
                        --distribution-id EXXXXXXXXXXXXX
```

The script reads the Function URL from the CloudFormation stack (or takes
`--function-url`), adds the Lambda origin, sets `DefaultRootObject`, allows POST
on the API behaviours, and invalidates the cache. Pass `--content-only` to
upload the page without touching the distribution.

Distribution ids are never hardcoded — they are scrub targets in
`expressions.txt` and are passed in as arguments or GitHub secrets.

## Continuous Integration

| Workflow | Trigger | Does |
|----------|---------|------|
| `.github/workflows/ci.yml` | push to `main`/`dev`, PRs | Runs the test suite; builds the Docker image for all three architectures; asserts the arch/checkpoint guard rejects a mismatch |
| `.github/workflows/deploy-frontend.yml` | push to `main`/`dev` touching `website/**` | Syncs the page to the matching S3 bucket and invalidates only the changed paths |

`main` deploys to production, `dev` to the dev channel. Backend image deploys
remain a deliberate manual step (`./scripts/deploy-backend.sh`).

## API Endpoints

The API is reached through the CloudFront domain. The Lambda Function URL itself
is `AWS_IAM`-authenticated and only the configured CloudFront distributions may
invoke it, so the raw `*.lambda-url.*` endpoint will reject an unsigned request —
that is what stops anyone from bypassing the CDN or running up the bill against
the origin directly.

| Method | Path       | Description                              |
|--------|------------|------------------------------------------|
| GET    | `/`        | Web UI for uploading & identifying flowers |
| POST   | `/predict` | Upload an image, returns top-K JSON      |
| GET    | `/health`  | Model status & device info               |

### Example Request

```bash
./scripts/predict.sh flower.jpg 5
```

`top_k` accepts 1–102 (the number of flower categories); anything outside that
range returns a 422.

#### Why not a plain `curl -F`

`curl -F "file=@flower.jpg"` returns **403** with a message about an AWS secret
access key. That message is misleading — no caller of this API has or needs AWS
credentials.

`/predict` reaches the Lambda Function URL through a CloudFront Origin Access
Control, which SigV4-signs each origin request. CloudFront never reads the
body, so it signs whatever payload hash the viewer supplied, and a Function URL
with IAM auth rejects a request whose hash does not match the bytes it
received. The caller must therefore send the body's SHA-256, lowercase hex, in
`x-amz-content-sha256`. The `UNSIGNED-PAYLOAD` sentinel that S3 accepts is
rejected here, so there is nothing to substitute.

That also means the multipart body has to be assembled by hand: `curl -F` and
the browser's `FormData` both choose their own boundary and will not reveal the
exact bytes they produced, leaving nothing to hash. `scripts/predict.sh` does
this, as do the web front end and the Android app.

A POST that arrives without the header is answered by a CloudFront Function
(`infra/cloudfront/predict-guard.js`) with a 400 explaining the requirement,
rather than the origin's 403 about credentials.

### Example Response

```json
{
  "predictions": [
    { "class_id": "21", "flower_name": "fire lily", "probability": 0.9823 },
    { "class_id": "69", "flower_name": "windflower", "probability": 0.0102 },
    { "class_id": "47", "flower_name": "marigold", "probability": 0.0041 }
  ]
}
```

## Architecture

```mermaid
graph TD
    Browser["Browser"]

    subgraph AWS["AWS Cloud"]
        CF["CloudFront<br/>florasense.websaleem.com"]
        S3["S3 Bucket<br/>index.html"]
        URL["Function URL<br/>AuthType: AWS_IAM"]
        Lambda["Lambda Function<br/>FloraSense API (Container)"]
        ECR["ECR Repository<br/>florasense"]
        IAM["IAM Role<br/>Lambda Execution"]
    end

    Browser -->|HTTPS| CF
    CF -->|"/ (cached)"| S3
    CF -->|"/predict, /health<br/>SigV4-signed"| URL
    URL --> Lambda
    ECR -->|image| Lambda
    IAM -->|permissions| Lambda

    DeployWeb["./scripts/deploy-web.sh<br/>+ deploy-frontend.yml"] -->|"upload page,<br/>configure origins"| CF
    DeployWeb --> S3
    Deploy["./scripts/deploy-backend.sh"] -->|"CloudFormation deploy"| ECR
    Deploy -->|"docker build & push"| ECR
```

Requests never reach the Lambda unsigned: CloudFront signs them with Origin
Access Control, and the Function URL accepts nothing else.

## Model Checkpoints

Training saves two checkpoint files into `checkpoints/`:
- `checkpoint_{arch}_best.pth` — saved whenever validation loss improves
- `checkpoint_{arch}_latest.pth` — saved at the end of training

The API loads the best checkpoint first, falling back to latest or the legacy `checkpoint_{arch}.pth` format.

## Dependencies

Install with pip:

```bash
pip3 install -r backend/lambda/requirements.txt   # runtime only
pip3 install -r requirements-dev.txt              # runtime + test tooling
```

| Package | Purpose |
|---------|---------|
| `torch` | PyTorch deep learning framework |
| `torchvision` | Pre-trained models & image transforms |
| `Pillow` | Image processing |
| `fastapi` | Web API framework |
| `mangum` | AWS Lambda adapter for ASGI apps |
| `uvicorn` | ASGI server (for local development) |
| `python-multipart` | File upload support |
| `tqdm` | Training progress bars |
