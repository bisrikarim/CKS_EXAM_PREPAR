## 1. Network Policies

### Setup initial — Créer l'environnement de test

Avant toute manipulation, créer les objets de base (namespace + 3 Pods) :

```yaml
# Fichier : setup.yaml
apiVersion: v1
kind: Namespace
metadata:
  labels:
    app: orion       # Label utilisé plus tard dans les NetworkPolicies (namespaceSelector)
  name: g04
---
apiVersion: v1
kind: Pod
metadata:
  labels:
    tier: backend    # Label clé pour la sélection dans les NetworkPolicies
  name: backend
  namespace: g04
spec:
  containers:
  - image: bmuschko/nodejs-hello-world:1.0.0
    name: hello
    ports:
    - containerPort: 3000   # Port exposé par l'app Node.js
  restartPolicy: Never
---
apiVersion: v1
kind: Pod
metadata:
  labels:
    tier: frontend
  name: frontend
  namespace: g04
spec:
  containers:
  - image: alpine
    name: frontend
    args:
    - /bin/sh
    - -c
    - while true; do sleep 5; done;   # Boucle infinie pour garder le Pod actif
  restartPolicy: Never
---
apiVersion: v1
kind: Pod
metadata:
  labels:
    tier: outside
  name: other          # Pod dans le namespace "default" — simule un Pod externe
spec:
  containers:
  - image: alpine
    name: other
    args:
    - /bin/sh
    - -c
    - while true; do sleep 5; done;
  restartPolicy: Never
```

```bash
# Créer tous les objets
kubectl apply -f setup.yaml

# Vérifier les Pods et leurs IPs dans g04
kubectl get pods -n g04 -o wide
# → backend  : IP ex. 10.0.0.43
# → frontend : IP ex. 10.0.0.193

# Vérifier le Pod dans le namespace default
kubectl get pods
# → other   Running
```

---

### Comportement par défaut

Sans NetworkPolicy, **tout Pod peut communiquer avec tout autre Pod**, quel que soit le namespace.

```bash
# Tester la connectivité depuis un Pod
kubectl exec frontend -it -n g04 -- /bin/sh
wget --spider --timeout=1 10.0.0.43:3000  # → remote file exists (pas de restriction)
```

---

### Deny-All Ingress (principe du moindre privilège)

**Règle de base** : bloquer tout, puis ouvrir au minimum requis.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: g04
spec:
  podSelector: {}         # {} = tous les Pods du namespace
  policyTypes:
  - Ingress               # Bloque tout trafic entrant ; l'Egress reste libre
```

```bash
kubectl apply -f deny-all-ingress-network-policy.yaml
# Résultat : wget timeout depuis tous les Pods
```

---

### Allow Fine-Grained Ingress (trafic sélectif)

Les NetworkPolicies sont **additives** : on cumule les règles pour ouvrir progressivement.

```bash
# Identifier les labels nécessaires pour la sélection
kubectl get ns g04 --show-labels          # → app=orion
kubectl get pods -n g04 --show-labels     # → tier=backend, tier=frontend
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-ingress
  namespace: g04
spec:
  podSelector:
    matchLabels:
      tier: backend        # S'applique uniquement au Pod backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          app: orion       # Namespace source autorisé
      podSelector:
        matchLabels:
          tier: frontend   # Pod source autorisé (ET logique avec namespaceSelector)
    ports:
    - protocol: TCP
      port: 3000           # Seul ce port est ouvert
```

> ⚠️ **Piège** : `namespaceSelector` + `podSelector` au même niveau = **ET logique** (même élément `from`).  
> Séparés par `-` = **OU logique** (deux entrées distinctes dans `from`).

---

### Protéger le Metadata Server Cloud (Egress)

Le metadata server AWS est accessible sur `169.254.169.254`. Un Pod compromis peut l'atteindre et voler des tokens.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress-metadata-server
  namespace: a12
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0           # Autoriser tout le trafic sortant...
        except:
        - 169.254.169.254/32      # ...sauf le metadata server AWS
```

---

## 2. CIS Benchmark & kube-bench

### Principe

Le **CIS Kubernetes Benchmark** est un catalogue de bonnes pratiques de sécurité pour les composants du cluster (API server, etcd, kubelet...).

**kube-bench** automatise la vérification de ces règles.

---

### Exécution

```bash
# Vérification du control plane
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml

# Attendre la complétion du Job
kubectl get pods   # → kube-bench-master-xxxxx   Completed

# Lire les résultats
kubectl logs kube-bench-master-8f6qh

# Ou sauvegarder dans un fichier
kubectl logs kube-bench-master-8f6qh > results.txt
```

---

### Structure du rapport kube-bench

| Marqueur | Signification |
|----------|---------------|
| `[PASS]` | Vérification réussie |
| `[FAIL]` | Problème détecté → à corriger |
| `[WARN]` | Vérification manuelle requise |
| `== Remediations ==` | Actions correctives proposées |
| `== Summary ==` | Bilan global (pass/fail/warn) |

---

### Corriger un problème détecté

Exemple : ajouter le plugin `AlwaysPullImages` à l'API server.

```bash
# Éditer le manifest statique de l'API server
sudo vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

```yaml
# Dans la section spec.containers[].command :
- --enable-admission-plugins=NodeRestriction,AlwaysPullImages
# L'API server redémarre automatiquement après la modification
```

```bash
# Vérifier que la correction est effective
kubectl delete job kube-bench-master
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml
kubectl logs <nouveau-pod> | grep 1.2.12   # → [PASS]
```

> 📁 Les manifests des composants control plane sont dans : `/etc/kubernetes/manifests/`

---

### Ports par défaut à connaître (CKS)

**Control Plane :**
| Port | Composant |
|------|-----------|
| 6443 | API server |
| 2379-2380 | etcd |
| 10250 | Kubelet API |
| 10259 | kube-scheduler |
| 10257 | kube-controller-manager |

**Worker Node :**
| Port | Composant |
|------|-----------|
| 10250 | Kubelet API |
| 30000-32767 | NodePort Services |

---

## 3. Ingress avec TLS Termination

### Architecture

```
Client HTTPS → Ingress (TLS termination) → Service → Pods (HTTP interne)
```

L'Ingress déchiffre le TLS ; la communication **en aval reste en HTTP**.

---

### Étape 1 — Générer le certificat TLS

```bash
openssl req -nodes -new -x509 \
  -keyout accounting.key \
  -out accounting.crt \
  -subj "/CN=accounting.tls"
```

---

### Étape 2 — Créer le Secret TLS

```bash
# Méthode impérative (recommandée à l'exam, pas besoin d'encoder en base64)
kubectl create secret tls accounting-secret \
  --cert=accounting.crt \
  --key=accounting.key \
  -n t75
```

```yaml
# Équivalent déclaratif
apiVersion: v1
kind: Secret
metadata:
  name: accounting-secret
  namespace: t75
type: kubernetes.io/tls    # Type obligatoire
data:
  tls.crt: <base64>        # Valeur base64 du certificat
  tls.key: <base64>        # Valeur base64 de la clé privée
```

```bash
# Encoder manuellement si nécessaire
base64 accounting.crt
```

---

### Étape 3 — Créer l'Ingress

```bash
# Méthode impérative
kubectl create ingress accounting-ingress \
  --rule="accounting.internal.acme.com/*=accounting-service:80,tls=accounting-secret" \
  -n t75
```

```yaml
# Équivalent déclaratif
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: accounting-ingress
  namespace: t75
spec:
  tls:
  - hosts:
    - accounting.internal.acme.com
    secretName: accounting-secret     # Référence au Secret TLS
  rules:
  - host: accounting.internal.acme.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: accounting-service
            port:
              number: 80
```

```bash
# Vérifier : le port 443 doit apparaître
kubectl get ingress -n t75
# NAME                 CLASS   HOSTS   ADDRESS   PORTS
# accounting-ingress   nginx   ...     ...       80, 443  ← TLS activé

kubectl describe ingress accounting-ingress -n t75
# TLS: accounting-secret terminates accounting.internal.acme.com
```

---

## 4. Kubernetes Dashboard — Sécurité

### Risques

- Le Dashboard expose une interface graphique complète sur le cluster
- Si exposé sans authentification → vecteur d'attaque (ex: attaque Tesla 2018)
- Par défaut : Service `ClusterIP` (accès interne uniquement)

---

### Installation

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.6.0/aio/deploy/recommended.yaml

# Vérifier les objets créés
kubectl get deployments,pods,services -n kubernetes-dashboard
```

---

### Accès temporaire (troubleshooting uniquement)

```bash
kubectl proxy
# Accès via : http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy
```

---

### Utilisateur Admin (droits complets)

```yaml
# ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
# ClusterRoleBinding → cluster-admin
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin       # Rôle built-in avec tous les droits
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
```

```bash
# Générer le Bearer Token (expire après 24h par défaut)
kubectl create token admin-user -n kubernetes-dashboard
# --ttl=40h pour changer la durée ; --ttl=0 pour ne jamais expirer
```

---

### Utilisateur Restreint (lecture seule)

```yaml
# ClusterRole personnalisé — get/list/watch uniquement
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-developer
rules:
- apiGroups: ['*']
  resources: ['*']
  verbs: [get, list, watch]    # Pas de create/update/delete/patch
- nonResourceURLs: ['*']
  verbs: [get, list, watch]
```

**Processus en 3 étapes :**
1. Créer un `ServiceAccount`
2. Créer un `ClusterRole` avec les verbes autorisés
3. Créer un `ClusterRoleBinding` pour lier les deux

---

### Arguments à éviter absolument

| Argument | Risque |
|----------|--------|
| `--insecure-port` | Expose un endpoint HTTP non chiffré |
| `--enable-insecure-login` | Login en HTTP au lieu de HTTPS |
| `--enable-skip-login` | Permet de contourner l'authentification |

---

## ✅ Points clés pour la CKS

### Network Policies
- `podSelector: {}` → sélectionne **tous** les Pods du namespace
- NetworkPolicies **additives** : toujours commencer par deny-all, puis ouvrir
- `namespaceSelector` + `podSelector` au même niveau = **ET** ; séparés = **OU**
- Bloquer `169.254.169.254/32` via `ipBlock.except` pour protéger le metadata server

### CIS Benchmark / kube-bench
- Fichiers de config control plane : `/etc/kubernetes/manifests/`
- Exécuter kube-bench via un **Job** sur le cluster
- `[FAIL]` → corriger le manifest YAML statique → redémarrage automatique du composant
- Connaître les ports par défaut : 6443 (API), 2379-2380 (etcd), 10250 (kubelet)

### Ingress TLS
- Ordre : `openssl` → `kubectl create secret tls` → `kubectl create ingress`
- Secret de type `kubernetes.io/tls` avec `tls.crt` et `tls.key`
- La référence se fait via `spec.tls[].secretName`
- Vérification : `PORTS` doit afficher `80, 443`

### Dashboard
- Ne jamais utiliser `--enable-skip-login` ou `--insecure-port`
- Token Bearer = `kubectl create token <serviceaccount> -n kubernetes-dashboard`
- Toujours créer des utilisateurs avec le **minimum de permissions** (principe du moindre privilège)

---

## ⚠️ Pièges fréquents à l'examen

1. **NetworkPolicy ET/OU** : la position du `-` dans `from[]` change tout — vérifier si `namespaceSelector` et `podSelector` sont sous le même `-` (ET) ou deux `-` séparés (OU).
2. **kube-bench** : ne pas oublier de supprimer l'ancien Job avant de relancer (`kubectl delete job kube-bench-master`).
3. **Secret TLS impératif** : utiliser `kubectl create secret tls` évite l'encodage base64 manuel — gain de temps à l'exam.
4. **Ingress sans controller** : un Ingress sans Ingress Controller installé ne fonctionne pas.
5. **Metadata server** : l'IP `169.254.169.254` est à mémoriser (AWS/GCP/Azure).
6. **Dashboard** : `kubectl proxy` est temporaire et non sécurisé — ne pas l'utiliser en production.

---

## 🏢 Exercices du Monde Réel

---

### Exercice 1 — Isolation réseau d'une application e-commerce multi-tiers

**Contexte entreprise :**  
Votre équipe SRE gère un cluster de production hébergeant une application e-commerce en 3 tiers : `frontend` (React), `api` (Node.js), `database` (PostgreSQL) dans le namespace `ecommerce`.  
Un audit de sécurité révèle que tous les Pods peuvent se parler librement — violation des exigences PCI-DSS.

**Mission :**
1. Bloquer tout trafic ingress et egress dans le namespace `ecommerce` par défaut
2. Autoriser uniquement : `frontend` → `api` (port 8080) et `api` → `database` (port 5432)
3. Autoriser l'egress DNS (port 53 UDP) pour tous les Pods
4. Vérifier l'isolation depuis un Pod externe

---

**Solution complète :**

```bash
# Étape 0 — Créer l'environnement de test
kubectl create namespace ecommerce
kubectl label namespace ecommerce env=production

kubectl run frontend --image=nginx -n ecommerce --labels="tier=frontend"
kubectl run api      --image=nginx -n ecommerce --labels="tier=api"
kubectl run database --image=postgres:14 -n ecommerce --labels="tier=database" \
  --env="POSTGRES_PASSWORD=secret"
kubectl run attacker --image=alpine -- /bin/sh -c "while true; do sleep 5; done"
# ↑ Pod "attacker" dans le namespace default, simulera un Pod compromis
```

```yaml
# Fichier : 01-deny-all.yaml
# Étape 1 — Bloquer TOUT (ingress + egress) dans le namespace ecommerce
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: ecommerce
spec:
  podSelector: {}          # Tous les Pods du namespace
  policyTypes:
  - Ingress
  - Egress                 # Les deux directions bloquées simultanément
```

```yaml
# Fichier : 02-allow-dns.yaml
# Étape 2 — Autoriser le DNS pour tous (sinon les appps ne peuvent pas résoudre les noms)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: ecommerce
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - ports:
    - protocol: UDP
      port: 53             # DNS — indispensable pour la résolution de noms de service
    - protocol: TCP
      port: 53
```

```yaml
# Fichier : 03-allow-frontend-to-api.yaml
# Étape 3 — Autoriser frontend → api sur le port 8080 uniquement
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: ecommerce
spec:
  podSelector:
    matchLabels:
      tier: api            # Règle appliquée sur le Pod api (destinataire)
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: frontend   # Seul le Pod frontend peut initier la connexion
    ports:
    - protocol: TCP
      port: 8080
```

```yaml
# Fichier : 04-allow-api-to-database.yaml
# Étape 4 — Autoriser api → database sur le port 5432 uniquement
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-database
  namespace: ecommerce
spec:
  podSelector:
    matchLabels:
      tier: database       # Règle appliquée sur le Pod database (destinataire)
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: api        # Seul le Pod api peut accéder à la base de données
    ports:
    - protocol: TCP
      port: 5432           # Port PostgreSQL
```

```bash
# Appliquer toutes les policies
kubectl apply -f 01-deny-all.yaml
kubectl apply -f 02-allow-dns.yaml
kubectl apply -f 03-allow-frontend-to-api.yaml
kubectl apply -f 04-allow-api-to-database.yaml

# Vérification — depuis le Pod attacker (namespace default) : DOIT échouer
kubectl exec attacker -it -- wget --spider --timeout=2 <IP-pod-api>:8080
# → wget: download timed out ✅ (bloqué)

# Vérification — depuis frontend vers api : DOIT réussir
kubectl exec frontend -it -n ecommerce -- wget --spider --timeout=2 <IP-pod-api>:8080
# → remote file exists ✅

# Vérification — depuis frontend vers database : DOIT échouer (pas de policy)
kubectl exec frontend -it -n ecommerce -- wget --spider --timeout=2 <IP-pod-database>:5432
# → wget: download timed out ✅ (bloqué — isolation correcte)

# Lister toutes les policies appliquées
kubectl get networkpolicies -n ecommerce
```

> 💡 **Leçon entreprise** : Dans un contexte PCI-DSS ou SOC2, chaque tier doit être isolé. La base de données ne doit jamais être accessible directement depuis le frontend — même dans le même namespace.

---

### Exercice 2 — Audit CIS & durcissement de l'API server en production

**Contexte entreprise :**  
Vous êtes ingénieur sécurité chez une fintech. Un pentest interne a révélé que l'API server de votre cluster de staging accepte des connexions anonymes et ne force pas la vérification des certificats kubelet. Votre CISO exige une conformité CIS Benchmark niveau 1 avant la mise en production.

**Mission :**
1. Lancer kube-bench et identifier les échecs critiques
2. Corriger les flags `--anonymous-auth` et `--kubelet-certificate-authority`
3. Activer le plugin d'admission `EventRateLimit`
4. Re-valider avec kube-bench

---

**Solution complète :**

```bash
# Étape 1 — Lancer l'audit kube-bench sur le control plane
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml

# Attendre la fin du Job
kubectl wait --for=condition=complete job/kube-bench-master --timeout=120s

# Sauvegarder le rapport complet
kubectl logs $(kubectl get pods -l job-name=kube-bench-master -o name) \
  > /tmp/audit-report.txt

# Filtrer uniquement les FAIL
grep "\[FAIL\]" /tmp/audit-report.txt
```

```bash
# Résultat typique (extrait) :
# [FAIL] 1.2.1  --anonymous-auth=false non défini
# [FAIL] 1.2.6  --kubelet-certificate-authority non défini
# [FAIL] 1.2.10 --enable-admission-plugins ne contient pas EventRateLimit
```

```bash
# Étape 2 — Éditer le manifest statique de l'API server
sudo cp /etc/kubernetes/manifests/kube-apiserver.yaml \
        /etc/kubernetes/manifests/kube-apiserver.yaml.bak  # ← TOUJOURS sauvegarder avant

sudo vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

```yaml
# Extrait du fichier kube-apiserver.yaml après corrections
spec:
  containers:
  - command:
    - kube-apiserver
    - --advertise-address=192.168.56.10
    - --allow-privileged=true
    - --authorization-mode=Node,RBAC

    # CORRECTION 1.2.1 — Désactiver l'authentification anonyme
    - --anonymous-auth=false

    # CORRECTION 1.2.6 — Vérifier les certificats du kubelet
    - --kubelet-certificate-authority=/etc/kubernetes/pki/ca.crt

    # CORRECTION 1.2.10 — Ajouter le plugin EventRateLimit
    - --enable-admission-plugins=NodeRestriction,AlwaysPullImages,EventRateLimit

    # CORRECTION 1.2.10 — Fichier de config du plugin EventRateLimit
    - --admission-control-config-file=/etc/kubernetes/admission/eventrate-config.yaml

    - --client-ca-file=/etc/kubernetes/pki/ca.crt
    # ... autres flags existants inchangés
```

```bash
# Créer le fichier de configuration EventRateLimit
sudo mkdir -p /etc/kubernetes/admission
sudo tee /etc/kubernetes/admission/eventrate-config.yaml <<EOF
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: EventRateLimit
  configuration:
    apiVersion: eventratelimit.admission.k8s.io/v1alpha1
    kind: Configuration
    limits:
    - type: Namespace
      qps: 50       # Max 50 requêtes/seconde par namespace
      burst: 100    # Burst autorisé
      cacheSize: 2000
EOF
```

```bash
# Monter le répertoire dans le Pod API server (ajouter dans kube-apiserver.yaml)
# Dans spec.containers[].volumeMounts :
#   - mountPath: /etc/kubernetes/admission
#     name: admission-config
#     readOnly: true
# Dans spec.volumes :
#   - hostPath:
#       path: /etc/kubernetes/admission
#       type: DirectoryOrCreate
#     name: admission-config

# Vérifier que l'API server a redémarré correctement
kubectl get pods -n kube-system | grep apiserver
# → kube-apiserver-<node>   1/1   Running   1   2m  (RESTARTS=1 = redémarrage ok)

# Étape 3 — Re-valider avec kube-bench
kubectl delete job kube-bench-master
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml
kubectl logs $(kubectl get pods -l job-name=kube-bench-master -o name) \
  | grep -E "1\.2\.(1|6|10)"
# → [PASS] 1.2.1  ✅
# → [PASS] 1.2.6  ✅
# → [PASS] 1.2.10 ✅
```

> 💡 **Leçon entreprise** : En production, automatisez kube-bench via un CronJob qui s'exécute chaque nuit et envoie les résultats dans votre SIEM (Splunk, Datadog...). Tout nouveau `[FAIL]` déclenche une alerte PagerDuty.

---

### Exercice 3 — Exposition sécurisée d'une API interne via Ingress HTTPS + Dashboard avec RBAC restreint

**Contexte entreprise :**  
Votre équipe DevOps doit exposer l'API REST du service `payments` (namespace `finops`) en HTTPS sur le domaine `payments.internal.corp.com`. Parallèlement, les développeurs junior doivent avoir accès au Dashboard Kubernetes en **lecture seule** (pas de droits de suppression ou de modification).

**Mission :**
1. Générer un certificat TLS auto-signé et créer l'Ingress HTTPS pour `payments`
2. Créer un utilisateur Dashboard en lecture seule pour les devs junior
3. Tester que les devs ne peuvent pas supprimer des Pods depuis le Dashboard

---

**Solution complète :**

```bash
# === PARTIE A : Ingress HTTPS pour l'API payments ===

# Étape 1 — Créer l'environnement
kubectl create namespace finops

kubectl create deployment payments-api \
  --image=nginx:1.25 \
  --replicas=2 \
  -n finops

kubectl expose deployment payments-api \
  --port=80 \
  --target-port=80 \
  --name=payments-svc \
  -n finops

# Vérifier
kubectl get all -n finops
```

```bash
# Étape 2 — Générer le certificat TLS (CN = domaine exact de l'Ingress)
openssl req -nodes -new -x509 \
  -keyout payments.key \
  -out payments.crt \
  -days 365 \
  -subj "/CN=payments.internal.corp.com/O=CorpFinOps"

# Étape 3 — Créer le Secret TLS (impératif = pas de base64 manuel)
kubectl create secret tls payments-tls-secret \
  --cert=payments.crt \
  --key=payments.key \
  -n finops

# Vérifier le secret
kubectl get secret payments-tls-secret -n finops -o yaml | grep type
# → type: kubernetes.io/tls ✅
```

```yaml
# Fichier : payments-ingress.yaml
# Étape 4 — Créer l'Ingress avec TLS termination
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payments-ingress
  namespace: finops
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"     # Forcer HTTPS (redirect HTTP → HTTPS)
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - payments.internal.corp.com
    secretName: payments-tls-secret    # Référence au Secret créé ci-dessus
  rules:
  - host: payments.internal.corp.com
    http:
      paths:
      - path: /api
        pathType: Prefix               # /api, /api/v1, /api/payments... tous couverts
        backend:
          service:
            name: payments-svc
            port:
              number: 80
      - path: /health
        pathType: Exact                # Endpoint de healthcheck — chemin exact uniquement
        backend:
          service:
            name: payments-svc
            port:
              number: 80
```

```bash
kubectl apply -f payments-ingress.yaml

# Vérification finale Ingress
kubectl get ingress -n finops
# → PORTS doit afficher 80, 443

kubectl describe ingress payments-ingress -n finops
# → TLS: payments-tls-secret terminates payments.internal.corp.com ✅

# Test HTTPS (ajouter dans /etc/hosts si cluster local)
echo "$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}') \
  payments.internal.corp.com" | sudo tee -a /etc/hosts

curl -k https://payments.internal.corp.com/health
# → 200 OK ✅  (-k ignore le certificat auto-signé)
```

```bash
# === PARTIE B : Dashboard Kubernetes — Utilisateur Dev Junior (lecture seule) ===

# Étape 5 — Créer le ServiceAccount pour les devs junior
kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dev-junior
  namespace: kubernetes-dashboard
EOF
```

```yaml
# Fichier : dev-junior-clusterrole.yaml
# Étape 6 — ClusterRole lecture seule sur les ressources courantes
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: dev-junior-readonly
rules:
# Ressources Kubernetes standard — lecture uniquement
- apiGroups: ["", "apps", "batch", "networking.k8s.io"]
  resources:
  - pods
  - deployments
  - replicasets
  - services
  - ingresses
  - configmaps
  - events
  - namespaces
  verbs: [get, list, watch]   # PAS de create, update, patch, delete

# Accès aux logs des Pods (très utile pour les devs)
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: [get, list]

# Interdire explicitement les secrets (données sensibles)
# Note : l'absence de "secrets" dans resources suffit à les bloquer
```

```yaml
# Fichier : dev-junior-binding.yaml
# Étape 7 — Lier le ClusterRole au ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: dev-junior-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: dev-junior-readonly   # Le ClusterRole créé ci-dessus
subjects:
- kind: ServiceAccount
  name: dev-junior
  namespace: kubernetes-dashboard
```

```bash
kubectl apply -f dev-junior-clusterrole.yaml
kubectl apply -f dev-junior-binding.yaml

# Étape 8 — Générer un token longue durée (48h) pour les devs
kubectl create token dev-junior \
  -n kubernetes-dashboard \
  --duration=48h            # Token valide 48h (adapté à un sprint de 2 jours)

# Vérifier les permissions avec kubectl auth can-i (simulation du compte)
kubectl auth can-i list pods \
  --as=system:serviceaccount:kubernetes-dashboard:dev-junior
# → yes ✅

kubectl auth can-i delete pods \
  --as=system:serviceaccount:kubernetes-dashboard:dev-junior
# → no ✅

kubectl auth can-i get secrets \
  --as=system:serviceaccount:kubernetes-dashboard:dev-junior
# → no ✅  (les secrets sont protégés)

# Accès au Dashboard via proxy (test local uniquement)
kubectl proxy &
# URL : http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy
# → Coller le token généré → connexion en lecture seule
```

> 💡 **Leçon entreprise** :
> - En production, ne jamais utiliser `kubectl proxy` — configurer un Ingress dédié avec authentification OIDC (ex: Okta, Azure AD).
> - Les tokens de ServiceAccount doivent être rotatés régulièrement. Préférer des tokens courts (`--duration=8h`) intégrés dans un pipeline CI/CD.
> - `kubectl auth can-i --as=` est l'outil de référence pour auditer les permissions avant de déployer en prod.
