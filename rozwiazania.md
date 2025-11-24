## Podstawowe komendy

Można użyć komendy `kubectl run` albo stworzyć plik konfiguracyjny i użyć komendy `kubectl apply` by stworzyć poda

### Przy użyciu linii komend

```
 kubectl run web-nginx --image httpd --labels app=web-httpd --port 80
```

### Przy użyciu pliku

Należy stworzyć następujący plik a następnie wywołać komendę kubectl apply -f <nazwa_pliku.yaml>

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: web-server
  name: web-httpd
spec:
  containers:
  - image: httpd
    name: web-httpd
    ports:
    - containerPort: 80
```

## Stwórz poda który będzie zawierał zarówno aplikację jak i bazę danych

Zalecanym rozwiązaniem jest utworzenie pliku na przykład o nazwie `app-pod.yaml` który będzie zawierał następującą definicję poda:

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: backend
  name: zad2
spec:
  containers:
  - image: mongo
    name: mongo
    imagePullPolicy: IfNotPresent
    ports:
    - containerPort: 27017
  - image: docentcik/backend
    name: backend
    env:
    - name: DATABASE_URL
      value: mongodb://localhost:27017
    imagePullPolicy: IfNotPresent
    ports:
    - containerPort: 8000
```
Deklaracja poda zawiera:
- deklarację dwóch kontenerów w podzie o nazwie `backend` i `mongodb`
- Pod dla kontenera z apką backendową udostępnia port `8000` a dla bazy danych port `27017`
- Dla kontenera z backendem jest definiowana zmienna środowiskowa pod polem `env` o nazwie `DATABASE_URL` i wartośći `mongodb://localhost:27017`
- ma Stworzoną labelę `app:backend`

Aby zainstalować dane zasoby wystarczy użyć komendy `kubectl apply -f <nazwa_pliku>`

## Stworzenie serwisu do udostępnienia aplikacji
Tylko rozwiązanie dla `ClusterIP`:

Należy utworzyć serwis, który udostępni ruch `TCP` na porcie `8000`. Należy również ustawić mu selektor by zgadzał się z którąś z labelek w podzie który utworzyliśmy w poprzednim zadaniu (w tym przypadku `app:backend`) Przykładowy plik poniżej:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 8000
```

## Utwórz kontroler typu Deployment na zastępstwo samodzielnego poda.

Najprościej znowu będzie stworzyć plik o nazwie np `deployment.yaml` i uzupełnić go następującą definicją:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    # Tu się zaczyna część którą równie dobrze można skopiować z definicji poda
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - image: docentcik/backend
        name: backend
        env:
        - name: DATABASE_URL
          value: mongodb://localhost:27017
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8000
```
Aby zainstalować dane zasoby wystarczy użyć komendy `kubectl apply -f <nazwa_pliku>`

Podana wyżej definicja będzie tworzyła trzy pody zawierające aplikację backendową. Każdy z nich będzie miał otwarty pod `8000` nasłuchującego na ruch. Każdy z tych podów będzie miał utworzoną labelkę `app:backend` oraz kontroler będzie pilnował za pośrednictwem tej labeli czy jest utworzona upragniona liczba kopii

Jak zapewnie się domyślasz na razie żadna operacja na bazie danych nie działa. Naprawimy to w kolejnym zadaniu

## Baza danych i StatefulSet

Ponownie należy stworzyć statefulSeta i Serwis. możemy to stworzyć w jednym pliku

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-service
spec:
  type: ClusterIP
  clusterIP: None
  selector:
    app: mongo
  ports:
    - protocol: TCP
      port: 27017
--- # Definicja nowego zasobu

apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo-statefulset
spec:
  selector:
    matchLabels:
      app: mongo # has to match .spec.template.metadata.labels
  serviceName: "db-service" # Nazwa serwisu do którego ma się podpiąć
  replicas: 3 # by default is 1
  minReadySeconds: 10 # by default is 0
  template:
    metadata:
      labels:
        app: mongo # has to match .spec.selector.matchLabels
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: mongo
        image: mongo
        ports:
        - containerPort: 27017
          name: web
        volumeMounts: # Definicja montowania wolumenu
        - name: mongo-storage
          mountPath: /data/db
  volumeClaimTemplates:
  - metadata:
      name: mongo-storage # volumeclaim
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "default" # Podstawowa klasa storage'a
      resources: # Trzeba określić żądanie pamięci
        requests:
          storage: 1Gi
```

Aby zainstalować dane zasoby wystarczy użyć komendy `kubectl apply -f <nazwa_pliku>`. Następnie wystarczy pdomienić zmienną środowiskową w deploymencie z `localhost` na `db-service`