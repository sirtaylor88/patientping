# A small docker image to host on AWS ECR (Elastic Container Registry).

## Build image.

```bash
    docker build --tag patientping-ecs .
```

## Run image.

```bash
    docker run --rm --name patientping-container -p 8000:8000 patientping-ecs
```
