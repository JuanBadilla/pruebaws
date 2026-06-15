# 🛒 Tienda Online - Evaluación 2

**Carrera:** Ingeniería en Ejecución Informática - UCM  
**Académico:** Pablo Vilches Valenzuela  
**Arquitectura:** Microservicios con Docker + CI/CD + AWS

---

## 📐 Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────┐
│                    AWS Cloud (VPC)                   │
│  ┌──────────────────────────────────────────────┐   │
│  │            Amazon ECS Cluster                │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  │   │
│  │  │ Frontend │  │ Backend  │  │app-pagos │  │   │
│  │  │ Angular  │◄─│ FastAPI  │◄─│Node/MP   │  │   │
│  │  │ (Nginx)  │  │          │  │          │  │   │
│  │  └──────────┘  └──────────┘  └──────────┘  │   │
│  │       ▲              ▲                       │   │
│  │  ALB (Load Balancer) │                       │   │
│  │                 ┌────┴────┐                  │   │
│  │                 │   RDS   │                  │   │
│  │                 │Postgres │                  │   │
│  │                 └─────────┘                  │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘

CI/CD: GitHub → GitHub Actions → ECR → ECS Fargate
```

## 🐳 Contenedores

| Contenedor | Tecnología | Puerto | Descripción |
|---|---|---|---|
| `frontend` | Angular 17 + Nginx | 4200/80 | Catálogo, carrito, checkout |
| `backend` | FastAPI (Python) | 8000 | API REST: usuarios, productos, carrito, pagos |
| `app-pagos` | Node.js + Mercado Pago SDK | 3000 | Microservicio de pagos |

## 🚀 Levantar localmente

### Prerequisitos
- Docker Desktop instalado
- Git

### Pasos

```bash
# 1. Clonar el repositorio
git clone <url-del-repo>
cd tienda-online

# 2. Copiar y completar variables de entorno
cp .env.example .env
# Editar .env con tu MP_ACCESS_TOKEN de Mercado Pago

# 3. Levantar todos los servicios
docker-compose up --build

# 4. Acceder:
# Frontend: http://localhost:4200
# Backend API: http://localhost:8000/docs
# Pagos: http://localhost:3000
```

## ☁️ Despliegue en AWS (pasos manuales iniciales)

### 1. Crear repositorios en ECR
```bash
aws ecr create-repository --repository-name tienda-frontend --region us-east-1
aws ecr create-repository --repository-name tienda-backend --region us-east-1
aws ecr create-repository --repository-name app-pagos --region us-east-1
```

### 2. Crear cluster ECS Fargate
```bash
aws ecs create-cluster --cluster-name tienda-cluster --region us-east-1
```

### 3. Crear Task Definitions (una por servicio)
- Ir a ECS > Task Definitions > Create
- Tipo: Fargate
- CPU: 256, Memoria: 512
- Configurar variables de entorno (DATABASE_URL, SECRET_KEY, MP_ACCESS_TOKEN)

### 4. Crear Services en el cluster
- Uno por cada Task Definition
- Asociar al Application Load Balancer

### 5. Configurar RDS PostgreSQL
```bash
# Crear instancia RDS PostgreSQL db.t3.micro (free tier)
# Guardar el endpoint como DATABASE_URL en Secrets Manager
```

### 6. Agregar Secrets en GitHub
En tu repo → Settings → Secrets → Actions:
```
AWS_ACCESS_KEY_ID       → Credenciales IAM
AWS_SECRET_ACCESS_KEY   → Clave secreta IAM  
AWS_ACCOUNT_ID          → ID cuenta AWS
API_URL                 → URL del ALB del backend
```

## 🔄 Pipeline CI/CD

El pipeline en `.github/workflows/ci-cd.yml` se activa automáticamente con cada `push` a `main`:

1. **Build** → Construye las 3 imágenes Docker
2. **Push** → Sube las imágenes a AWS ECR
3. **Deploy** → Actualiza los servicios en ECS Fargate automáticamente

### Demo de CI/CD para la presentación:
```bash
# Hacer un cambio visible (ej: cambiar el título del catálogo)
# Editar frontend/src/app/components/productos/productos.component.ts
# Cambiar "Catálogo de Productos" por "🆕 Catálogo Actualizado"

git add .
git commit -m "demo: actualizar título catálogo"
git push origin main
# → El pipeline se ejecuta automáticamente en GitHub Actions
```

## 📋 Funcionalidades

- ✅ Registro e inicio de sesión (JWT)
- ✅ Catálogo de productos con imágenes
- ✅ Carrito de compras (agregar/eliminar)
- ✅ Proceso de pago con Mercado Pago
- ✅ Integración con microservicio de pagos
- ✅ Persistencia en PostgreSQL (RDS en producción)
- ✅ CI/CD con GitHub Actions
- ✅ Despliegue en AWS ECS Fargate

## 🔑 Obtener credenciales Mercado Pago

1. Ir a https://www.mercadopago.cl/developers/panel
2. Crear aplicación
3. Copiar el **Access Token de prueba** (TEST-xxx)
4. Pegarlo en `.env` como `MP_ACCESS_TOKEN`
# pruebaws
