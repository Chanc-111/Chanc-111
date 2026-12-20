# Configuration Twingate

## Intégration à l’architecture

Twingate assure l’accès aux ressources internes selon le principe du moindre privilège. Contrairement au VPN traditionnel, l’utilisateur n’accède pas à un segment réseau après authentification : seuls les services publiés dans Twingate et autorisés par une politique lui sont accessibles.

Le laboratoire utilise Twingate Starter. Le plan de contrôle est hébergé par Twingate, tandis que les ressources métier restent dans le SI local. Le Connector est installé dans une zone locale dédiée. Il est raccordé à l’architecture au travers du pare-feu Stormshield, comme représenté dans le schéma cible. Le pare-feu conserve le contrôle des flux réseau ; Twingate gère l’autorisation d’accès aux ressources publiées.

## Authentification

L’authentification repose sur des comptes Microsoft. L’intégration directe à Active Directory local n’a pas été retenue dans ce laboratoire ; les comptes Microsoft permettent de disposer d’une identité utilisable par Twingate sans mettre en place de fédération avec l’AD.

Les exigences de connexion visibles dans la console sont les suivantes :
- authentification multifacteur (MFA) obligatoire ;
- nouvelle authentification tous les 30 jours ;
- respect des exigences de sécurité du terminal pour pouvoir se connecter.

![Exigences de connexion Twingate](twingate_sign_in_requirements.png)

## Sécurité des terminaux

Les systèmes d’exploitation et les critères de sécurité sont définis dans Twingate. La configuration générale autorise Windows, macOS, Linux et iOS, tandis qu’Android est bloqué. Les versions minimales et les critères propres à chaque système sont indiqués dans la console.

Les exigences configurées comprennent notamment :
- **Windows** : verrouillage de l’écran, pare-feu et antivirus requis ; chiffrement du disque non requis.
- **macOS** : verrouillage de l’écran, biométrie, chiffrement du disque et pare-feu requis.
- **Linux** : chiffrement du disque et pare-feu requis.
- **iOS** : verrouillage de l’écran et biométrie requis.
- **Android** : système bloqué.

![Systèmes d’exploitation approuvés et exigences associées](twingate_approved_os.png)

Une politique de sécurité des terminaux nommée **Trusted Policy** est également définie au niveau des ressources. Elle utilise le mode *Custom*. Dans cette politique, iOS et Windows sont activés ; Linux et macOS ne le sont pas. Aucun *Trusted Profile* n’est défini dans la capture. La politique comporte deux exigences et est associée à deux ressources.

![Politique de sécurité des terminaux Trusted Policy](twingate_device_security_check.png)

## Ressources publiées et politiques d’accès

Deux ressources internes sont publiées dans Twingate. Elles appartiennent au réseau distant `On_prem_Network` :

| Ressource | Adresse IP |
|---|---|
| Serveur applicatif | `192.168.20.35` |
| Serveur de fichiers | `192.168.20.3` |

Les accès sont organisés au moyen de deux groupes manuels, chacun associé à une ressource :

| Groupe Twingate | Ressource associée |
|---|---|
| `Accès_Serveur_Applicatif` | Serveur applicatif |
| `Accès_Serveur_de_fichiers` | Serveur de fichiers |

Cette séparation permet d'attribuer les droits indépendamment pour chaque service, sans accorder un accès global au VLAN serveurs. La politique **Trusted Policy** est utilisée par les deux ressources afin de prendre en compte les exigences de sécurité du terminal.

![Ressources internes publiées dans Twingate](twingate_ressources.png)

Les permissions applicatives et les droits propres aux serveurs restent complémentaires aux règles Twingate.

## Connector et chemin d’accès

Le Connector est hébergé dans une zone locale dédiée du SI. Le schéma d’architecture cible le représente raccordé au pare-feu Stormshield : les échanges entre le Connector et les zones internes sont donc soumis au filtrage réseau défini sur cet équipement.

Le Connector établit la connectivité avec l’infrastructure Twingate depuis le réseau local. Les ressources internes ne sont pas directement exposées sur Internet. Après authentification et autorisation, le trafic vers une ressource publiée est acheminé de manière chiffrée entre le client Twingate et le Connector, directement lorsque cela est possible ou via un relais Twingate.

Le plan de contrôle Twingate intervient dans l’authentification et la décision d’accès ; il ne constitue pas le chemin de transit systématique du trafic applicatif.

## Validation

La configuration est évaluée au travers des scénarios ZTNA-01 à ZTNA-05 du cahier de recette : accès d’un utilisateur autorisé, refus d’un utilisateur non autorisé, prise en compte de la conformité du terminal et blocage des chemins d’accès directs qui contourneraient Twingate.

Les résultats et les preuves d’exécution sont présentés séparément dans le cahier de recette. Les captures de cette documentation attestent des paramètres visibles dans la console ; elles ne suffisent pas, à elles seules, à démontrer la réussite des tests.
