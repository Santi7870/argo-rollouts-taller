# Despliegue progresivo con Argo Rollouts

Universidad de Las Américas (UDLA)  
Procesos de Software — Santiago Panchi Panchi

## Objetivo
Implementar Canary y Blue-Green en Kubernetes, con promoción manual y recuperación ante fallos.

## Requisitos
Docker Desktop, Minikube, kubectl, PowerShell y plugin kubectl-argo-rollouts.

## Preparación
```powershell
minikube start --driver=docker
kubectl config use-context minikube
minikube kubectl -- create namespace argo-rollouts
minikube kubectl -- apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
minikube kubectl -- rollout status deployment/argo-rollouts -n argo-rollouts
$pluginDir = "$env:USERPROFILE\argo-tools"
New-Item -ItemType Directory -Force -Path $pluginDir
Invoke-WebRequest -Uri "https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-windows-amd64" -OutFile "$pluginDir\kubectl-argo-rollouts.exe"
$env:Path += ";$pluginDir"
kubectl argo rollouts version
minikube kubectl -- create namespace taller-rollouts
```

## Imágenes
```powershell
docker build -t udla-rollouts:v1 --build-arg VERSION=1.0 --build-arg "COLOR=#1756A9" ./app
docker build -t udla-rollouts:v2 --build-arg VERSION=2.0 --build-arg "COLOR=#21834C" ./app
docker build -t udla-rollouts:v3-error -f app/Dockerfile.error ./app
minikube image load udla-rollouts:v1
minikube image load udla-rollouts:v2
minikube image load udla-rollouts:v3-error
```

## Canary
```powershell
minikube kubectl -- apply -f canary/
kubectl argo rollouts get rollout canary-rollout -n taller-rollouts
```
Cuando V1 esté Healthy, abrir el servicio en otra terminal:
```powershell
minikube service canary-service -n taller-rollouts
```
Actualizar a V2:
```powershell
kubectl argo rollouts set image canary-rollout web=udla-rollouts:v2 -n taller-rollouts
kubectl argo rollouts get rollout canary-rollout -n taller-rollouts
```
Validar cada etapa (20%, 40%, 60%, 80%, 100%). Cada etapa intermedia tiene una pausa de cinco minutos seguida de una pausa indefinida. Esperar a la pausa indefinida y promover manualmente:
```powershell
kubectl argo rollouts promote canary-rollout -n taller-rollouts
kubectl argo rollouts get rollout canary-rollout -n taller-rollouts
```
Repetir la validación y promoción hasta Healthy con V2 estable. La proporción de tráfico es aproximada, basada en réplicas, sin un enrutador de tráfico dedicado.

## Fallo controlado y rollback
```powershell
kubectl argo rollouts set image canary-rollout web=udla-rollouts:v3-error -n taller-rollouts
minikube kubectl -- get pods -n taller-rollouts
minikube kubectl -- get events -n taller-rollouts --sort-by=.lastTimestamp
```
Confirmar el error 503 de readiness antes de cancelar. V2 conserva sus cinco réplicas disponibles.
```powershell
kubectl argo rollouts abort canary-rollout -n taller-rollouts
kubectl argo rollouts get rollout canary-rollout -n taller-rollouts
kubectl argo rollouts undo canary-rollout --to-revision=2 -n taller-rollouts
kubectl argo rollouts get rollout canary-rollout -n taller-rollouts
```
La revisión 2 corresponde a V2 en una ejecución inicial; verificar el historial si se repite el ejercicio.

## Blue-Green
```powershell
minikube kubectl -- apply -f blue-green/
kubectl argo rollouts get rollout bluegreen-rollout -n taller-rollouts
```
Cuando V1 esté Healthy:
```powershell
kubectl argo rollouts set image bluegreen-rollout web=udla-rollouts:v2 -n taller-rollouts
kubectl argo rollouts get rollout bluegreen-rollout -n taller-rollouts
```
Abrir cada servicio en una terminal independiente, manteniendo los túneles abiertos:
```powershell
minikube service bluegreen-active -n taller-rollouts
minikube service bluegreen-preview -n taller-rollouts
```
Validar V1 en active y V2 en preview. Confirmar el estado Paused y promover:
```powershell
minikube kubectl -- get svc -n taller-rollouts -o wide
kubectl argo rollouts promote bluegreen-rollout -n taller-rollouts
kubectl argo rollouts get rollout bluegreen-rollout -n taller-rollouts
minikube kubectl -- get svc -n taller-rollouts -o wide
```
Actualizar la página active y comprobar V2. Tras el retraso de 30 segundos, comprobar el escalado a cero de V1.
```powershell
minikube kubectl -- get rollouts -n taller-rollouts
minikube kubectl -- get pods -n taller-rollouts
```

## Resultados observados
Canary completado en incrementos de 20%; error HTTP 503 detectado por readinessProbe; rollback a V2; Blue-Green promovido con la misma URL de producción. Estado final: cinco réplicas Canary y dos Blue-Green disponibles.

## Referencias
- https://argo-rollouts.readthedocs.io/
- https://kubernetes.io/docs/
- https://minikube.sigs.k8s.io/docs/
