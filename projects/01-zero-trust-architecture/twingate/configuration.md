# Configuration Twingate

## Intégration à l’architecture

Pour ce laboratoire, j’ai retenu Twingate afin de mettre en place un accès aux ressources internes fondé sur le principe du moindre privilège. Mon objectif est de remplacer l’accès VPN traditionnel par un accès limité aux services dont l’utilisateur a réellement besoin, plutôt que de lui donner accès à un segment réseau.

J’utilise Twingate Starter. Le plan de contrôle est hébergé par Twingate, tandis que les ressources métier restent dans mon environnement local. J’ai déployé le Connector dans une zone dédiée du SI et je l’ai raccordé au pare-feu Stormshield, comme représenté dans le schéma d’architecture cible. Les échanges entre le Connector et les réseaux internes passent ainsi par le pare-feu, qui conserve le contrôle des flux réseau.

## Authentification

Pour l’authentification, j’ai utilisé des comptes Microsoft. Je n’ai pas intégré mon Active Directory local : dans le cadre de ce laboratoire, je ne pouvais pas l’utiliser comme fournisseur d’identité pour Twingate.

J’ai configuré les exigences de connexion suivantes :
- authentification multifacteur (MFA) obligatoire ;
- nouvelle authentification tous les 30 jours ;
- respect des exigences de sécurité du terminal.

![Exigences de connexion Twingate](twingate_sign_in_requirements.png)

## Sécurité des terminaux

J’ai défini les systèmes d’exploitation autorisés et les exigences de sécurité associées. Windows, macOS, Linux et iOS sont autorisés dans la configuration générale ; Android est bloqué.

Les exigences configurées varient selon le système :
- **Windows** : verrouillage de l’écran, pare-feu et antivirus requis ; chiffrement du disque non requis.
- **macOS** : verrouillage de l’écran, biométrie, chiffrement du disque et pare-feu requis.
- **Linux** : chiffrement du disque et pare-feu requis.
- **iOS** : verrouillage de l’écran et biométrie requis.
- **Android** : système bloqué.

![Systèmes d’exploitation approuvés et exigences associées](twingate_approved_os.png)

J’ai également créé une politique de sécurité des terminaux appelée **Trusted Policy**, appliquée aux ressources publiées. J’ai choisi le mode *Custom*. Dans cette politique, iOS et Windows sont activés, tandis que Linux et macOS ne le sont pas. Aucun *Trusted Profile* n’est défini. La politique comporte deux exigences et est associée aux deux ressources.

![Politique de sécurité des terminaux Trusted Policy](twingate_device_security_check.png)

## Ressources publiées et groupes d’accès

J’ai publié deux ressources internes dans mon réseau distant Twingate nommé `On_prem_Network` :

| Ressource | Adresse IP |
|---|---|
| Serveur applicatif | `192.168.20.35` |
| Serveur de fichiers | `192.168.20.3` |

Pour gérer les habilitations, j’ai créé deux groupes de type **Manual**, chacun associé à une ressource :

| Groupe Twingate | Ressource associée |
|---|---|
| `Accès_Serveur_Applicatif` | Serveur applicatif |
| `Accès_Serveur_de_fichiers` | Serveur de fichiers |

J’ai séparé les accès de cette manière afin de pouvoir attribuer les droits sur le serveur applicatif indépendamment de ceux du serveur de fichiers.

Les membres des groupes sont répartis selon les besoins d’accès suivants :

| Utilisateur | Groupe Twingate | Serveur applicatif | Serveur de fichiers |
|---|---|---|---|
| `test_co` | `Accès_Serveur_Applicatif` | Autorisé | Non autorisé |
| `testit` | `Accès_Serveur_de_fichiers` | Non autorisé | Autorisé |
| `testrh` | `Accès_Serveur_de_fichiers` | Non autorisé | Autorisé |
| `testre` | `Accès_Serveur_de_fichiers` | Non autorisé | Autorisé |

Cette répartition permet de vérifier que l’accès est accordé ressource par ressource, en fonction de l’appartenance au groupe correspondant. Ainsi, `test_co` peut accéder au serveur applicatif, mais pas au serveur de fichiers. À l’inverse, `testit`, `testrh` et `testre` peuvent accéder au serveur de fichiers, mais pas au serveur applicatif.

![Ressources internes publiées dans Twingate](twingate_ressources.png)

## Connector et chemin d’accès

J’ai déployé le Connector dans une zone locale dédiée et l’ai raccordé au pare-feu Stormshield. Il assure la connectivité entre mon infrastructure interne et Twingate, sans exposer directement les ressources sur Internet.

Lorsqu’un utilisateur demande l’accès à une ressource, Twingate vérifie son identité et les règles qui lui sont applicables. Une fois l’accès autorisé, le trafic est acheminé de manière chiffrée entre le client Twingate et le Connector, directement lorsque cela est possible ou via un relais Twingate. Le plan de contrôle intervient dans l’authentification et la décision d’accès ; il ne constitue pas le chemin de transit systématique du trafic applicatif.
