### Setting up Kubernetes
+ Install **microk8s**
    - In Linux follow [this tutorial](https://microk8s.io/docs/getting-started)
    - In other OS follow any of the [relevant tutorials](https://microk8s.io/docs/install-alternatives)
+ **Tip:** Export your current configuration (aka. *kubeconfig*) to a file (e.g. `microk8s-config`). You can refer to this file when asked for authentication tokens (e.g. when accessing the dashboard). \
`microk8s kubectl config view --raw > ~/.kube/microk8s-config`

### Push StarExec container image to a registry
+ Unless stated otherwise you can assume uploaded StarExec images (among related others) to exist in this [public AWS-ECR registry](https://gallery.ecr.aws/o3t8t9c0/)
+ The URI of the latest working StarExec image is thus: `public.ecr.aws/o3t8t9c0/starexec:latest`
+ To upload a new (version of) StarExec image follow the instructions in the corresponding [Wiki page](Publishing-Container-Images)


### Deploy StarExec using Kubernetes

#### All-at-once 'smoke test' deployment
You can deploy everything at once (in particular if you have not done so already). See next section for explanations.
```bash
microk8s kubectl apply -f pvc.yaml
microk8s kubectl apply -f deployment.yaml
microk8s kubectl apply -f service.yaml
microk8s kubectl apply -f ingress.yaml
```

#### Step by step deployment
+ Storage Volumes: create the corresponding [persistent volume claims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) (only if they don't exist already!) \
 `microk8s kubectl apply -f pvc.yaml`
The corresponding file `pvc.yaml` is shown below for convenience:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: star-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pro-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: sandbox-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```
+ Deployment: create the corresponding [deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) \
 `microk8s kubectl apply -f deployment.yaml`
The corresponding file `deployment.yaml` is shown below for convenience:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: volume-init-script
data:
  init.sh: |
    #!/bin/bash
    directories=("/var/lib/mysql" "/home/starexec" "/home/sandbox" "/project")
    for dir in "${directories[@]}"; do
    if [ "$(ls -A ${dir}-init)" ]; then
        echo "Volume ${dir} is already initialized."
    else
        echo "Volume ${dir} is empty. Copying data."
        cp -a ${dir}/. ${dir}-init/
    fi
    done
    exit 0
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: starexec-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: starexec
  template:
    metadata:
      labels:
        app: starexec
    spec:
      initContainers:
      - name: init-volume
        image: public.ecr.aws/o3t8t9c0/starexec:latest
        command: ["/bin/bash", "/etc/scripts/init.sh"]
        volumeMounts:
        - name: scripts
          mountPath: /etc/scripts
        - name: vol-db
          mountPath: /var/lib/mysql-init
        - name: vol-star
          mountPath: /home/starexec-init
        - name: vol-pro
          mountPath: /project-init
        - name: vol-sandbox
          mountPath: /home/sandbox-init
      containers:
      - name: starexec
        image: public.ecr.aws/o3t8t9c0/starexec:latest
        ports:
        - containerPort: 80
        - containerPort: 443
        volumeMounts:
        - name: vol-db
          mountPath: /var/lib/mysql
        - name: vol-star
          mountPath: /home/starexec
        - name: vol-pro
          mountPath: /project
        - name: vol-sandbox
          mountPath: /home/sandbox
      volumes:
      - name: scripts
        configMap:
          name: volume-init-script
      - name: vol-db
        persistentVolumeClaim:
          claimName: db-claim
      - name: vol-star
        persistentVolumeClaim:
          claimName: star-claim
      - name: vol-pro
        persistentVolumeClaim:
          claimName: pro-claim
      - name: vol-sandbox
        persistentVolumeClaim:
          claimName: sandbox-claim
```
+ Service
+ Ingress
