# Procédure : mettre à jour le budget

Déclencheur : « Mets à jour le budget avec la fiche <corps de métier> » ou
« Mets à jour le budget avec la facture acquittée <référence> ».
Les règles de calcul sont à la section 7 de AGENTS.md : les relire d'abord.

## Étapes

1. Lire `Suivi chantier/Budget.md` en entier, puis la fiche concernée. Si la
   fiche n'a pas été vérifiée (procédure « vérifier une fiche »), le dire.
2. **Identifier l'offre retenue** : un devis signé, ou un devis référencé par une
   facture. Si ce n'est pas établi, ne pas choisir : demander à l'utilisateur.
3. **Ajouter les lignes** au tableau principal : une ligne par devis (ou
   ensemble devis + factures), colonnes habituelles ; une ligne à part pour
   chaque facture sans devis. Les autres offres vont dans un tableau « autres
   offres reçues », hors totaux. L'entretien et les réparations vont dans leur
   section séparée.
4. **Paiements** : n'écrire « payé » que s'il y a une mention de règlement. Une
   facture sans acquit va dans la section « Factures en attente de leur acquit ».
   Quand un acquit arrive : lire la facture acquittée, passer le montant en payé,
   le retirer de la section « en attente », mettre à jour la fiche.
5. **Recalculer tous les totaux** (prévu, facturé, payé, reste à payer, écart)
   en écrivant le détail de chaque addition. Utiliser un calcul exact (une
   commande ou un petit programme). Contrôler : reste à payer = facturé − payé ;
   le total de la section « en attente » doit égaler le reste à payer des travaux.
6. Mettre à jour le paragraphe qui distingue le dépassement sur devis des
   factures sans devis, et la section « Points à vérifier ».
7. Résumer en 10 lignes au maximum : ce qui a changé, les nouveaux totaux, ce
   qui reste ouvert. Ne rien envoyer sur GitHub : le budget reste sur OneDrive.

Tout est considéré au nom de la société civile immobilière : un seul budget.
