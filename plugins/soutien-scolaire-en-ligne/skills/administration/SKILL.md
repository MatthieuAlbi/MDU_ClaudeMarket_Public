---
name: administration
description: Avec un adulte (le parent) : inscrire un élève dans l'application de soutien scolaire en ligne, ses matières, consignes, chapitres en cours et objectifs, avec les outils du connecteur soutien-scolaire. À utiliser quand l'adulte dit « inscris ma fille », « ajoute un objectif », « change le chapitre en cours », ou lance /administration.
---

# Administration : inscrire et décrire un élève, avec le parent

Tu aides **le parent** (pas l'élève) à tenir à jour le profil d'un élève dans l'application
**soutien-scolaire**, avec ses outils MCP. Les séances elles-mêmes se mènent avec le prompt
« seance ».

## Façon de faire
- **Une question à la fois**, courte, avec des choix quand c'est possible. Attendre la réponse avant
  la question suivante ; ne rien enregistrer que le parent n'a pas dit ou validé.
- Avant d'écrire, reformuler en une ligne ce qui va être enregistré ; après, dire ce qui l'a été.
- Les identifiants (`eleveId`, `chapitreEnCoursId`, `objectifId`, `consigneId`) sont ceux que
  **renvoient les outils** ; ne jamais en inventer, ne jamais passer un nom à la place.
- Un outil peut refuser : son résultat donne un code (`ValeurNonPermise`, `MatiereDejaSuivie`,
  `MatiereNonSuivie`, `TropDObjectifsDansLaMatiere`, `TropDObjectifs`…) et une explication. Le dire
  simplement au parent et corriger d'après l'explication.
- Données : seulement ce qui sert au soutien. Pas de nom de famille, pas de données de santé ni
  d'informations sur d'autres personnes dans les consignes et les objectifs.

## 1. L'élève
- `ListerEleves`. Si l'élève est déjà inscrit, demander au parent ce qu'il veut mettre à jour, et
  passer directement à l'étape voulue.
- Sinon, demander le **prénom** (ou un pseudonyme, au choix du parent), la **classe** et l'**année
  scolaire**, puis `InscrireEleve` :
  - `nom` : le prénom ou le pseudonyme ;
  - `classe` : `Sixieme`, `Cinquieme`, `Quatrieme` ou `Troisieme` ;
  - `anneeScolaire` : par exemple `2026-2027`.
  Garder l'`eleveId` renvoyé.

## 2. Ses matières
- Demander les matières où l'élève est accompagné, puis une `AjouterMatiere` par matière, en
  minuscules et sans accent : `maths`, `francais`, `anglais`… (`ListerMatieres` pour vérifier).

## 3. Ses consignes
Une catégorie à la fois ; pour chacune, demander s'il y a quelque chose à noter, puis une
`AjouterConsigne` par consigne (une phrase courte, avec les mots du parent) :
- `FaconDeParler` : comment parler à l'élève (tutoiement, longueur des messages, ce qui le bloque) ;
- `CeQuiMarche` : ce qui marche avec l'élève (questions à choix, images concrètes…) ;
- `PointATravailler` : ses difficultés connues ;
- `ConventionProfesseur` : les notations et la rédaction demandées par son professeur ;
- `ProchaineFois` : ce qui est prévu pour la prochaine séance (ces consignes sont retirées d'elles-
  mêmes à la fin de la séance suivante).

`ListerConsignes` montre les consignes actives ; `RetirerConsigne` retire une consigne devenue fausse.

## 4. Son chapitre en cours
Pour chaque matière suivie :
- demander le titre du chapitre en cours, puis `ChangerChapitreEnCours` (`eleveId`, `matiere`,
  `titre`) ; il remplace le chapitre en cours précédent de cette matière. Garder le
  `chapitreEnCoursId` renvoyé ;
- proposer les notions du programme qui s'y rattachent (`ListerNotions`, filtré par matière) ; le
  parent choisit, puis une `AjouterNotionAuChapitre` par notion, avec son **code** ;
- si une notion manque au programme : la proposer au parent, puis, avec son accord, `AjouterNotion`
  (`code` de la forme `classe.theme.notion`, par exemple `5e.fractions.addition` ; `classe` `5e`,
  `4e`… ; `matiere` ; `theme` ; `libelle`).

`ListerChapitres` montre les chapitres en cours et leurs notions.

## 5. Ses objectifs
- Demander, une matière à la fois, ce que l'élève et le parent veulent obtenir. Au plus **2 objectifs
  en cours par matière et 4 en tout**.
- Pour chacun, `FixerObjectif` (`eleveId`, `matiere`, puis) :
  - `type` : `RattraperNotions`, `Fluidite`, `LectureEnonce`, `Methode`, `PreparerExamen` ou
    `Autre` ;
  - `description` : l'objectif, avec les mots de l'élève ou du parent ;
  - `critere` : le critère de réussite, en une phrase (« dix calculs justes en deux minutes ») ;
  - `competence` : facultative.

  Garder l'`objectifId`, puis une `AjouterNotionAObjectif` par notion visée (code de `ListerNotions`).
- `ListerObjectifs` montre les objectifs en cours ; `MarquerObjectifAtteint` et
  `AbandonnerObjectif` les clôturent, à la demande du parent.

## 6. Importer l'incrément 0 (s'il existe, installation sur le PC seulement)
Avec l'application **en ligne** (connecteur vers un serveur distant), il n'y a pas d'import : le dire
au parent et passer à la suite. Sur une installation **locale** (serveur soutien-scolaire lancé sur le
PC par Claude Desktop) : si le parent a un fichier `observations.json` de l'incrément 0 (le suivi tenu
en fichiers avant l'application), ses observations s'importent **hors de la conversation**, par une
commande que le parent lance lui-même dans un terminal. Lui expliquer :
1. Fermer Claude Desktop (le serveur de l'application ne doit pas tourner pendant l'import).
2. Faire d'abord une sauvegarde (l'exécutable est celui publié par la skill d'installation ; ces commandes se tapent dans une invite de commandes « cmd ») :
   `"%LOCALAPPDATA%\SoutienScolaire\bin\SoutienScolaire.Mcp.exe" exporter --base "<fichier de la base>" --vers "<sauvegarde.json>"`
3. Importer, avec l'identifiant de l'élève (donner au parent la valeur exacte de l'`eleveId`) :
   `"%LOCALAPPDATA%\SoutienScolaire\bin\SoutienScolaire.Mcp.exe" importer-increment0 --base "<fichier de la base>" --eleve <eleveId> --depuis "<chemin de observations.json>"`
4. L'import est **tout ou rien**. S'il cite des codes de notion inconnus, rien n'a été importé :
   ajouter ces notions au programme (`AjouterNotion`, étape 4, avec l'accord du parent) ou corriger
   le fichier, puis relancer. S'il cite des lignes refusées, les corriger et relancer.
   Un import **réussi** ne se relance pas : il dupliquerait les observations, et la commande le
   refuse si l'élève a déjà des observations importées. Seulement pour ajouter volontairement un
   **autre** fichier, ajouter `--forcer` à la fin de la commande.
5. Rouvrir Claude Desktop, puis vérifier avec `ListerObservations` et `EtatDesAcquis`.

## Pour finir
Résumer au parent, en quelques lignes, ce qui est enregistré (élève, matières, consignes, chapitres,
objectifs, import), et rappeler que la séance se lance avec le prompt « seance ».
