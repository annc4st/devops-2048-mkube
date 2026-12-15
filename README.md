# 2048 Game — Kubernetes Deployment

A practical DevOps project demonstrating how to containerise and deploy the 2048 game using Docker, Nginx and Kubernetes (Minikube).

## Technology Stack

- Ubuntu 24.04 (x86-64) running in UTM on macOS
- Docker
- Kubernetes / Minikube
- Nginx
- SSH port forwarding

## Project Structure

```text
2048/
├── source/
├── Dockerfile
├── game-deployment.yaml
├── game-service.yaml
└── README.md
```

## Deployment Instructions

### 1. Start Minikube

```bash
minikube start --driver=docker
minikube status
minikube kubectl -- get nodes
```

### 2. Prepare the Application

Clone the original 2048 game repository into the project directory:

```bash
git clone https://github.com/gabrielecirulli/2048.git source
```

The application is served using Nginx.

**Dockerfile:**

```dockerfile
FROM nginx:alpine

COPY source/ /usr/share/nginx/html/

EXPOSE 80
```

### 3. Build and Load the Docker Image

```bash
docker build -t game-2048:v2 .
minikube image load game-2048:v2
```

Verify the application files inside the image:

```bash
docker run --rm game-2048:v2 \
  cat /usr/share/nginx/html/index.html | grep '<title>'
```

### 4. Deploy the Application

Apply the Deployment configuration to create two application replicas:

```bash
minikube kubectl -- apply -f game-deployment.yaml
minikube kubectl -- get pods -o wide
```

### 5. Expose the Application

Apply the NodePort Service configuration:

```bash
minikube kubectl -- apply -f game-service.yaml
minikube kubectl -- get svc
minikube service game-2048 --url
```

Verify the application from Ubuntu:

```bash
curl http://$(minikube ip):30080
```

### 6. Access the Game from macOS

Since Minikube runs inside an Ubuntu VM, SSH port forwarding is used to access the application from the host machine.

Run on macOS:

```bash
ssh -N -L 8085:192.168.49.2:30080 crow@192.168.64.7
```

Open `http://localhost:8085` in the browser.

Replace the IP addresses and username with those of your environment.

### 7. Access the Game from Other Devices

To allow access from devices on the same local network:

```bash
ssh -N -L 0.0.0.0:8085:192.168.49.2:30080 crow@192.168.64.7
```

Find the Mac's local IP address:

```bash
ipconfig getifaddr en0
```

Open `http://<MAC_IP>:8085` on another device connected to the same network.

## Scaling and Self-Healing

Scale the Deployment to five replicas:

```bash
minikube kubectl -- scale deployment game-2048 --replicas=5
```

Monitor the Pods:

```bash
minikube kubectl -- get pods -w
```

Delete a Pod to demonstrate Kubernetes self-healing:

```bash
minikube kubectl -- delete pod <pod-name>
```

Kubernetes automatically creates a replacement Pod to maintain the desired replica count.

## Challenges and Solutions

| Issue | Solution |
|---|---|
| Docker socket permission denied | Added the user to the Docker group |
| `kubectl` not installed | Used `minikube kubectl --` |
| Original 2048 image used an obsolete manifest format | Built a custom Docker image using Nginx |
| Incorrect Docker `COPY` destination | Corrected the Nginx document root |
| Default Nginx welcome page displayed | Rebuilt the image as `v2` and updated the Deployment |
| Kubernetes network inaccessible from macOS | Configured SSH port forwarding |

## Cleanup

Stop the cluster while preserving its resources:

```bash
minikube stop
```

Permanently remove the cluster:

```bash
minikube delete
```

## Learning Outcomes

- Docker image creation and versioning
- Kubernetes Deployments, Pods and Services
- Application scaling and self-healing
- Rolling updates
- Network isolation and SSH tunnelling
- Container and infrastructure troubleshooting

## Credits

Original 2048 game by [Gabriele Cirulli](https://github.com/gabrielecirulli/2048).