# Soutien scolaire avec Claude : mode d'emploi

Une séance de 20 à 25 minutes où votre enfant (collège, 6e à 3e) travaille **lui-même** avec Claude
sur un point qui coince, surtout en maths (les autres matières sont acceptées).

Claude ne fait pas les devoirs à sa place. Il pose d'abord quelques questions courtes pour trouver la
vraie cause du blocage (souvent un outil d'une année précédente), puis l'explique pas à pas avec une
image concrète et des questions à choix (a/b/c, avec toujours « je ne sais pas »), jusqu'à ce que
l'enfant réussisse un exercice seul. Ni note, ni chrono, et la séance se termine toujours sur une
réussite.

## Ce qu'il faut
- **Claude Code**, soit dans l'application Claude (onglet **Code**), soit dans un terminal
  (commande `claude`), avec un compte Claude payant (Pro ou plus).
- Une feuille et un crayon pour l'enfant, et de quoi photographier sa feuille ou sa leçon (le
  téléphone, puis glisser la photo dans la conversation).

## Installer (une fois)
Dans Claude Code, taper ces deux lignes, l'une après l'autre :

```
/plugin marketplace add MatthieuAlbi/MDU_ClaudeMarket_Public
/plugin install soutien-scolaire@mdu-claude-market
```

Puis redémarrer Claude Code (ou ouvrir une nouvelle conversation).

## Mise en route (une fois, 5 minutes)
1. Créer un dossier dédié, par exemple `Documents\Soutien-<prénom>`.
2. Ouvrir Claude Code **dans ce dossier** : dans l'application, choisir ce dossier en démarrant une
   session ; dans un terminal, `cd` vers ce dossier puis `claude`.
3. Taper `/soutien config`. Claude vous pose 6 questions au plus, la plupart à choix : la classe,
   les chapitres en cours, les difficultés connues, ce qui marche avec votre enfant, les notations
   du professeur de maths, et s'il peut écrire le suivi sans demander à chaque fois. Chaque
   question peut être passée.
4. Claude prépare le dossier : le profil, le dossier de suivi et, si vous l'avez accepté,
   l'autorisation d'écrire **dans ce dossier seulement** (pour que votre enfant n'ait pas à
   accepter chaque écriture quand il est seul).

Relancez `/soutien config` quand vous voulez mettre le profil à jour : nouveau chapitre, nouvelle
difficulté repérée, nouvelle classe. Si vous sautez cette étape, la première séance demande juste la
classe à l'enfant et crée un profil minimal.

C'est dans ce dossier que Claude écrit, au fil des séances :
- `profil.md` : la classe, les chapitres en cours, ce qui marche avec votre enfant ;
- `suivi/journal.md` : quelques lignes par séance, avec une partie **« Pour le parent »** ;
- `suivi/observations.json` : le détail des réponses (pour suivre les progrès) ;
- `seances/` : les fiches d'exercices à imprimer, avec le corrigé sur une page à part.

Aucun nom n'y est écrit, et tout reste sur votre ordinateur. Si vous n'avez pas donné l'autorisation
pendant la mise en route, Claude demande avant d'écrire un fichier : acceptez, sinon le suivi n'est
pas gardé.

## Faire une séance
1. Ouvrir Claude Code dans le dossier de suivi.
2. Taper `/soutien`, éventuellement suivi du sujet : `/soutien les équations ça coince`, ou
   `/soutien il bloque sur les fractions`. Sans sujet, Claude propose des choix.
3. Laisser l'enfant lire et répondre lui-même. Claude lui parle directement ; vous n'avez rien à
   faire pendant la séance.
4. À la fin, Claude écrit quelques lignes « Pour le parent » : la piste principale, ce qu'il
   faudra revérifier, la fiche à imprimer, l'idée pour la prochaine séance.

## Votre enfant, seul, quand il veut
Votre enfant peut lancer une séance seul, à tout moment, sur ce qui le gêne :
- ouvrir Claude Code dans **son** dossier (dans l'application, épinglez la session pour qu'il la
  retrouve facilement) ;
- taper `/soutien`, éventuellement suivi du sujet : `/soutien les fractions me gênent`. Sans
  sujet, Claude lui demande sur quoi il veut travailler et lui propose des idées.

Claude ne fait pas ses devoirs à sa place : sur un exercice à rendre, il l'aide à trouver lui-même,
par étapes. Les notes pour vous vont dans `suivi/journal.md` sans lui être affichées : lisez-les de
temps en temps.

Vous pouvez aussi modifier `profil.md` à la main : Claude en tient compte à chaque séance, et la
section « Consignes propres à l'élève » passe avant la méthode générale.

## Conseils
- Une séance courte et régulière (2 par semaine) vaut mieux qu'une longue.
- La séance suivante commence par 2 questions rapides sur la notion précédente : c'est là qu'on voit
  si c'est vraiment acquis.
- Une photo de la leçon du cahier aide Claude à expliquer avec les mots et les notations du
  professeur.
- Pour retirer une photo ou une observation, il suffit de le demander.

## Mettre à jour
```
/plugin marketplace update mdu-claude-market
```
