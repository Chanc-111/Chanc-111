# Configuration Twingate

## Intégration à l’architecture

Twingate assure l’accès aux ressources internes selon le principe du moindre privilège. Contrairement au VPN traditionnel, l’utilisateur n’accède pas à un segment réseau après authentification : seuls les services publiés dans Twingate et autorisés par une politique lui sont accessibles.

Le laboratoire utilise Twingate Starter. Le plan de contrôle est hébergé par Twingate, tandis que les ressources métier restent dans le SI local. Le Connector est installé dans une zone locale dédiée. Il est raccordé au pare-feu Stormshield, comme représenté dans le schéma d’architecture cible. Les échanges entre le Connector et les réseaux internes passent ainsi par le pare-feu, qui conserve le contrôle des flux réseau.

## Authentification

L’authentification repose sur des comptes Microsoft. L’intégration directe à Active Directory local n’a pas été retenue dans ce laboratoire ; les comptes Microsoft permettent de s’authentifier auprès de Twingate sans fédération avec l’AD local.

Les exigences de connexion configurées sont les suivantes :
- authentification multifacteur (MFA) obligatoire ;
- nouvelle authentification tous les 30 jours ;
- respect des exigences de sécurité du terminal.

![Exigences de connexion Twingate](twingate_sign_in_requirements.png)

## Sécurité des terminaux

La configuration générale autorise Windows, macOS, Linux et iOS, tandis qu’Android est bloqué. Des exigences spécifiques sont appliquées selon le système d’exploitation :

- **Windows** : verrouillage de l’écran, pare-feu et antivirus requis ; chiffrement du disque non requis.
- **macOS** : verrouillage de l’écran, biométrie, chiffrement du disque et pare-feu requis.
- **Linux** : chiffrement du disque et pare-feu requis.
- **iOS** : verrouillage de l’écran et biométrie requis.
- **Android** : système bloqué.

![Systèmes d’exploitation approuvés et exigences associées](twingate_approved_os.png)

Une politique de sécurité des terminaux nommée **Trusted Policy** est appliquée aux ressources. Elle utilise le mode *Custom*. Dans cette politique, iOS et Windows sont activés ; Linux et macOS ne le sont pas. Aucun *Trusted Profile* n’est défini. La politique comporte deux exigences et est associée aux deux ressources publiées.

![Politique de sécurité des terminaux Trusted Policy](twingate_device_security_check.png)

## Ressources publiées et groupes d’accès

Deux ressources internes sont publiées dans Twingate. Elles appartiennent au réseau distant `On_prem_Network` :

| Ressource | Adresse IP |
|---|---|
| Serveur applicatif | `192.168.20.35` |
| Serveur de fichiers | `192.168.20.3` |

Les autorisations sont réparties entre deux groupes de type **Manual** :

| Groupe Twingate | Ressource associée |
|---|---|
| `Accès_Serveur_Applicatif` | Serveur applicatif |
| `Accès_Serveur_de_fichiers` | Serveur de fichiers |

Chaque groupe donne accès à une ressource distincte. Cette organisation permet de séparer les habilitations selon le service auquel l’utilisateur doit accéder.

![Ressources internes publiées dans Twingate](twingate_ressources.png)

## Connector et chemin d’accès

Le Connector est déployé dans une zone locale dédiée du SI et raccordé au pare-feu Stormshield. Il établit la connectivité avec l’infrastructure Twingate depuis le réseau local. Les ressources internes ne sont pas directement exposées sur Internet.

Après authentification et autorisation, le trafic vers une ressource publiée est acheminé de manière chiffrée entre le client Twingate et le Connector, directement lorsque cela est possible ou via un relais Twingate. Le plan de contrôle Twingate intervient dans l’authentification et la décision d’accès ; il ne constitue pas le chemin de transit systématique du trafic applicatif.
