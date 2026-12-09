# Мониторинг VM: Prometheus, Grafana, Node Exporter, cAdvisor (ПР14)

Стек разворачивается на учебной VM `devops-vm` средствами Docker Compose.
Все службы работают в режиме `network_mode: host` и слушают только `127.0.0.1`.

| Файл | Назначение |
|------|------------|
| `compose.yml` | пять сервисов: prometheus, grafana, node-exporter, cadvisor, demo (`monitoring-demo`) и два именованных тома |
| `prometheus.yml` | интервал опроса 15 s, хранение 7 суток / 1 ГБ, три задания: `prometheus`, `node`, `cadvisor` |
| `datasources.yml` | provisioning источника данных Grafana `Prometheus` с фиксированным `uid: prometheus-lab` |
| `dashboard.json` | экспорт дашборда «DevOps VM — Маврин» (классический формат) с пятью панелями: VM CPU, VM RAM, Container CPU, Container RAM, Targets |

| Служба | Порт на VM |
|--------|-----------|
| Prometheus | 127.0.0.1:9090 |
| Grafana | 127.0.0.1:3000 |
| Node Exporter | 127.0.0.1:9100 |
| cAdvisor | 127.0.0.1:18080 |

## Запуск

На VM (нужен rootful Docker с `/var/lib/docker` и Compose V2 ≥ 2.15):

```bash
mkdir -p ~/monitoring && cd ~/monitoring
# скопировать сюда compose.yml, prometheus.yml, datasources.yml
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep -E ':(3000|9090|9100|18080)\b'
curl --fail http://127.0.0.1:9090/-/ready
```

На хосте открыть SSH-туннель (адрес VM — свой Host-only адрес) и оставить терминал открытым:

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.2
```

Prometheus: http://127.0.0.1:9090, Grafana: http://127.0.0.1:3000.
При первом входе в Grafana (`admin` / `admin`) сразу задать новый пароль; пароль в репозиторий не попадает.

Дашборд импортируется через Dashboards → New → Import → `dashboard.json`.
Источник данных выбирать не нужно: панели ссылаются на `uid: prometheus-lab` из `datasources.yml`.

## Остановка

```bash
sudo docker compose down      # контейнеры удаляются, тома с метриками и базой Grafana остаются
```

`sudo docker compose down -v` удалит и тома `devops-monitoring_prometheus-data`, `devops-monitoring_grafana-data`
(история метрик, пароль и дашборды Grafana будут потеряны). Не публиковать порты мониторинга в Интернет.
