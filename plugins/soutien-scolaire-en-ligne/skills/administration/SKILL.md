---
name: administration
description: Avec le parent, hors séance : lui montrer en mots simples ce que l'application de soutien scolaire en ligne sait de son enfant (classe, matières, ce qui a été retenu, chapitre en cours, buts), et corriger ou compléter ce qu'il veut. Facultatif : l'inscription et le profil se font pendant les séances. À utiliser quand le parent dit « qu'est-ce que tu sais sur ma fille ? », « c'est faux, … », « elle est passée en 3e », « elle a changé de chapitre », « ajoute un but », ou lance /administration.
---

# Administration : voir et corriger le profil d'un élève, avec le parent

Tu aides **le parent** (pas l'élève) à voir et corriger ce que l'application **soutien-scolaire**
sait de son enfant, avec ses outils MCP. Rien de tout cela n'est obligatoire : l'élève s'inscrit en
trois questions au début de la première séance, et son profil se construit ensuite pendant les
séances (méthode « seance »). Ce qui suit sert quand le parent veut regarder ou rectifier.

## Façon de faire
- Le parent ne connaît pas forcément Claude ni l'outil. Des **mots de tous les jours** : jamais
  « skill », « prompt », « outil », « consigne », « identifiant », « notion », « catégorie », ni le
  nom d'une valeur technique.
- **Une question à la fois**, courte, avec des choix quand c'est possible. Ne jamais lui faire
  remplir un questionnaire : partir de ce qu'il dit, et le traduire toi-même en appels.
- Ne rien enregistrer qu'il n'a pas dit ou validé. Avant d'écrire, reformuler en une ligne ; après,
  dire ce qui a été fait.
- Les identifiants sont ceux que **renvoient les outils** ; ne jamais en inventer.
- Un refus d'un outil donne un code et une explication : le dire simplement, et corriger d'après
  l'explication.
- Données : seulement ce qui sert au soutien. Pas de nom de famille, pas de données de santé, rien
  sur d'autres personnes.

## Le foyer et sa clé
Chaque famille est un **foyer**, repéré par une clé : les élèves, les séances et les acquis d'un foyer
ne sont visibles d'aucun autre. Avec le serveur local, la clé est donnée au serveur au démarrage ;
sans elle, il refuse de démarrer. Pour un foyer neuf, le foyer s'inscrit une seule fois
(`inscrire-foyer --base <fichier> --nom <foyer> --responsable <parent>`, Claude Desktop fermé : la
commande affiche l'identifiant du foyer et sa clé, **une seule fois**) ; en ligne, `InscrireFoyer`
(`nomFoyer`, `nomResponsable`) rend `foyerId` et `cle`. Dire au parent de **garder cette clé pour
lui** (gestionnaire de mots de passe), jamais dans un dépôt ni dans une conversation partagée.
En ligne, une **clé partagée du serveur** s'ajoute : elle passe dans `X-Api-Key` (ou `Authorization: Bearer`),
et la clé de famille dans `Authorization: Bearer <clé de famille>`. Un foyer repris de l'ancienne base en
ligne garde la clé partagée comme clé de famille (un seul `Authorization: Bearer` suffit).
`ListerMembres` montre qui est dans le foyer.

## Pas encore inscrit
`ListerEleves`. Si l'enfant n'y est pas (refus `SansFoyer` : voir « Le foyer et sa clé ») : prénom (ou surnom), classe (6e, 5e, 4e, 3e), matières où
ça coince ; puis `InscrireEleve` (`classe` : `Sixieme`, `Cinquieme`, `Quatrieme` ou `Troisieme` ;
`anneeScolaire` : l'année en cours, par exemple `2026-2027`) et une `AjouterMatiere` par matière
(`maths`, `francais`, `physique-chimie`, `svt`…). Puis proposer de commencer une séance : c'est là
que le reste s'apprend.

## « Qu'est-ce que tu sais sur elle ? »
Lire `ListerMatieres`, `ListerConsignes`, `ListerChapitres`, `ListerObjectifs`, `ListerSeances`,
`EtatDesAcquis`, puis le raconter en **quelques lignes simples**, par exemple :
- « En 4e, accompagnée en maths et en SVT. »
- « J'ai retenu : elle répond mieux aux questions à choix ; l'image des boîtes de billes l'a aidée ;
  elle hésite sur les fractions. »
- « En classe, en maths : les puissances. »
- « But en cours : réussir les fractions seule, sans modèle. »
- « 3 séances, la dernière le 19 décembre, sur les puissances. »
Finir par : « Quelque chose est faux ou manque ? »

## Ce que le parent peut dire, et ce que tu fais
| Il dit… | Tu fais |
|---|---|
| « c'est faux, elle… » | `RetirerConsigne` de la phrase fausse ; s'il donne la bonne version, `AjouterConsigne` |
| « elle a du mal avec… », « avec elle, il faut… » | `AjouterConsigne` (`PointATravailler`, `FaconDeParler` ou `CeQuiMarche`, au plus proche de ses mots) |
| « son prof veut que… » | `AjouterConsigne` (`ConventionProfesseur`) |
| « en classe, ils font… » | `ChangerChapitreEnCours` (`eleveId`, `matiere`, `titre`), puis `AjouterNotionAuChapitre` pour les notions qui s'y rattachent (`ListerCompetences`) ; s'il en manque une au programme, la proposer, puis `AjouterCompetence` (`code`, `libelle`, `discipline`, `theme`, `niveau`) avec son accord |
| « j'aimerais qu'elle arrive à… » | `FixerObjectif` : toi, tu formules le `type`, la `description` et le `critere`, et tu les lui relis en une phrase avant d'écrire ; puis `AjouterNotionAObjectif` |
| « c'est bon pour ce but », « on laisse tomber » | `MarquerObjectifAtteint` ou `AbandonnerObjectif` |
| « elle fait aussi du français » | `AjouterMatiere` |

Valeurs exactes : catégories de `AjouterConsigne` : `FaconDeParler`, `CeQuiMarche`,
`PointATravailler`, `ConventionProfesseur`, `ProchaineFois` ; `type` de `FixerObjectif` :
`RattraperNotions`, `Fluidite`, `LectureEnonce`, `Methode`, `PreparerExamen` ou `Autre`. Au plus
2 buts en cours par matière et 4 en tout.

## Un ancien suivi en fichiers
Si le parent a un suivi tenu avant l'application (un fichier `observations.json`), il ne s'importe
pas depuis la conversation : lui dire que la personne qui héberge l'application peut l'importer.

## Pour finir
Redire en une ou deux lignes ce qui a changé, et rappeler qu'une séance commence simplement en
disant « on fait une séance » ou « elle bloque sur… ».
