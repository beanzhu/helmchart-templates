# helmchart-templates

统一的 Kubernetes Helm Chart 模板仓库，供 `deploy-server-go` + 云效 Flow 通用 CD 流水线使用。

## 目录结构

```text
.
└── charts/
    └── standard-service/        # 通用微服务模板（Deployment / Service / Ingress / HPA）
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── _helpers.tpl
            ├── deployment.yaml
            ├── service.yaml
            ├── ingress.yaml
            └── hpa.yaml
```

## 与 `deploy` 仓库的配合关系

- 本仓库（`beanzhu/helmchart-templates`）：仅存放**通用 Chart 模板**，由平台运维统一维护。
- Values 仓库（`beanzhu/deploy`）：存放各服务的 `values/<service_name>/<env>-<region>.yaml`，由 `deploy-server-go` 通过 GitHub API 自动合并并提交。
- 在 `deploy-server-go` 中注册服务时，将 `helm_template` 设为 `standard-service`，触发发布时会自动透传 `HELM_TEMPLATE=standard-service`。

## 本地校验

```bash
helm lint charts/standard-service

helm template ops-server-go charts/standard-service \
  -f ../deploy/values/ops-server-go/test-test-stage.yaml \
  --set-string fullnameOverride=ops-server-go \
  --set-string nameOverride=ops-server-go \
  --set-string image.tag=v0.0.17
```
