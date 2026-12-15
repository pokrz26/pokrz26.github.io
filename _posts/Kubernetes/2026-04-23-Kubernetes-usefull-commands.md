---
title: Useful Kubernetes Commands
date: 2026-12-15 12:27:00 +0100
categories: [Kubernetes]
tags: [kubernetes, aks, kubectl, keda]
description: A collection of useful Kubernetes commands for managing AKS clusters and resources.
---

## Document Information

- **Azure CLI Version:** 2.84.0
- **PowerShell Version:** 7.6.1
- **Client Version:** v1.31.2
- **Kustomize Version:** v5.4.2
- **Server Version:** v1.33.6

## Login to Azure AKS

Use Azure CLI to download AKS cluster credentials and configure kubelogin.

```powershell
az aks get-credentials --resource-group <resource-group-name> --name <aks-cluster-name>
kubelogin convert-kubeconfig -l azurecli
```

## Manage kubeconfig contexts

View and switch between Kubernetes contexts stored in your kubeconfig.

### Get current context

```powershell
kubectl config current-context
```

### Get all contexts

```powershell
kubectl config get-contexts
```

### Get kubeconfig

```powershell
kubectl config view
```

### Change context

```powershell
kubectl config use-context <context-name>
```

### Fully delete context from kubeconfig

```powershell
kubectl config delete-cluster <cluster-name-from-config-view>
kubectl config delete-context <context-name-from-config-view>
kubectl config unset users.<user-name-from-config-view>
```

### Remove cached kubelogin tokens

Use this when you need to clear cached Azure authentication tokens and force a fresh login flow.

```powershell
kubelogin remove-tokens
```

## Get resources with selected types

```powershell
kubectl get CronJobs,Jobs,Pods -n <namespace-name>
```

## Manage jobs

### Create Job from CronJob

```powershell
kubectl create job --from=cronjob/<cron-job-name> <job-name> -n <namespace-name>
```

### Get live logs from Pod

```powershell
kubectl get pods -n <namespace-name>
kubectl logs <pod-name-from-previous-step> -n <namespace-name> -f
```

### Delete Job

```powershell
kubectl delete job <job-name> -n <namespace-name>
```

### Delete Jobs matching a name pattern

Use this to remove multiple jobs in the same namespace when they share a common prefix.

```powershell
kubectl get jobs -n <namespace-name> -o name | Where-Object { $_ -match "<job-name-prefix>" } | ForEach-Object { kubectl delete $_ -n <namespace-name> }
```

### Force delete a stuck Pod

Use this only when a pod is stuck in `Terminating` and a normal delete does not complete.

<!-- markdownlint-capture -->
<!-- markdownlint-disable -->
> `--force --grace-period=0` skips graceful shutdown. The container process may not finish cleanup, in-flight work can be lost, and attached systems may observe abrupt termination.
{: .prompt-warning }
<!-- markdownlint-restore -->

```powershell
kubectl delete pod <pod-name> -n <namespace-name> --force --grace-period=0
```

### Force delete Pods matching a name pattern

Use this to remove multiple stuck pods in the same namespace when they share a common prefix.

<!-- markdownlint-capture -->
<!-- markdownlint-disable -->
> Apply the same caution as for single-pod force deletion. Prefer a normal `kubectl delete pod` first and use force deletion only for pods that do not terminate cleanly.
{: .prompt-warning }
<!-- markdownlint-restore -->

```powershell
kubectl get pods -n <namespace-name> -o name | Where-Object { $_ -match "<pod-name-prefix>" } | ForEach-Object { kubectl delete $_ -n <namespace-name> --force --grace-period=0 }
```

### Inspect processes running inside a Pod

Use this to inspect the process tree, parent process relationships, and wait channels inside a running container.

```powershell
kubectl exec -n <namespace-name> <pod-name> -- ps -eo pid,ppid,pgid,stat,wchan:32,args
```

## Replace an AKS node pool

Create the replacement pool before starting. Run the following PowerShell blocks in the same session.

### 1. Identify the old pool and prepare replacement capacity

```powershell
kubectl get nodes -L kubernetes.azure.com/agentpool

$oldPool = "<old-node-pool-name>"
```

<!-- markdownlint-capture -->
<!-- markdownlint-disable -->
> Pre-scale the new pool to at least the same node count as the old pool before cordoning or draining any nodes. If VM sizes differ, provide at least equivalent allocatable CPU, memory, and pod capacity. Wait until the new nodes are `Ready` and check that workload selectors, affinity, taints, and storage constraints allow scheduling there. If cluster autoscaler is enabled, set a suitable minimum count so it does not remove this spare capacity during migration. When replacing a system pool, ensure another suitable system-mode pool exists before removing the old one.
{: .prompt-warning }
<!-- markdownlint-restore -->

### 2. Cordon the old pool

Cordoning prevents new pods from being scheduled on the old nodes; existing pods keep running.

```powershell
$nodes = @(kubectl get nodes `
  -l "kubernetes.azure.com/agentpool=$oldPool" `
  -o name)

if ($LASTEXITCODE -ne 0) {
  throw "Failed to list nodes in pool: $oldPool"
}

if ($nodes.Count -eq 0) {
  throw "No nodes found in pool: $oldPool"
}

foreach ($node in $nodes) {
  kubectl cordon $node

  if ($LASTEXITCODE -ne 0) {
    throw "Cordon failed: $node. Migration stopped."
  }
}
```

### 3. Drain one node at a time

<!-- markdownlint-capture -->
<!-- markdownlint-disable -->
> For near-zero downtime, drain one node at a time and wait for its replacement pods to become ready and application health checks to pass before proceeding. A successful drain only confirms eviction, not replacement-pod readiness. Workloads need sufficient replicas, readiness probes, graceful termination, and appropriate PodDisruptionBudgets; zero downtime is not guaranteed. `--delete-emptydir-data` allows deletion of pods using `emptyDir` volumes and permanently loses their local data. Back up anything needed first. Do not bypass a blocking PodDisruptionBudget; investigate unavailable replicas or insufficient capacity instead.
{: .prompt-warning }
<!-- markdownlint-restore -->

In another terminal, inspect pod placement and readiness with `kubectl get pods -A -o wide` and check application health after each drain. The loop pauses for confirmation before moving to the next node.

```powershell
foreach ($node in $nodes) {
  kubectl drain $node `
    --ignore-daemonsets `
    --delete-emptydir-data `
    --timeout=15m

  if ($LASTEXITCODE -ne 0) {
    throw "Drain failed: $node. Migration stopped; investigate before continuing."
  }

  $confirmation = Read-Host "Verify replacement pods are ready and application health is good after draining $node. Type 'continue' to proceed"
  if ($confirmation -ne "continue") {
    throw "Migration stopped for workload health verification."
  }
}
```

`--ignore-daemonsets` leaves DaemonSet pods running. If the loop stops, old nodes remain cordoned and some pods may already have moved. Resolve the cause and verify workload health before resuming.

Only delete the old AKS node pool after every node has drained successfully and workloads are healthy on the replacement pool.

## Check KEDA scaler logs

```powershell
kubectl get pods -n <keda-namespace>
kubectl logs <keda-operator-pod-name> -n <keda-namespace> -f
```

## Check cert-manager resources

Use these commands to troubleshoot certificate request failures in cert-manager.

### Get certificate information

```powershell
kubectl get certificate -n <namespace-name>
```

### Get certificate request information

```powershell
kubectl get certificaterequest -n <namespace-name>
```

### Watch certificate challenges

```powershell
kubectl get challenges -n <namespace-name> -w
```
