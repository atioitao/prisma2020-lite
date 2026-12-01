# PRISMA 2020 Lite pour Notion — guide de construction (environ 20 minutes)

Notion importe les CSV comme bases de données, mais pas les formules ni les options de sélection. Ce guide les ajoute. L'édition Excel/Google Sheets gratuite reste la version de référence, car Notion ne peut pas lancer automatiquement les 10 contrôles de cohérence.

## 1. Importer les quatre fichiers CSV

1. Dans Notion, créez une page **PRISMA 2020 Lite**.
2. Ouvrez son menu *⋯*, choisissez **Importer → CSV**, et importez un par un : `1_Journal_Recherche.csv`, `2_Selection.csv`, `3_Textes_Integraux.csv` et `4_Checklist_PRISMA_2020.csv`.
3. Supprimez la ligne d'exemple de chaque base.

## 2. Régler les types de propriétés

| Base | Propriété | Type | Options |
|---|---|---|---|
| Journal | Type de source | Sélection | Base de données, Registre, Site web, Organisation, Recherche de citations, Autre méthode |
| Journal | Date de recherche | Date | |
| Journal | Documents obtenus | Nombre | |
| Sélection | Évaluateur 1, Évaluateur 2, Consensus | Sélection | Inclure, Exclure, Incertain |
| Sélection | Exclu par | Sélection | Humain, Outil d'automatisation |
| Textes intégraux | Voie | Sélection | Bases/registres, Autres méthodes |
| Textes intégraux | Récupéré | Sélection | Oui, Non |
| Textes intégraux | Décision | Sélection | Inclure, Exclure |
| Textes intégraux | Motif d'exclusion | Sélection | vos motifs (p. ex. Population non éligible...) |
| Checklist | Statut | Sélection | Non commencé, Rédigé, Terminé, Non applicable |

## 3. Ajouter la formule de décision (Sélection)

Ajoutez une propriété **Formule** nommée *Décision finale* :

```
if(!empty(prop("Consensus")), prop("Consensus"), if(prop("Évaluateur 1") == prop("Évaluateur 2"), prop("Évaluateur 1"), "CONFLIT"))
```

Avec un seul évaluateur, recopiez *Évaluateur 1* dans *Évaluateur 2*, ou remplacez la formule par `prop("Évaluateur 1")`. Le langage de formules de Notion évolue parfois ; en cas d'erreur, resélectionnez les noms de propriétés dans l'éditeur de formules.

## 4. Obtenir les effectifs PRISMA 2020

Utilisez des vues tableau avec **Calculer** (pied de chaque colonne) :

| Case du diagramme | Où | Comment |
|---|---|---|
| Documents identifiés (bases, registres) | Journal | Filtre *Type de source* = Base de données (puis Registre) ; *Documents obtenus* → Calculer → **Somme** |
| Documents examinés | Sélection | *ID document* → Calculer → **Tout compter** |
| Documents exclus | Sélection | Filtre *Décision finale* = Exclure → Tout compter |
| Rapports recherchés | Textes intégraux | Filtre *Voie* ; Tout compter |
| Rapports non récupérés | Textes intégraux | Filtre *Récupéré* = Non ; Tout compter |
| Rapports exclus, par motif | Textes intégraux | Filtre *Décision* = Exclure ; **Grouper par** *Motif d'exclusion* |
| Études incluses | Textes intégraux | Filtre *Décision* = Inclure ; *ID étude* → Calculer → **Compter les valeurs uniques** |
| Rapports des études incluses | Textes intégraux | Filtre *Décision* = Inclure ; Tout compter |

Vérifiez à la main : documents examinés = identifiés − retirés avant sélection, et rapports évalués = recherchés − non récupérés. L'édition Excel fait ces contrôles pour vous.

## 5. Dessiner le diagramme

Reportez les effectifs dans `flow_generator.html` (inclus dans le téléchargement gratuit), qui fonctionne hors ligne et exporte en SVG ou PNG.

## Votre copie reste privée

Les bases se trouvent dans votre propre espace Notion et restent privées tant que vous ne les partagez pas vous-même. Fichiers CSV et ce guide : CC BY 4.0, AtioSci Lab.
