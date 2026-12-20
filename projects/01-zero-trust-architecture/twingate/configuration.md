# Configuration Twingate — accès Zero Trust

## 1. Rôle de Twingate dans l’architecture

Twingate fournit le mécanisme d’accès distant et local aux ressources internes selon une logique Zero Trust. Il remplace, pour les accès utilisateurs couverts par ce projet, le modèle d’accès VPN traditionnel fondé sur l’entrée dans un réseau.

Les ressources métier restent hébergées dans le SI local. Le plan de contrôle Twingate est hébergé par le fournisseur et accessible via Internet ; le connecteur Twingate est déployé dans l’environnement local, au plus près des ressources publiées.

Twingate ne remplace pas le pare-feu réseau, les permissions applicatives, les ACL ni les mécanismes de filtrage des hôtes. Ces contrôles restent nécessaires pour protéger les flux et les ressources.

## 2. Principe de fonctionnement

Le parcours d’accès repose sur les composants suivants :

- **Twingate Client** : installé sur le terminal de l’utilisateur ; il permet de demander l’accès aux ressources publiées.
- **Plan de contrôle Twingate** : applique les règles d’authentification et d’autorisation configurées pour l’organisation.
- **Twingate Connector** : déployé dans le SI local ; il établit une connectivité sécurisée entre l’infrastructure interne et Twingate.
- **Ressources publiées** : serveurs, applications ou services internes auxquels un utilisateur ou un groupe peut être autorisé à accéder.

Le connecteur initie ses communications vers l’infrastructure Twingate. Il n’est donc pas nécessaire d’exposer directement les ressources internes sur Internet. Une fois l’accès autorisé, le trafic applicatif est acheminé de manière chiffrée entre le client et le connecteur, directement lorsque cela est possible ou via un relais Twingate.

Le plan de contrôle intervient dans la décision d’accès ; il ne constitue pas le chemin de transit systématique du trafic applicatif.

## 3. Contrôles d’accès configurés

La configuration Twingate du laboratoire s’articule autour de trois catégories de paramètres.

### 3.1 Exigences de connexion — *Sign-in Requirements*

Cette partie définit les conditions à satisfaire pour qu’un utilisateur puisse s’authentifier auprès de l’organisation Twingate.

Elle doit être documentée en précisant les mécanismes réellement activés dans le laboratoire : fournisseur d’identité utilisé, méthode d’authentification, éventuelle authentification multifacteur et restrictions complémentaires.


### 3.2 Sécurité du terminal — *Device Security*

Les contrôles de sécurité du terminal permettent de conditionner l’accès à une ressource à la conformité de l’appareil utilisé.

Les captures du projet présentent les paramètres relatifs aux systèmes d’exploitation autorisés et aux vérifications de sécurité des terminaux.

Pour rendre ce contrôle vérifiable, préciser :
- les systèmes d’exploitation acceptés ;
- les contrôles de sécurité effectivement activés ;
- le comportement attendu lorsqu’un terminal ne satisfait pas les exigences.



### 3.3 Ressources et politiques — *Resources & Resource Policies*

Les ressources publiées représentent les services internes accessibles via Twingate. Les politiques déterminent quels utilisateurs ou groupes peuvent accéder à ces ressources.

La configuration doit être décrite ressource par ressource, sans publier d’informations sensibles :

| Élément | Information à documenter |
|---|---|
| Ressource | Nom fonctionnel ou nom anonymisé |
| Cible | Type de service et port(s) nécessaires |
| Utilisateurs autorisés | Utilisateur ou groupe concerné |
| Politique | Règle d’accès associée |
| Justification | Besoin métier ou technique justifiant l’accès |

L’objectif est de limiter les autorisations à la ressource nécessaire, plutôt que d’accorder un accès général au réseau interne.


## 4. Déploiement du Connector

Le Twingate Connector est déployé dans le SI local. Il permet de rendre les ressources internes accessibles via le service ZTNA sans publier directement ces ressources sur Internet.

Dans l’architecture du laboratoire, le connecteur constitue le point de liaison entre l’infrastructure locale et le service Twingate. Le pare-feu Stormshield conserve son rôle de filtrage réseau, notamment pour les communications inter-VLAN.



Ne pas indiquer une implantation VLAN ou des règles de pare-feu qui ne correspondent pas à la configuration réellement déployée.

## 5. Éléments de preuve

Les captures d’écran associées à cette documentation sont conservées dans le dossier `twingate/` :

- `twingate_sign_in_requirements.png`
- `twingate_approved_os.png`
- `twingate_device_security_check.png`
- `twingate_ressources.png`

Elles illustrent les écrans de configuration correspondants. Les valeurs exactes doivent être reprises depuis la console et les captures avant de considérer les champs « À compléter » comme renseignés.

---

