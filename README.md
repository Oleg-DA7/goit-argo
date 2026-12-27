# goit-argo — GitOps-репозиторій для Argo CD

Kubernetes-маніфести, які Argo CD автоматично синхронізує з EKS-кластером.

## Як це працює

Argo CD ApplicationSet (Git directory generator) відстежує шлях `namespace/*`:
кожна папка `namespace/<name>` → окремий Argo CD Application `<name>`,
який деплоїть усі маніфести папки в namespace `<name>`.

```
goit-argo
├── namespace
│   ├── application            → Application "application"
│   │   ├── ns.yaml            #   Namespace application
│   │   └── demo-nginx.yaml    #   Deployment (2 репліки nginx:1.27-alpine) + Service
│   └── infra-tools            → Application "infra-tools"
│       └── ns.yaml            #   Namespace infra-tools (Argo CD; Prune/Delete=false)
└── README.md
```

## Як додати застосунок

1. Створити папку `namespace/<новий-namespace>/` з маніфестами (або додати файл в існуючу).
2. `git commit` + `git push` у гілку `main`.
3. Протягом ~1 хв ApplicationSet створить Application, а Argo CD задеплоїть ресурси
   (`timeout.reconciliation: 60s`, sync policy: automated, prune, selfHeal).

Видалення файлу з Git → ресурс видаляється з кластера (prune).
Ручна зміна в кластері (`kubectl edit/scale`) → відкочується до стану з Git (selfHeal).

Інфраструктура (EKS + Argo CD через Terraform): https://github.com/Oleg-DA7/eks-vpc-cluster/tree/lesson-7
