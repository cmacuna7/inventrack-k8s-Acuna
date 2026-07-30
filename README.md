# inventrack-k8s

Manifiestos de despliegue de InvenTrack en Kubernetes.

## Orden de aplicación

```bash
# 0. Namespace primero (todo lo demás depende de él)
kubectl apply -f 1namespace.yml

# 1. Editar 2secrets.yml con tus valores reales en base64:
#    echo -n "tu_valor" | base64
kubectl apply -f 2secrets.yml
kubectl apply -f 3configmap.yml

# 2. ConfigMap del init.sql (generado desde el archivo real del proyecto,
#    NO es un yaml estático — se crea directo desde el repo clonado):
kubectl create configmap mysql-init-script \
  --from-file=init.sql=./mysql-init/init.sql \
  -n inventrack-prod

# 3. Base de datos primero (backend depende de ella)
kubectl apply -f 4mysql.yml
kubectl wait --for=condition=ready pod -l app=mysql -n inventrack-prod --timeout=120s

# 4. Backend y frontend
#    Antes: reemplaza "tuusuario/inventrack-backend:1.0" y
#    "tuusuario/inventrack-frontend:1.0" en 5backend.yml y 6frontend.yml
kubectl apply -f 5backend.yml
kubectl apply -f 6frontend.yml

# 5. Ingress
kubectl apply -f 7ingress.yml
```

## Verificación

```bash
kubectl get all -n inventrack-prod
kubectl get ingress -n inventrack-prod
kubectl get pvc -n inventrack-prod
```

## Dominio local (Windows)

```powershell
minikube ip
# Añadir en C:\Windows\System32\drivers\etc\hosts:
# <IP_MINIKUBE>  conjunta3p.espe.edu.ec
```
