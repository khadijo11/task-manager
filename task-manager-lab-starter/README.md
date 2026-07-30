# Task Manager API

A simple task management REST API.

## Endpoints

| Method | Endpoint         | Description                          |
|--------|------------------|---------------------------------------|
| GET    | `/api/tasks`     | Soo helida dhammaan tasks-ka          |
| GET    | `/api/tasks/:id` | Soo helida hal task oo `id` ku qoran  |
| POST   | `/api/tasks`     | Abuurista task cusub                  |
| PUT    | `/api/tasks/:id` | Update-ka task jira                   |
| DELETE | `/api/tasks/:id` | Tirtirida task                        |

## Running Locally

```bash
npm install
npm start
```

## Infrastructure

- `k8s/` — Kubernetes manifests for deployment
- `terraform/` — Infrastructure as code (cloud resources)