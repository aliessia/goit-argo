Структура репозиторію

goit-argo
├── namespaces
│   ├── application
│   │   ├── ns.yaml
│   │   └── nginx.yaml
│   └── infra-tools
│       └── ns.yaml
└── application
    └── app.yaml

1. Розгортання ArgoCD

ArgoCD розгорнуто в кластері EKS за допомогою Terraform як Helm-реліз у namespace infra-tools.
Після встановлення ArgoCD поди мають відображатися командою:

kubectl get pods -n infra-tools

2. ArgoCD Application

Файл application/app.yaml містить опис ArgoCD Application, який вказує ArgoCD:

де знаходиться Git-репозиторій (repoURL),

яку директорію застосунку потрібно синхронізувати (path),

у який namespace виконувати деплой (application),

що необхідно автоматично створювати namespace,

що ввімкнена автоматична синхронізація (prune, selfHeal).

Після застосування:

kubectl apply -f application/app.yaml -n infra-tools
kubectl get applications -n infra-tools


ArgoCD автоматично створює namespace application та деплоїть workload.

3. Перевірка розгортання застосунку

Перевірка створених pod:

kubectl get pods -n application


Перевірка сервісу:

kubectl get svc -n application

4. Доступ до NGINX

За допомогою порт-форвардингу:

kubectl port-forward svc/nginx-demo -n application 8080:80


Доступ до сервісу:

http://localhost:8080