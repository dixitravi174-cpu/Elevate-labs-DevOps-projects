# Project 10: GitOps with Argo CD & Kubernetes

Declarative Kubernetes deployment managed via GitOps on GitHub (project-10-gitops/k8s) and reconciled by Argo CD (selfHeal: true, prune: true).

## Evidence & Screenshots
- ss1.png: Applications overview showing gitops-web-app as **Healthy** and **Synced**.
- ss2.png: Argo CD deployment history showing initial sync (9cbd5c2) and automated sync (8aacf7f).
- ss3.png: Application resource tree after auto-sync scaling replicas from 2 to 4 (8aacf7f).
