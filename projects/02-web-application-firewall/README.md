# 🛡️ Projet 02 — Conception et déploiement d'une architecture de protection applicative Web (WAF)

## 🎯 Contexte et objectif

Le projet porte sur la protection d'une application Web conçue pour être accessible à ses utilisateurs, qu'ils se trouvent sur le réseau local ou sur Internet. Pour le laboratoire, l'application est hébergée sur une VM Debian dans EVE-NG et les essais sont réalisés depuis un client du LAN. Dans l'architecture initiale, le client accède directement à l'application, sans inspection dédiée des requêtes au niveau applicatif.

L'objectif est de concevoir puis de déployer une architecture dans laquelle un Web Application Firewall (WAF) inspecte les requêtes avant leur transmission à l'application.

Le laboratoire s'appuie sur **OWASP Juice Shop**, une application volontairement vulnérable destinée à l'apprentissage et aux tests de sécurité. Les essais seront réalisés exclusivement dans l'environnement isolé du laboratoire.

## 🧱 Architecture existante — état de référence

L'application Juice Shop est hébergée dans un conteneur Docker sur une VM Debian située dans le VLAN serveurs (192.168.20.0/24). Dans le laboratoire, un client du LAN accède directement à l'application au travers du Stormshield, sur le port applicatif publié par la VM. Le modèle étudié reste celui d'un site Web pouvant recevoir des requêtes de clients provenant de différents réseaux, notamment d'Internet. Aucun WAF ne s'interpose entre les clients et l'application.

- Le Stormshield assure le routage et le filtrage réseau.
- La VM Debian héberge Docker Engine et le conteneur OWASP Juice Shop.
- Les requêtes HTTP atteignent directement Juice Shop, sans inspection par un WAF dédié.

```mermaid
flowchart LR
  C["Client LAN"] -->|"HTTP · TCP 3000"| FW["Stormshield SNS"]
  FW -->|"HTTP · TCP 3000"| VM
  subgraph HOST["VM Debian · VLAN serveurs · Docker Engine"]
    direction TB
    VM["Interface réseau de la VM"]
    JS["Conteneur OWASP Juice Shop<br/>TCP 3000"]
    VM --> JS
  end
```

## 🔎 Limites de l'architecture initiale

- **Absence d'inspection HTTP dédiée :** les requêtes sont transmises à Juice Shop sans analyse spécialisée de leur contenu, de leurs paramètres ou de leurs en-têtes.
- **Absence de détection des attaques Web au niveau applicatif :** aucune couche ne confronte les requêtes aux signatures et mécanismes de détection dédiés aux attaques telles que les injections SQL, les XSS ou les tentatives de traversée de répertoires.
- **Absence de visibilité sur les requêtes suspectes :** les événements liés aux attaques applicatives ne sont pas identifiés et consignés par un moteur WAF ; il est donc difficile d'analyser les règles qui auraient pu correspondre à une requête.
- **Absence de mécanisme de prévention applicative :** aucune décision centralisée ne permet de laisser passer une requête légitime ou de rejeter une requête identifiée comme malveillante avant qu'elle n'atteigne l'application.

Le laboratoire vise précisément à apporter cette couche d'inspection, à observer les détections et les scores d'anomalie, puis à activer le blocage après analyse du comportement des règles et des éventuels faux positifs.

## 🏗️ Architecture cible — principes

La cible introduit une couche WAF devant Juice Shop. Dans le laboratoire actuellement déployé, les deux services fonctionnent sous forme de conteneurs Docker distincts sur une même VM Debian intégrée à EVE-NG. Le conteneur WAF constitue le point d'entrée HTTP(S) ; il transmet au conteneur Juice Shop les requêtes qu'il laisse passer.

1. **Inspection applicative :** les requêtes HTTP(S) des clients sont dirigées vers le WAF, qui les inspecte avant de les transmettre à l'application.
2. **Séparation des composants :** NGINX/ModSecurity/CRS et Juice Shop sont exécutés dans deux conteneurs distincts, reliés par le réseau Docker.
3. **Protection de l'origine :** le port applicatif de Juice Shop n'est pas publié sur l'hôte ; les requêtes applicatives passent par le reverse proxy WAF.
4. **Détection et blocage :** ModSecurity, associé à l'OWASP Core Rule Set (CRS), inspecte les requêtes et applique les règles configurées.
5. **Traçabilité :** les événements WAF sont journalisés afin de faciliter l'analyse des requêtes bloquées, des alertes et des faux positifs.

```mermaid
flowchart LR
  C["Client LAN / Internet"] -->|"Requêtes HTTP"| W
  subgraph VM["VM Debian · EVE-NG · Docker Engine"]
    direction LR
    W["Conteneur WAF<br/>NGINX + ModSecurity v3<br/>OWASP CRS 4.25"]
    J["Conteneur applicatif<br/>OWASP Juice Shop"]
    W -->|"Réseau Docker<br/>http://juice-shop:3000"| J
  end
  A["SQLi · XSS · Path Traversal<br/>et autres requêtes suspectes"] -.->|"Inspection"| W
  W -.->|"Événements et règles déclenchées"| L["Journaux d'audit"]
```

## 🧰 Technologies et environnement

| Fonction | Technologie | Rôle |
|---|---|---|
| Émulation réseau | EVE-NG | Hébergement de la VM Debian dans le laboratoire |
| Système hôte | Debian | Machine virtuelle qui héberge Docker Engine |
| Conteneur WAF | `owasp/modsecurity-crs:4.25-nginx-lts` | Image intégrant NGINX, ModSecurity v3 et OWASP CRS |
| Reverse proxy | NGINX | Point d'entrée HTTP et transfert des requêtes vers Juice Shop |
| Moteur WAF | ModSecurity v3 | Inspection des requêtes HTTP |
| Jeu de règles | OWASP Core Rule Set 4.25 | Détection des attaques Web courantes |
| Conteneur applicatif | `bkimminich/juice-shop:latest` | Application Web volontairement vulnérable |
| Orchestration | Docker Compose | Définition et démarrage des deux conteneurs |
| Client de test | Linux | Navigation et génération de requêtes HTTP |

Les deux conteneurs sont déployés sur la même VM Debian. Ils communiquent via le réseau Docker : le WAF utilise le nom de service `juice-shop` et le port applicatif 3000 comme backend.

## 🔌 Publication des ports et configuration actuelle

| Élément | Valeur | Signification |
|---|---|---|
| Port publié sur l'hôte | TCP 3000 | Port d'accès depuis le client LAN |
| Port du conteneur WAF | TCP 8080 | Port d'écoute NGINX dans le conteneur |
| Backend du WAF | `http://juice-shop:3000` | Destination du reverse proxy sur le réseau Docker |
| Port du conteneur Juice Shop | TCP 3000 | Port applicatif interne, non publié dans le Compose fourni |

La directive Docker `3000:8080` publie le port 8080 du conteneur WAF sur le port 3000 de la VM Debian. Le port 3000 de Juice Shop reste accessible au WAF sur le réseau Docker.

## ⚙️ État actuel de ModSecurity

| Paramètre | Valeur | Effet |
|---|---|---|
| `MODSEC_RULE_ENGINE` | `DetectionOnly` | Inspecte et journalise sans bloquer les requêtes |
| `MODSEC_AUDIT_ENGINE` | `RelevantOnly` | Journalise les transactions considérées comme pertinentes |
| `BLOCKING_PARANOIA` | `1` | Niveau de paranoïa utilisé pour le blocage |
| `DETECTION_PARANOIA` | `2` | Niveau de paranoïa utilisé pour la détection |

Le moteur est actuellement en mode détection seule. Les requêtes suspectes peuvent être journalisées, mais ne sont pas encore bloquées par ModSecurity.

## 🧪 Plan de validation prévisionnel

| ID | Test | Résultat attendu |
|---|---|---|
| WAF-01 | Accès légitime à Juice Shop via le WAF en HTTPS | Application accessible |
| WAF-02 | Tentative d'injection SQL dirigée vers le WAF | Phase détection : règle et score identifiés dans les journaux ; phase blocage : requête rejetée |
| WAF-03 | Tentative de XSS dirigée vers le WAF | Phase détection : règle et score identifiés dans les journaux ; phase blocage : requête rejetée |
| WAF-04 | Requête légitime susceptible de déclencher une règle CRS | Faux positif identifié et traité sans désactiver inutilement la protection |
| WAF-05 | Tentative d'accès direct au serveur Juice Shop en contournant le WAF | Connexion refusée ; l'origine n'est pas directement accessible au client |
| WAF-06 | Analyse des journaux après les tests | Règles déclenchées, requêtes et décisions identifiables |

La validation sera menée en deux phases distinctes. D'abord, le mode détection seule permettra de lancer les tests, d'identifier les règles déclenchées, d'étudier les scores d'anomalie et de repérer les faux positifs sans interrompre les requêtes. Ensuite, après analyse et ajustement, le moteur sera placé en mode blocage afin de vérifier le rejet des requêtes malveillantes tout en préservant les accès légitimes. Les tests offensifs seront limités à l'application du laboratoire.


## 📌 Avancement

**Projet en cours.** Les deux conteneurs Docker sont déployés sur une même VM Debian dans EVE-NG. Le WAF est configuré en mode détection seule ; l'analyse des journaux, les essais de détection et les ajustements de règles restent à poursuivre.
