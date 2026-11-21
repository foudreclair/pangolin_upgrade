# Ansible Role – Pangolin Upgrade

Ce rôle Ansible permet de **mettre à jour Pangolin et son écosystème**
via **Docker Compose**, en appliquant une stratégie simple et assumée :
**arrêt → mise à jour → redémarrage → nettoyage**.

⚠️ Ce rôle implique **un court downtime**.

## Mise à jour 2026-05-09

Le rôle a été mis à jour pour intégrer **CrowdSec Manager** et un site **Newt** dédié, afin d'exposer l'interface CrowdSec Manager via Pangolin et son SSO, sans publier directement le port `8080` sur Internet.

Cette évolution ajoute :

- CrowdSec Manager dans le template Docker Compose ;
- Newt dans le même réseau Docker que CrowdSec Manager ;
- l'injection de `NEWT_ID` et `NEWT_SECRET` depuis les secrets Gitea Actions ;
- la variabilisation des versions CrowdSec et CrowdSec Manager ;
- la suppression de l'exposition publique du port métriques CrowdSec `6060`.

Le chemin attendu devient :

```text
Internet -> Pangolin -> SSO -> Newt -> crowdsec-manager:8080
```


👉 Pour le contexte complet, les choix techniques et le retour d’expérience :
**https://cryptolab.re/posts/2025/pangolin/**

👉 Pour la suite dédiée à CrowdSec Manager :
**https://cryptolab.re/posts/2026/pangolin-crowdsec-manager/**
---

## 🎯 Objectifs

- Arrêter Pangolin proprement
- Mettre à jour les fichiers de configuration (Jinja2)
- Re-pull les images Docker
- Redémarrer Pangolin
- Nettoyer les images Docker inutilisées
- Exposer CrowdSec Manager via Pangolin SSO, sans port public dédié

---

## 📦 Composants gérés

- Pangolin
- Gerbil
- Traefik
- Badger
- CrowdSec
- CrowdSec Traefik Bouncer
- CrowdSec Manager
- Newt

---

## 📁 Structure attendue

```
.
├── README.md
├── playbook-pangolin-upgrade.yml
├── inventory/
│   └── prod.ini
├── vars/
│   └── main.yml
└── roles/
    └── pangolin_upgrade/
        ├── tasks/
        │   └── main.yml
        ├── defaults/
        ├── vars/
        ├── templates/
        │   ├── docker-compose.yml.j2
        │   └── traefik_config.yml.j2
        └── handlers/
```

---

## ▶️ Exécution du playbook

```
ansible-playbook -i inventory/prod.ini playbook-pangolin-upgrade.yml
```

### Exécution sur la cible Pangolin

Préparer le fichier d'environnement contenant les secrets Newt :

```bash
cp .env.example .env
chmod 600 .env
```

Renseigner les valeurs dans `.env`, puis lancer :

```bash
./run-pangolin.sh
```

Le script charge `.env`, vérifie les variables requises et exécute le playbook
sur le groupe `pangolin` défini dans `inventory/prod.ini`. La cible peut être
locale ou distante selon l'inventaire. Les options supplémentaires sont
transmises à `ansible-playbook`, par exemple `./run-pangolin.sh --check` ou
`./run-pangolin.sh --ask-become-pass`.

---

## 🧾 Exemple de playbook

```yaml
- hosts: pangolin
  become: true
  vars_files:
    - vars/main.yml
  roles:
    - pangolin_upgrade
```

---

## ⚙️ Variables

Définies dans `vars/main.yml` :

```yaml
gerbil_version: "1.6.0"
pangolin_version: "ee-1.27.1"
traefik_version: "v3.7.19"
badger_version: "v1.8.0"
crowdsec_traefik_version: "v1.8.2"
crowdsec_version: "latest"
crowdsec_manager_version: "latest"
newt_enabled: true
newt_version: "latest"
newt_pangolin_endpoint: "{{ lookup('env', 'NEWT_PANGOLIN_ENDPOINT') }}"
newt_id: "{{ lookup('env', 'NEWT_ID') }}"
newt_secret: "{{ lookup('env', 'NEWT_SECRET') }}"

pangolin_compose_path: "/data/pangolin"
pangolin_traefik_path: "/data/pangolin/config/traefik"
pangolin_geolite_url: "https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb"
pangolin_geolite_path: "{{ pangolin_compose_path }}/config/GeoLite2-Country.mmdb"
```

Badger `v1.8.0` active les redirections permanentes introduites dans Pangolin
1.25. Le problème de contrôle d'intégrité du plugin Traefik est corrigé depuis
le 3 novembre 2026.

À chaque exécution, le rôle télécharge la dernière base GeoLite2 Country dans
un fichier temporaire, la contrôle, puis remplace atomiquement la base utilisée
par Pangolin. Aucune ancienne copie GeoLite2 n'est conservée.

---

## 🔐 Variables Gitea Actions

Les secrets Newt ne doivent pas être commités dans Git.

Dans Gitea, configurer une variable :

```text
NEWT_PANGOLIN_ENDPOINT=https://pangolin.example.com
```

Puis deux secrets :

```text
NEWT_ID=...
NEWT_SECRET=...
```

Ces valeurs sont injectées dans le workflow Gitea puis lues par Ansible avec `lookup('env', ...)`.

Le rôle vérifie que ces valeurs existent lorsque `newt_enabled` vaut `true`.

---

## Rotation des logs

Le rôle configure trois rotations indépendantes des durées de conservation
des journaux HTTP dans Pangolin et des alertes dans CrowdSec Manager :

- accès Traefik : `/etc/logrotate.d/pangolin-traefik` ;
- fichier applicatif Manager : `/etc/logrotate.d/pangolin-crowdsec-manager` ;
- sorties Docker : pilote `json-file`, limité par défaut à trois fichiers de
  10 Mo pour chacun des services de la stack.

Les deux fichiers applicatifs sont contrôlés quotidiennement par
`logrotate.timer`, avec sept archives et compression différée. La directive
`maxsize 100M` est évaluée lors de ce contrôle : ce n'est pas une limite stricte
entre deux exécutions. `copytruncate` conserve le fichier ouvert par les
services, sans redémarrage ni signal ; quelques lignes peuvent être perdues
pendant la copie et la troncature. Les archives les plus anciennes sont
supprimées lorsque la limite de conservation est atteinte.

Variables disponibles dans les defaults du rôle :

```yaml
pangolin_log_rotation_count: 7
pangolin_log_rotation_max_size: "100M"
pangolin_docker_log_max_size: "10m"
pangolin_docker_log_max_files: 3
```

Pour déployer uniquement ces rotations :

```bash
./run-pangolin.sh --tags pangolin_log_rotation
```

Ce déploiement valide puis sauvegarde le Compose précédent et exécute
`docker compose up --wait` sans téléchargement ni construction d'images.
L'application des limites Docker recrée les conteneurs concernés et provoque
une courte coupure ; les volumes persistants sont conservés. Le niveau de
logs `info` et les durées de conservation des bases de données ne changent pas.
Une nouvelle exécution sans changement laisse les conteneurs en place.

La première rotation des fichiers existants n'est pas forcée par le rôle.
Elle sera effectuée par le timer selon l'état de logrotate. Pour déclencher
manuellement une première rotation après validation et vérification de
l'espace libre :

```bash
sudo logrotate --debug /etc/logrotate.d/pangolin-traefik /etc/logrotate.d/pangolin-crowdsec-manager
sudo ionice -c 3 nice -n 19 logrotate --force /etc/logrotate.d/pangolin-traefik /etc/logrotate.d/pangolin-crowdsec-manager
```

La copie initiale d'un fichier volumineux sollicite le disque et nécessite
de l'espace pour l'archive. La première archive reste non compressée jusqu'à
la rotation suivante.

Référence : [rotation des accès Traefik dans la documentation Pangolin](https://docs.pangolin.net/self-host/advanced/traefik-log-rotation).

## 🛡️ Synchronisation des IP des sites dans CrowdSec

Le rôle installe `/usr/local/sbin/pangolin-crowdsec-allowlist` sur le serveur
Pangolin. Une fois par jour, un timer systemd lit les IP publiques observées
dans `sites.endpoint` de la base Pangolin et ajoute celles qui manquent dans
l’allowlist CrowdSec `pangolin-whitelist`.

Le script est idempotent, ignore les IP privées et ne supprime aucune ancienne
entrée. Il ne journalise que les ajouts réellement effectués dans :

```text
/var/log/pangolin-crowdsec-allowlist.log
```

La fréquence et le nom de l’allowlist sont configurables avec :

```yaml
pangolin_crowdsec_allowlist_schedule: "daily"
pangolin_crowdsec_allowlist_name: "pangolin-whitelist"
```

Pour déployer uniquement cette synchronisation, sans relancer la stack :

```bash
ansible-playbook -i inventory/prod.ini playbook-pangolin-upgrade.yml \
  --tags pangolin_crowdsec_allowlist
```

---

## 🌐 Exposition CrowdSec Manager

CrowdSec Manager est exposé uniquement dans le réseau Docker :

```yaml
expose:
  - "8080"
```

Il ne doit pas avoir de mapping public du type :

```yaml
ports:
  - "8080:8080"
```

La ressource Pangolin doit cibler le site Newt correspondant :

```text
Node de sortie : site Newt du serveur CrowdSec Manager
Protocole : http
Host : crowdsec-manager
Port : 8080
Authentification : SSO Pangolin activé
```

Même principe pour les métriques CrowdSec : le port `6060` reste interne au réseau Docker.

---

## 🔄 Déroulement exact du rôle

1. Stop Pangolin  
2. Déploiement des templates Jinja2  
3. Pull des images Docker  
4. Redémarrage de Pangolin  
5. Nettoyage des images Docker inutilisées  

---

## ⚠️ Points d’attention

- Downtime pendant l’exécution
- `docker image prune -af` est agressif
- À utiliser sur un hôte dédié Pangolin

---

## 🔐 Prérequis

- Docker
- Docker Compose v2
- Ansible ≥ 2.14
- Accès SSH root ou sudo

---

## 📜 Licence

MIT
