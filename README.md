# GitOps demo with argocd 
Created web-gitops app with 3 replicas on `containerPort: 80` running on local kind-cluster. Then created service to get endpoints to open app on localhost browser. 

## How it works:
After pushing it to git commit. Now, argocd analyse and then compare desired state(git) with cluster(live). With auto_sync on, Argocd will apply automatically. First it marked status as OutOfSync and auto-sync can be paired with self-heal(puts the cluster back to match Git if someone has changed it by hand,) and prune(deletes things that were removed from Git). ArgoCD notices a change in about 3 mins or right away after a manual Refresh.

## How do I run it:
1.  Installed the kind-cluster. 
2.  Created a new cluster.
3.  Then installed argocd.
4.  Then using port-forward with command `kubectl port-forward svc/argocd-server -n argocd 8080:443` for argocd. 
5.  Then open `https://localhost:8080` and login with admin user.
6.  The created app with following detail 
       a. Give the name: `web-gitops`
       b. Repository URL: `https://github.com/Suraj021194/argocd`
       c. Cluster: demo and namespace: default
       d. Sync policy: automatic, Sync with and  without: prune
       e. Path: .

## What I learned and next steps
1. I learned that deploy an app from git to cluster and sync it.
2. In git, I have used "git revert" which is rollback. If we committed wrong then using `git revert` we can rollback.
3. I learned about outofsync -> I did one mistake i spelt limit and request, the API server silently dropped the misspelt field, which turned outofsync was showing in argocd after push the code to git and argocd tried to sync
4. Before every push I checked with command `kubectl apply --dry-run=server --validate=strict` whether something wrong or not
5. Probe: 
  Add probes with Readiness, Liveness and Startup. Check that if it is fail, check the what is the cause for failing 