# Deploying a Multi-Tier Web Application on Kubernetes

## Project Overview

This project demonstrates the deployment of a containerized, multi-tier Java web application on a Kubernetes cluster using Minikube.

The application is based on the VProfile architecture and consists of multiple services responsible for web traffic routing, application processing, database storage, caching, messaging, and search.

The main objective is to deploy the application on Kubernetes while applying container security hardening, resource management, persistent storage, and service discovery.

## Architecture

| Component | Technology | Purpose |
|---|---|---|
| Web Server | NGINX | Handles incoming HTTP traffic |
| Application Server | Apache Tomcat | Runs the Java web application |
| Database | MariaDB 11.4 | Stores application data |
| Cache | Memcached 1.6 | Provides caching |
| Message Broker | RabbitMQ 4 | Handles asynchronous messaging |
| Search Engine | Elasticsearch 7.10.2 | Provides search functionality |

### Application Flow

1. Users access the application through the NGINX service.
2. NGINX forwards requests to the Tomcat application server.
3. Tomcat communicates with MariaDB, Memcached, RabbitMQ, and Elasticsearch.
4. Kubernetes Services provide internal service discovery and communication.

## Technologies Used

- Kubernetes
- Minikube
- Docker
- Dockerfiles
- NGINX
- Apache Tomcat
- MariaDB
- Memcached
- RabbitMQ
- Elasticsearch
- YAML Kubernetes manifests
- Linux / Ubuntu

## Project Structure

```text
Kubernetes-Project/
├── Dockerfile.tomcat
├── README.md
├── .gitignore
├── nginx/
│   ├── Dockerfile
│   └── conf.d/
│       └── default.conf
├── tomcat/
│   └── conf/
│       └── server.xml
└── k8s/
    ├── elasticsearch.yaml
    ├── mariadb.yaml
    ├── memcached.yaml
    ├── nginx-config.yaml
    ├── nginx.yaml
    ├── rabbitmq.yaml
    └── tomcat.yaml
```

## Kubernetes Resources

The project uses:

- Deployments to manage application workloads.
- ClusterIP Services for internal communication.
- A NodePort Service to expose NGINX on port 30080.
- ConfigMaps for application configuration and database initialization.
- PersistentVolumeClaims for MariaDB storage.
- Kubernetes Secrets for sensitive credentials.
- Resource requests and limits for workload management.

## Security Hardening

Security controls implemented in selected workloads include:

- Running Tomcat, Memcached, RabbitMQ, and Elasticsearch with non-root users.
- Disabling privilege escalation.
- Dropping unnecessary Linux capabilities where configured.
- Using a read-only root filesystem for Memcached.
- Applying container resource requests and limits.
- Keeping sensitive database and messaging credentials outside the Git repository.

**Security consideration:** The current Tomcat configuration passes database and RabbitMQ credentials through Java system properties in `JAVA_OPTS`. These may be visible in process arguments. Further secret-handling improvements are required before production use.

## Deployment Environment

The application was deployed and tested using:

- Ubuntu Linux VM
- Minikube with Docker driver
- Kubernetes 1.37
- kubectl 1.37

## Deployment Prerequisites

Before deploying, prepare the following locally:

- Minikube and kubectl.
- The VProfile application WAR file at `app/ROOT/ROOT.war`.
- A local `.env` file containing the required credentials:
  - `DB_PASSWORD`
  - `RABBITMQ_USER`
  - `RABBITMQ_PASSWORD`
- A sanitized MariaDB initialization SQL file at `database/init/01-db_backup.sql`.

The WAR file, `.env` file, and SQL initialization file are intentionally excluded from Git.

### 1. Start Minikube

```bash
minikube start --driver=docker --cpus=3 --memory=4096
```

### 2. Create the Kubernetes Secret

```bash
kubectl create secret generic vprofile-secrets \
  --from-env-file=.env
```

### 3. Create the MariaDB Initialization ConfigMap

```bash
kubectl create configmap mariadb-init \
  --from-file=database/init/01-db_backup.sql
```

MariaDB initialization scripts are executed when the database data directory is first initialized. Updating the ConfigMap does not automatically re-import data into an existing database.

### 4. Build the Custom Images

```bash
minikube image build -t vprofile-nginx:1.0 -f nginx/Dockerfile .
```

```bash
minikube image build -t vprofile-tomcat:1.1 -f Dockerfile.tomcat .
```

### 5. Deploy Kubernetes Resources

```bash
kubectl apply -f k8s/
```

### 6. Verify the Deployment

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pvc
```

Check the application through the NGINX NodePort:

```bash
curl -I http://$(minikube ip):30080/
```

### 7. Access the Application

Open the following URL from a machine that can reach the Minikube node:

```text
http://MINIKUBE_IP:30080/
```

Alternatively, use port forwarding:

```bash
kubectl port-forward --address 0.0.0.0 service/nginx 8080:80
```

Then access:

```text
http://VM_IP:8080/
```

## Screenshots

The following screenshots demonstrate the Kubernetes deployment and validation results.

### 1. Kubernetes Pods
![Kubernetes Pods](screenshots/01-pods.png)

### 2. Deployments and Services
![Deployments and Services](screenshots/02-deployments-services.png)

### 3. Persistent Volume Claim
![MariaDB PVC](screenshots/03-pvc.png)

### 4. Application in Browser
![Application](screenshots/04-application.png)

### 5. HTTP Response Test
![HTTP 200 Response](screenshots/05-http-test.png)

### 6. Tomcat Security Configuration
![Tomcat Security](screenshots/06-security.png)

## Validation

The deployment was validated by checking:

- Kubernetes Pod readiness and Deployment status.
- Kubernetes Service availability.
- PersistentVolumeClaim status.
- HTTP response through the NGINX NodePort.

The NGINX endpoint successfully returned HTTP 200 during testing. This confirms the HTTP response path, but does not independently validate every backend integration or application workflow.

## Future Improvements

- Improve secret handling to prevent credentials from appearing in process arguments.
- Apply additional security hardening to MariaDB and NGINX.
- Introduce Kubernetes NetworkPolicies.
- Review and standardize readiness, liveness, and startup probes.
- Add centralized logging and monitoring.
- Implement automated CI/CD deployment.
- Add TLS termination and HTTPS access.

## Author

**Mayada Ahmed**
