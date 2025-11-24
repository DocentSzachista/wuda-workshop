- Czym jest pod (Uruchomienie poda, pokazanie co zawiera w sobie)
- Tworzenie go deklaratywnie vs tworzenie imperatywnie
- Czym jest Deployment 
    - skalowanie deploymentu
    - podmiana obrazu
    - 

## Ćwiczenie
1. Stwórz deployment o nazwie nginx:
    - niech korzysta z obrazu nginx:latest
    - niech tworzy 3 repliki
2. skaluj deployment by zobaczyć co się dzieje 
    - niech będzie 5 replik zamiast 3
    - aby przejrzeć status podów wykonaj `kubectl get pods`
3. Podmiana obrazów     
- `kubectl set image deployment/nginx-deployment nginx=nginx:1.25`
- `kubectl rollout status deployment/nginx-deployment`
- `kubectl rollout history deployment/nginx-deployment`
    - 

## Linki
[Tworzenie deploya](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#creating-a-deployment)
[COnfigmapy](https://kubernetes.io/docs/concepts/configuration/configmap/#configmaps-and-pods)
[Sekrety](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#create-a-secret)
[StatefullSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#components)



```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          ports:
            - containerPort: 5432
          env: 
          # TODO: DOdaj tutaj pola 
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ "ReadWriteOnce" ]
        resources:
          requests:
            storage: 1Gi

```

Uwzględnij do tego zadania następująće zmienne środowiskowe:
Przekazuj je w formacie 

```
- name: nazwa
  value: wartość
```

```
POSTGRES_DB: mydb
POSTGRES_PASSWORD: paswd
POSTGRES_USER: user
```