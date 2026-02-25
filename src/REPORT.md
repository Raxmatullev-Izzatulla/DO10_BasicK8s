<h1>Part 1. Использование готового манифеста</h1>

<br>1) Запустить окружение Kubernetes с памятью 4 GB.

<img src="./images/start4096kubernet.png">

<br>2) Применить манифест из директории ```/src/example``` к созданному окружению Kubernetes.

<img src="./images/readymanifestusing.png">

<br>3) Запустить стандартную панель управления Kubernetes с помощью команды ```minikube dashboard```

<br>У меня есть и запуск с терминала

<img src="./images/terminalrunningkubernetes.png">

<br>А так же в браузере

<img src="./images/dashboardkuberneteslocal.png">

<br>4) Прокинуть туннели для доступа к развернутым сервисам с помощью команды ```minikube service list```

<img src="./images/checkingservicelist.png">

<br>5) Удостовериться в работоспособности развернутого приложения, открыв в браузере страницу приложения (сервис apache).

<img src="./images/apacheservicechecking.png">

<h1>Part 2. Написание собственного манифеста</h1>

<br>1) Написать собственные yml-файлы манифестов для приложения из первого проекта (/src/services), реализующие следующее:

<br><li>карту конфигурации со значениями хостов БД и сервисов,</li>
<br><li>секреты с паролем и логином к БД и ключами межсервисной авторизации (их можно найти в файлах application.properties),</li>
<br><li>поды и сервисы для всех модулей приложения: postgres, rabbitmq и 7 сервисов приложения. Для всех сервисов нужно использовать единственную реплику.</li>

<img src="./images/mymanifests.png">

<br>2) Запустить приложение путем последовательного применения манифестов командой kubectl apply -f <манифест>.yaml.

<img src="./images/applyprocess.png">

<br>3) Проверить статус созданных объектов (секреты, конфигурационная карта, поды и сервисы) в кластере с помощью команд ```kubectl get <тип_объекта> <имя_объекта>``` и ```kubectl describe <тип_объекта> <имя_объекта>```. Результат отобразить в отчете.

<img src="./images/viewofpods.png">

<img src="./images/infofallpods.png">

<img src="./images/appsecret.png">

<br>4) Проверить наличие правильных значений секретов, применив, например, команду ```kubectl get secret my-secret -o jsonpath='{.data.password}' | base64 --decode``` для декодирования секрета.

<img src="./images/appsecretinterminalecoding.png">

<br>5) Проверить логи приложения, запущенного в кластере, командой kubectl logs <имя_контейнера>. Скриншот отобразить в отчете.

<img src="./images/containerlogs.png">

<br>6) Прокинуть туннели для доступа к gateway service и session service.

<img src="./images/portforward8081.png">

<img src="./images/portforward8087.png">

<br>7) Запустить функциональные тесты Postman и удостовериться в работоспособности приложения.

<img src="./images/url8081.png">

<img src="./images/url8087.png">

<br>8) Запустить стандартную панель управления Kubernetes с помощью команды minikube dashboard. Отобразить в отчете следующую информацию в виде скриншотов с дашборда: текущее состояние узлов кластера, список запущенных Pod, а также другие метрики, такие как загрузка ЦП и память, логи Pod, конфигурации и секреты.

<br>Кластер Nodes

<img src="./images/nodespanel.png">

<br>Лист запущеных Pods

<img src="./images/myservicesdashboard.png">

<br>Панель Services

<img src="./images/servicespanel.png">

<br>Панель Secret

<img src="./images/secretspanel.png">

<br>9) Обновить приложение (добавив новую зависимость в pom-файл) и пересобрать его со следующими стратегиями развертывания (замерить время переразвертывания приложения для каждого случая и отметить результаты в отчете):

```bash
kubectl apply -f booking-deployment.yml
```

<br><li>Recreate</li>

<br> Session before recreate

<img src="./images/sessionbeforerecreate.png">

<br> Session after recreate

<img src="./images/sessionafterrecreate.png">

<br>Тут короче изменился id контейнера и при изменении он будет не доступен ну сервис.

<br><li>Rolling</li>

<br> Session before rolling

<img src="./images/sessionbeforerolling.png">

<br> Session after rolling

<img src="./images/sessionafterrolling.png">

<br>Тут короче изменился id контейнера, но при изменении он будет доступен.