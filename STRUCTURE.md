# Структура проекта

## Корневые директории:

### `/terraform` - Infrastructure as Code
Terraform конфигурации для GCP ресурсов
- `/modules` - переиспользуемые Terraform модули
- `/environments` - конфиги для разных окружений

### `/kubernetes` - Kubernetes манифесты
Базовые K8s ресурсы и Kustomize overlays
- `/base` - базовые манифесты
- `/overlays` - специфичные для окружений

### `/applications` - Приложения
Код и манифесты наших приложений
- `/demo-app` - демо приложение
- `/platform-api` - API платформы
- `/monitoring` - monitoring stack

### `/infrastructure` - Platform components
Инфраструктурные компоненты платформы
- `/argocd` - ArgoCD конфигурация
- `/monitoring` - Grafana, Loki, Prometheus
- `/security` - Vault, policies
- `/networking` - Ingress, certificates
- `/database` - Database configurations

### `/frontend` - Web UI
Next.js frontend приложение
- `/src` - исходный код
- `/public` - статические файлы
- `/components` - React компоненты

### `/docs` - Документация
Вся документация проекта
- `/architecture` - архитектурные диаграммы
- `/runbooks` - операционные runbooks
- `/api` - API документация

### `/scripts` - Automation скрипты
Bash скрипты для автоматизации
- `/setup` - скрипты установки
- `/maintenance` - обслуживание
- `/backup` - backup/restore

### `/.secrets` - Секретные данные (НЕ в Git!)
Пароли, ключи, credentials
- Защищено через .gitignore
- Только локально
