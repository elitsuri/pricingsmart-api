# PricingSmart API

> Dynamic pricing engine API for e-commerce and SaaS platforms

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
FastAPI, SQLAlchemy, PostgreSQL, Docker

## 🏗️ Architecture
Backend service with FastAPI, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/pricingsmart-api
cd pricingsmart-api

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
