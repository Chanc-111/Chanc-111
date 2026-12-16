# Politique de filtrage du pare-feu

Cette section présente l'évolution de la politique de filtrage du pare-feu entre l'architecture existante (AS-IS) et l'architecture cible Zero Trust.

## Avant — Architecture existante

La capture de la politique de filtrage Stormshield sera ajoutée ici.

Fichier prévu : `01-firewall-policy-before.png`

Elle illustre notamment les accès VPN aux ressources internes (Active Directory, intranet et serveur de fichiers) dans l'environnement initial.

## Après — Architecture cible

La capture de la politique de filtrage après mise en œuvre sera ajoutée ici.

Fichier prévu : `02-firewall-policy-after.png`

Les changements seront documentés après leur déploiement effectif. Le pare-feu réseau conserve son rôle de filtrage inter-zones ; les contrôles ZTNA et la microsegmentation apportent des mécanismes complémentaires.
