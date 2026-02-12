# k8s-utils-ds

## Test

```
helm template k8s-utils-ds . --values values.yaml --debug
```

## Install and Upgrade
```
helm -n default upgrade -i k8s-utils-ds . --create-namespace --values values.yaml --wait --dry-run="server" --debug
helm -n default upgrade -i k8s-utils-ds . --create-namespace --values values.yaml --timeout=5m --atomic --debug
```
