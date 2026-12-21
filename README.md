# devops-course-2026

Чтобы заупстить системы мониторинга необходимо установить образы для Docker
```bash
sudo docker pull prom/prometheus:v3.13.5

sudo docker pull grafana/grafana:13.2.4-ubuntu

sudo docker pull quay.io/prometheus/node-exporter:v1.10.2

sudo docker pull ghcr.io/google/cadvisor:v0.60.4

sudo docker pull python:3.12-slim
```
После проверяем конфигурации и запускаем стек
```bash
sudo docker compose config -q

sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \

  prometheus check config /etc/prometheus/prometheus.yml

sudo docker compose up -d

sudo docker compose ps
```
Для начала работы с Grafana войдите с под 
login: admin
password: admin

