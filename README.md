# LLM on Kubernetes

DeepSeek-R1 1.5B running on Ollama, on a single-node Kubernetes cluster
(minikube) hosted on an AWS EC2 instance. A home lab for learning Kubernetes
the hands-on way: the model is small enough to fit a cheap box, and every
failure along the way was a real one.

Built by Andre Sobers, Nov 2026.

## What it is

- **Model:** `deepseek-r1:1.5b` (1.1 GB), served by Ollama
- **Cluster:** minikube, docker driver, Kubernetes v1.37.0
- **Host:** EC2 `t3.medium` — 2 vCPU / 4 GB RAM, Ubuntu, us-east-1
- **Storage:** 20Gi PersistentVolumeClaim `ollama-data` (storageClass
  `standard`) mounted at `/root/.ollama`, so the pulled model survives pod
  restarts
- **Access:** ClusterIP Service `ollama` on port 11434 (in-cluster only)

Verified working: `ollama run deepseek-r1:1.5b` answered `2 + 2 equals 4`
with its reasoning trace. **CPU-only inference — about a minute per short
answer including model load.** No GPU on this box, and none is needed for the
point of the lab.

## Architecture

```
EC2 t3.medium (2 vCPU / 4 GB RAM, 100 GB root disk)
└── minikube (docker driver, --cpus=2 --memory=3072)
    └── namespace ai-lab
        ├── Deployment/ollama (ollama/ollama:latest, 1 replica)
        │   ├── limits: cpu 2 / memory 2Gi
        │   └── volumeMount: /root/.ollama → PVC ollama-data (20Gi)
        └── Service/ollama (ClusterIP, port 11434)
```

## Reproduce it

On an EC2 instance (or any Linux box with Docker):

```bash
# 1. Install minikube + kubectl, then start a small single-node cluster.
#    3072 MB is tight on a 4 GB box — minikube warns about system overhead.
minikube start --driver=docker --cpus=2 --memory=3072

# 2. Apply the manifests (namespace, PVC, Deployment, Service)
kubectl apply -f ollama-deployment.yaml

# 3. Wait for the pod, then pull the model inside it
kubectl -n ai-lab rollout status deploy/ollama
kubectl exec -n ai-lab deploy/ollama -- ollama pull deepseek-r1:1.5b

# 4. Chat with it
kubectl exec -n ai-lab deploy/ollama -- ollama run deepseek-r1:1.5b "2 + 2 equals?"
```

## The disk-full lesson

The first attempt failed before it started: the 8 GB root disk ran out of
space mid-pull — the pod's image pull died with `no space left on device`
while extracting the `ollama/ollama:latest` layer into containerd's
overlayfs. The old pod sat stuck in `ContainerCreating` for over a week.

The fix was two parts:

1. **Expand the root EBS volume 8 GB → 100 GB** (and grow the filesystem).
   A 1.5B model is small; the container runtime, image layers, and model
   cache together are not.
2. **Give the model persistent storage.** The original manifest had no
   volume, so a pulled model would vanish on pod restart. The 20Gi PVC at
   `/root/.ollama` fixes that.

One more snag on the way: the new pod stayed `Pending` with
`Insufficient cpu` because the old pod was still running and both requested
1 CPU on a 2-vCPU node. The fix was a rollout strategy of
`maxSurge: 0, maxUnavailable: 1` — terminate the old pod before starting
the new one.

**Takeaway: size the box for the model, and size the disk for the runtime.**
A 7B model will not fit in 4 GB RAM — 1.5B is the right call for this box.

## What this lab does not cover

This repo is a build log: provisioning, manifests, storage, and the fixes
for real failures. It is not a guide to attacking or jailbreaking models,
and it contains no prompt-injection or red-team instructions.

## Current state

The EC2 instance (`kubernetesllm`) is currently stopped, so the lab is
offline until it is started again. The manifests in this repo are the
documented configuration from the Nov 15, 2026 build; if the live files
differ when the instance is next up, the live files win.
