# 🧪 Compte rendu des tests

Ce dossier regroupe les résultats de validation de l’architecture Zero Trust et les preuves associées.

## Résultats

| ID | Test | Résultat | Preuve |
|---|---|---|---|
| ZTNA-01 | Accès au serveur applicatif par un utilisateur autorisé | **Réussi** | [Capture](ztna-01.png) |
| ZTNA-02 | Refus d’accès au serveur de fichiers par un utilisateur non autorisé | **Réussi** | [Capture](ztna-02.png) |
| ZTNA-03 | Refus d’accès depuis un terminal non conforme | **Réussi** | [Capture](ztna-03.png) |
| ZTNA-04 | Blocage de l’accès direct à une ressource sans passer par Twingate | **Réussi** | [Capture](ztna-04.png) |

## ZTNA-01 — Accès autorisé au serveur applicatif

Le compte Twingate `testcolabchanc@outlook.fr` accède au serveur applicatif. La capture montre l’intranet hébergé à l’adresse `http://192.168.20.35:3000`, ainsi que la ressource « Serveur applicatif » disponible dans le client Twingate.

![ZTNA-01 — Accès au serveur applicatif](ztna-01.png)

## ZTNA-02 — Refus d’accès au serveur de fichiers

Avec le compte Twingate utilisé, seule la ressource « Serveur applicatif » apparaît dans le client. Le serveur de fichiers n’est pas proposé et la tentative d’ouverture de `\\192.168.20.3` depuis l’Explorateur Windows échoue.

![ZTNA-02 — Accès au serveur de fichiers refusé](ztna-02.png)

## ZTNA-03 — Refus d’accès depuis un terminal non conforme

La tentative d’authentification est bloquée par Twingate. Le message « Device security not met » indique que le terminal ne satisfait pas aux exigences minimales de sécurité définies pour accéder au réseau.

![ZTNA-03 — Terminal non conforme](ztna-03.png)

## ZTNA-04 — Blocage de l’accès direct à une ressource sans passer par Twingate

Une tentative d’accès direct à l’adresse `http://192.168.20.35:3000`, sans établir le chemin d’accès Twingate, aboutit à un délai d’attente dépassé. La ressource n’est donc pas accessible par cette connexion directe.

![ZTNA-04 — Accès direct bloqué](ztna-04.png)

## Conclusion

Les quatre tests ont été exécutés avec succès. Ils illustrent le contrôle des accès aux ressources selon les autorisations attribuées, la prise en compte de la conformité du terminal et le blocage de l’accès direct en dehors du chemin d’accès Twingate.
