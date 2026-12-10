# Ideal Teacher — infraestructura

Este repositorio reúne referencias versionadas al backend y al frontend, que conservan repositorios Git independientes:

- Frontend: [Miyuki1023/ideal-teacher-frontend](https://github.com/Miyuki1023/ideal-teacher-frontend)
- Backend: [Miyuki1023/profeidealBackend](https://github.com/Miyuki1023/profeidealBackend)

## Desarrollo local

Clona ambos proyectos con sus submódulos:

```powershell
git clone --recurse-submodules https://github.com/Miyuki1023/ideal-teacher-infra.git
```

Consulta el README de cada repositorio para instalar dependencias, definir variables de entorno y ejecutar sus pruebas. No guardes archivos `.env` ni secretos en Git.

## Despliegue

- Frontend en Vercel desde el repositorio `ideal-teacher-frontend`. Define `NEXT_PUBLIC_API_URL` con la URL HTTPS pública de la API antes de compilar.
- Backend NestJS en Render desde `profeidealBackend`, con `npm ci`, `npm run build` y `npm run start:prod`. Configura `PORT`, `DATABASE_URL`, las variables de Supabase y `CORS_ORIGIN` como variables privadas del servicio.
- PostgreSQL y autenticación se administran actualmente mediante Supabase; no se configura ni migra una base de datos de Render.
- Health checks del backend: `/api/health/live` y `/api/health/ready`.

No hay endpoints ni credenciales de producción registrados en este repositorio. La conexión final se valida después de configurar las variables de cada plataforma.
