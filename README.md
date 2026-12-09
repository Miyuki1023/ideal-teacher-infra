# Ideal Teacher — Infraestructura

Infraestructura independiente para ejecutar el backend, el frontend y PostgreSQL administrado en Supabase. Los repositorios de aplicación se mantienen separados:

- [Frontend](https://github.com/Miyuki1023/ideal-teacher-frontend)
- [Backend](https://github.com/Miyuki1023/profeidealBackend)
- Infraestructura: `Miyuki1023/ideal-teacher-infra`

```mermaid
flowchart LR
    Browser[ navegador ] -->|HTTP/HTTPS| Web[ Next.js :3000 ]
    Web -->|API REST /api| API[ NestJS :4000 ]
    API -->|Prisma + PostgreSQL| DB[(Supabase PostgreSQL)]
    API -->|JWT/JWKS y Auth Admin| Auth[Supabase Auth]
    API -. recuperación opcional .-> SMTP[Servidor SMTP]
```

## Clonar los tres repositorios

Clona el frontend y backend como carpetas hermanas de este repositorio. Los directorios `Backend/` y `Frontend/` deben existir antes de clonar:

```powershell
git clone https://github.com/Miyuki1023/ideal-teacher-infra.git
cd ideal-teacher-infra
New-Item -ItemType Directory -Force Backend, Frontend
git clone https://github.com/Miyuki1023/profeidealBackend.git Backend\profeidealBackend
git clone https://github.com/Miyuki1023/ideal-teacher-frontend.git Frontend\ideal-teacher-frontend
```

## Configuración local

1. Rota en Supabase las credenciales de base de datos y la clave secreta que se compartieron anteriormente; no las reutilices.
2. Copia `.env.compose.example` a `.env.compose` y completa solo los valores nuevos:
   - `DATABASE_URL`: cadena PostgreSQL de Supabase con `sslmode=require`. Codifica en URL los caracteres especiales de la contraseña.
   - `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` y `SUPABASE_JWKS_URL`: valores del proyecto Supabase.
   - `NEXT_PUBLIC_API_URL`: dirección de la API visible desde el navegador. En local, `http://localhost:4000/api`.
   - `CORS_ORIGIN`: origen del frontend.
   - `SMTP_*`: opcionales, pero necesarios para recuperar contraseñas por correo.
3. Las variables `.env.compose` son locales e ignoradas por Git. No copies credenciales en archivos versionados.

Antes del primer arranque, instala dependencias y aplica la migración desde el repositorio backend, usando la misma `DATABASE_URL` rotada:

```powershell
cd Backend\profeidealBackend
npm ci
Copy-Item .env.example .env
# Completa DATABASE_URL y las variables Supabase en .env local.
npm run db:deploy
cd ..\..
```

Arranca frontend y backend con Docker Desktop:

```powershell
docker compose --env-file .env.compose config
docker compose --env-file .env.compose up --build -d
docker compose --env-file .env.compose ps
```

Abre <http://localhost:3000>. La API está en <http://localhost:4000/api>; liveness y readiness en `/api/health/live` y `/api/health/ready`. El servicio de readiness comprueba la conexión a Supabase. Para detener los servicios: `docker compose --env-file .env.compose down`.

El Compose de producción local **no inicia una base de datos local**: usa Supabase administrado. No se debe declarar saludable el backend hasta tener credenciales nuevas válidas y comprobar la conexión real.

## Capturas reales

Estas capturas se tomaron del stack Docker Compose de frontend y backend; el backend respondió HTTP 200 y conectó a la PostgreSQL aislada de E2E. La base de prueba no tenía docentes. No representan datos de producción ni una conexión a Supabase real.

![Inicio, escritorio](docs/screenshots/home-desktop.png)

![Ranking, móvil 390 px](docs/screenshots/ranking-mobile.png)

## Kubernetes

Los manifiestos están en [`k8s/`](./k8s/). Usa un clúster disponible, actualiza el ConfigMap con tu URL y dominio, y crea `ideal-teacher-secrets` desde un gestor de secretos o desde un archivo local protegido. `secret.example.yaml` contiene solo marcadores y no debe aplicarse como si fueran credenciales funcionales.

Supabase aloja PostgreSQL fuera del clúster, por lo que estos manifiestos no incluyen `PersistentVolumeClaim` ni una carga de MongoDB. Esto es intencional; no hay almacenamiento de base de datos propio que persistir en Kubernetes. La imagen frontend debe construirse con `NEXT_PUBLIC_API_URL` apuntando a la URL pública con que Ingress expone `/api`.

Comprueba el contexto y los pods después de desplegar:

```powershell
kubectl config current-context
kubectl apply -f k8s\namespace.yaml
kubectl apply -f k8s\configmap.yaml
kubectl apply -f k8s\backend-deployment.yaml
kubectl apply -f k8s\backend-service.yaml
kubectl apply -f k8s\frontend-deployment.yaml
kubectl apply -f k8s\frontend-service.yaml
kubectl apply -f k8s\ingress.yaml
kubectl get deployments,pods,services,ingress -n ideal-teacher
```

No se declara un despliegue Kubernetes realizado: en el entorno de trabajo no hay un contexto ni un clúster accesible.
