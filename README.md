# Graduation Project: AI-assisted endoscopy image analysis platform

A graduation project with three parts: an ASP.NET Core API, a React web app, and a Python service that classifies endoscopy images. Patients upload images, an AI model suggests a classification, and a doctor reviews the result.

## Parts

### Backend: `Graduation_Project/` (ASP.NET Core 8 Web API)
- Auth: login, patient and doctor registration, photo upload, email check (JWT, Identity, role seeding)
- Patients, doctors (including an "available" list), medical records, reports, lookups (specializations, blood types, diet types, family history, chronic diseases)
- AI analysis flow: upload an image, assign it to a doctor, doctor review, list unreviewed analyses, and a direct-analyze endpoint
- Chat between patient and doctor: chats, messages, unread counts
- Layered architecture (Core, Infrastructure, Shared), services, DTOs, Unit of Work

### Frontend: `Frontend/` (React 19 + Vite)
Role picker, login and register, patient dashboard and doctor dashboard, chat, report and review modals, image preview, toasts. Talks to the API at `http://localhost:5170/api`.

### AI service: `AI/` (Python, PyTorch, FastAPI)
- A hybrid model combining **DenseNet201** and **Swin Transformer (tiny)** (via `timm`) with a small fully connected head
- Classifies 8 endoscopy image classes: dyed-lifted-polyps, dyed-resection-margins, esophagitis, normal-cecum, normal-pylorus, normal-z-line, polyps, ulcerative-colitis
- `graduation.py` training script, `predict.py` single-image prediction, `api.py` FastAPI server that loads `best_densenet_swin_model.pth`. The trained weights are not in this repo; add them next to `api.py`, otherwise predictions are disabled.

## Stack

C#, .NET 8, EF Core, SQL Server, Identity/JWT, Swagger, React, Vite, Python, PyTorch, timm, FastAPI.

## Run (development)

1. Backend: set your connection string and JWT secret (user secrets or environment variables), then `dotnet run --project Graduation_Project/GraduationProject`.
2. AI service: `pip install torch torchvision timm pillow fastapi uvicorn`, place the model weights in `AI/`, run `python api.py`.
3. Frontend: `cd Frontend && npm install && npm run dev`.

## Disclaimer

Academic project. Not a medical device and not for clinical use.
