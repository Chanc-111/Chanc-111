# 🛡️ Projet 02 — Conception et déploiement d'une architecture de protection applicative Web (WAF)

## 🎯 Contexte et objectif

Une application Web hébergée dans le réseau serveurs doit être protégée contre les requêtes HTTP(S) malveillantes. Dans l'architecture initiale, les clients peuvent joindre directement l'application, sans inspection dédiée des requêtes au niveau applicatif.

L'objectif est de concevoir puis de déployer une architecture dans laquelle un Web Application Firewall (WAF) inspecte les requêtes avant leur transmission à l'application.

Le laboratoire s'appuie sur **OWASP Juice Shop**, une application volontairement vulnérable destinée à l'apprentissage et aux tests de sécurité. Les essais seront réalisés exclusivement dans l'environnement isolé du laboratoire.

## 🧱 Architecture existante — état de référence

L'application Juice Shop est hébergée dans le VLAN serveurs (192.168.20.0/24). Les clients des VLAN internes peuvent accéder directement à l'application au travers du Stormshield. Aucun WAF ne s'interpose entre les clients et le serveur applicatif.

- Le Stormshield assure le routage et le filtrage entre les réseaux.
- Le serveur applicatif est situé dans le VLAN serveurs.
- Les requêtes HTTP(S) à destination de l'application ne font pas l'objet d'une inspection par un WAF dédié.

```mermaid
flowchart LR
  C["Client"] -->|"Requêtes HTTP / HTTPS"| S["Serveur Web<br/>OWASP Juice Shop"]
```

## 🔎 Limites identifiées

- Les requêtes HTTP(S) atteignent directement le serveur applicatif sans couche dédiée d'inspection applicative.
- Les règles de filtrage réseau ne remplacent pas l'analyse du contenu et du comportement des requêtes HTTP.
- L'application ne bénéficie pas d'un point de contrôle centralisé permettant de détecter et bloquer les requêtes correspondant à des signatures d'attaques Web.
- La journalisation et l'analyse des événements propres à la protection applicative ne sont pas centralisées au niveau d'un WAF.

## 🏗️ Architecture cible — principes

La cible introduit un WAF dans la DMZ du Stormshield, tandis que Juice Shop reste hébergé dans le VLAN serveurs.

1. **Inspection applicative :** les requêtes HTTP(S) des clients sont dirigées vers le WAF, qui les inspecte avant de les transmettre à l'application.
2. **Séparation des zones :** le WAF est placé dans la DMZ (10.0.30.0/24) ; Juice Shop reste dans le VLAN serveurs (192.168.20.0/24).
3. **Contrôle des flux :** le Stormshield autorise le flux HTTPS des clients vers le WAF et le flux applicatif du WAF vers Juice Shop. L'accès direct des clients à Juice Shop est interdit.
4. **Détection et blocage :** ModSecurity, associé à l'OWASP Core Rule Set (CRS), inspecte les requêtes et applique les règles configurées.
5. **Traçabilité :** les événements WAF sont journalisés afin de faciliter l'analyse des requêtes bloquées, des alertes et des faux positifs.

```mermaid
flowchart LR
  C["Client"] -->|"Requêtes HTTP / HTTPS"| W["WAF<br/>NGINX + ModSecurity<br/>OWASP CRS"]
  W -->|"Requêtes légitimes"| S["Serveur Web<br/>OWASP Juice Shop"]
  A["Attaques Web<br/>SQLi · XSS · requêtes malveillantes"] -.->|"Détection / blocage"| W
  W -.->|"Requêtes bloquées"| B["⛔ Rejet"]
```

## 🧰 Technologies et environnement

| Fonction | Technologie | Rôle |
|---|---|---|
| Pare-feu et segmentation | Stormshield SNS | Routage et filtrage entre réseaux internes, DMZ et VLAN serveurs |
| Émulation réseau | EVE-NG | Intégration des VM dans la topologie du laboratoire |
| Système du WAF | Debian 13 | Hébergement des composants WAF |
| Reverse proxy | NGINX | Point d'entrée HTTP(S) et proxy vers l'application |
| Moteur WAF | ModSecurity v3 | Inspection et filtrage des requêtes HTTP |
| Jeu de règles | OWASP Core Rule Set (CRS) | Détection des attaques Web courantes |
| Serveur applicatif | Debian 13 | Hébergement de Juice Shop |
| Application de test | OWASP Juice Shop | Cible de validation volontairement vulnérable |
| Conteneurisation applicative | Docker Engine | Déploiement de Juice Shop |
| Client de test | Linux | Navigation et génération de requêtes de test |

Le WAF sera installé directement sur sa VM. Juice Shop sera déployé dans un conteneur Docker sur une VM distincte.

## 🌐 Plan d'adressage prévisionnel

| Équipement | Zone | Adresse |
|---|---|---|
| Interface DMZ du Stormshield | DMZ | 10.0.30.1/24 |
| VM WAF | DMZ | 10.0.30.10/24 |
| VM Juice Shop | VLAN serveurs | 192.168.20.40/24 |

La passerelle du serveur Juice Shop reste celle déjà configurée pour le VLAN serveurs. Les adresses et règles seront vérifiées avant le déploiement.

## 🔐 Politique de flux cible

| Source | Destination | Service | Décision |
|---|---|---|---|
| VLAN utilisateurs autorisés | WAF (DMZ) | HTTPS / TCP 443 | Autoriser |
| WAF (DMZ) | Juice Shop | TCP 3000 | Autoriser |
| VLAN utilisateurs | Juice Shop | TCP 3000 | Refuser |
| Autres zones | WAF | Selon le besoin | Refuser par défaut |
| Réseau d'administration | VM WAF et VM applicative | SSH / TCP 22 | Autoriser selon les règles d'administration |

Le port applicatif et les règles exactes seront confirmés pendant la mise en œuvre. Le serveur Juice Shop ne devra pas publier son port applicatif à destination des réseaux utilisateurs.

## 🧪 Plan de validation prévisionnel

| ID | Test | Résultat attendu |
|---|---|---|
| WAF-01 | Accès légitime à Juice Shop via le WAF en HTTPS | Application accessible |
| WAF-02 | Tentative d'injection SQL dirigée vers le WAF | Requête détectée puis bloquée en mode prévention |
| WAF-03 | Tentative de XSS dirigée vers le WAF | Requête détectée puis bloquée en mode prévention |
| WAF-04 | Requête légitime susceptible de déclencher une règle CRS | Faux positif identifié et traité sans désactiver inutilement la protection |
| WAF-05 | Tentative d'accès direct à Juice Shop depuis le VLAN utilisateur | Connexion refusée par le filtrage réseau |
| WAF-06 | Analyse des journaux après les tests | Règles déclenchées, requêtes et décisions identifiables |

La validation sera menée progressivement : observation du fonctionnement de l'application, activation du WAF en mode détection, analyse des événements, ajustement des règles, puis passage en mode blocage. Les tests offensifs seront limités à l'application du laboratoire.

## 🧩 Règles WAF

Cette section sera complétée au fur et à mesure de la configuration de ModSecurity et de l'OWASP CRS.

| Référence | Règle / protection | Source | Mode | Ajustement / justification |
|---|---|---|---|---|
| WAF-R01 | À définir | OWASP CRS / règle personnalisée | Détection puis blocage | À documenter |
| WAF-R02 | À définir | OWASP CRS / règle personnalisée | Détection puis blocage | À documenter |

Pour chaque règle ajoutée ou modifiée, documenter son identifiant, le type de menace couvert, le comportement observé, les éventuelles exclusions et le motif de l'ajustement. Les identifiants et paramètres réels seront renseignés après déploiement et validation ; aucune règle n'est considérée comme déjà configurée à ce stade.

## ⚠️ Hors périmètre

- Développement ou correction du code source de Juice Shop.
- Protection de plusieurs applications.
- Déploiement d'un SIEM ou d'une plateforme SOC.
- Haute disponibilité et clustering du WAF.
- Exposition publique de l'application volontairement vulnérable.

## 📌 Avancement

**Projet cadré — déploiement à réaliser.** Les architectures de référence et cible, le plan d'adressage prévisionnel, les principes de filtrage et les livrables sont définis. La mise en œuvre et les tests restent à effectuer.
