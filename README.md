# Taloslinux
Talos Linux learning path
mkdir -p ~/k8s-lab && cat << 'EOF' > ~/k8s-lab/ROADMAP.md
# Docker, Kubernetes & Talos Linux Learning Roadmap

## Phase 1: Docker Fundamentals
- **Mental Model:** A container is a Linux process isolated via kernel namespaces (PID, net, mnt) and resource-limited via cgroups.
- **Ephemeral Layer vs. Volumes:** Container filesystems reset when removed. Use named volumes (`-v name:/path`) or bind mounts (`-v /host:/path`) to persist data.
- **Core Commands:**
  - `docker build -t my-app:v1 .`
  - `docker run -d --name demo -p 8080:80 my-app:v1`
  - `docker logs -f demo`
  - `docker top demo`

## Phase 2: Kubernetes Core Primitives
- **Pods:** Smallest deployable unit (one or more containers sharing an IP/network namespace).
- **Deployments:** Declarative controller ensuring `N` replicas stay running and self-heal.
- **Services:** Stable internal virtual IP and DNS endpoint load-balancing across ephemeral Pod IPs.
- **PersistentVolumeClaims (PVCs):** Dynamic storage requests backed by a CSI driver so data survives Pod rescheduling.
- **Core Commands:**
  - `kubectl apply -f manifest.yaml`
  - `kubectl get pods,svc,pvc -o wide`
  - `kubectl port-forward svc/<name> 8080:80`

## Phase 3: Talos Linux & Sidero Labs Architecture
- **Cluster Lifecycle:**
  - `talosctl cluster create docker` (spin up local cluster)
  - `docker stop/start talos-default-controlplane-1 talos-default-worker-1` (pause without losing state)
  - `talosctl cluster destroy` (irreversible wipe of containers, bridge network, and `~/.talos/clusters/`)
- **Node Inspection (No SSH):**
  - `talosctl dashboard -n 10.5.0.2`
  - `talosctl logs kubelet -n 10.5.0.2`
  - `talosctl get machineconfig -n 10.5.0.2 -o yaml`
  - `talosctl edit machineconfig -n 10.5.0.2`

## Next Topics to Explore
- [ ] Kubernetes PersistentVolumeClaims (PVCs) on Talos
- [ ] Exposing apps externally (NodePort, LoadBalancer, Ingress)
- [ ] Loading custom local Docker images into Talos (`containerd`)
- [ ] Inspecting Talos immutable partitions via `talosctl`
EOF

## Progress Log

### 2026-12-19 - Kubernetes Deployment and Pod Security

- Reviewed the Docker fundamentals and Kubernetes primitives before continuing through Talos Linux.
- Created the Talos Docker cluster and confirmed both the control plane and worker containers are running.
- Used `talosctl dashboard -n 10.5.0.2` and inspected Talos components with `talosctl dashboard`.
- Created a Deployment with:
  ```bash
  kubectl create deployment hello-talos --image=nginx
  ```
- Confirmed the Deployment created a running Pod:
  - `hello-talos-5d78cf6794-jftxm`
  - `READY 1/1`
  - `STATUS Running`
- Encountered a Pod Security `restricted:latest` warning for the default `nginx` container because it does not set a compliant container security context.
- The warning did not stop the Pod; it indicates that Pod Security Admission is in `warn` mode for the namespace.
- Next step: revisit Pod Security and recreate the workload with an unprivileged NGINX image and an explicit `securityContext`.
