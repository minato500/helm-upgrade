# Helm Upgrade failure

Create the cluster setup using the Helm chart

```
helm install my-release ./payment-chart
```

To upgrade app label to the payment-v2 for the new release creates the conflicts

```
helm upgrade my-release ./payment-chart --set appLabel=payment-v2
```

This cause the error: `Error: UPGRADE FAILED: cannot patch Deployment: spec.selector: Invalid value: field is immutable`

When you ran helm upgrade, Helm generated a new YAML manifest where app: payment was replaced with app: payment-v2. Helm then sent a PATCH request to the Kubernetes API to update the running Deployment.Because a Deployment uses the selector to know which Pods belong to it. If Kubernetes allowed you to change the selector on a running Deployment, the Deployment would instantly lose its connection to the existing Pods. Those Pods would keep running forever (orphaned), and the Deployment would spin up new ones, causing chaos. Therefore, Kubernetes hard-codes the spec.selector as strictly immutable (unchangeable) upon creation.

To fix these we need to redesign the Helm chart so that the selector relies on static, permanent labels, while the Pods can still receive dynamic version labels.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: payment-service 
  template:
    metadata:
      labels:
        version: {{ .Values.appLabel }} 
    spec:
      containers:
        - name: app
          image: nginx:{{ .Values.imageTag }}
```

Now install the fixed chart:

```
helm install my-release ./payment-chart --set appLabel=payment
```

Perform the upgrade successfully:

```
helm upgrade my-release ./payment-chart --set appLabel=payment-v2
```

Now it doesnot cause the conflict
