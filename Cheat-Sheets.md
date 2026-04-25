This is a quick cheat sheet for common commands/scripts that you may use in your day-to-day travels.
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
kubectl get pvc -n namespace --no-headers | awk '$6 == "nfs-multimedia" || $6 == "nfs-backups" {print $1}' | xargs kubectl delete pvc -n arr-stack
```

Remove fiinalizers on all PVCs with StorageClass `nfs-multimedia` or `nfs-backups` in a namespace:
```bash
kubectl get pvc -n namespace --no-headers | awk '$6 == "nfs-multimedia" || $6 == "nfs-backups" {print $1}' | xargs -I{} kubectl patch pvc {} -n arr-stack -p '{"metadata":{"finalizers":null}}'
```

Delete a single pvc:
```bash
kubectl delete pvc pvc_name -n namespace
```

Remove Finalizer from a single resource:
```bash
kubectl patch pvc resource_name -n namespace -p '{"metadata":{"finalizers":null}}'
```

Copy files from a folder on the host to a pod:
```bash
kubectl cp /path/to/local/folder/. namespace/podname:/path/in/pod/
```

## ArgoCD
Login:
```bash
argocd login domain.com
```

Sync an app:
```bash
argocd app sync app_name
```
