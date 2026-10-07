This is a quick cheat sheet for common commands/scripts that you may use in your day-to-day travels.
# git
- `git fetch --prune` - Prunes remote branches that no longer exist on the server (Does not remove your local branch)
- `git branch -vv | awk '/: gone]/ {print $1}' | xargs git branch -D` - Delete all local branches whose remotes have been pruned

---

# bash
- `watch -n 10 'ps -o pid,etime,stat,cmd -p PID'` - Same as running `ps aux PID` every 10 seconds, useful to watch for when a process completes. You can put multiple PIDs by separating them with a space.

---

# vi

- `dd` - delete current line
- `i` — enter insert mode at cursor position
- `o` — enter insert mode on a new line below the current line (this is what you want)
- `Escape` — go back to normal mode
- `hjkl` — move left/down/up/right in normal mode (or just use arrow keys)
- `:wq` — save and quit (type this in normal mode)
- `:q!` — quit without saving if you've made a mess

---

# Traefik
Test Traefik router/service without browser
```bash
curl -k --resolve "sub.example.com:443:192.168.1.100" https://sub.example.com
```
---

# Kubernetes
Delete all PVCs with the StorageClass `nfs-multimedia` or `nfs-backups` in a namespace
```bash
kubectl get pvc -n NAMESPACE --no-headers | awk '$6 == "nfs-multimedia" || $6 == "nfs-backups" {print $1}' | xargs kubectl delete pvc -n NAMESPACE 
```

Remove fiinalizers on all PVCs with StorageClass `nfs-multimedia` or `nfs-backups` in a namespace:
```bash
kubectl get pvc -n NAMESPACE --no-headers | awk '$6 == "nfs-multimedia" || $6 == "nfs-backups" {print $1}' | xargs -I{} kubectl patch pvc {} -n NAMESPACE  -p '{"metadata":{"finalizers":null}}'
```

Delete a single pvc:
```bash
kubectl delete pvc RESOURCE_NAME -n NAMESPACE 
```

Remove Finalizer from a single resource (Change `pvc` to the actual resource kind):
```bash
kubectl patch pvc RESOURCE_NAME -n NAMESPACE -p '{"metadata":{"finalizers":null}}'
```

Copy files from a folder on the host to a pod:
```bash
kubectl cp /path/to/local/folder/. namespace/podname:/path/in/pod/
```

Rolling restart on a deployment (Necessary after ConfigMap changes)
```bash
kubectl rollout restart deployment/APPNAME -n NAMESPACE
```

View the status of a rolling restart on a deployment (This command will hold the thread until everything is up and running)
```bash
kubectl rollout status deployment/APPNAME -n NAMESPACE
```

View the previous pods logs (Good for crash-loops where you can't see the logs)
```bash
kubectl logs --previous
```
Example:
```bash
kubectl logs -n librechat deployment/rag-api --previous
```

## ArgoCD
Login:
```bash
argocd login DOMAIN.COM
```

Sync an app:
```bash
argocd app sync APP_NAME 
```

Refresh a single app:
```bash
argocd app get APP_NAME --refresh
```

Refresh all apps
```bash
argocd app list -o name | xargs -I {} argocd app get {} --refresh
```

---

# Cloud
## Azure
Login using device code (Required with dev container)
```bash
az login --use-device-code
```

Change Subscription
```bash
az account set --subscription "Name of Subscription"
```

SSH to VM
```bash
az ssh vm -g resource_group_name -n vm_name_in_az
```

# Docker
Run this devcontainer with `.ssh` volume
```bash
docker run -it -rm --user vscode -v "$HOME/.ssh":/home/vscode/.ssh taegost/devops-toolbox:latest bash
```