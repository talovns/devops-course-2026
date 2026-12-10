# DevOps Monitoring

Практическая работа № 14.
Мониторинг виртуальной машины и Docker-контейнеров.

## Компоненты

- Prometheus — сбор и хранение метрик.
- Grafana — визуализация метрик.
- Node Exporter — метрики виртуальной машины.
- cAdvisor — метрики Docker-контейнеров.
- monitoring-demo — контейнер для нагрузочного эксперимента.

## Запуск

sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps

## Доступ

Prometheus: 127.0.0.1:9090
Grafana: 127.0.0.1:3000

Доступ с управляющего компьютера через SSH-туннель.

## Дашборд

Файл dashboard.json содержит пять панелей Grafana.
Источник данных: prometheus-lab.

## Остановка

sudo docker compose down

Именованные тома сохраняют историю метрик
и настройки Grafana.
