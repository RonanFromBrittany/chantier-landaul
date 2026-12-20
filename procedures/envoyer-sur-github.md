# Procédure : envoyer sur GitHub

Déclencheur : « Envoie sur GitHub » (ou un fichier précis). Seuls des fichiers du
dépôt partent : jamais OneDrive, jamais les fiches, jamais le budget.

## Étapes

1. Afficher `git status` et `git diff` : la liste exacte de ce qui part.
2. **Contrôle de confidentialité** sur ce contenu : chercher « € », les nombres
   avec virgule décimale, les majuscules de noms propres (artisans,
   entreprises, personnes), les arobases, les adresses, les numéros de
   téléphone, les mots « IBAN » et « BIC ». Dire le résultat en une phrase.
   À la moindre trace, s'arrêter et demander.
3. Attendre l'accord écrit de l'utilisateur.
4. `git add` des fichiers nommés seulement (jamais `git add .`), puis
   `git commit` avec un message court en français, puis `git push`. L'utilisateur
   valide chaque commande quand l'outil la demande.
5. Afficher `git log -1` et `git status`.
6. Ne jamais envoyer : `opencode.jsonc`, photos, documents d'origine, et tout
   fichier de « Suivi chantier ».
