# Build and Deploy voter app in minikube

- Deploy redis

  ```go
   kubectl create deploy  redis --image redis:alpine
  ```
- Expose redis as service

   ```go
   kubectl expose deploy redis --port 6379
   ```

## Build voter-app image

-  To point your terminal to use the docker daemon inside minikube run this:

    ```bash
    eval $(minikube docker-env)
    ```

-  Build voter-app image

   ```go
   docker build . -t voter-app:v1
   ```

- Deploy voter-app

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    creationTimestamp: null
    labels:
        app: voter-app
    name: voter-app
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: voter-app
    template:
        metadata:
        creationTimestamp: null
        labels:
            app: voter-app
        spec:
        containers:
        - image: voter-app:v1
            name: voter-app
            env:
            - name: VOTER_REDIS_ADDR
            value: "redis:6379"
            - name: VOTER_REDIS_PASSWORD
            value: ''
            - name: VOTER_REDIS_DB
            value: "0"
    ```

- Expose voter-app service

   ```go
   kubectl expose deploy voter-app --type NodePort --port 8080
   ```
## Access application

```go
minikube service voter-app
```
