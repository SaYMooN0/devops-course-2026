# Мониторинг учебной ВМ

На Ubuntu VM с Docker Engine и Compose выполните `sudo docker compose config -q`, затем `sudo docker compose up -d`. Grafana слушает `127.0.0.1:3000`, Prometheus — `127.0.0.1:9090`. Открывайте их с хоста через SSH-туннель. При первом входе в Grafana смените начальный пароль.

Импортируйте `dashboard.json`. Он использует источник `prometheus-lab`, подключённый через provisioning. В Prometheus проверьте три строки `up` для `prometheus`, `node` и `cadvisor`. Контейнер `monitoring-demo` используется для ограниченного нагрузочного эксперимента.

`sudo docker compose down` останавливает стек. Именованные тома сохраняют историю Prometheus и настройки Grafana.
