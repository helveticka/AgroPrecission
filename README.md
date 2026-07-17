# Laboratori de Projectes de Software - 21782

## Content
This repository contains **AgroPrecision**, a precision-agriculture platform developed for the Laboratori de Projectes subject. It is split into two directories, a backend and a frontend.

### back: API and IoT simulator
The backend is a FastAPI application backed by PostgreSQL (SQLAlchemy, JWT authentication with python-jose and passlib), containerised with Docker Compose. It models the domain of a precision-farming operation — farms, plots, cells, sensors and measurements, together with crop types, crop cycles and manual records — and exposes it as a versioned REST API. It also ships an IoT simulator that creates sensors and streams automatic measurements to the API.

```bash
cd back
cp .env.example .env          # fill in the values
docker compose up -d          # starts PostgreSQL + the FastAPI API
```

Swagger UI at `http://localhost:8000/docs`, health check at `http://localhost:8000/health/live`. Optionally, run the IoT simulator (API must be running):

```bash
python scripts/setup_test_data.py
python scripts/iot_simulator/main.py
```

### front: web client
The frontend is a progressive web app (PWA) built with React, TypeScript and Vite, styled with Tailwind CSS and component libraries (shadcn/ui, Material UI). It consumes the backend API to browse farms, plots and sensor readings, with charts and client-side routing. The initial UI was scaffolded with Figma Make; see `front/ATTRIBUTIONS.md` for third-party components and assets.

```bash
cd front
npm install
npm run dev
```

## Author
Developed by [Harpo Joan](https://github.com/helveticka) [Bernat Parera](bernaatparera), [Otto Vásquez](ovasquezz), [Josep Oliver](ElPepe00) & [Marc Ferrer](Kow13)

## License
This repository is licensed under a Creative Commons Attribution-NonCommercial 4.0 International License.
Copyright (c) 2026 Harpo Joan, Bernat Parera, Otto Vásquez, Josep Oliver & Marc Ferrer