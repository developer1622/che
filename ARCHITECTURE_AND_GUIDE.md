# Eclipse Che: Architecture & Ecosystem Guide

Welcome to the Eclipse Che ecosystem! This guide is designed for beginners and experts alike, explaining how the entire platform works from the high-level user interface down to the Linux kernel. It also helps you get started with this meta-repository.

## 1. High-Level Architecture Diagram

The following diagram illustrates the flow of a user creating a workspace. It shows how the components interact, from the browser to the underlying Linux system.

```mermaid
graph TD
    subgraph "User Layer (Browser)"
        User[Developer] -->|Clicks 'Create Workspace'| Dashboard[Che Dashboard]
        User -->|Uses IDE| IDE[Theia / VS Code]
    end

    subgraph "Control Plane (Kubernetes Namespace: eclipse-che)"
        Dashboard -->|REST API| CheServer[Che Server]
        CheServer -->|Creates Custom Resource| K8sAPI[Kubernetes API Server]

        DevWorkspaceOperator[DevWorkspace Operator] -->|Watches| K8sAPI
        DevWorkspaceOperator -->|Reconciles & Creates| Pods[Workspace Pods]
        DevWorkspaceOperator -->|Creates| Services[Services & Ingress]
        DevWorkspaceOperator -->|Creates| PVC[Persistent Volume Claims]
    end

    subgraph "Data Plane (User Namespace)"
        Pods -->|Runs| Containers[Container Runtimes (CRI-O / Docker)]
        IDE -.->|WebSocket / HTTP| Ingress[Ingress / Route]
        Ingress -.->|Traffic| Service[K8s Service]
        Service -.->|Traffic| Pods
    end

    subgraph "Infrastructure Layer (Linux Node)"
        Containers -->|Syscalls| Kernel[Linux Kernel]
        Kernel -->|Namespaces| Isolation[Process Isolation]
        Kernel -->|Cgroups| Resources[CPU/RAM Limits]
        PVC -->|Mounts| Filesystem[Node Filesystem / NFS / EBS]
    end
```

## 2. From High to Low Abstraction: How It Works

Understanding Eclipse Che requires peeling back the layers of abstraction. Here is how a single user action translates down to the hardware.

### Layer 1: The High Level (User & Devfile)
*   **Concept**: You define your development environment in a file called `devfile.yaml`. This YAML file lists the tools (e.g., Maven, Node.js), the editor (VS Code), and the commands (Build, Run) you need.
*   **Action**: You click "Create Workspace" in the **Che Dashboard**.
*   **Abstraction**: The dashboard sends a JSON representation of your Devfile to the **Che Server** API.

### Layer 2: The Orchestration (Kubernetes Custom Resources)
*   **Concept**: Kubernetes (K8s) is the platform Che runs on. K8s can be extended with Custom Resource Definitions (CRDs). Che uses a CRD called `DevWorkspace`.
*   **Action**: The **Che Server** receives your request and creates a `DevWorkspace` object in Kubernetes.
*   **Abstraction**: This object is just a record in the K8s database (etcd) saying "I want a workspace with these specs."

### Layer 3: The Operator Pattern (DevWorkspace Operator)
*   **Concept**: An "Operator" is a program that watches K8s resources and acts on them.
*   **Action**: The **DevWorkspace Operator** sees the new `DevWorkspace` object. It reads the Devfile definition and translates it into standard Kubernetes objects:
    *   **Deployment / StatefulSet**: To manage the Pods.
    *   **Service**: To network the Pods.
    *   **Ingress / Route**: To expose the IDE to the internet.
    *   **PersistentVolumeClaim (PVC)**: To store your project files.
*   **Abstraction**: The Operator converts "I want a Java environment" into "Run image `ubi8/openjdk-11` on port 8080."

### Layer 4: The Pod & Container (Runtime)
*   **Concept**: A **Pod** is the smallest deployable unit in K8s. It contains one or more **Containers**.
*   **Action**: The Kubelet (K8s agent on the node) sees the Pod assignment. It instructs the Container Runtime (like CRI-O or Docker) to pull the image and start the container.
*   **Abstraction**: Your IDE and tools are now running inside a container, isolated from the host system.

### Layer 5: The Linux Kernel (Low Level)
*   **Concept**: Containers are just Linux processes with restricted views of the system.
*   **Action**: The Linux Kernel uses **Namespaces** to hide other processes and **Cgroups** (Control Groups) to limit CPU and RAM usage.
    *   **PID Namespace**: The container thinks it is PID 1.
    *   **Network Namespace**: The container has its own IP address (virtual ethernet pair).
    *   **Mount Namespace**: The container sees a different root filesystem (based on the image).
*   **Syscalls**: When your IDE saves a file, the process makes a system call (`open`, `write`) to the Kernel. The Kernel verifies permissions and writes the data to the physical disk mounted via the PVC.

## 3. Getting Started with This Repository

This repository (`eclipse/che`) is the **meta-repository**. It ties the ecosystem together.

### Key Files
*   **`.repositories.yaml`**: The map of the ecosystem. It lists every component (Server, Dashboard, Operator) and where its source code lives. Think of it as the "BOM" (Bill of Materials) for the project.
*   **`.devfile.yaml`**: This file allows you to open *this* repository in a Che workspace! It sets up an environment with tools to update documentation and run scripts.
*   **`make-release.sh`**: The master script for releasing a new version of Eclipse Che. It coordinates version bumps across multiple repositories.

### Exploring the Ecosystem
To understand a specific component, look it up in `.repositories.yaml` and visit its URL. For example:
*   **`che-server`**: The brain. Java code.
*   **`che-dashboard`**: The face. Angular/React code.
*   **`che-operator`**: The installer. Go code.

### Running Tests
The `tests/` directory contains the integration tests that verify the entire platform works together.
1.  **`tests/e2e`**: Node.js scripts that use Selenium to click through the browser UI, simulating a real user.
2.  **`tests/devworkspace-happy-path`**: Shell scripts that verify the "Happy Path" (Create -> Start -> Stop) using Kubernetes commands directly.

### First Contribution
1.  **Pick an issue**: Check the issue tracker.
2.  **Setup**: Use the provided `.devfile.yaml` to spin up a dev environment.
3.  **Code**: Make changes.
4.  **Test**: Run `npm test` in `tests/e2e` (requires a running Che instance).
5.  **Submit**: Open a Pull Request.

Welcome to the community!
