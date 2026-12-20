# Chantier de Landaul

Dépôt privé de suivi de la rénovation d'une maison à Landaul (Morbihan),
menée par deux frères avec l'aide d'un assistant d'intelligence artificielle.

Ce dépôt ne contient **que des éléments non sensibles** : les consignes de
l'assistant, puis, au fur et à mesure, les comptes-rendus, le planning, le
journal des décisions et l'index des documents. Aucun montant, aucun nom
d'artisan ou d'entreprise, aucune adresse, aucune photo.

## Organisation

| Où | Quoi | Sensible |
|---|---|---|
| Dossier OneDrive « OneDrive Landaul » | Documents d'origine (devis, factures, plans, photos) et dossier « Suivi chantier » (fiches par corps de métier, budget) | Oui : ne quitte jamais OneDrive |
| Ce dépôt GitHub | Consignes, comptes-rendus, planning, décisions, index | Non |
| Dossier de travail local | Copie de ce dépôt, où l'assistant écrit ses productions partageables | Non |

## Fichiers

- `AGENTS.md` : les consignes lues par l'assistant au début de chaque séance
  (droits d'accès, confidentialité, format des fiches, règles du budget, méthode).
- `CLAUDE.md` : renvoie vers `AGENTS.md` pour les utilisateurs de Claude Code.
- `comptes-rendus/` : comptes rendus de réunion, en version épurée (créé avec le premier
  compte rendu). Les assistants les relisent pour préparer les réunions suivantes.
- `procedures/` : les procédures des tâches courantes (traiter un corps de métier,
  vérifier une fiche, mettre à jour le budget, intégrer un compte rendu, envoyer sur GitHub…).
- `README.md` : ce fichier.

## Démarrer une séance

1. Récupérer le dépôt : `git clone` du dépôt, puis ouvrir le dossier dans l'outil.
2. Chacun utilise son propre outil et son propre abonnement :
   - OpenCode (lit `AGENTS.md`) ;
   - Claude Code (lit `CLAUDE.md`, qui renvoie vers `AGENTS.md`).
3. Donner à l'assistant le chemin du dossier OneDrive sur son ordinateur, en
   lecture seule, et l'accès en écriture au seul dossier « Suivi chantier ».
4. Travailler un corps de métier à la fois.

## Règles à retenir

- Tout est considéré au nom de la société civile immobilière propriétaire.
- L'assistant n'ouvre ni les dossiers bancaires, fiscaux ou de financement,
  ni aucun document bancaire.
- Il ne décide pas quelle offre est retenue et ne compte un paiement qu'avec
  une preuve.
- Rien n'est envoyé sur GitHub sans validation de l'utilisateur, après
  affichage de ce qui sera envoyé.

Le détail est dans `AGENTS.md`.

## Lancer l'assistant (OpenCode, version web)

```
cd ~/Projects/chantier-landaul && opencode serve --port 4096
```

Ouvrir ensuite l'adresse affichée dans le navigateur. Le nom d'utilisateur est
`opencode` ; le mot de passe est affiché à chaque démarrage. Choisir un modèle
léger dans le sélecteur de modèle (il suffit pour lire les documents).

Si le port 4096 est déjà utilisé, arrêter l'ancien serveur puis relancer :

```
lsof -ti tcp:4096 | while read p; do ps -p "$p" -o command= | grep -q opencode && kill "$p"; done; sleep 2; cd ~/Projects/chantier-landaul && opencode serve --port 4096
```

## Phrases types

- « Traite le dossier Plomberie. »
- « Vérifie la fiche Plomberie. »
- « Mets à jour le budget avec la fiche Plomberie. »
- « Intègre ce compte rendu : … »
- « Prépare la prochaine réunion. »
- « J'ai ajouté la facture acquittée de l'électricien dans Travaux/Electricité. »
- « Envoie sur GitHub. »

En cas d'interruption (limite d'usage), relancer plus tard avec : « Reprends où
tu t'es arrêté. » L'assistant relit la fiche déjà écrite.
