# Microservices_project_using_Helm
its actual we use here microservices and how look like company env 

with ues helm chart and how to manage multiple company env here like 

dev qa and stage (or we can add uat and production also) 


helm-project/
│
├── order-service/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│
├── payment-service/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│
└── environments/
    ├── dev/
    │   ├── order-values.yaml
    │   └── payment-values.yaml
    │
    ├── qa/
    │   ├── order-values.yaml
    │   └── payment-values.yaml
    │
    └── uat/
        ├── order-values.yaml
        └── payment-values.yaml
