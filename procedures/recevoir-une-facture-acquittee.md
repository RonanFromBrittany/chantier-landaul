# Procédure : recevoir une facture acquittée

Déclencheur : « J'ai ajouté la facture acquittée <émetteur ou référence> dans
<dossier> ».

## Étapes

1. Retrouver le nouveau fichier dans `Travaux/<corps de métier>/`. Le lire.
2. Vérifier : même numéro de facture et même montant que la facture déjà fichée ;
   mention de règlement présente (date, mode). Si le montant diffère, le signaler
   et ne rien conclure.
3. Mettre à jour la fiche du corps de métier : ajouter la ligne de l'exemplaire
   acquitté (statut « payé »), sans doubler le montant (c'est le même document).
4. Appliquer la procédure « mettre à jour le budget » pour cette facture : payé,
   reste à payer, section « en attente de leur acquit ».
5. Résumer : ce qui est maintenant payé, ce qui reste en attente.
