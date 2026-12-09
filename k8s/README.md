# Kubernetes

Estos manifiestos apuntan a Supabase administrado y no incluyen MongoDB.

## Preparación

1. Actualiza `configmap.yaml` con el dominio y el `SUPABASE_URL`/`SUPABASE_JWKS_URL` del proyecto.
2. Construye imágenes con nombres coincidentes con los Deployments. La URL del frontend se compila en el bundle:

   ```powershell
   docker build -t ideal-teacher-backend:latest Backend\profeidealBackend
   docker build --build-arg NEXT_PUBLIC_API_URL=https://ideal-teacher.example.com/api -t ideal-teacher-frontend:latest Frontend\ideal-teacher-frontend
   ```

   Para un clúster remoto, publica las imágenes en un registry y cambia las referencias `image:`; para `kind` o `minikube`, carga las imágenes locales al clúster.
3. Rota las credenciales filtradas previamente. Crea `ideal-teacher-secrets` en el namespace `ideal-teacher` con un gestor de secretos o desde un archivo local protegido, con `DATABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` y, opcionalmente, `SMTP_USER`/`SMTP_PASS`. `secret.example.yaml` solo muestra el formato: no apliques sus valores de marcador.
4. Aplica la migración Prisma a la base Supabase usando `.env` local del backend y `npm run db:deploy`. Evita ejecutar migraciones desde cada réplica.

## Despliegue y verificación

```powershell
kubectl apply -f k8s\namespace.yaml
kubectl apply -f k8s\configmap.yaml
kubectl apply -f k8s\backend-deployment.yaml
kubectl apply -f k8s\backend-service.yaml
kubectl apply -f k8s\frontend-deployment.yaml
kubectl apply -f k8s\frontend-service.yaml
kubectl apply -f k8s\ingress.yaml
kubectl get deployments,pods,services,ingress -n ideal-teacher
```

El backend usa `/api/health/live` para liveness y `/api/health/ready` para readiness; esta última comprueba PostgreSQL. Revisa pods y eventos antes de afirmar que el despliegue funciona. El Ingress requiere un controlador y TLS/dominio configurados por el operador.

No hay PVC: la base PostgreSQL es un servicio administrado de Supabase fuera del clúster. Por tanto, no existe almacenamiento de base de datos en estos manifiestos que deba persistirse localmente.

En el entorno de desarrollo actual `kubectl` no tiene contexto configurado ni clúster accesible; los manifiestos no se han desplegado ni se han comprobado pods.
