# The Ultimate Guide to Eclipse Che Architecture & Ecosystem

Welcome to the definitive guide for understanding Eclipse Che. This document is written as a "book" for beginners and experts alike. We will take you on a journey from the highest level of user interaction (clicking a button in a browser) down to the lowest level of the Linux kernel (system calls).

Whether you are a frontend developer, a Kubernetes administrator, or a systems engineer, this guide will help you understand how Eclipse Che orchestrates Cloud Development Environments (CDEs).

---

## Table of Contents

1.  [The Big Picture: Architecture Diagram](#1-the-big-picture-architecture-diagram)
2.  [The Journey: From User Click to Linux Syscall](#2-the-journey-from-user-click-to-linux-syscall)
    *   [Layer 1: The User Experience (Frontend & Devfile)](#layer-1-the-user-experience-frontend--devfile)
    *   [Layer 2: The Control Plane (API & Orchestration)](#layer-2-the-control-plane-api--orchestration)
    *   [Layer 3: Kubernetes Scheduling (The Brain)](#layer-3-kubernetes-scheduling-the-brain)
    *   [Layer 4: The Node & Runtime (The Engine)](#layer-4-the-node--runtime-the-engine)
    *   [Layer 5: The Linux Kernel (The Hardware Interface)](#layer-5-the-linux-kernel-the-hardware-interface)
3.  [Deep Dive: Networking (How the IDE connects)](#3-deep-dive-networking-how-the-ide-connects)
4.  [Deep Dive: Storage (How your code is saved)](#4-deep-dive-storage-how-your-code-is-saved)
5.  [Getting Started with This Repository](#5-getting-started-with-this-repository)

---

## 1. The Big Picture: Architecture Diagram

This diagram visualizes the flow of data and control. It separates the **Control Plane** (where decisions are made) from the **Data Plane** (where your code actually runs).

```mermaid
graph TD
    subgraph "User Plane (Your Laptop)"
        User[Developer] -->|HTTPS / WSS| Dashboard[Che Dashboard (React/Angular)]
        User -->|HTTPS / WSS| IDE[Web IDE (VS Code / Theia)]
    end

    subgraph "Control Plane (Namespace: eclipse-che)"
        Dashboard -->|REST API| CheServer[Che Server (Java)]
        CheServer -->|Authentication| Keycloak[Keycloak (OIDC)]
        CheServer -->|Postgres Protocol| DB[(PostgreSQL Database)]

        CheServer -->|K8s API Calls| K8sAPI[Kubernetes API Server]

        DevWorkspaceOperator[DevWorkspace Operator (Go)] -->|WATCH| K8sAPI
        DevWorkspaceOperator -->|Reconcile Loop| K8sAPI
    end

    subgraph "Kubernetes Infrastructure"
        K8sAPI -->|Writes State| Etcd[(Etcd Key-Value Store)]
        K8sAPI -->|Schedules| Scheduler[K8s Scheduler]
        Scheduler -->|Assigns Pod| Kubelet[Kubelet (Node Agent)]
    end

    subgraph "Data Plane (User Namespace)"
        Kubelet -->|CRI gRPC| CRI[Container Runtime (CRI-O / Docker)]
        CRI -->|OCI Spec| Runc[Runc (OCI Runtime)]

        subgraph "Workspace Pod"
            Runc -->|Exec| MainContainer[Universal Developer Image]
            Runc -->|Exec| Sidecar[Plugin Sidecars]
        end

        IDE -.->|Traffic| Ingress[Ingress Controller / HAProxy]
        Ingress -.->|Service Discovery| Service[K8s Service]
        Service -.->|Routing| WorkspacePod
    end

    subgraph "Physical Layer (Linux Kernel)"
        MainContainer -->|Syscalls (open, write, socket)| Kernel[Linux Kernel]
        Kernel -->|Namespace Isolation| Namespaces[PID, MNT, NET Namespaces]
        Kernel -->|Resource Limits| Cgroups[Cgroups v1/v2]
        Kernel -->|Storage I/O| Disk[Physical Disk / NVMe]
    end
```

---

## 2. The Journey: From User Click to Linux Syscall

Let's trace exactly what happens when you create a new workspace. We will peel back the layers one by one.

### Layer 1: The User Experience (Frontend & Devfile)
**The "What"**: You want a Java environment to code in.
**The Components**: Browser, Che Dashboard, `devfile.yaml`.

1.  **The Definition**: You provide a `devfile.yaml`. This is a blueprint. It says: "I need a container with Java 17, Maven 3.8, and the VS Code editor."
2.  **The Trigger**: You click "Create Workspace" on the Dashboard.
3.  **The Transmission**: The browser sends an HTTP POST request to the Che Server API (e.g., `POST /api/workspace`). The payload is a JSON representation of your Devfile.

### Layer 2: The Control Plane (API & Orchestration)
**The "Decision"**: The system validates your request and decides *how* to fulfill it.
**The Components**: Che Server, Kubernetes API, Custom Resource Definitions (CRDs).

1.  **Validation**: The **Che Server** (written in Java) checks if you have quota remaining and if the Devfile is valid.
2.  **Translation**: The Server converts your request into a Kubernetes Custom Resource called `DevWorkspace`.
3.  **Persistence**: The Server talks to the **Kubernetes API Server** (written in Go). It says: "Create a `DevWorkspace` object named `my-java-workspace`."
4.  **Storage**: Kubernetes saves this intent into **etcd**, its highly consistent database. At this point, no containers exist yet. Just a record in a database.

### Layer 3: Kubernetes Scheduling (The Brain)
**The "Translation"**: Turning a high-level intent into concrete infrastructure resources.
**The Components**: DevWorkspace Operator, K8s Controller Manager, K8s Scheduler.

1.  **The Operator Loop**: The **DevWorkspace Operator** (a Go program running in the cluster) is "watching" for new `DevWorkspace` objects. It sees the new record.
2.  **Reconciliation**: The Operator reads the `DevWorkspace` spec. It calculates what K8s resources are needed:
    *   A **Deployment** or **Pod** to run the containers.
    *   A **Service** to expose the network ports (3000 for the app, 443 for the IDE).
    *   A **PersistentVolumeClaim (PVC)** to store your source code (`/projects`).
    *   **Secrets** and **ConfigMaps** for environment variables.
3.  **Applying Resources**: The Operator creates these standard K8s objects via the API Server.
4.  **Scheduling**: The **K8s Scheduler** sees a "Pending" Pod. It looks at all available Nodes (servers) in the cluster. It checks CPU/RAM availability (`requests` and `limits`) and picks the best Node to run your workspace.

### Layer 4: The Node & Runtime (The Engine)
**The "Execution"**: Downloading software and starting processes.
**The Components**: Kubelet, Container Runtime Interface (CRI), CRI-O / Containerd, OCI Image Registry.

1.  **Assignment**: The Scheduler tells the **Kubelet** on Node A: "Run this Pod."
2.  **Image Pulling**: The Kubelet talks to the Container Runtime (e.g., CRI-O) via gRPC. It says: "Pull the image `quay.io/devfile/universal-developer-image:ubi8-latest`."
3.  **Networking**: The Kubelet calls the CNI (Container Network Interface) plugin (like Calico or SDN) to allocate an IP address for the Pod.
4.  **Storage Mounting**: The Kubelet calls the CSI (Container Storage Interface) driver to attach the Persistent Volume (disk) to the Node and mount it into the Pod's directory structure.

### Layer 5: The Linux Kernel (The Hardware Interface)
**The "Reality"**: It's all just processes and system calls.
**The Components**: runc, Linux Kernel, Namespaces, Cgroups, Syscalls.

1.  **Container Creation**: The Runtime (CRI-O) delegates the actual container creation to a low-level tool called **runc**.
2.  **Isolation (Namespaces)**: `runc` asks the Linux Kernel to clone the current process with specific flags (`CLONE_NEWPID`, `CLONE_NEWNS`, `CLONE_NEWNET`).
    *   **PID Namespace**: The process sees itself as PID 1, unaware of other processes on the host.
    *   **Mount Namespace**: It sees a fresh filesystem (from the container image) instead of the host's `/`.
3.  **Resource Control (Cgroups)**: The Kernel assigns this process to a **Cgroup**. This limits the CPU cycles it can use and the memory it can consume. If it exceeds the limit, the OOM Killer (Out of Memory) stops it.
4.  **Security (Capabilities & Seccomp)**: The Kernel drops dangerous privileges (Capabilities like `CAP_SYS_ADMIN` are usually removed). A Seccomp (Secure Computing) profile filters which system calls the process is allowed to make.
5.  **The Syscall**: Finally, the IDE starts. When you save a file `Hello.java`:
    *   The IDE process calls `open("/projects/Hello.java", O_WRONLY)`.
    *   The CPU switches to **Kernel Mode**.
    *   The Kernel checks permissions.
    *   The Kernel writes data to the file descriptor.
    *   The data travels through the Virtual Filesystem (VFS) to the mounted volume (which might be network-attached storage like NFS or AWS EBS).

---

## 3. Deep Dive: Networking (How the IDE connects)

How do you see the IDE in your browser?

1.  **Ingress/Route**: The Operator creates an **Ingress** (or OpenShift **Route**) rule. This maps a URL like `https://workspace-id.che.example.com` to the internal K8s Service.
2.  **Reverse Proxy**: An Ingress Controller (like Nginx or HAProxy) listens on port 443 of the cluster. It terminates the TLS (HTTPS) connection.
3.  **Service Discovery**: The Ingress Controller looks up the **Service** to find the Pod's IP address.
4.  **Pod Routing**: The packet is forwarded to the Pod's virtual IP. The Linux network stack inside the Pod receives it on port 3000 (or whatever port the IDE uses).
5.  **WebSocket**: The IDE establishes a WebSocket connection to stream the UI to your browser.

---

## 4. Deep Dive: Storage (How your code is saved)

Containers are ephemeral (they lose data when they restart). Eclipse Che uses **Persistent Volumes (PVs)** to keep your code safe.

1.  **PVC**: The Operator creates a `PersistentVolumeClaim`. This is a request: "I need 1GB of storage."
2.  **Dynamic Provisioning**: A StorageClass (e.g., `gp2` on AWS, `standard` on Minikube) automatically creates a `PersistentVolume` (PV) that matches the request.
3.  **Binding**: The K8s Control Plane binds the PVC to the PV.
4.  **Mounting**: When the Pod starts, the Node mounts this block device or network share to `/projects`.
5.  **Result**: Even if the Pod is deleted, the PV remains. When you restart the workspace, the new Pod attaches to the *same* PV, and your code is still there.

---

## 5. Getting Started with This Repository

This repository (`eclipse/che`) is the **meta-repository**. It is the glue that holds the ecosystem together.

### Key Files Explained
*   **`.repositories.yaml`**: The "Bill of Materials". This file lists every repository that is part of the Eclipse Che product. It includes:
    *   `url`: Where the code lives.
    *   `components`: Sub-projects within that repo.
    *   This file is used by the release scripts to know what to build and tag.
*   **`.devfile.yaml`**: The "Dogfooding" configuration. This file allows developers to develop Eclipse Che *using* Eclipse Che. It defines a workspace with tools like `jq`, `yq`, `oc`, `kubectl`, and `npm` needed to work on this repo.
*   **`make-release.sh`**: The "Release Manager". A complex Bash script that automates the release versioning. It iterates through the repositories listed in `.repositories.yaml`, updates version numbers in `package.json` and `pom.xml` files, commits changes, and creates Git tags.

### How to Contribute
1.  **Understanding Structure**:
    *   If you want to fix the Dashboard, go to the `che-dashboard` repo (found in `.repositories.yaml`).
    *   If you want to fix the Server logic, go to `che-server`.
    *   If you want to add a new Test, stay here in `tests/`.
2.  **Running E2E Tests**:
    *   The `tests/e2e` folder contains a TypeScript/Selenium framework.
    *   It treats the Che instance as a "Black Box".
    *   It launches a browser (headless or headed), logs in, creates a workspace, types code, and asserts that the output is correct.
    *   Run them using `npm test` inside the `tests/e2e` directory (requires a running Che instance and environment variables set).

### Key Technologies to Learn
To master this repo, you should be comfortable with:
*   **Bash Scripting**: Most automation here is Bash.
*   **Kubernetes/OpenShift**: Understanding Pods, PVCs, and Services is mandatory.
*   **Node.js/TypeScript**: Used for the E2E test suite.
*   **Docker/Podman**: Understanding how images are built and run.

Welcome to the community!
