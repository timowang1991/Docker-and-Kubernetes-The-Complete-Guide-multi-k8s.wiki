# Secret as a yaml file

## [Official Doc: Use-Case: As container environment variables](https://kubernetes.io/docs/concepts/configuration/secret/#use-case-as-container-environment-variables)

* Create secret file
```
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  USER_NAME: YWRtaW4=
  PASSWORD: MWYyZDFlMmU2N2Rm
```

* Execute
```
kubectl apply -f mysecret.yaml
```

* Use the secret
```
apiVersion: v1
kind: Pod
metadata:
  name: secret-test-pod
spec:
  containers:
    - name: test-container
      image: k8s.gcr.io/busybox
      command: [ "/bin/sh", "-c", "env" ]
      envFrom:
      - secretRef:
          name: mysecret
  restartPolicy: Never
```

* also see medium blogs as reference
  * [Deploying Kubernetes Secrets with CircleCI](https://medium.com/@abhiyerra/deploying-kubernetes-secrets-with-circleci-23c5496a1027): uses python script to generate secret yaml files
  * [[Kubernetes / K8s]機密數據藏起來- Secret| Kubernetes Secrets let you store and manage sensitive information](https://medium.com/k8s%E7%AD%86%E8%A8%98/kubernetes-k8s-%E6%A9%9F%E5%AF%86%E6%95%B8%E6%93%9A%E8%97%8F%E8%B5%B7%E4%BE%86-secret-kubernetes-secrets-let-you-store-and-manage-sensitive-1da06dea6257)