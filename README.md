# Оркестрация. Kubernetes

## 1. Жұмыстың мақсаты

Контейнерлерді оркестрациялау принциптерін меңгеру, Kubernetes архитектурасын зерттеу және Nginx веб-серверін Kubernetes кластерінде орналастыру.

## 2. Оркестрация дегеніміз не?

Оркестрация — контейнерлік қосымшаларды орналастыруды, басқаруды, масштабтауды және қалпына келтіруді автоматтандыру процесі. Контейнерлер саны артқан кезде оларды қолмен басқару қиынға соғады. Оркестрация осы мәселені шешеді.

Негізгі мүмкіндіктері:

- Контейнерлерді автоматты орналастыру;
- Жүктемені бөлу;
- Қосымшаларды масштабтау;
- Істен шыққан контейнерлерді қалпына келтіру;
- Қосымшаларды кезең-кезеңімен жаңарту;
- Ресурстарды тиімді пайдалану.

## 3. Kubernetes дегеніміз не?

Kubernetes (K8s) — контейнерлік қосымшаларды басқаруға арналған ашық бастапқы кодты оркестрация платформасы. Алғашында Google компаниясында әзірленген, қазіргі уақытта CNCF жобасы болып табылады.

Kubernetes пайдаланушы көрсеткен қажетті күйді (desired state) сақтауға тырысады. Мысалы, үш Pod жұмыс істеуі қажет болса, олардың бірі жойылған кезде контроллер жаңа Pod жасайды.

## 4. Kubernetes архитектурасы

``` mermaid
flowchart TD
    U[kubectl] --> A[kube-apiserver]
    A <--> E[etcd]
    S[kube-scheduler] <--> A
    C[kube-controller-manager] <--> A
    A <--> K1[kubelet: Worker Node 1]
    A <--> K2[kubelet: Worker Node 2]
    K1 --> P1[Pod]
    K2 --> P2[Pod]
```

### Control Plane — басқару бөлігі

| Компонент               | Қызметі                                      |
|-------------------------|----------------------------------------------|
| kube-apiserver          | Kubernetes API сұраныстарын қабылдайды       |
| etcd                    | Кластердің күйі мен конфигурациясын сақтайды |
| kube-scheduler          | Pod үшін қолайлы Node таңдайды               |
| kube-controller-manager | Нақты күйді қажетті күйге сәйкестендіреді    |

### Worker Node — жұмыс түйіні

| Компонент         | Қызметі                                                                           |
|-------------------|-----------------------------------------------------------------------------------|
| kubelet           | Түйіндегі Pod жұмысын бақылайды                                                   |
| Container Runtime | Контейнерлерді іске қосады, мысалы containerd                                     |
| kube-proxy        | Қолданылатын желілік іске асыруға байланысты Service трафигін бағыттауға қатысады |

## 5. Негізгі объектілер

| Объект           | Анықтамасы                                                          |
|------------------|---------------------------------------------------------------------|
| Cluster          | Басқару және жұмыс түйіндерінің жиынтығы                            |
| Node             | Контейнерлер орындалатын физикалық немесе виртуалды машина          |
| Pod              | Бір немесе бірнеше контейнерден тұратын ең кіші орналастыру бірлігі |
| Deployment       | Pod көшірмелерін және жаңартуларын басқарады                        |
| ReplicaSet       | Pod көшірмелерінің қажетті санын сақтайды                           |
| Service          | Pod тобына тұрақты желілік қолжетімділік береді                     |
| Namespace        | Кластер ресурстарын логикалық топтарға бөледі                       |
| ConfigMap        | Құпия емес конфигурацияны сақтайды                                  |
| Secret           | Құпия деректерді сақтауға арналған объект                           |
| Ingress          | HTTP/HTTPS трафигін бағыттау ережелерін анықтайды; контроллер қажет |
| PersistentVolume | Тұрақты сақтау ресурсын сипаттайды                                  |

## 6. Docker және Kubernetes айырмашылығы

| Сипаттама       | Docker                                                  | Kubernetes                                            |
|-----------------|---------------------------------------------------------|-------------------------------------------------------|
| Негізгі мақсаты | Контейнер бейнелерін құру және контейнерлерді іске қосу | Контейнерлік қосымшаларды кластерде басқару           |
| Масштабтау      | Docker Engine-де көбіне қолмен                          | Қолмен немесе автоматты түрде                         |
| Қалпына келтіру | Қайта іске қосу саясаты                                 | Контроллерлер арқылы Pod көшірмелерін қалпына келтіру |
| Жүктемені бөлу  | Қосымша құралдар немесе Swarm арқылы                    | Service арқылы                                        |

Docker және Kubernetes бірін-бірі толықтыра алады. Kubernetes Docker арқылы жасалған OCI-үйлесімді бейнелерді containerd сияқты CRI-үйлесімді runtime көмегімен іске қоса алады.

## 7. Практикалық жұмыс: Windows жүйесінде Minikube арқылы Kubernetes іске қосу

### 7.1. Қажетті құралдар

- Windows 10/11 және аппараттық виртуализация;
- Docker Desktop (Linux containers режимі);
- Minikube;
- kubectl;
- PowerShell.

Docker Desktop орнатылып, іске қосылған болуы керек. Winget қолжетімді болса, PowerShell арқылы:

``` powershell
winget install -e --id Kubernetes.kubectl
winget install -e --id Kubernetes.minikube
```

Терминалды қайта ашып, құралдарды тексеру:

``` powershell
docker version
kubectl version --client
minikube version
```

### 7.2. Кластерді іске қосу

``` powershell
minikube start --driver=docker
kubectl get nodes
kubectl cluster-info
```

Күтілетін нәтиже: minikube түйінінің күйі `Ready` болады.

### 7.3. Deployment құру

`deployment.yaml` атты файл жасап, келесі конфигурацияны енгізіңіз:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```

``` powershell
kubectl apply -f deployment.yaml
kubectl rollout status deployment/nginx-deployment
kubectl get deployments
kubectl get pods -o wide
```

`replicas: 2` — екі Pod көшірмесін құру талабын білдіреді. `selector` және `labels` Deployment пен Pod арасындағы байланысты анықтайды.

### 7.4. Service құру

`service.yaml` файлы:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

``` powershell
kubectl apply -f service.yaml
kubectl get services
kubectl port-forward service/nginx-service 8080:80
```

Браузерде <http://localhost:8080> адресін ашыңыз. Nginx бастапқы беті көрсетілуі тиіс. Port-forward командасы орындалып тұрған терминалды ашық қалдырыңыз. Тоқтату үшін Ctrl+C басыңыз.

### 7.5. Масштабтау

``` powershell
kubectl scale deployment nginx-deployment --replicas=3
kubectl get pods
```

Күтілетін нәтиже: үш Pod іске қосылады. Бұл көлденең масштабтау деп аталады. YAML файлында екі көшірме көрсетілгендіктен, оны қайта қолданғанда көшірме саны қайтадан екіге өзгеруі мүмкін.

### 7.6. Автоматты қалпына келтіруді тексеру

``` powershell
kubectl get pods
kubectl delete pod <POD_NAME>
kubectl get pods -w
```

`<POD_NAME>` орнына нақты Pod атауын енгізіңіз. Deployment контроллері жойылған Pod орнына жаңа Pod құруы тиіс. Бақылауды Ctrl+C арқылы тоқтатуға болады.

### 7.7. Журналдар және диагностика

``` powershell
kubectl logs deployment/nginx-deployment
kubectl describe deployment nginx-deployment
kubectl get events --sort-by=.metadata.creationTimestamp
```

### 7.8. Ресурстарды жою

``` powershell
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
minikube stop
```

Кластерді толық жою қажет болса ғана `minikube delete` командасын орындаңыз.

## 8. Негізгі kubectl командалары

| Команда                                | Қызметі                            |
|----------------------------------------|------------------------------------|
| `kubectl get nodes`                    | Түйіндерді көрсету                 |
| `kubectl get pods`                     | Pod тізімін көрсету                |
| `kubectl get svc`                      | Service тізімін көрсету            |
| `kubectl get deployments`              | Deployment тізімін көрсету         |
| `kubectl apply -f file.yaml`           | Конфигурацияны қолдану             |
| `kubectl describe pod NAME`            | Pod туралы толық ақпарат           |
| `kubectl logs NAME`                    | Pod журналын оқу                   |
| `kubectl exec -it NAME -- sh`          | Контейнер терминалына кіру         |
| `kubectl delete pod NAME`              | Pod жою                            |
| `kubectl rollout undo deployment/NAME` | Алдыңғы Deployment нұсқасына қайту |

## 9. Kubernetes қауіпсіздігі

- **RBAC:** пайдаланушылар мен сервистік аккаунттардың құқықтарын шектеу.
- **NetworkPolicy:** қолдайтын желілік плагин арқылы Pod арасындағы трафикті шектеу.
- **Secret:** құпия деректерді Git репозиторийіне ашық түрде жүктемеу. Base64 шифрлау емес; etcd деректерін шифрлауды бөлек баптау қажет.
- **Pod Security Standards:** қауіпті контейнер конфигурацияларын шектеу.
- **Image scanning:** контейнер бейнелерін осалдықтарға тексеру.
- **Resource limits:** процессор мен жедел жадты тұтынуды шектеу.
- **Audit logging:** API әрекеттерін тіркеу және бақылау.
- **TLS:** желі арқылы берілетін деректерді қорғау.

Бұл Nginx мысалы оқу мақсатында берілген, өндірістік орта үшін қосымша қауіпсіздік баптаулары қажет.

## 10. Артықшылықтары мен кемшіліктері

| Артықшылықтары       | Кемшіліктері                                       |
|----------------------|----------------------------------------------------|
| Автоматтандыру       | Баптаудың күрделілігі                              |
| Масштабтау           | Қосымша ресурстарды қажет етеді                    |
| Ақауға төзімділік    | Үйренуге уақыт қажет                               |
| Жаңартуларды басқару | Қауіпсіздік пен мониторингті тұрақты бақылау қажет |

## 11. Қорытынды

Kubernetes контейнерлік қосымшаларды басқаруды автоматтандыратын маңызды технология болып табылады. Deployment, Pod және Service объектілері арқылы қосымшаны орналастыруға, желіге қосуға және масштабтауға болады. Практикалық мысал Kubernetes кластерінде Nginx веб-серверін іске қосу және автоматты қалпына келтіру механизмін тексеру жолдарын көрсетеді. Нақты нәтижелер командалар пайдаланушының ортасында орындалғаннан кейін анықталады.

## 12. Пайдаланылған әдебиеттер

1.  [Kubernetes ресми құжаттамасы](https://kubernetes.io/docs/)
2.  [Kubernetes архитектурасы](https://kubernetes.io/docs/concepts/architecture/)
3.  [Minikube құжаттамасы](https://minikube.sigs.k8s.io/docs/start/)
4.  [Docker құжаттамасы](https://docs.docker.com/)
5.  [Kubernetes қауіпсіздігі](https://kubernetes.io/docs/concepts/security/)
