[← Облака и инфраструктура как код](19-cloud.md) · [Карта](../README.md) · [Наблюдаемость и Blue Team →](21-monitoring.md)

# 20. Kubernetes и политики доступа

Инфраструктура · Недели 46–47 · 50 ч при интенсивном темпе

Namespace группирует объекты, но сам по себе не задаёт сетевую изоляцию. Политики соединений действуют при поддержке сетевым компонентом кластера. Проверяй поведение на учебных сервисах.

## Что изучать по порядку

1. Pod, Deployment, Service, Ingress, ConfigMap, Secret, Helm, etcd.
2. ServiceAccount, Role, RoleBinding, Pod Security Standards, securityContext.
3. NetworkPolicy, ResourceQuota, LimitRange, admission, Kyverno, Gatekeeper, audit.

## Практика

1. Размести на схеме frontend, API и БД в локальном кластере. Укажи разрешённые соединения и DNS.
2. Подготовь манифест приложения без административных прав с requests и limits. Объясни назначение каждого поля.
3. На Minikube с поддержкой NetworkPolicy проверь разрешённый поток и изоляцию по тестовым правилам. При работе на бумаге пометь поведение как непроверенное.

**Что сохранить** — манифест и таблица ожидаемых и фактических соединений.

## Самопроверка

- [ ] Различаешь полномочия к API Kubernetes и сетевой доступ к приложению. Известно, где обеспечивается каждая гарантия.
- [ ] Могу без подсказки ответить на вопрос «Когда одному приложению вообще не нужен токен ServiceAccount?»
- [ ] В [отчёте](../TEMPLATES.md) указаны условия, наблюдение и границы вывода.

## Материалы

Начни с [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/). Остальные источники открывай по мере выполнения упражнения.

- [Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
- [Minikube](https://minikube.sigs.k8s.io/docs/)

[Календарь](../PLAN.md) · [Отметить прогресс в своей копии](../PROGRESS.md)

[← Облака и инфраструктура как код](19-cloud.md) · [Карта](../README.md) · [Наблюдаемость и Blue Team →](21-monitoring.md)
