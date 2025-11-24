## Założenia Kubernetesa i czym są Pody
<p style="text-align:justify">
Kubernetes jest otwartoźródłowym systemem służącym do automatyzacji wdrażania, skalowania oraz zarządzania aplikacjami kontenerowymi. Pozwala on na łatwe zarządzanie grupami kontenerów działającymi na wielu serwerach, oferując przy tym mechanizmy dla zapewnienia dostępności, skalowalności i bezpieczeństwa aplikacji.
</p>
<p style="text-align:justify">
Pody są podstawowymi jednostkami w Kubernetesie, które reprezentują procesy działające na klastrze. Pod to grupa jednego lub wielu kontenerów, które są współlokowane na tym samym hoście i mogą współdzielić zasoby, takie jak sieć i przestrzeń dyskowa. Kontenery w ramach tego samego Poda są zawsze planowane razem na tym samym węźle i działają w tej samej lokalnej sieci, co pozwala im komunikować się między sobą za pomocą localhost.

![](../images/pod_container_service.jpg)

</p>

## Jak wygląda architektura w całości

![](../images/Kubernetes-Architecture-Diagram.jpg)

Po krótce można podzielić Kubernetesa na dwa rodzaje węzłów (ang node):
- Control plane
- Worker nodes

### Control plane (Master node)
Jest to node który zarządza wszystkimi zasobami na klastrze i podejmuje decyzje wobec jego funkcjonowania takimi jak:

- **Planowanie zadań** – decyduje, na którym węźle workerowym uruchomić dany pod.
- **Zarządzanie stanem klastra** – śledzi, które zasoby są dostępne i w jakim są stanie.
- **Wdrażanie i skalowanie aplikacji** – realizuje żądania skalowania i zarządza konfiguracjami.
- kluczowe składniki które wykorzystuje Master node:

    - **API Server** – punkt komunikacji dla użytkowników i narzędzi.
    - **Scheduler**– przypisuje zadania do workerów.
    - **Controller Manager** – zarządza kontrolerami, np. replikacją.
    - **etcd** – przechowuje dane stanu klastra w formie rozproszonej bazy danych. Trzyma też wszystkie konfiguracje tj ConfigMapy, definicje kontrolerów itd

### Worker node
Są to węzły które wykonują całą pracę tj są na nich uruchamiane aplikacje w postaci pod'ów

Bardziej szczegółowo rzecz opisana jest [tutaj](https://www.simform.com/blog/kubernetes-architecture/)



## Zasoby w Kubernetesie
Można je opisywać za pomocą JSON'a bądź YAML'a. Zazwyczaj stosuje się yaml'a. Inną możliwością jest odpowiednie zastosowanie komendy `kubectl create` z określeniem rodzaju zasobu jaki chciemy stworzyć.

## Workloads/Kontrolery
Są to zasoby które mają monitorować czy stan jaki zdefiniowaliśmy jest osiągnięty (Na przykład czy nasz backend żyje, udostępnia odpowiednie porty, ma przekazane odpowiednie zmienne środowiskowe czy też kontener działa)
Istnieją następujące typy workload'ów

### ReplicaSet
zezwala jedynie na automatyczne skalowanie liczby podów oraz ich dotwarzanie w razie potrzeb.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  # modify replicas according to your case
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: php-redis
        image: us-docker.pkg.dev/google-samples/containers/gke/gb-frontend:v5
```
Najważniejsze pola:

- **apiVersion, kind, metadata**:
    Podobnie jak w definicji Poda, `apiVersion` określa wersję API, `kind` typ zasobu (ReplicaSet), a `metadata` zawiera dane takie jak `name` i `labels` do identyfikacji.

- **spec.replicas**:
   Określa liczbę replik Poda, które mają być uruchomione. To pole nie istnieje w definicji pojedynczego Poda.

- **spec.selector**:
    Definiuje reguły (np. `matchLabels`) do identyfikacji Podów zarządzanych przez ReplicaSet. Selector musi precyzyjnie wskazywać Pody na podstawie etykiet.

- **spec.template**:
   Zawiera szablon Poda (metadane i specyfikację kontenerów), który ReplicaSet będzie używać do tworzenia nowych replik. Pole to jest praktycznie identyczne jak pełna definicja Poda.

  - **spec.template.metadata.labels**:
    Etykiety w szablonie muszą pasować do `spec.selector.matchLabels`, aby ReplicaSet mógł zarządzać tworzonymi Podami.

  - **spec.template.spec**:
    Obejmuje szczegóły dotyczące kontenerów, takie jak `name` i `image`, identycznie jak w specyfikacji Poda.

### Deployment

- Zezwala na skalowanie aplikacji poprzez zarządzanie `ReplicaSet`
- Wprowadza dodatkową funkcjonalność jak:
  -  Rolling Updates -> Aktualizacja replika po replice aplikacji przy okazji zapewniając że dostępność do produktu nie ulega zmianie
  -  Rollback - Automatyczny powrót aplikacji do stanu przed update'em jeżeli ten się nie powiedzie
  -  Kontrolę wersji: Jest to dodatkowy element zezwalający na śledzenie wersji aplikacji wporwadzonych do klastra i przemieszczania się pomiędzy wersjami.
- Każdy Pod ma nadawane unikalne ID które jest przydzielane losowo.

```yaml
# Przykład Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
```
Najważniejsze co się zmienia w porównaniu do ReplicaSet:
- `spec.strategy` zezwala na konfigurację aktualizacji oraz ustawianie utrzymywania historii wersji

- można ją ustawić na dwie wartości
  - type: `Recreate`: Usuwa wszystkie repliki aplikacji a następnie tworzy nowe zaktualizowanymi wartościami.
  - type: `RollingUpdate`: W przeciwieństwie do `Recreate`, aktualizuje aplikacje krok po kroku. Wytwarza nowe instancje aplikacji a te stare wyłącza w momencie, kiedy nowa instancja już działa. Można to wszystko parametryzować za pomocą parametrów: `maxSurge`, `maxUnavailable`.
    - `maxSurge`: definiuje liczbę podów jaka może być włączona ponad porządaną liczbę w deploymencie (ustawianą przez parametr `replicas`). Domyślnie ustawione jest `25%` ale prócz procentów można też ustawiać liczby. Procenty są liczone na podstawie parametru `replicas`. Jeżeli na przykład `maxSurge` ustawimy na 4 to deployment będzie zezwalał na czas update'u na dodanie dodatkowych 4 podów ponad ustawiony limit przez `replicas` do celów aktualizacji

    - `maxUnavailable`: Definiuje liczbe podów jaka może być niedostępna na czas update'u aplikacji. Czyli podczas update'u jeżeli `maxUnavailable` wynosi 3 to deployment wyłączy od razu 3 pody i będzie na ich miejsce próbował od razu wstawić 3 pody z nową wersją aplikacji

Po więcej kliknij [tu](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment)

### StatetullSet

  -  Jest to workload zarządzający podami które wymagają zapamiętywanie stanu (np bazy danych).
  -  Każdy Pod ma indywidualne, łatwe do śledzenia ID np tworzac statefull Set o nazwe "Przykład" z trzema replikami stworzy on Pody o nazwach: `"Przykład-0"` `"Przykład-1" ` `"Przykład-2"`
  -  Do każdego poda jest domyślnie przytwierdzony Persistent Storage umożliwiający na utrzymywanie danych.
  -  Każdy z podów ma stałą identyfikację sieciową oraz hosta na podstawie przydzielonego ID które potem jest wykorzystywane w komunikacji między innymi podami w klastrze.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: nginx # has to match .spec.template.metadata.labels
  serviceName: "nginx"
  replicas: 3 # by default is 1
  minReadySeconds: 10 # by default is 0
  template:
    metadata:
      labels:
        app: nginx # has to match .spec.selector.matchLabels
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: nginx
        image: registry.k8s.io/nginx-slim:0.24
        ports:
        - containerPort: 80
          name: web
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: ""
      resources:
        requests:
          storage: 1Gi
```
Najważniejsze pola w porównaniu do poprzednich workload'ów

- **serviceName**: Nazwa usługi Headless Service, która umożliwia unikalny dostęp do każdego Poda.

- **volumeClaimTemplates**: Tworzy unikalne wolumeny dla każdego Poda (np. `www`).
    - **accessModes**: definiuje tryb dostępu (np. `ReadWriteOnce`).
    - **storageClassName**: wskazuje na klasę pamięci.
    - **resources.requests.storage**: deklaruje zapotrzebowanie na miejsce (np. `1Gi`).


### DaemonSet

  -  Są to workload'y których celem jest aby zawsze działała pojedyncza instancja na każdym węźle w klastrze kubernetesowym.
  -  Wykorzystywane są do zbierania logów i śledzenia ruchu sieciowego w klastrze

### Job i CronJob
- definiuje się za ich pomocą zadania które mają zostać wykonane, np wykonanie backup'u, wyczyszczenie pamięci a następnie się zatrzymać.
- `CronJob` zezwala na uruchomienie tego samego zadania co jakiś czas kiedy sam `Job` to jest jednorazowe wykonanie

### Linki
- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [Joby i Cronjoby](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)


## Serwisy
Jest to zasób umożliwiający udostępnianie aplikacji sieciowej bez konieczności zmieniania konfiguracji tej aplikacji, która działa na jednym czy większej liczbie podów.
Przykładowa definicja zasobu:
```
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: moja-apka
  ports:
    - protocol: TCP
      port: 80
      containerPort: 30001
```
Opis kluczowych pól:

- `type:` określa typ serwisu jaki chcemy stworzyć z następujących opcji: `ClusterIP` `NodePort` `LoadBalancer` `ExternalName`
- `selector:` Jest to pole po którym Serwis ma szukać podów z którymi ma zostać powiązany i udostępnić wybrany port
- `ports:` definiuje jakie porty udostępnić i pod jakim protokołem



Można zdefiniować następujace typy serwisów

**ClusterIP**

Serwis typu ClusterIP udostępnia wewnętrzny adres IP tylko w obrębie klastra Kubernetes. Jest to przydatne do komunikacji między różnymi komponentami aplikacji w klastrze, gdy chcemy, aby komunikacja odbywała się wyłącznie w obrębie klastra, a nie była dostępna z zewnątrz.

**NodePort**

Serwis typu NodePort otwiera stały port na wszystkich węzłach w klastrze i przekierowuje ruch na ten port do odpowiednich usług wewnątrz klastra. Jest to przydatne, gdy chcemy udostępnić naszą aplikację na zewnątrz klastra poprzez stały port na każdym węźle w klastrze.

**LoadBalancer Service**:

Serwis typu LoadBalancer automatycznie tworzy zasoby LoadBalancer w chmurze publicznej, które przekierowują ruch na odpowiednie serwisy w klastrze. Jest to przydatne, gdy chcemy mieć równoważenie obciążenia na naszej aplikacji i chcemy, aby była ona dostępna z zewnątrz klastra za pomocą stałego adresu IP LoadBalancer'a.

**ExternalName Service**:

Serwis typu ExternalName pozwala na przekierowanie ruchu z wewnątrz klastra na zewnętrzną nazwę hosta. Jest to przydatne, gdy chcemy, aby aplikacja w klastrze korzystała z zasobów zewnętrznych, które są dostępne poza klastrem, na przykład baz danych zarządzanych poza klastrem.

**Headless Service**:

Najlepsze [wytłumaczenie](https://stackoverflow.com/questions/52707840/what-is-a-headless-service-what-does-it-do-accomplish-and-what-are-some-legiti)

Więcej rzeczy jak zawsze w [dokumentacji](https://kubernetes.io/docs/concepts/services-networking/service/)

## Trzymanie konfiguracji

### Configmapy

Jak nazwa wskazuje jest to struktura do trzymania konfiguracji. Mogą to być słowniki, mogą to być pliki. Ich celem jest po prostu to aby móc łatwo wrzucać konfiguracje aplikacji bez męczenia się pisać klauzul env bez końca (a potem co gorsza je jeszcze modyfikować).

Przykład configmapy ze zmiennymi środowiskowymi
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  ENV_VAR_1: "value1"
  ENV_VAR_2: "value2"
```
jak widać zmienne środowiskowe są listowane jako klucze - wartości w słowniku `data`

Aby je dodać do aplikacji należy dodać dla każdego kontenera, w którym chcemy zaaplikować te zmienne środowiskowe w kontrolerze bądź podzie klauzulę `envFrom` a pod nią `configMapRef` wraz z atrybutem `name`, gdzie podamy nazwę ConfigMapy.

```yaml

apiVersion: v1
kind: Pod
metadata:
  labels:
    app: web-server
  name: zad1
spec:
  containers:
  - image: httpd
    name: httpd
    imagePullPolicy: IfNotPresent
    ports:
    - containerPort: 80
    envFrom:
    - configMapRef:
        name: app-config
```
Przykład configmapy z plikiem.
```yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config-file
data:
  my_config: |
    hello world
    how ya doing?
```
Nazwę pliku podajemy jako klucz a wartością będzie zawartość pliku. W celu aby zachował on swoje oryginalne formatowanie można skorzystać ze znaku `|` który zezwala na przyjęcie wielu linii w pliku jako pojedyncza wartość. Musimy tylko pamiętać o tym żeby tabulacja była wszędzie taka sama aż nie będziemy chcieli dodefiniować drugiego pliku w tej samej `ConfigMap'ie`.


Aby dodać plik z configmapy trzeba podjąć inne kroki. Musimy podmontować plik, także wpierw należy stworzyć wolumen w `volumes`, który będzie przyjmował `ConfigMapę` a potem wskazać kubernetesowi gdzie go ma wgrać za pomocą `volumeMounts`. Schemat wygląda następująco
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: web-server
  name: zad1
spec:
  containers:
  - image: httpd
    name: httpd
    imagePullPolicy: IfNotPresent
    ports:
    - containerPort: 80
    envFrom:
    - configMapRef:
        name: app-config
    volumeMounts:
    - name: auth-volume
      mountPath: /task/.config
      subPath: .config
  volumes:
  - name: auth-volume
    configMap:
      name: auth-config
```
Najważniejsze:
`volumes:` tutaj tworzymy referencje do zasobów z których chcemy skorzystać w podzie. Wymaga podania:
  - nazwy jaką będziemy się posługiwać w podzie
  - typ zasobu skąd bierzemy (w tym przypadku `configMap`)
    - nazwy istniejącej configmapy
`volumeMounts:` Montuje wolumeny zdefiniowane w `volumes`:
  - wymaga podania nazwy do jakiej się odnosimy oraz ścieżek
    - `mountPath` by wskazać kubernetesowi pełną ścieżkę, gdzie ma wstawić plik/folder
    - `subPath` gdzie podajemy tylko nazwe pliku, tak aby k8s wiedział że ma do czynienia z plikiem a nie z folderem

### Sekrety

Sekret typem configmapy który zabezpiecza teoretycznie nasze dane wrażliwe (np token do API chat GPT) przed niechianymi oczami. Tak po prawdzie same sekrety są zabezpieczane w k8s jedynie komendą `base64` która jak wiadomo nie jest mocno bezpieczną metodą. Można ich definiować różnego rodzaju typy. Przykładowo `Opaque` jest to najbardziej generyczny typ sekretu ogólnego przeznaczenia. Więcej typów jest podanych [tutaj](https://kubernetes.io/docs/concepts/configuration/secret/)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: dotfile-secret
type: Opaque
data:
  .secret-file: dmFsdWUtMg0KDQo=
```

Aby się odwoływać do sekretów w postaci plików sprawa wygląda analogicznie jak w przypadku configmap. Podajemy w volumes zamiast `configMap` serket i a potem wpisujemy nazwę sekretu istniejącego w klastrze. Tak samo sytuacja ma się w przypadku zmiennych środowiskowych jak pokazano poniżej.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-dotfiles-pod
spec:
  volumes:
    - name: secret-volume
      secret:
        secretName: dotfile-secret
  containers:
    - name: dotfile-test-container
      image: registry.k8s.io/busybox
      envFrom:
      - secretRef:
          name: example-secret
      command:
        - ls
        - "-l"
        - "/etc/secret-volume"
      volumeMounts:
        - name: secret-volume
          readOnly: true
          mountPath: "/etc/secret-volume"
```
Więcej przykładów oraz rodzajów `Configmap` znajdziesz [tutaj](https://kubernetes.io/docs/concepts/configuration/secret/)
a odnośnie secretów [tutaj](https://kubernetes.io/docs/concepts/configuration/configmap/)

## Przetrzymywanie pamięci



### PersistentVolume
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: example-backend-volume
spec:
  claimRef:
    name: example-backend-volume-claim
    namespace: default
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath:
    path: /path/to/host/folder
```
- `capacity`: Określa pojemność woluminu, w tym przypadku `1 gigabajt`.

- `volumeMode`: Tryb woluminu, w tym przypadku `Filesystem`.
- `accessModes`: Określa dostępne tryby dostępu, w tym przypadku `ReadWriteOnce`, co oznacza możliwość jednoczesnego odczytu i zapisu tylko dla jednego woluminu.
- `persistentVolumeReclaimPolicy`: Określa politykę dotyczącą zatrzymywania woluminu po usunięciu zasobu, w tym przypadku Retain, co oznacza, że wolumin zostanie zachowany i może być ręcznie przywrócony po usunięciu.
- `storageClassName`: Nazwa klasy magazynowania, która definiuje sposób, w jaki wolumin jest dynamicznie przypisywany do PV.
- `hostPath`: Ścieżka na hoście, do której jest montowany wolumin.

- `claimRef`: jest to dwustronne łączenie pomiędzy wolumenem a żądaniem na wolumen. Jest tworzone po to aby zapewnić że tylko określone żądanie będzie miało dostęp do konkretnego wolumenu



### PersistentVolumeClaim
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: example-backend-volume-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: standard
```

- `spec`: Zawiera specyfikację dla żądania wolumenu trwałego.

- `accessModes`: Określa dostępne tryby dostępu do wolumenu. Tutaj ustawiony jest tylko jeden tryb ReadWriteOnce, co oznacza, że wolumen może być montowany w trybie tylko do odczytu/zapisu przez jedno urządzenie w danym czasie.

- `resources`: Określa żądane zasoby dla wolumenu.
- `requests`: Określa minimalne wymagane zasoby. Tutaj ustawiona jest żądana pojemność przechowywania na poziomie 1 gigabajta (1Gi).

- `storageClassName`: Określa klasę magazynu, która ma być używana do tworzenia wolumenu. Tutaj używana jest klasa standard, która jest jedną z domyślnych klas dostępnych w klastrze Kubernetes.

Więcej opcji jakie oferują wolumeny znajdziesz [tutaj](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)


## Dodatkowe rzeczy z kubernetesa które się przydają

### InitContainers

Są to kontenery które są tworzone przed odpaleniem faktycznego kontenera z waszą aplikacją. Ich główne wykorzystanie jest takie aby przygotowywać środowisko w którym aplikacja ma się znajdować, na przykład jak macie pod'a z bazą danych to zanim doda wam poda to najpierw możecie zgrać backup, a potem dopiero odpalacie bazkę.



#### Przykładowy config:

```yaml
 spec:
      containers:
      - name: mongodb-container
        image: mongo:latest
        ports:
        - containerPort: 27017
        volumeMounts:
        - name: mongo-data
          mountPath: /data/db
      initContainers:
      - name: check-backup
        image: busybox:latest
        command: ['sh', '-c', ' echo "Make Backup."']
        volumeMounts:
        - name: backup-volume
          mountPath: /data/backup
```

Jak widać config jest prawie taki sam. Jeżeli setup naszego środowiska składa się wielu różnych kroków, to możemy też dodać kilka różnych kontenerów. Wartą zaznaczenia informacją jest to, że `initContainers` wykonują się sekwencyjnie w kolejności jaką zdefiniujemy konfiguracje kontenerów  w `yamlu`. Po więcej informacji odsyłam [tutaj](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)

### LiveNess i ReadinnesProbe

- Liveness Probe - jest to mechanizm, który sprawdza, czy aplikacja jest nadal aktywna i działa poprawnie. Liveness probe jest używana do wykrywania, czy aplikacja jest w stanie obsługiwać żądania, czy może została zawieszona lub uległa awarii. Przykładowo, może wysyłać żądania HTTP do serwera aplikacji i oczekiwać odpowiedzi z kodem stanu 200 OK. Jeśli odpowiedź nie jest zgodna z oczekiwaniami (na przykład otrzymujemy kod stanu 404 Not Found), to Kubernetes może zinterpretować to jako sygnał, że aplikacja nie działa poprawnie i podejmować odpowiednie działania, takie jak restart kontenera.

- Readiness Probe - jest to mechanizm, który sprawdza, czy aplikacja jest gotowa do obsługi żądań. Readiness probe jest używana do zapewnienia, że aplikacja jest w pełni skonfigurowana i gotowa do przyjęcia ruchu. Przykładowo, readiness probe może sprawdzać, czy aplikacja połączyła się z bazą danych i wczytała niezbędne dane do pamięci podręcznej. Jeśli readiness probe zakończy się niepowodzeniem, to aplikacja jest tymczasowo wyłączana z ruchu, aby uniknąć wysyłania do niej żądań, które mogą zakończyć się niepowodzeniem.

#### Przykładowy config

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: moj-pod
spec:
  containers:
  - name: moj-kontener
    image: twoja-aplikacja-backendowa:latest
    ports:
    - containerPort: 8080
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 20
    readinessProbe:
      httpGet:
        path: /readyz
        port: 8080
      initialDelaySeconds: 10
      periodSeconds: 15

```

- `livenessProbe` definiuje, jak Kubernetes sprawdza, czy aplikacja działa poprawnie. W tym przypadku, co `20` sekund Kubernetes wyśle żądanie `GET` na ścieżkę `/healthz` na porcie `8080` twojej aplikacji. Jeśli otrzyma odpowiedź inną niż kod `200`, uznaje, że aplikacja nie działa poprawnie. Pierwsze sprawdzenie zostanie wykonane po `15` sekundach od uruchomienia kontenera.

- `readinessProbe` definiuje, czy aplikacja jest gotowa do obsługi ruchu. Tutaj, co `15` sekund Kubernetes wysyła żądanie GET na ścieżkę `/readyz` na porcie `8080`. Jeśli otrzyma odpowiedź inną niż `kod 200`, uznaje, że aplikacja nie jest gotowa do obsługi ruchu. Pierwsze sprawdzenie zostanie wykonane po `10` sekundach od uruchomienia kontenera.

Obydwa probe'y mogą być konfigurowane na różną liczbę sposobów. Wspierane są następujące opcje sprawdzania:

- **httpGet** – Zapytanie HTTP do kontenera, jak w `livenessProbe`.
- **tcpSocket** – Sprawdzenie, czy port jest otwarty, jak w `livenessProbe`.
- **exec** – Uruchomienie komendy w kontenerze, jak w `livenessProbe`.

Prócz tego są jeszcze następujące opcje

- **initialDelaySeconds** – Czas oczekiwania przed rozpoczęciem probe.
- **periodSeconds** – Czas pomiędzy kolejnymi próbami.
- **timeoutSeconds** – Czas oczekiwania na odpowiedź.
- **successThreshold** – Liczba sukcesów potrzebnych do uznania kontenera za gotowego.
- **failureThreshold** – Liczba nieudanych prób, po której kontener uznawany jest za niedostępny.


Więcej o tym znajdziecie [tutaj](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)



## Linki do innych zasobów które nie zostaną potraktowane ale warto znać

- `Konta serwisowe`. Po krótce są to konta którymi możemy tworzyć np użytkowników którzy mogą wykonywać zapytania do API kubernetesowego i na przykład generować dodatkowe zasoby w kubernetesie. Więcej na ten temat znajdziesz [tutaj](https://kubernetes.io/docs/concepts/security/service-accounts/) a przykłady zastosowań znajdziesz [tu](https://overcast.blog/kubernetes-service-accounts-a-practical-guide-f99c1ed65483)
- `Network Policy` - Jest to zasób który zezwala na ograniczanie ruchu sieciowego do i z podów, zależy od preferencji. Jeżeli chcemy ograniczyć ruch przychodzący to wtedy mamy do czynienia z `Ingress` a jak wychodzący z poda to wtedy `Egress`. Więcej na ten temat znajdziesz [tutaj](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

## Dodatkowe linki

Link do kursu z wyzwaniami z kodeklouda na dodatkowe ćiwczenia. Polecam zrobić po zrobieniu ćwiczeń z repozytorium.
[kodecloud](https://kodekloud.com/courses/kubernetes-challenges/)