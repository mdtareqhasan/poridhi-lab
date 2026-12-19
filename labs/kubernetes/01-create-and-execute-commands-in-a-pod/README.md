# Creating and Executing Commands in a Kubernetes Pod

> **Module:** Kubernetes · **Lab:** 01 · **Level:** Beginner · **Duration:** 120 min
>
> Animated diagrams (in [`images/`](./images/)) are embedded at each step below — they switch dark/light with your theme (toggle glyph, top-right of each diagram).

## What is a Kubernetes Pod?

Think of a Pod as a small house that can hold one or more containers (like rooms in the house). All containers in a Pod share the same resources:

- **Network:** They can talk to each other using `localhost`
- **Storage:** They can share files
- **Lifecycle:** They start and stop together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pod-house-dark.svg">
  <img src="images/pod-house-light.svg" alt="A visitor opens yoursite.com; the request reaches the nginx container inside the Pod, inside a Worker node, inside the Cluster. The two containers in the Pod share network, storage and lifecycle.">
</picture>

So a Pod is the **smallest unit you can deploy in Kubernetes**. You don't deploy containers directly — you deploy Pods!

In this lab, we will learn how to create a Pod and execute commands inside it using both **imperative** and **declarative** approaches.

## Objectives

In this exercise, we will:

- Create a Pod running the `nginx:latest` image.
- Execute commands inside the Pod to interact with the running container.
- Verify that the command execution inside the Pod is successful.

## Step 1: Creating a Pod

Kubernetes provides two primary methods to create resources:

1. **Imperative approach** — creating resources directly via command line.
2. **Declarative approach** — defining resources in a YAML manifest and applying them.

We'll demonstrate both.

### Option 1: Imperative Approach

The imperative method is the quickest way to create a resource. It's ideal for testing or quick setup.

Run the following command to create a Pod named `my-nginx` using the latest NGINX image:

```bash
kubectl run my-nginx --image=nginx:latest --restart=Never --port=80
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/imperative-run-dark.svg">
  <img src="images/imperative-run-light.svg" alt="You type kubectl run at your terminal; the command travels to the API Server, which creates the my-nginx Pod while it pulls the nginx image (ContainerCreating).">
</picture>

**Explanation:**

- `kubectl run` → "Hey Kubernetes, create and run something for me!"
- `my-nginx` → Name of our Pod (you can choose any name)
- `--image=nginx:latest` → Use the NGINX web server (latest version)
- `--restart=Never` → Create a Pod, not a Deployment (important!)
- `--port=80` → The container will listen on port 80 (standard web port)

This command creates a single Pod that runs the NGINX web server.

### Option 2: Declarative Approach

The declarative method is the preferred way in production environments. It allows you to store resource definitions in YAML files for version control and reusability.

**Step 1: Create a YAML file:**

```bash
vim my-pod.yaml
```

Add the following manifest to define the Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

Save and close the file, then apply it to create the Pod:

```bash
kubectl apply -f my-pod.yaml
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/declarative-yaml-dark.svg">
  <img src="images/declarative-yaml-light.svg" alt="The my-pod.yaml manifest in an editor, saved in git; kubectl apply sends it to the API Server, which creates the same my-nginx Pod as the imperative command.">
</picture>

**Manifest Breakdown:** Understanding this manifest is key to working with Kubernetes declaratively. The `apiVersion: v1` field specifies which version of the Kubernetes API we're using for Pod objects. The `kind: Pod` field tells Kubernetes what type of resource we're creating. Under `metadata`, we define the Pod's name, which is how we'll reference it later. The `spec` section is where the real definition lives — it describes the containers that should run within the Pod, including the container name, the image to use, and which ports the container will expose.

| Field | Meaning |
|---|---|
| `apiVersion: v1` | Which version of the Kubernetes API to use for Pod objects |
| `kind: Pod` | What type of resource we're creating |
| `metadata.name` | The Pod's name — how we'll reference it later |
| `spec.containers` | The containers that run inside the Pod (name, image, ports) |

## Step 2: Verifying the Pod

Once you've created the Pod, you can check its status to ensure it's running properly.

Run the following command:

```bash
kubectl get pod
```

You should see output similar to:

```text
NAME       READY   STATUS    RESTARTS   AGE
my-nginx   1/1     Running   0          12s
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/verify-get-pod-dark.svg">
  <img src="images/verify-get-pod-light.svg" alt="kubectl get pod reports my-nginx Running with READY 1/1; the first look right after creation often shows ContainerCreating while the image pulls, and the second look shows Running — and visitors start getting pages.">
</picture>

**In the output:**

- The **NAME** column displays the Pod name (`my-nginx` in our case).
- The **READY** column shows the ratio of ready containers to total containers — `1/1` means one container is ready out of one total container.
- The **STATUS** column is particularly important; it should show "Running" when the Pod is active and healthy.
- Finally, the **AGE** column tells you how long the Pod has been running.

> If you check immediately after creation, you might see "ContainerCreating" in the STATUS column. This is normal — Kubernetes needs a few moments to pull the container image and start the container. Wait a few seconds and check again; the status should change to "Running" once initialization is complete.

## Step 3: Executing Commands Inside the Pod

Now that your Pod is running, you can execute commands inside it to interact with the containerized environment. This capability is incredibly useful for debugging issues, inspecting logs, testing configurations, or simply exploring how your application behaves in its runtime environment.

To open an interactive shell session inside the `my-nginx` Pod, use the `kubectl exec` command:

```bash
kubectl exec -it my-nginx -- /bin/sh
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/exec-inside-dark.svg">
  <img src="images/exec-inside-light.svg" alt="kubectl exec opens a session that steps through into the Pod: your prompt changes to root@my-nginx:/#, inside the container that keeps serving visitors.">
</picture>

**Command Explanation:**

- `kubectl exec`: Runs a command inside a container.
- `-it`: Opens an interactive terminal session.
- `my-nginx`: The name of the target Pod.
- `-- /bin/sh`: Specifies the command to run (in this case, launching the `/bin/sh` shell).

Once inside the Pod's shell, you can run standard Linux commands. For example, to check the NGINX version:

```bash
nginx -v
```

**Expected output:**

```text
nginx version: nginx/1.27.x
```

This will display output showing the NGINX version, confirming that NGINX is properly installed and accessible within the container.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/inside-explore-dark.svg">
  <img src="images/inside-explore-light.svg" alt="Inside the exec session: nginx -v answers from the container itself; ls shows the filesystem, ps aux shows the nginx master and worker processes, and /etc/nginx/ holds the configuration — then exit returns you to your host while the Pod keeps running.">
</picture>

You can explore further by:

- Listing files with `ls` to see the directory structure
- Checking running processes using `ps aux` to understand what's executing inside the container
- Inspecting NGINX configuration files located under `/etc/nginx/` to see how the web server is configured

When you've finished exploring and want to return to your local terminal, simply type:

```bash
exit
```

This will return you to your local terminal.

## Conclusion

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/recap-journey-dark.svg">
  <img src="images/recap-journey-light.svg" alt="The whole lab in four moves: type kubectl run or apply a YAML manifest, the Pod is created running nginx, kubectl get pod verifies Running 1/1, and kubectl exec takes you inside to explore and exit.">
</picture>

Through this hands-on lab, you've gained practical experience with fundamental Kubernetes Pod operations. You learned how to create Pods using both imperative commands for quick tasks and declarative YAML manifests for production-ready configurations. You verified Pod status using `kubectl get pod` to ensure your resources are running correctly. Most importantly, you learned how to execute commands inside Pods using `kubectl exec`, a skill that's essential for debugging and troubleshooting in real-world Kubernetes environments.

These skills form the foundation of working with Kubernetes. As you continue your journey, you'll build on these basics to deploy more complex applications, manage multiple Pods, and orchestrate entire microservices architectures. The imperative and declarative approaches you've learned here apply to **all** Kubernetes resources, not just Pods, making this knowledge transferable to everything you'll do with Kubernetes in the future.
