# Stack ML « Breast Cancer » : CI/CD avec GitHub Actions

Ce dépôt automatise le déploiement de la stack Kubernetes du TP (MinIO, Job d'entraînement, Redis, API FastAPI, front Streamlit) avec **GitHub Actions** :

- **CI** (`ci.yml`) : à chaque push et pull request, un Minikube jetable est créé sur un runner GitHub, les images sont construites, la stack est déployée et l'API est testée.
- **CD** (`cd.yml`) : si la CI est verte sur `main`, un **runner auto-hébergé** (le PC du TP, avec Minikube) reconstruit l'image de l'API, fait un rolling update, teste l'Ingress et déclenche un **rollback automatique** en cas d'échec.

---

## 1. Tableau des tests réalisés

| Test | Scénario | Ce qu'on provoque | CI | CD | Résultat attendu |
|---|---|---|---|---|---|
| **0** | Fonctionnement normal | Rien (état sain) | ✅ verte | ✅ verte | La nouvelle version est déployée |
| **1** | Manifeste invalide | `kind: Deploymentt` dans `06-api.yaml` | ❌ rouge | ⏭ skipped | La CI bloque, la production n'est pas touchée |
| **2** | Image introuvable | `image: bc-api:9.9` dans `06-api.yaml` | ❌ rouge (timeout) | ⏭ skipped | La CI détecte les Pods en `ErrImagePull`, la production n'est pas touchée |
| **3** | Production inaccessible | `minikube tunnel` coupé pendant la CD | ✅ verte | ❌ rouge | Le test Ingress échoue, **rollback automatique** vers l'ancienne version |

---

## 2. Structure du dépôt

```
.
├── .github/workflows/
│   ├── ci.yml
│   └── cd.yml
├── tp-ml-k8s/
│   ├── app/            (trainer, api, front + Dockerfiles)
│   ├── k8s/            (manifestes 02 à 09)
│   └── scripts/
├── screens/            (captures de ce README)
└── .gitignore          (01-secrets.yaml, actions-runner/)
```

`01-secrets.yaml` n'est **jamais** dans Git : les Secrets Kubernetes sont créés par la CI depuis les **secrets GitHub** (`MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `API_KEY`).

---

## 3. Fonctionnement du pipeline

![pipeline:](screens/pipeline.png)

**Pourquoi un runner auto-hébergé ?** Minikube tourne sur le PC du TP : un runner du cloud ne peut pas l'atteindre.

---

## 4. Tests

### Test 0 : fonctionnement normal (CI et CD vertes)

Un push sur `main` déclenche la CI, puis la CD. Les deux réussissent et la nouvelle image (tag = SHA du commit) est déployée sans coupure.

![Test 0 : CI et CD vertes](screens/test0-ci-cd-vert.png)

---

### Test 1 : manifeste invalide

**Provocation** : dans `tp-ml-k8s/k8s/06-api.yaml`, `kind: Deployment` devient `kind: Deploymentt`.

**Résultat** : l'étape « Déployer la stack » échoue, la CI est rouge et la CD est ignorée (`skipped`). La production reste intacte.

**Capture 1 : CI rouge et CD skipped**

![Test 1 : CI rouge, CD skipped](screens/test1-ci-rouge-cd-skipped.png)

**Capture 2 : l'erreur dans l'étape « Déployer la stack »**

![Test 1 : erreur dans la stack](screens/test1-erreur-stack.png)

**Correction** : retour à `kind: Deployment`, push, CI et CD de nouveau vertes.

---

### Test 2 : image introuvable

**Provocation** : dans `06-api.yaml`, `image: bc-api:1.0` devient `image: bc-api:9.9`.

**Résultat** : les Pods API passent en `ErrImagePull`, `rollout status` expire, la CI est rouge et la CD est ignorée. La production reste intacte.

**Capture 1 : CI rouge et CD skipped**

![Test 2 : CI rouge, CD skipped](screens/test2-ci-rouge-cd-skipped.png)

**Capture 2 : l'erreur dans l'étape « Déployer la stack » (timeout)**

![Test 2 : erreur dans la stack](screens/test2-erreur-stack.png)

**Correction** : retour à `image: bc-api:1.0`, push, CI et CD de nouveau vertes.

---

### Test 3 : échec de la CD et rollback automatique

**Provocation** : le code est correct (la CI passe), mais `minikube tunnel` est coupé pendant la CD. Le rolling update réussit, le test via `http://bc.local/api/info` échoue, puis l'étape de rollback s'exécute.

**Capture 1 : état avant le test** (image déployée et historique des révisions)

```powershell
kubectl get deploy bc-api -o jsonpath="{.spec.template.spec.containers[0].image}"
kubectl rollout history deployment/bc-api
```

![Test 3 : état avant](screens/test3-1-avant.png)

**Capture 2 : CI verte et CD rouge**

![Test 3 : CI verte, CD rouge](screens/test3-2-ci-verte-cd-rouge.png)

**Capture 3 : détail du job `deploy`** (Rolling update ✅, Test via Ingress ❌, Rollback ✅)

![Test 3 : détail du job deploy](screens/test3-3-job-deploy.png)

**Capture 4 : log de l'étape « Rollback si échec »** (`deployment.apps/bc-api rolled back`)

![Test 3 : log du rollback](screens/test3-4-log-rollback.png)

**Capture 5 : état après le rollback** (même image qu'avant, nouvelle révision dans l'historique)

```powershell
kubectl get deploy bc-api -o jsonpath="{.spec.template.spec.containers[0].image}"
kubectl rollout history deployment/bc-api
kubectl get rs -l app=bc-api
```

![Test 3 : état après](screens/test3-5-apres.png)

---

## 5. Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|---|---|---|
| `docker build` échoue dans la CI (`404 page not found`) | Minikube démarre en `containerd` sur le runner GitHub | `container-runtime: docker` dans `setup-minikube` |
| `path "app/trainer" not found` | Le projet est dans le sous-dossier `tp-ml-k8s/` | `working-directory: tp-ml-k8s` dans la CI |
| `the path "k8s/02-configmaps.yaml" does not exist` | `k8s/` était à la racine du dépôt | Déplacement de `k8s/` dans `tp-ml-k8s/` |
| `services "bc-api" not found` | Le Service est dans `07-api-service.yaml`, non appliqué | Ajout du fichier dans l'étape de déploiement |
| Rolling update en timeout (`ErrImagePull`) | L'image `bc-api:<sha>` n'était pas chargée dans Minikube | Build et `minikube image load` vérifiés (`$LASTEXITCODE`, `minikube image ls`) |
| Push refusé (`fetch first`) | Des commits existaient sur GitHub | `git pull --no-rebase origin main` avant `git push` |
| Dossier `actions-runner/` suivi par Git | Le runner est dans le dossier du projet | `git rm -r --cached` et ajout dans `.gitignore` |

---

## 6. Limites connues

- `kubectl set image` modifie le cluster mais pas `06-api.yaml` : un `kubectl apply -f 06-api.yaml` ultérieur ramènerait `bc-api:1.0` (dérive). Une approche GitOps mettrait à jour le fichier dans Git.
- Le runner auto-hébergé doit être lancé (`.\run.cmd`), avec Minikube et `minikube tunnel` actifs, pour que la CD s'exécute.
