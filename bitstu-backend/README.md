# BITstu AI Backend Overview

Here starts the high-level overview of the backend architecture for BITstu AI

## Project Structure

```
bitstu-backend/
├── app/
│   ├── __init__.py
│   ├── main.py                  # Server entry point, CORS configuration, router aggregation
│   │
│   ├── core/                    # System-wide infrastructure layers
│   │   ├── config.py            # Environment variable validation via Pydantic Settings
│   │   ├── database.py          # SQLAlchemy engine initialization & session generation
│   │   ├── security.py          # Cryptographic hashing & JWT generation tokens
│   │   └── middleware.py        # Global error interceptors & request logging
│   │
│   └── domains/                 # Domain-driven isolated backend modules
│       ├── auth/                # Session handling, token distribution
│       │   ├── router.py        # POST /api/auth/login, POST /api/auth/logout
│       │   ├── services.py      # Credential evaluation, JWT generation
│       │   ├── models.py        # Database entity (User, Role maps)
│       │   └── schemas.py       # Pydantic input/output payload validations
│       │
│       ├── flags/               # Feature flag controls
│       │   ├── router.py        # GET /api/flags, PUT /api/flags/{id}/toggle
│       │   ├── services.py      # Rule tracking logic (Testing, Prod, Lead gates)
│       │   ├── models.py        # Database entity (FeatureFlag records)
│       │   └── schemas.py       # Pydantic input/output validations
│       │
│       ├── knowledge_base/      # [Sprint 1] Vector Ingestion Pipelines
│       │   ├── router.py        # POST /api/kb/ingest, GET /api/kb/query
│       │   ├── services.py      # Text processing, chunking algorithms, embedding API hooks
│       │   ├── models.py        # Database entity for document metadata / pgvector links
│       │   └── schemas.py       # Pydantic schema maps
│       │
│       ├── playbooks/           # [Sprint 1/2] Playbook structures & JSON validation
│       │   ├── router.py        # GET /api/playbooks, POST /api/playbooks/create
│       │   ├── services.py      # Graph structures evaluation (DAG circular loop validations)
│       │   ├── models.py        # Database entity for templates
│       │   └── schemas.py       # Pydantic schema enforcing structured JSON DAG shapes
│       │
│       └── artifacts/           # Resource log tracking
│           ├── router.py        # GET /api/artifacts/logs, GET /api/artifacts/download/{id}
│           ├── services.py      # Object storage interaction layers (S3/GCS/Disk)
│           └── models.py        # Database entity linking file generation logs to runs
│
├── requirements.txt             # Project dependencies (fastapi, uvicorn, sqlalchemy, pydantic-settings)
└── README.md
```

## Project Architecture Explained

On the backend, Domain-Driven Architecture flips the traditional MVC pattern (Model-View-Controller) on its head. Instead of putting all database models in one giant file and all API endpoints in another, everything that belongs to a specific business capability lives inside its own isolated folder.

In FastAPI, this is incredibly powerful. Your endpoints, validation schemas, business logic, and database persistence layer all sit together.

### 🧭 The Layered Anatomy of a Backend Domain

Let's look inside a single domain folder (like app/domains/auth/ or app/domains/knowledge_base/) to see exactly how data flows from a client's request down to the database:

```py
app/domains/knowledge_base/
├── router.py        # 1. THE RECEPTIONIST (FastAPI Endpoints)
├── schemas.py       # 2. THE GATEKEEPER  (Pydantic Data Validation)
├── services.py      # 3. THE ENGINE      (Core Business Logic)
└── models.py        # 4. THE WAREHOUSE   (SQLAlchemy / DB Entities)
```

Here is how these four files handle a request like uploading a document to your knowledge base:

#### 1. router.py (The Presentation Layer)

The router's only job is HTTP plumbing. It handles routing, status codes, and security checks. It should never touch raw database queries or handle heavy processing. It hands data immediately over to the service layer.

```py
# app/domains/knowledge_base/router.py
from fastapi import APIRouter, Depends, status
from sqlalchemy.orm import Session
from app.core.database import get_db
from . import schemas, services

router = APIRouter(prefix="/kb", tags=["Knowledge Base"])

@router.post("/", response_model=schemas.DocumentResponse, status_code=status.HTTP_201_CREATED)
def ingest_document(payload: schemas.DocumentCreate, db: Session = Depends(get_db)):
    # Hand off execution immediately to the service layer
    return services.process_and_store_document(db=db, document_data=payload)
```

#### 2. schemas.py (The Validation Layer)

This file houses your Pydantic models. They define the strict data contracts for incoming requests and outgoing responses. If a frontend client tries to send bad data, Pydantic intercepts it and returns a clean 422 Unprocessable Entity error before it ever runs any Python logic.

```py
# app/domains/knowledge_base/schemas.py
from pydantic import BaseModel, HttpUrl
from datetime import datetime

class DocumentCreate(BaseModel):
    title: str
    source_url: HttpUrl
    raw_text: str

class DocumentResponse(BaseModel):
    id: int
    title: str
    chunk_count: int
    created_at: datetime

    class Config:
        from_attributes = True  # Allows Pydantic to read SQLAlchemy models directly
```

#### 3. services.py (The Business Logic Layer)

This is where the real work happens. This file is pure Python business logic. If you need to chunk text, calculate embeddings, interface with a vector index, or evaluate a business rule, it lives here. It orchestrates reading from or writing to the database using the ORM models.

```py
# app/domains/knowledge_base/services.py
from sqlalchemy.orm import Session
from . import models, schemas

def process_and_store_document(db: Session, document_data: schemas.DocumentCreate) -> models.Document:
    # 1. Perform complex domain logic (e.g., text chunking simulation)
    chunks = [document_data.raw_text[i:i+500] for i in range(0, len(document_data.raw_text), 500)]

    # 2. Map the validated input data to a database model instance
    db_document = models.Document(
        title=document_data.title,
        source_url=str(document_data.source_url),
        chunk_count=len(chunks)
    )

    # 3. Commit to database persistence
    db.add(db_document)
    db.commit()
    db.refresh(db_document)

    return db_document

```

#### 4. models.py (The Data Access Layer)

This contains your SQLAlchemy models. They explicitly define how data maps directly to your relational database tables (PostgreSQL, SQLite, etc.). They don't care about HTTP requests or business rules; they only represent state.

```py
# app/domains/knowledge_base/models.py
from sqlalchemy import Column, Integer, String, DateTime
from sqlalchemy.sql import func
from app.core.database import Base

class Document(Base):
    __tablename__ = "kb_documents"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String, nullable=False)
    source_url = Column(String, nullable=True)
    chunk_count = Column(Integer, default=0)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
```

### 🔌 Tying It All Together in main.py

To make these independent domain modules accessible to the web server, you use FastAPI’s APIRouter nesting capabilities inside your root initialization file.

```py
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.domains.auth.router import router as auth_router
from app.domains.knowledge_base.router import router as kb_router
from app.domains.flags.router import router as flags_router

app = FastAPI(title="BITStu.ai Core API V2")

# Attach structural infrastructure middlewares
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"], # Your React/Next frontend address
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Aggregate domain modules onto the unified API surface
app.include_router(auth_router, prefix="/api")
app.include_router(kb_router, prefix="/api")
app.include_router(flags_router, prefix="/api")
```

## 🎯 Why This Architecture is Key for High-Performance Teams

- **Isolated Blast Radius**: If a database schema changes inside knowledge_base, the files inside auth or flags remain completely untouched, zero risk of accidental breaking regressions.

- **Microservices Escape Hatch**: If one domain experiences severe resource bottlenecks (like vector processing or massive token streaming loads), you can copy that single domain folder out, paste it into a separate repo, change the database connection, and deploy it as an isolated microservice without refactoring your primary application framework.
