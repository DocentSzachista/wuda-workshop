# Zadania

## Podstawowe komendy
Są to głównie ćwiczenia które mają za zadanie oswoić użytkownika z linią komend w kubernetesie.
1. Utwórz poda o nazwie `web-httpd` używając obrazu `httpd`.
2. Dodaj labelkę `web-server` w tym podzie oraz informację jaki port jest udostępniany (chcesz udostępnić port `80`)
3. Utwórz Serwis `service-httpd` który będzie typem `ClusterIP` oraz będzie udostępniał ruch tcp na porcie `80`
4. Aby dało radę się połączyć z aplikacją przez przeglądarkę, należy wykonać forwarding portów
`kubectl port-forward service/service-httpd 80:80`
5. Przerwij działanie forwardingu portów.
6. Za pomocą `kubectl edit pod <nazwa_poda>` zedytuj obraz poda z `httpd` na `httpd-abc`.
7. Zobacz co się zmieniło w stanie poda. Użyteczne mogą być komendy `kubectl get pod`, `kubectl describe pod`

## Tworzenie aplikacji i udostępnianie ruchu
### Stwórz poda który będzie zawierał zarówno aplikację jak i bazę danych
- Musisz zdefiniować dwa kontenery w definicji poda, jeden będzie przyjmował obraz `mongo` a drugi obraz aplikacji udostępnionej użytkownika przez `docentki` `backend`.
- Do kontenera z backendem dodaj zmienną `DATABASE_URL` podmieniając nazwę hosta z bazą danych na `localhost`
- Dodaj informacje o udostępnianych przez kontenery portach `8000` dla backendu i `27017` dla bazy danych
- Dodaj labelkę która będzie miała klucz `app` a wartość `backend`

### Stwórz Serwis do udostępniania ruchu sieciowego
Aby udostępnić dostęp do aplikacji z przeglądarki musimy udostępnić port aplikacji na świat. Pracując lokalnie (bez technologii chmurowej) jesteśmy w stanie zrobić to dwa sposoby
- Stworzenie serwisu jako typ ClusterIP i przeprowadzenia port forwarding
- Stworzenia serwisu jako typ NodePort

Twoim celem jest stworzenie serwisu o nazwie `backend-service` i udostępnić port `8000` by móc wejść z poziomu przeglądarki.

Podpowiedzi:
- W przypadku użycia serwisu o typie `NodePort` podczas konfigurowania portu trzeba dodać pole nodePort jak w przykładzie poniżej.
    ```yaml
    ports:
    - protocol: TCP
      port: 80          # Port jaki chcemy udostępnić wewnątrz
      targetPort: 3000  # Port na którym aplikacja działa
      nodePort: 30000   # Port dostępny poza klastrem jak i do innych węzłów w klastrze
    ```
- Port podany w NodePort musi być w przedziale od `30000-32768`. Niższego bądź większego nie zezwoli utworzyć ze względu na ustawienia domyślne w kubernetesie.
  - Jeżeli chcesz to zrobić na minikubie to musisz jeszcze przeprowadzić tunelowanie, poprzez użycie komendy `minikube service <nazwa serwisu>`

- W przypadku użycia  ClusterIP potrzebny będzie forwarding portów. Polecam z zapoznaniem się z komendą ```kubectl port-foward```

### Utwórz kontroler typu `Deployment` na zastępstwo samodzielnego poda.
W prawdziwym świecie na klastrze chcemy aby nasza aplikacja była obsługiwana przez `Deployment` który jest w stanie z automatu postawić pod'a jeżeli poprzedni który postawił się zepsuje.

- deployment ma mieć nazwę `backend-deployment`
- Korzysta z obrazu aplikacji użytkownika `docentcik` o nazwie `backend` z poprzednich laboratoriów
- posiada labelkę `app:backend`
- udostępnia port `8000`
- Definiuje zmienną środowiskową `DATABASE_URL`

Spróbuj usunąć utworzony przez deployment pod i w ramach ćwiczenia zastanów co się zmieniło. Następnie spróbuj usunąć poda, którego utworzyłeś/aś wcześniej:
```
kubectl get pods
kubectl delete pod <nazwa_poda>
kubectl get pods
```
Na razie requesty do bazy danych nie będą działały ale to naprawione zostanie w kolejnym zadaniu.


### Utwórz kontroler typu `StatefullSet` oraz zdefiniuj do niego Serwis typu `ClusterIP`

Jeżeli decydujemy się w projekcie hostować bazę danych na klastrze kubernetesowym, najlepiej jest użyć StatefullSet'a gdyż nie musimy specjalnie definiować wolumenów. Także w ramach zadania należy zrobić następujące rzeczy:
- Stwórz StatefullSet o nazwie `mongo-database` korzystający z obrazu `mongo`.
  - Dodaj mu selektor szukający label `app:database` oraz określ w template tą samą label.
  - Stwórz żądanie o wolumen w polu  `volumeClaimTemplates` o nazwie `mongo-volume`, który będzie miał dostęp `ReadWriteOnce` tworząc żądanie o 1 Gigabajt pamięci
  - Użyj storage klasy o nazwie `hostpath`
  - Podłącz wolumen do kontenera pod ścieżką `/data/db`
  - Udostępnij port `27017` w kontenerze
- Stwórz serwis o nazwie `mongo-serwis` o typie `ClusterIP` aby udostępniał port `27017` w statefullSecie.
  - Dodaj selektor który będzie mapował po labeli `app:database`
  - Dodaj nazwę serwisu do StatefullSet'a aby każdy z podów trzymanych w k8s miał stabilny DNS.

Przykładowy config z krótkim opisem znajdziesz w [pliku](../materialy-do-czytania/wiedza-użyteczna.md#statetullset)

## Komendy wykonywane w kubernetesie i ich opisy

### Listowanie zasobów

```
kubectl get <nazwa_typu_zasobu> <opcje>
```
Komenda ta zwróci wam listing typu zasobu jaki potrzebujecie, domyślnie dla namespace'a **default**.
#### Flagi które są przydatne
- `--namespace` - przestrzeń nazw z której chcemy zobaczyć zasób
- `--output` - format w jakim zwróci nam komenda wybrane zasoby. Część ze wspieranych opcji: `json|yaml|wide|name|`

#### Przykładowe wywołanie komend
```
kubectl get pods
```
```
kubectl get deployments --namespace aplikacje
```
Wyciąga wszystkie deploymentu w przestrzeni 'aplikacje'

### Szczegóły na temat zasobu
```
kubectl describe <typ_zasobu> <nazwa_zasobu> <opcje>
```
Komenda ta zwraca nam konkretną konfigurację wybranego przez nas zasobu, bądź zestawu zasobów. (informację np z jakiego jest namespace'a, jakie ma przydzielone zasoby, wydarzenia jakie się zdarzyły itd)

#### Przykładowe wywołania
- Zwrócenie konfiguracji podów (będą listowane jeden pod drugim)
```
kubectl describe pod
```
- Zwrócenie konfiguracji konkretnego poda
```
kubectl describe nginx
```

### Usuwanie zasobów w kubernetesie

Usuwamy zasób z kubernetesa. Potrzebujemy wiedzieć jego typ i nazwę, możemy też podać różne opcje

```
kubernetes delete <typ_zasobu> <nazwa_zasobu> <flagi>
```

#### Flagi

- `--all:` Usuwa wszystkie zasoby określonego typu w bieżącej przestrzeni nazw.
- `--namespace lub -n`: Określa przestrzeń nazw, z której mają być usuwane zasoby.
- `--selector lub -l`: Usuwa zasoby, które pasują do określonych selektorów etykiet.
- `--grace-period`: Określa czas (w sekundach), jaki Kubernetes ma czekać przed wymuszeniem usunięcia zasobu. Użycie wartości 0 wymusza natychmiastowe usunięcie.
- `--force`: Używane do wymuszenia usunięcia zasobu, może być potrzebne w niektórych przypadkach, aby natychmiast usunąć zasób bez czekania na jego normalne zamknięcie.

#### Przykładowe wywołania
```
kubectl delete pods --all
```

```
kubectl delete pod my-pod-name --force
```

### Tworzenie zasobów w kubernetesie

#### Tworzenie poda
Tworzymy poda samego w sobie
```
kubectl run <nazwa_poda> [opcje]
```
opcje jakie są używane najczęściej

- `-n --namespace` przestrzeń nazw do której chcemy dodać pod
- `--image` obraz który kontener  ma korzystać
- `--labels` labele jakie mają zostać stworzone. są odzielane przecinkiem `app:backend,type:rest`
- `--port` - port jaki ma zostać przypisany do udostępnienia przez kontener w podzie

#### Z pliku

```
    kubectl create -f [plik.yaml]
```
#### Z linii komend
```
kubectl create <typ_zasobu> <nazwa_zasobu> <flagi>
```


#### Opcje
Dla konkretnych zasobów mogą być dostępne konkretne opcje, podaje się je  po nazwie zasobu wraz z flagami. Opcje defaultowe:
- `--filename lub -f`: Ścieżka do pliku konfiguracyjnego zawierającego definicję zasobu do utworzenia. Można podać wiele plików oddzielając je przecinkami lub używając flagi wielokrotnie.
- `--dry-run`: Symulacja tworzenia zasobu. Przydatne do weryfikacji definicji zasobu bez rzeczywistego tworzenia go w klastrze.
- `--output lub -o`: Określa format wyjściowy polecenia. Przykłady wartości to yaml, json, które pozwalają zobaczyć, co zostanie utworzone, bez rzeczywistego tworzenia zasobu.

W przypadku kiedy nie korzystamy z flagi `-f` można korzystać z tych samych opcji co w przypadku tworzenia poda



#### Przykłady

Tworzenie deploymentu z pliku. Jak może wyglądać przykładowy plik można znaleźć [tutaj](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#creating-a-deployment)
```
kubectl create -f deployment.yaml
```
Tworzenie poda z linii poleceń.

```
kubectl run my-pod --image=nginx
```

Tworzenie namespace'a z linii poleceń
```
kubectl create namespace my-namespace
```


### Kubernetes apply

Jest to alternatywa dla komendy `kubernetes create`. Najważniejsze róznice pomiędzy tymi dwiema komendami, które was będą interesować w czasie labów to:
- `kubectl create` zwróci błąd, jeżeli będziecie chcieli stworzyć zasób o nazwie która już istnieje w danym namespace'ie, a `apply` przejdzie dalej
- `kubectl apply` zezwala na podanie w parametrze -f katalogu gdzie znajdują się wszystkie yaml'e z których chcecie stworzyć aplikację

#### Przykład komendy

```
kubectl apply -f ./
```
Tworzy, bądź aktualizuje zasoby w kubernetesie na bazie wszystkich plików które są w danej ścieżce
```
kubectl apply -f my_deployment.yaml
```
Tworzy bądź aktualizuje zasób zdefiniowany w deployment.yaml
### Dodatkowe komendy

#### Wchodzenie do poda
Czasem chcemy coś sprawdzić w podzie czy się wszystko dobrze skonfigurowało (pliki mają właściwe uprawnienia itd)
```
kubectl exec <nazwa_poda> [opcje] -- [komenda]
```
Częste opcje
- `-i` - tryb interaktywny, możemy wykonywać polecenia w terminalu
- `-t` - przydzielanie terminala
- `-n` - przestrzeń nazw gdzie znajduje się pod
- `-c <nazwa_kontenera>` - kontener na którym chcemy wykonać tą komendę

### Przeglądanie logów

```
kubectl logs <nazwa_poda> [opcje]
```
Przegląda logi w kontenerze. Przykładowe wywołania

```bash

# Pokaż logi w podzie nginx'a
kubectl logs nginx

# Pokaż logi z ostatniej godziny w nginx'ie
kubectl logs --since=1h nginx
```


## Setup Kubernetesa na windows


### Instalacja kubernetesa za pomocą Docker Desktopa
Można iść instrukcją [stąd](https://docs.docker.com/desktop/features/kubernetes/)
Ale generalnie kroki:
1. Po włączeniu Docker desktop przejdź do Ustawień
2. Wybierz z panelu bocznego `Kubernetes`
3. Zaznacz checkox `Enable Kubernetes`
4. Kliknij `Apply & Restart` a potem `Install` by potwierdzić. Następnie zaczekać aż sobie wszystko zainstaluje.
### Instalacja Kubernetesa za pomocą minikube'a

Wystarczy pobrać plik exe i go uruchomić z linku stąd. Są na stronie też przestawione kroki do weryfikacji instalacji. [Link](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download)


### Instalacja kubectl
Instaluje tylko linię komend która komunikuje się z kubernetesem. Polecam wpierw zasetupować kubernetesa
Najprościej jest użyć menagera pakietów `winget` bądź `choco`. Instrukcja jak się pakiet nazywa można wziąć  [stąd](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/#install-kubectl-binary-on-windows-via-direct-download-or-curl)
Choco można wziąć przykładowo [stąd](https://docs.chocolatey.org/en-us/choco/setup/)
Polecam użyć linii komend jako administrator.
Aby zweryfikować instalację wystarczy wykonać komende: `kubectl cluster-info`

### Polecane wtyczki
- polecam zainstalować wtyczki **Kubernetes** i **Yaml** jeżeli korzystasz z VSC