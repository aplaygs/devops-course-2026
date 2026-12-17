# Мониторинг devops-vm

Учебный стенд Ubuntu, rootful Docker, Compose ≥ 2.15. cAdvisor использует привилегированный режим и сокет Docker. Запускайте только на выделенной учебной VM.

Скопируйте три YAML-файла в ~/monitoring на VM. Из этого каталога выполните:

```sh
docker compose config -q
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:9090/-/ready
```

На управляющем узле с настроенным SSH-алиасом:

```sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:19090:127.0.0.1:9090 -L 127.0.0.1:13000:127.0.0.1:3000 devops
```

Проверьте три источника UP на http://127.0.0.1:19090/targets. В Grafana на http://127.0.0.1:13000 при первом входе смените пароль администратора. Импортируйте dashboard.json через Dashboards → New → Import. Источник prometheus-lab создаётся автоматически. Для rate подождите минуту.

После демонстрации выполните на VM `docker compose down` без удаления томов и завершите туннель Ctrl+C. История доступна до семи суток с ограничением блоков в 1 ГБ.
