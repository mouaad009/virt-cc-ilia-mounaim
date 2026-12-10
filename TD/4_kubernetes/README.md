# TD 4 · Kubernetes

MOUNAIM Mouaad · ILIA · Polytech Dijon

[Énoncé du TD](https://github.com/JeromeMSD/module_virtualisation-et-cloud-computing/blob/main/tds/4_kubernetes.md)

Les commandes s’exécutent depuis `TD/4_kubernetes`, dans Ubuntu (WSL), avec `kubectl` connecté au cluster GKE du cours.

## Consigne

Le fichier de connexion au cluster (`~/.kube/config`) reste hors du dépôt : il contient la clé privée de l’utilisateur `student`. Le `.gitignore` exclut les fichiers `kubeconfig*`.

## Installation de kubectl

```sh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

Le processeur AMD Ryzen est en architecture x86-64 : on télécharge donc le binaire `amd64`.

### Connexion au cluster

```sh
cd
mkdir -p .kube && vim .kube/config
chmod 600 .kube/config
kubectl get namespace
```

`kubectl` lit par défaut `~/.kube/config`. Ce fichier contient l’adresse du cluster, son certificat et les identifiants de l’utilisateur.

### Namespace personnel

```sh
kubectl create namespace mouaad
kubectl describe ns mouaad
kubectl config set-context --current --namespace=mouaad
```

Un namespace isole mes ressources de celles des autres étudiants. `set-context` le définit par défaut : plus besoin d’ajouter `-n mouaad` à chaque commande.

## Une charge de travail = un Pod

`pod.yaml` décrit un Pod `kuard` avec un seul conteneur, qui écoute sur le port `8080`.

```sh
kubectl apply -f pod.yaml
kubectl get pod
kubectl describe pod kuard
kubectl port-forward kuard 8080:8080
```

Ouvrir http://localhost:8080. Le port 8080 de la machine est relié au port 8080 du conteneur.

**Schéma de la communication**

```mermaid
flowchart LR
  B[Navigateur<br/>localhost:8080] --> K[kubectl port-forward<br/>sur le poste]
  K -->|tunnel HTTPS| API[API Server<br/>du cluster GKE]
  API --> KL[kubelet<br/>du nœud]
  KL -->|port 8080| C[Conteneur kuard<br/>dans le Pod]
```

Le navigateur parle à `kubectl` sur le poste. `kubectl` ouvre un tunnel vers l’API Server du cluster. L’API Server relaie le flux au kubelet du nœud qui héberge le Pod, puis le kubelet le transmet au port 8080 du conteneur. L’IP du Pod n’est jamais joignable directement depuis le poste.

## Déploiement · ReplicaSet

`replicaset.yaml` décrit un ReplicaSet `kuard-rs` qui maintient `1` Pod portant les labels `app: frontend` et `soft: nginx`. Le `template` reprend le Pod précédent.

```sh
kubectl apply -f replicaset.yaml
kubectl get replicaset
kubectl describe replicaset kuard-rs
kubectl get pod -o wide
kubectl delete pod kuard-rs-<suffixe>
kubectl get pod -o wide
```

**Que pouvez-vous observer ?**

Un nouveau Pod `kuard-rs-<autre-suffixe>` apparaît aussitôt, avec un autre nom et une autre IP. Le ReplicaSet compte 0 Pod alors que `replicas: 1` en demande 1 : il en recrée un à partir de son `template`. C’est la boucle de réconciliation de Kubernetes, qui ramène l’état réel vers l’état déclaré.

Le Pod `kuard` créé seul n’est géré par aucun contrôleur : une fois supprimé, il n’est pas recréé.

Les Pods sont donc jetables : leur nom et leur IP changent. Une adresse stable est nécessaire, d’où le Service.

## Service

```sh
kubectl expose replicaset kuard-rs
kubectl get service
kubectl describe service kuard-rs
kubectl scale replicaset kuard-rs --replicas 3
kubectl get pod -o wide
kubectl describe service kuard-rs
kubectl port-forward svc/kuard-rs 8080:8080
```

`expose` crée un Service `kuard-rs` de type `ClusterIP`. Il reprend le selector du ReplicaSet. Après le passage à 3 répliques, la ligne `Endpoints` du Service liste les 3 IP des Pods. L’IP du Service, elle, ne change pas.

**Schéma de la communication**

```mermaid
flowchart LR
  B[Navigateur<br/>localhost:8080] --> K[kubectl port-forward<br/>sur le poste]
  K -->|tunnel HTTPS| API[API Server]
  API --> S[Service kuard-rs<br/>IP virtuelle stable]
  S -->|selector app=frontend, soft=nginx| P1[Pod 1]
  S --> P2[Pod 2]
  S --> P3[Pod 3]
```

Dans le cluster, le Service répartit le trafic entre les Pods qui correspondent à son selector. `kubectl port-forward svc/...` choisit en revanche un seul Pod au démarrage du tunnel.

## Liveness Probe

`pod-liveness.yaml` ajoute une sonde : Kubernetes appelle `GET /healthy` sur le port 8080 toutes les 10 s, après 5 s d’attente. Après 3 échecs consécutifs, il redémarre le conteneur.

```sh
kubectl apply -f pod-liveness.yaml
kubectl get pods -w
# dans un second terminal
kubectl port-forward kuard-liveness 8080:8080
```

Dans l’onglet **Liveness** de kuard, la sonde est configurée pour renvoyer une erreur.

**Que se passe-t-il ?**

Après environ 30 s (3 échecs × 10 s), la colonne `RESTARTS` passe à 1. `kubectl describe pod kuard-liveness` montre l’événement `Liveness probe failed`, puis le redémarrage du conteneur. Kuard repart de zéro et `/healthy` répond de nouveau 200. Le `port-forward` se coupe au redémarrage et doit être relancé.

## Requests & Limits

`pod-resources.yaml` ajoute un bloc `resources` au même niveau que `livenessProbe` :

- `requests` : ressources réservées, utilisées par le scheduler pour placer le Pod (`50m` = 0,05 cœur, `128Mi` de mémoire) ;
- `limits` : plafond autorisé. Au-delà du CPU, le conteneur est ralenti. Au-delà de la mémoire, il est tué.

**Quelle est la qualité de service (QoS) du Pod ?**

`Guaranteed` : les requests sont égales aux limits pour le CPU et pour la mémoire.

```sh
kubectl apply -f pod-resources.yaml
kubectl get pod kuard-resources -o jsonpath='{.status.qosClass}'
kubectl port-forward kuard-resources 8080:8080
```

Le champ `status.qosClass` contient cette information. Elle apparaît aussi sur la ligne `QoS Class` de `kubectl describe pod`.

**Dépassement de la limite mémoire**

Dans l’onglet **Memory** de kuard, l’allocation dépasse 128Mi. Kuard cesse de répondre et le tunnel se coupe. Kubernetes tue le conteneur (`Reason: OOMKilled` dans `kubectl describe pod kuard-resources`), puis le redémarre : `RESTARTS` augmente de 1.
