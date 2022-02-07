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

* also see medium blog ([Deploying Kubernetes Secrets with CircleCI](https://medium.com/@abhiyerra/deploying-kubernetes-secrets-with-circleci-23c5496a1027)) that uses python