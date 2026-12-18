# Мониторинг учебной VM

На Linux-VM выполните `sudo docker compose config -q`, затем
`sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml`
и `sudo docker compose up -d`. Откройте Prometheus и Grafana через SSH-туннель
на портах 9090 и 3000. В Grafana импортируйте dashboard.json с источником prometheus-lab.

После одной минуты сбора выполните двухминутный эксперимент.

```bash
sudo docker compose exec -T -d demo python -c '
import time
buf = bytearray(64 * 1024 * 1024)
for i in range(0, len(buf), 4096):
    buf[i] = 1
end = time.monotonic() + 120
while time.monotonic() < end:
    pass
'
sudo docker stats --no-stream monitoring-demo
```

Сравните VM CPU, VM RAM, Container CPU и Container RAM до, во время и после нагрузки.
Проверьте переход Targets 1 → 0 → 1 командами `sudo docker compose stop node-exporter`
и `sudo docker compose start node-exporter`, дождитесь двух опросов между шагами.
Пересоздайте стек через `down` и `up -d` и проверьте историю и дашборд.
Именованные тома сохраняют метрики Prometheus и настройки Grafana.
