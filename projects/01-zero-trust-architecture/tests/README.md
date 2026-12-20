# 🧪 Compte rendu des tests

Ce dossier regroupe les résultats de validation de l’architecture Zero Trust et les preuves associées.

## Résultats

| ID | Test | Résultat | Preuve |
|---|---|---|---|
| ZTNA-01 | Accès au serveur applicatif par un utilisateur autorisé | **Réussi** | Application accessible sur `192.168.20.35:3000/login` avec le compte Twingate `testcolabchanc@outlook.fr`. |
| ZTNA-02 | Accès au serveur de fichiers par un utilisateur non autorisé | **Réussi** | Avec le même compte Twingate, seul le serveur applicatif apparaît dans les ressources disponibles. L’accès à `\\\\192.168.20.3` depuis l’Explorateur Windows échoue. |
| ZTNA-03 | Accès depuis un terminal conforme | À réaliser | — |
| ZTNA-04 | Refus d’accès depuis un terminal non conforme | À réaliser | — |
| ZTNA-05 | Blocage de l’accès direct à une ressource sans passer par Twingate | À réaliser | — |

## ZTNA-01 — Accès autorisé au serveur applicatif

Le compte Twingate `testcolabchanc@outlook.fr` dispose de l’accès au serveur applicatif. Depuis le poste connecté à Twingate, la page de connexion de l’application est accessible à l’adresse `http://192.168.20.35:3000/login`.

## ZTNA-02 — Refus d’accès au serveur de fichiers

Le compte utilisé n’appartient pas au groupe Twingate autorisé à accéder au serveur de fichiers. Après retrait de l’accès accordé au groupe `Everyone`, le serveur de fichiers n’est plus présenté parmi les ressources disponibles pour ce compte. Une tentative d’ouverture de `\\\\192.168.20.3` depuis l’Explorateur Windows échoue.

## Conclusion

Les tests ZTNA-01 et ZTNA-02 ont été exécutés. Les résultats montrent la différenciation des accès aux ressources selon les autorisations Twingate attribuées au compte.
