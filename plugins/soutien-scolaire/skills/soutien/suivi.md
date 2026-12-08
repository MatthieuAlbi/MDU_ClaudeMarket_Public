# Format du suivi (dossier de suivi, sous-dossier suivi/)

## observations.json
Un tableau JSON, une observation par question ou exercice corrigé.

```json
[
  {
    "date": "2026-12-08",
    "support": "seance:2026-12-08-fractions",
    "notion": "4e.fractions.addition",
    "resultat": "erreur",
    "typeErreur": "notion",
    "fausseRegle": "a/b + c/d = (a+c)/(b+d)",
    "avecModele": false,
    "melange": false,
    "extrait": "1/2 + 1/3 = 2/5",
    "dureeSec": 95,
    "contestee": false
  }
]
```

| Champ | Valeurs |
|---|---|
| `support` | `copie:<fichier photo>` ou `seance:<fichier de séance>` |
| `notion` | `<classe>.<thème>.<notion>`, ex. `5e.relatifs.addition`, `cycle3.fractions.sens` ; garder le même identifiant d'une fois sur l'autre |
| `resultat` | `reussite`, `erreur`, ou `nonTraitee` (question laissée vide, souvent faute de temps en fin de copie ; ne compte pas comme une erreur) |
| `typeErreur` | `inattention`, `methode`, `notion`, `vocabulaire`, `lecture` (seulement pour une erreur) |
| `fausseRegle` | Facultatif : la règle fausse appliquée, quand on la reconnaît |
| `dureeSec` | Facultatif : temps de réponse approximatif, en secondes (voir « Mesurer le temps » dans SKILL.md). Pour une feuille faite d'un bloc, le temps total sur la première observation, avec `dureeBloc: true` |
| `avecModele` | Vrai si l'élève avait la règle ou un exemple sous les yeux |
| `melange` | Vrai si l'exercice mêlait plusieurs notions |
| `contestee` | Vrai si l'élève conteste l'erreur relevée (ajouter `motif`) ; une erreur contestée ne compte plus |

## journal.md
En tête, deux sections tenues à jour à chaque séance. Ensuite, quelques lignes par séance, la plus
récente en haut :

```markdown
## Ce qui marche
- Questions à choix a/b/c ; une étape par message ; une image concrète ; finir sans choix

## Prochaine fois
- 2 questions flash sans modèle sur l'addition de fractions, puis corriger la fiche

## 2026-12-08 — fractions (20 min)
- Sujet : « je comprends pas quand c'est pas le même nombre en bas »
- Sondage : additionne numérateurs et dénominateurs (2 fois, 1 support) ; sens de la fraction : réussi
- Explication : parts de pizza ; reprise de la question 3 du sondage, réussie ; finale sans choix
  1/2 + 1/4 = 3/4, réussie (avec l'image sous les yeux)
- Fiche : seances/2026-12-08-fractions.md
- Son avis (après l'explication) : utile. Choisi : « je sais additionner quand un dénominateur est
  le double de l'autre »
```
