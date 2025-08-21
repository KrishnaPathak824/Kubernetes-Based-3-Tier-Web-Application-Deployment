### Workfloow of the assignment

```mermaid
graph TB
    User[User] --> MetalLB[MetalLB LoadBalancer]
    MetalLB --> Ingress[NGINX Ingress]

    Ingress --> |"/"| Frontend[Frontend Service]
    Ingress --> |"/api/users"| Backend1[Backend1 Service]
    Ingress --> |"/api/blogs,/api/comments"| Backend2[Backend2 Service]

    Frontend --> FrontendPod[React App]
    Backend1 --> Backend1Pod[Node.js API]
    Backend2 --> Backend2Pod[Node.js API]

    Backend1Pod --> DB[PostgreSQL]
    Backend2Pod --> DB

    subgraph "dev namespace"
        Frontend
        Backend1
        Backend2
        FrontendPod
        Backend1Pod
        Backend2Pod
        DB
    end
```

### 1. Deploy nginx ingress controller

**_Answer:_**

- **HELM** is a package manager for Kubernetes that helps you define, install, and manage Kubernetes applications.

- Installed the script to install helm on my local machine and ran the script to install helm.

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

![alt text](image-2.png)

- There was issue of path while installing helm, so I added the path to my bash profile.

```bash
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bash_profile
```

![alt text](image.png)

- Added the helm repository for nginx ingress controller.

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

![alt text](image-3.png)

- Installed the nginx ingress controller using helm in the ingress-nginx namespace.

```bash
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.publishService.enabled=true
```

![alt text](image-4.png)

- Edited the kube-proxy to make StrictARP to true
  to make the IPs it assigns to LoadBalancer services reachable on the local network

```bash
kubectl edit configmap -n kube-system kube-proxy
```

```bash
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "ipvs"
ipvs:
  strictARP: true
```

- MetalLB is a load-balancer implementation for bare-metal Kubernetes clusters that allows you to expose services to ingress controller and other services.
- Deployed MetalLB.

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/main/config/manifests/metallb-native.yaml
```

![alt text](image-5.png)

- The services and pods of the metallb-system namespace should be in the `metallb-system` namespace.

```bash
kubectl get svc -n metallb-system
```

```bash
kubectl get pods -n metallb-system
```

![alt text](image-6.png)

- Created a ip address pool so that the metallb can assign IPs to the ingress controller.

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.213.240-192.168.213.250
```

- Created a layer 2 advertisement to advertise the IP address pool so that the IPs can be used by the ingress controller.

```yaml
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default
  namespace: metallb-system
spec:
  ipAddressPools:
    - default-pool
```

- Applied the IP address pool and layer 2 advertisement.

![alt text](image-7.png)

- The service nginx-ingress-controller should be in the `ingress-nginx` namespace and should have an external IP assigned by MetalLB.

```bash
kubectl get svc -n ingress-nginx
```

![alt text](image-19.png)

- Created a deployment for the nginx application.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
```

- Created a service to expose the nginx deployment.

```yaml
apiVersion: v1
kind: Service
metadata:
name: nginx-service
spec:
selector:
app: nginx
ports: - protocol: TCP
port: 80
targetPort: 80
```

- Created an ingress resource to expose the nginx service using the ingress controller.

- The ingress class name is set to `nginx` which is the name of the ingress controller.

- The host is set to `krishna.example.com`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: nginx-ingress
annotations:
nginx.ingress.kubernetes.io/rewrite-target: /
spec:
ingressClassName: nginx
rules: - host: krishna.example.com
http:
paths: - path: /
pathType: Prefix
backend:
service:
name: nginx-service
port:
number: 80
```

- Applied deployment, service, and ingress resources.

- Curl command to test the ingress controller and nginx service and the service was accessible using the IP address assigned by MetalLB.

```bash
curl -H "host: krishna.example.com" 192.168.213.240
```

![alt text](image-17.png)

- The host name `krishna.example.com` was added to the host file of the windows to resolve the IP address assigned by MetalLB.

![alt text](image-18.png)

- Then the nginx service was accessible using the host name `krishna.example.com` in the browser.

![alt text](image-8.png)

### 2. Create 3 tier application deployment configuration file using helm

**_Answer:_**

- Created a namespace for the 3-tier application `dev`.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

- Created a config-map resource for all the services in the 3-tier application.

- For the backend services, I created two config maps `backend1-config` and `backend2-config` and added the port, database client, node environment, and client URL.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
name: backend1-config
namespace: dev
data:
PORT: "3000"
DB_CLIENT: pg
NODE_ENV: local
CLIENT_URL: http://krishna-app.com

---
apiVersion: v1
kind: ConfigMap
metadata:
name: backend2-config
namespace: dev
data:
PORT: "3001"
DB_CLIENT: pg
NODE_ENV: local
CLIENT_URL: http://krishna-app.com
```

- For the frontend service, I created a config map `frontend-config` and added the api URLs and the Clerk publishable key.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
name: frontend-config
namespace: dev
data:
VITE_CLERK_PUBLISHABLE_KEY: pk_test_cmVndWxhci1zYXR5ci0zMS5jbGVyay5hY2NvdW50cy5kZXYk
VITE_API_URL_1: http://krishna-app.com
VITE_API_URL_2: http://krishna-app.com
```

- Created a secret resource for the database credentials and the backend service credentials.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: dev
type: Opaque
stringData:
  POSTGRES_USER: krishna
  POSTGRES_PASSWORD: "hellosaurav"
  POSTGRES_DB: fellowship

---
apiVersion: v1
kind: Secret
metadata:
  name: backend-secret
  namespace: dev
type: Opaque
stringData:
  CLERK_PUBLISHABLE_KEY: pk_test_cmVndWxhci1zYXR5ci0zMS5jbGVyay5hY2NvdW50cy5kZXYk
  CLERK_SECRET_KEY: sk_test_tFTEZn6QogIWeBc8XBLVt4juxAIEXzz2Coyg9Dc6Mv
  DB_HOST: postgres
  DB_USER: krishna
  DB_PASSWORD: hellosaurav
  DB_NAME: fellowship
```

- Created a deployment resource for the backend service `backend1` and `backend2`.

- The deployments use the config maps and secrets created earlier to set the environment variables for the containers.

- The deployment is used to match the label and manage the pods with `app: backend1` and `app: backend2` respectively.

- It uses the images `jhinga/backend1:latest` and `jhinga/backend2:latest` i have created and pushed to Docker Hub.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend1
  namespace: dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend1
  template:
    metadata:
      labels:
        app: backend1
    spec:
      containers:
        - name: backend1
          image: jhinga/backend1:latest
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: backend1-config
            - secretRef:
                name: backend-secret
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend2
  namespace: dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend2
  template:
    metadata:
      labels:
        app: backend2
    spec:
      containers:
        - name: backend2
          image: jhinga/backend2:latest
          ports:
            - containerPort: 3001
          envFrom:
            - configMapRef:
                name: backend2-config
            - secretRef:
                name: backend-secret
```

- Created a deployment resource for the frontend service where it uses the config map created to set the environment variables for the container.

- It uses my frontend image which was pushed to Docker Hub.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
  namespace: dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: jhinga/frontend:v69.69.69
          ports:
            - containerPort: 80
          imagePullPolicy: Always
          envFrom:
            - configMapRef:
                name: frontend-config
```

- **_Service are used to communicate between different pods like frontend and backend services._**

- Created service resources for the backend services, frontend service, and postgres service.

- The backend services and the frontend service are of type `ClusterIP` which is used for internal communication within the cluster.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend1-service
  namespace: dev
spec:
  selector:
    app: backend1
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: backend2-service
  namespace: dev
spec:
  selector:
    app: backend2
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 3001

---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: dev
spec:
  selector:
    app: frontend
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: dev
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

- The postgres service is of type `ClusterIP` with none which is used for stateful services.

- It is a headless service which allows the pods to communicate with each other directly without going through a load balancer.

---

- **_Stateful sets are used for stateful applications like databases where each pod has a unique identity and stable storage._**

- Created a stateful set resource for the postgres service which uses the postgres image and the secret created in secret resource.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: dev
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          ports:
            - containerPort: 5432
          envFrom:
            - secretRef:
                name: postgres-secret
```

### 3. Deploy your 3 tier web app and expose endpoint using ingress

**_Answer:_**

- Created an ingress resource to expose the different services using the ingress controller.

- The ingress resource uses the host `krishna-app.com` and different paths to route the traffic to /, /api/users, /api/blogs, and /api/comments to the frontend service and backend services.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myingress
  namespace: dev
spec:
  ingressClassName: nginx
  rules:
    - host: krishna-app.com
      http:
        paths:
          - path: /api/users
            pathType: Prefix
            backend:
              service:
                name: backend1-service
                port:
                  number: 80

          - path: /api/blogs
            pathType: Prefix
            backend:
              service:
                name: backend2-service
                port:
                  number: 80

          - path: /api/comments
            pathType: Prefix
            backend:
              service:
                name: backend2-service
                port:
                  number: 80

          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

- Applied the namespace, config maps, secrets, deployments, services, stateful set, and ingress resources.

![alt text](image-22.png)

- Exec into the backend1 to migrate into the postgres service.

```bash
kubectl exec -it backend1-6c8cf45459-v6j85 -n dev -- sh
```

- Similarly, exec into the backend2 to migrate the db in the postgres service.

![alt text](image-12.png)

- The `krishna-app.com` was added to the host file of the windows to resolve the IP address assigned by MetalLB.

![alt text](image-23.png)

- Then the application was accessible using the host name `krishna-app.com` in the browser.

- Created a blog to check the application and it was working fine.

![alt text](image-11.png)

![alt text](image-9.png)

---

### 4. Create self sign certificate and use certificate on your frontend application.

**_Answer:_**

- Created a self-signed certificate and key for our domain `krishna-app.com` using OpenSSL.

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -out self-signed-tls.crt -keyout self-signed-tls.key \
    -subj "/CN=krishna-app.com" \
    -reqexts SAN \
    -extensions SAN \
    -config <(cat /etc/ssl/openssl.cnf \
        <(printf "[SAN]\nsubjectAltName=DNS:krishna-app.com,DNS:*krishna-app.com"))
```

![alt text](image-13.png)

- Created a secret resource to store the self-signed certificate and key in the `dev` namespace.

```bash
kubectl create secret tls self-signed-tls --key=self-signed-tls.key --cert=self-signed-tls.crt -n dev
```

- Added the tls secret to the ingress resource to use the self-signed certificate for the host `krishna-app.com`.

- Also added the annotation to enable SSL redirection which redirects HTTP traffic to HTTPS.

```yaml
annotations:
  nginx.ingress.kubernetes.io/ssl-redirect: "true"
tls:
  - hosts:
      - krishna-app.com
    secretName: self-signed-tls
```

- The application was accessible using HTTPS with the self-signed certificate.

![alt text](image-15.png)

![alt text](image-24.png)

![alt text](image-14.png)

![alt text](image-16.png)

- The backend services were also accessible using HTTPS with the self-signed certificate.

![alt text](image-20.png)

![alt text](image-21.png)

---

**_This Kubernetes cluster implements a secure 3-tier web application with external access using NGINX Ingress Controller and MetalLB LoadBalancer._**

![alt text](image-25.png)

---

### Using Helm:

`winget install Helm.Helm`

![alt text](image.png)

![alt text](image-1.png)
