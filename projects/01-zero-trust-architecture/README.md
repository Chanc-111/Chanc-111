# 🛡️ Projet 01 — Conception et mise en place d’une architecture Zero Trust


## 🎯 Contexte et objectif

À la suite d’un incident impliquant l’utilisation frauduleuse d’identifiants VPN dérobés, une entreprise de taille intermédiaire souhaite renforcer la sécurité de son système d’information **on-premises**.

L’objectif est de faire évoluer progressivement l’architecture vers une approche Zero Trust en :
- vérifiant les accès selon l’identité de l'utilisateur, le contexte et la posture de sécurité de l'appareil utilisé;
- appliquant le principe du moindre privilège ;
- limitant les communications entre systèmes aux seuls flux nécessaires, grâce à la microsegmentation.

Les ressources métier restent hébergées localement. Seul le plan de contrôle de la solution ZTNA est hébergé par son fournisseur et accessible via Internet.

## 🧱 Architecture existante — état de référence

L’architecture initiale repose sur cinq zones réseau :

| VLAN | Affectation | Description | Plan d'adressage |
|---|---|---|---|
| 10 | Postes utilisateurs | Postes de travail des collaborateurs sur le réseau local | 192.168.10.0/24 |
| 20 | Serveurs | Serveurs hébergeant les services et applications internes | 192.168.20.0/24 |
| 30 | Administration | Postes dédiés à l’administration des systèmes et équipements | 192.168.30.0/24 |
| 40 | Gestion des équipements réseau | Interfaces d’administration des pare-feux, commutateurs et autres équipements | 192.168.40.0/24 |
| 50 | Accès distants | Zone logique d’arrivée des connexions VPN ; les postes distants n’intègrent pas le VLAN 10 | 192.168.50.0/24 |

Le routage et le filtrage entre les VLAN sont assurés par un pare-feu. Les communications entre systèmes d’un même VLAN ne traversent généralement pas ce pare-feu.

**Ressources :** Active Directory, serveur de fichiers, serveur métier, accès VPN et postes d’administration dédiés.

[Voir le schéma de l’architecture existante](diagrams/01-existing-architecture.mmd)

## 🔐 Limites identifiées

- Le VPN ouvre un périmètre réseau relativement étendu après authentification.
- L’appartenance à un VLAN ne garantit pas l’autorisation d’accéder à chaque ressource.
- Les communications entre serveurs d’un même VLAN échappent généralement au filtrage inter-VLAN.
- Les accès privilégiés doivent être contrôlés indépendamment de la localisation réseau.

## 🏗️ Architecture cible — principes

La cible repose sur trois dimensions complémentaires :

1. **ZTNA — accès par identité et contexte :** tous les accès utilisateurs aux ressources internes, sur site comme à distance, y compris les accès d’administration, passent par le contrôle ZTNA. La localisation réseau ne suffit pas à autoriser un accès.
2. **Moindre privilège :** chaque utilisateur et chaque système dispose uniquement des accès et opérations nécessaires.
3. **Segmentation et microsegmentation :** le pare-feu réseau conserve le filtrage inter-zones ; les pare-feux hôtes contrôlent plus finement les communications entre serveurs, y compris au sein du VLAN serveurs.

Le VPN traditionnel est remplacé, pour les accès utilisateurs, par le modèle ZTNA. Le VLAN 50, dédié à l’arrivée des connexions VPN, n’a donc plus vocation à exister dans la cible sous cette forme.

Le ZTNA ne remplace ni les permissions applicatives, ni les ACL réseau, ni les pare-feux hôtes.

[Voir le schéma de l’architecture cible](diagrams/02-target-architecture.mmd)

## 🧰 Technologies et environnement 

| Fonction | Technologie | Rôle |
|---|---|---|
| Accès Zero Trust | Twingate Starter | Contrôle des accès aux ressources internes |
| Bastion d'administration | Apache Guacamole | Centralisation des accès distants aux systèmes d'administration *(expérience professionnelle)* |
| Pare-feu réseau principal | Stormshield SNS EVA | Filtrage inter-VLAN |
| Pare-feu complémentaire | FortiGate-VM | Expérimentations ciblées et comparaison |
| Émulation réseau | EVE-NG | Construction de la topologie |
| Virtualisation | VMware Workstation | Hébergement des machines virtuelles |
| Annuaire et DNS | Windows Server 2022 | AD DS et DNS |
| Serveur de fichiers | Windows Server 2022 | SMB, permissions NTFS et groupes AD |
| Serveur applicatif | Ubuntu 26.04.01 | Wiki.js |
| Connecteur ZTNA | Debian 13 ou Ubuntu Server | Twingate Connector |
| Microsegmentation | Windows Defender Firewall et nftables | Filtrage des communications entre serveurs |



## 🔄 Parcours d’accès ZTNA

Le terminal initie une demande d’accès via le client Twingate. Le plan de contrôle évalue les règles d’accès ; si la demande est autorisée, le trafic rejoint le connecteur situé dans le SI local, puis la ressource publiée.

[Voir le diagramme du parcours ZTNA](diagrams/03-ztna-access-flow.mmd)

## 🧪 Cahier de recette — ZTNA

La campagne de validation porte sur quatre scénarios complémentaires : l'identité et les autorisations de l'utilisateur, la posture de sécurité du terminal, et la vérification de l'absence d'accès direct aux ressources en dehors du chemin ZTNA.

| ID | Test | Résultat attendu |
|---|---|---|
| ZTNA-01 | Un utilisateur authentifié et autorisé tente d'accéder à une ressource qui lui est attribuée | Accès accordé |
| ZTNA-02 | Un utilisateur authentifié, mais non autorisé à accéder à cette ressource, tente une connexion | Accès refusé |
| ZTNA-03 | Un utilisateur autorisé tente d'accéder à la ressource depuis un terminal qui ne respecte pas au moins un critère de sécurité | Accès refusé |
| ZTNA-04 | Depuis un poste du réseau local, un utilisateur tente de joindre directement une ressource (IP/nom et port du service), sans passer par le client ZTNA | Connexion directe bloquée ; l'accès à la ressource reste possible uniquement via le chemin ZTNA autorisé |

## 🧩 Difficultés rencontrées et points de vigilance

### 1. Passer d'un accès réseau à un accès par ressource

L'un des principaux enjeux de la conception a été de ne pas reproduire le fonctionnement d'un VPN traditionnel avec une simple authentification renforcée. Il a fallu raisonner en termes de ressources publiées et d'autorisations individuelles, plutôt qu'en termes d'accès à un réseau complet.

La configuration des ressources et des groupes Twingate devait ainsi traduire précisément les droits attendus pour chaque utilisateur.

**Enseignement :** l'authentification d'un utilisateur ne doit pas lui donner implicitement accès à l'ensemble des ressources internes.

### 2. Définir des autorisations cohérentes avec le moindre privilège

La gestion des groupes et des ressources nécessitait de vérifier que chaque utilisateur ne disposait que des accès correspondant à son besoin. Les droits sur le serveur applicatif et le serveur de fichiers ont donc été configurés séparément, puis vérifiés avec des comptes de test distincts.

**Enseignement :** la séparation des ressources et des groupes facilite l'application et la vérification du moindre privilège.

### 3. Prendre en compte la posture de sécurité des terminaux

La configuration des exigences de sécurité devait tenir compte des différences entre les systèmes d'exploitation. Les critères disponibles et leur activation ne sont pas nécessairement identiques d'une plateforme à l'autre.

Il a donc fallu définir les systèmes autorisés et les exigences associées, puis vérifier le comportement du contrôle d'accès avec un terminal ne satisfaisant pas les critères attendus.

**Enseignement :** la décision d'accès doit prendre en compte non seulement l'identité, mais aussi l'état de sécurité du terminal, dans les limites des contrôles effectivement disponibles.

### 4. Vérifier qu'un accès direct ne contourne pas le ZTNA

La validation ne pouvait pas se limiter à vérifier que l'accès fonctionnait avec le client Twingate. Il fallait également examiner le comportement d'une tentative de connexion directe à une ressource depuis le réseau local, sans passer par le chemin ZTNA.

Le scénario ZTNA-04 a produit un délai d'attente dépassé lors de cette tentative. Cette observation est cohérente avec le résultat attendu, mais une vérification complémentaire des règles de filtrage et des journaux réseau permettrait de confirmer précisément le mécanisme de blocage.

**Enseignement :** le contrôle ZTNA doit s'inscrire dans une architecture réseau qui empêche les chemins d'accès alternatifs non autorisés.

## ⚠️ Limites et axes d'amélioration

- **Microsegmentation non implémentée :** elle figure dans l'architecture cible, mais les règles de filtrage hôte à hôte n'ont pas été déployées et validées dans ce laboratoire. Une prochaine étape consisterait à appliquer des règles Windows Defender Firewall et nftables pour limiter les communications latérales entre serveurs.
- **Validation du contournement :** compléter le scénario ZTNA-04 par l'analyse des journaux du pare-feu et la vérification des règles réseau afin de confirmer que l'accès direct est effectivement bloqué par le dispositif de filtrage prévu.
- **Élargissement des tests :** étendre les scénarios à davantage de profils utilisateurs, de ressources et de situations de sécurité des terminaux.

## 💡 Enseignements tirés

Ce laboratoire m'a permis de mieux appréhender la différence entre un accès réseau traditionnel et un accès conditionné à une ressource. Il m'a également amené à considérer le ZTNA comme une composante d'une architecture de sécurité plus large : les politiques d'accès doivent être cohérentes avec la segmentation réseau, les permissions applicatives et les contrôles de sécurité des terminaux.

La validation doit enfin porter autant sur les accès autorisés que sur les tentatives d'accès non autorisées et les possibilités de contournement.

## 📌 Avancement

Le laboratoire Zero Trust est terminé. L’architecture cible a été déployée dans l’environnement de lab, les règles d’accès Twingate ont été configurées et les quatre scénarios de test ont été exécutés avec succès. Les schémas, configurations et résultats des tests sont documentés dans ce dépôt.
