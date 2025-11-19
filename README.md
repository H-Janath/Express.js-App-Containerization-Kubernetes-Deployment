# Express.js App – Containerization & Kubernetes Deployment

This guide will walk you step-by-step through containerizing an Express.js application and deploying it to Kubernetes on your local machine using **kubectl** and **minikube**.

---

## 1. Initialize a New Express.js Application

Create a new folder for your project, open it in VS Code, and run the following command in the root of the folder:

```bash
npm init -y
```

After that add Express dependancy with this cmd

```bash
npm install express
```

## 2. Install kubectl and minikube
Kubectl is the command-line tool used to interact with K8S clusters. To install it go to official kubernetes documentation at the link below:

https://kubernetes.io/docs/tasks/tools/

From there, open Task -> Install Tools, choose your operating systems, and follow the installation commands provided. After 

![Alt text](./public/k8sweb.png)