# DevOps Study Roadmap

A 16-week study plan and progress tracker for DevOps (L1) interviews.

**Live tracker:** open [`index.html`](index.html), or turn on GitHub Pages for this repo (Settings > Pages > Deploy from branch > `main` / root) and open `https://<your-username>.github.io/<repo-name>/`. Tap a box to move a subtopic from to do, to studying, to done. Progress is saved in your browser; use **Export progress** and **Import progress** at the bottom of the page to move it between devices.

**In this README:** tick the boxes by editing the file on GitHub (change `[ ]` to `[x]`), and GitHub shows the progress on each list.

Built from the 40 PDFs in the PNex Notes folder (Pathnex course notes plus the questions folder). Each tool lists the subtopics interviewers ask about, and the PDFs that cover them. Topics marked **(gap)** are common L1 questions the PDFs don't cover well; extra notes for those come in step 2.

Study order follows the DevOps Roadmap 2026 PDF: foundations first, then cloud, containers, IaC, CI/CD, observability, and security. AI for DevOps runs alongside from week 1, a little each day.

## Schedule

| Week | Main topic | AI for DevOps (alongside) |
|---|---|---|
| 1 | Linux | RAG |
| 2 | Networking basics | ↳ continued |
| 3 | Git | LLM basics for engineers (gap) |
| 4 | AWS (part 1 of 2) | ↳ continued |
| 5 | AWS (part 2 of 2) | AI agents (gap) |
| 6 | Docker | ↳ continued |
| 7 | Kubernetes (part 1 of 2) | MCP (gap) |
| 8 | Kubernetes (part 2 of 2) | ↳ continued |
| 9 | Helm, Argo CD and GitOps | AI coding assistants in daily DevOps work (gap) |
| 10 | Terraform | ↳ continued |
| 11 | Ansible | AIOps (gap) |
| 12 | GitLab CI and Jenkins, Change management | ↳ continued |
| 13 | Monitoring and logging | Guardrails (gap) |
| 14 | Kafka | ↳ continued |
| 15 | SSL/TLS, DevSecOps | Running AI workloads (gap) |
| 16 | SRE | ↳ continued |

## Phase 1: Foundations

### 1. Linux

_Week 1_ · Sources: Linux Commands, Linux Questions, Linux_Scripting

- [ ] File system, paths, file and directory commands (ls, find, grep vs egrep, less, head, tail, wc, diff)
- [ ] Permissions, ownership, users, groups, sudoers, inode
- [ ] Processes and services (ps, top, kill, systemctl, journalctl)
- [ ] Disk and memory (df, du, free, mount)
- [ ] Networking commands (ip, ss, netstat, ping, curl, traceroute, nslookup/dig)
- [ ] SSH keys and remote access
- [ ] Package management (apt, yum), tar, gzip
- [ ] Bash scripting: variables, loops, conditions, functions, exit codes, cron
- [ ] **(gap)** Troubleshooting scenarios: high CPU, disk full, service not starting, cannot SSH

### 2. Networking basics (gap)

_Week 2_

Only partly covered (ports page in Important Topics, 4XX and 5XX Errors).

- [ ] OSI and TCP/IP layers, TCP vs UDP
- [ ] DNS resolution step by step, record types
- [ ] HTTP/HTTPS request flow, status codes 4xx and 5xx (your 4XX and 5XX Errors PDF)
- [ ] Common port numbers
- [ ] CIDR and subnetting basics
- [ ] Load balancer, reverse proxy, Nginx basics

### 3. Git

_Week 3_ · Sources: Git, Git Interview Questions

- [ ] Setup, clone, commit, push, pull vs fetch
- [ ] Branching strategies (Git Flow, trunk-based)
- [ ] Merge vs rebase, resolving conflicts
- [ ] Reset (soft, mixed, hard) vs revert, stash, cherry-pick
- [ ] Clone vs fork, pull requests and code review
- [ ] Hooks and pre-commit checks

## Phase 2: Cloud

### 4. AWS

_Week 4–5_ · Sources: Aws Notes, Quick Revision, Important Topics, Azure with Aws Services

- [ ] IAM: users, groups, roles, policies, MFA, STS
- [ ] VPC: subnets (public vs private), route tables, IGW, NAT gateway, peering, Transit Gateway
- [ ] Security groups vs NACLs, bastion host, Session Manager
- [ ] EC2, AMIs, pricing (On-Demand, Reserved, Spot, Savings Plans), Auto Scaling
- [ ] ELB: ALB vs NLB
- [ ] Storage: S3 (classes, pricing, versioning, lifecycle), EBS, EFS, Glacier
- [ ] Route 53, CloudFront
- [ ] CloudWatch, CloudTrail
- [ ] Lambda and serverless, EC2 vs Lambda
- [ ] Databases: RDS, Aurora, DynamoDB, ElastiCache
- [ ] SQS vs SNS
- [ ] EKS, ECS, Fargate
- [ ] Landing Zone, Control Tower, Organizations
- [ ] Cost tools: Cost Explorer, Budgets, Trusted Advisor
- [ ] Azure and Azure DevOps equivalents of each AWS service

## Phase 3: Containers and orchestration

### 5. Docker

_Week 6_ · Sources: Docker, Docker Hub_Registry, Sample Docker file

- [ ] Containers vs VMs, images, layers, Docker Engine
- [ ] Dockerfile instructions (CMD vs ENTRYPOINT, COPY vs ADD), best practices
- [ ] Multi-stage builds, image size reduction
- [ ] Volumes and bind mounts
- [ ] **(gap)** Docker networking (bridge, host, overlay)
- [ ] Docker Compose
- [ ] Registries: Docker Hub vs private registry (ECR, Harbor), docker login, push and pull

### 6. Kubernetes

_Week 7–8_ · Sources: Kubernetes, Kubernetes_Interview_Notes, Yaml format for different kinds, Kubernetes upgrade steps, EKS Data

- [ ] Architecture: API server, etcd, scheduler, controller manager, kubelet, kube-proxy
- [ ] What happens when you create a Pod
- [ ] Pods, init containers, ReplicaSets, Deployments, StatefulSets, DaemonSets, Jobs, CronJobs
- [ ] Services (ClusterIP, NodePort, LoadBalancer), Ingress, how outside traffic reaches a Pod
- [ ] ConfigMaps and Secrets
- [ ] Probes: liveness, readiness, startup
- [ ] Scheduling: node affinity, pod affinity and anti-affinity, taints and tolerations
- [ ] Storage: PV, PVC, StorageClass
- [ ] Autoscaling: HPA, VPA, Cluster Autoscaler
- [ ] Rolling updates and rollbacks
- [ ] RBAC, namespaces, resource requests and limits
- [ ] EKS cluster upgrade steps
- [ ] Debugging: CrashLoopBackOff, ImagePullBackOff, Pending pods, OOMKilled (kubectl logs, describe, events, exec)

### 7. Helm

_Week 9_ · Sources: Helm, Helm Lab

- [ ] Chart structure (Chart.yaml, values.yaml, templates)
- [ ] Install, upgrade, rollback, release history
- [ ] Values per environment (dev, stage, prod)
- [ ] Templating basics: helpers, conditionals, loops

### 8. Argo CD and GitOps

_Week 9_ · Sources: ArgoCD, Helm Lab

- [ ] GitOps principles: Git as source of truth
- [ ] Application object, sync (manual vs auto), health, drift detection, self-heal
- [ ] Deploying Helm charts with Argo CD on EKS
- [ ] RBAC and multi-team setup

## Phase 4: Infrastructure as code

### 9. Terraform

_Week 10_ · Sources: Terraform, Terraform Questions, Terraform CLI Output

- [ ] Workflow: init, fmt, validate, plan, apply, destroy
- [ ] Providers, resources, variables, outputs, data blocks
- [ ] State: where it lives, remote backend (S3), state locking and unlock, drift
- [ ] Import existing resources, terraform state show
- [ ] Modules and workspaces
- [ ] count vs for_each, depends_on
- [ ] Lifecycle: create_before_destroy, prevent_destroy, ignore_changes
- [ ] Provisioners, null_resource, taint (and replace)
- [ ] Handling sensitive values
- [ ] Reading plan output (+ create, ~ change, - destroy)

### 10. Ansible

_Week 11_ · Sources: Ansible, Ansible Playbook Run Results, Ansible installation in a Virtual Environment

- [ ] Agentless model, SSH, control node vs managed nodes
- [ ] Inventory, ad hoc commands, playbooks, roles
- [ ] Modules (file, package, service, template), handlers
- [ ] Variables, facts, conditionals, loops
- [ ] Reading playbook run results (ok, changed, failed, skipped)
- [ ] Ansible vs Terraform

## Phase 5: CI/CD

### 11. GitLab CI and Jenkins

_Week 12_ · Sources: CI_CD, Quick Revision, Important Topics

- [ ] CI vs continuous delivery vs continuous deployment
- [ ] GitLab: .gitlab-ci.yml, stages, jobs, runners, artifacts, variables
- [ ] **(gap)** Jenkins: declarative vs scripted pipeline, agents, Jenkinsfile, plugins
- [ ] Deployment strategies: rolling, blue/green, canary
- [ ] Artifact repositories (Nexus, Artifactory, ECR)
- [ ] End-to-end pipeline: code, build, scan, image, push, Helm or Argo CD deploy

### 12. Change management

_Week 12_ · Sources: CAB_CR_Freeze

- [ ] Change request types: standard, normal, emergency
- [ ] CAB review checklist, rollback plan, change freeze windows

## Phase 6: Observability

### 13. Monitoring and logging

_Week 13_ · Sources: DataDog, ELK, EKS Prometheus Grafana Setup, 4XX and 5XX Errors

- [ ] Metrics vs logs vs traces
- [ ] Datadog: agent install (Linux, Helm), dashboards, monitors, APM, integrations
- [ ] ELK: Elasticsearch, Logstash or Beats, Kibana; shards and replicas formula; ILM
- [ ] Prometheus and Grafana on EKS (kube-prometheus-stack)
- [ ] **(gap)** PromQL basics and alert rules
- [ ] Troubleshooting 5xx errors (500, 502, 503, 504)

### 14. Kafka

_Week 14_ · Sources: Kafka, Kafka_Interview_QA

- [ ] Brokers, topics, partitions, offsets, replication, ISR
- [ ] Producers, consumers, consumer groups, rebalancing
- [ ] ZooKeeper vs KRaft
- [ ] Message ordering, commit modes
- [ ] Security: listeners, SASL/JAAS, ACLs; MSK and Confluent

## Phase 7: Security and reliability

### 15. SSL/TLS

_Week 15_ · Sources: SSL Certificate

- [ ] How TLS works (handshake, certificate chain)
- [ ] Self-signed vs CA-signed, generating a CSR with openssl
- [ ] Installing a certificate on Nginx, AWS ACM
- [ ] **(gap)** Debugging expired or mismatched certificates

### 16. DevSecOps

_Week 15_ · Sources: Secutity Tools

- [ ] SAST (SonarQube, Semgrep), SCA (Snyk, Trivy), DAST (OWASP ZAP)
- [ ] Container and IaC scanning
- [ ] Secrets management (AWS Secrets Manager, Vault, Kubernetes Secrets)
- [ ] Where each scan sits in the pipeline

### 17. SRE

_Week 16_ · Sources: SRE

- [ ] SLI, SLO, SLA, error budgets
- [ ] Toil and automation
- [ ] Incident response, runbooks, on-call
- [ ] Postmortems and RCA, MTTR and MTTD

## Running alongside: AI for DevOps

Sources: RAG (the only AI PDF). Everything below except RAG is a (gap) I'll fill in step 2.

- [ ] RAG: embeddings, vector databases, chunking, retriever, RAG vs fine-tuning (covered) _(weeks 1–2)_
- [ ] **(gap)** LLM basics for engineers: tokens, context window, hallucination, prompt structure _(weeks 3–4)_
- [ ] **(gap)** AI agents: what makes an agent (LLM plus tools plus loop), agents vs chatbots _(weeks 5–6)_
- [ ] **(gap)** MCP (Model Context Protocol) and how agents call tools like kubectl, AWS, GitHub _(weeks 7–8)_
- [ ] **(gap)** AI coding assistants in daily DevOps work (writing Terraform, Dockerfiles, pipelines) and reviewing their output _(weeks 9–10)_
- [ ] **(gap)** AIOps: anomaly detection, alert noise reduction, AI-assisted RCA _(weeks 11–12)_
- [ ] **(gap)** Guardrails: least-privilege access for agents, human approval for production changes, secrets safety, audit logs _(weeks 13–14)_
- [ ] **(gap)** Running AI workloads: GPUs on Kubernetes, model serving, cost basics _(weeks 15–16)_
