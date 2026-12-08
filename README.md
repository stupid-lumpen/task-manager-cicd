# task-manager-cicd

Учебное REST-приложение (Java 21, Spring Boot 3.5, Maven) для лабораторной работы № 4:
CI-конвейеры на Jenkins и GitHub Actions.

* `mvn -B -ntp clean verify` — сборка, 14 модульных (Surefire) и 11 интеграционных (Failsafe) тестов, отчёт JaCoCo.
* `-DskipUTs=true` — только интеграционные тесты; `-DskipITs=true` — только модульные.
* `Jenkinsfile` — конвейер Jenkins; `.github/workflows/ci.yml` — конвейер GitHub Actions.

API: `/api/tasks` (GET, POST), `/api/tasks/{id}` (GET, DELETE), `/api/tasks/{id}/status|priority` (PATCH).
