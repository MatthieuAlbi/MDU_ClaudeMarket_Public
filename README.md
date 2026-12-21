# MDU Claude Market

Marketplace de plugins [Claude Code](https://claude.com/claude-code) et d'extensions Claude Desktop :
des outils du quotidien, partagés pour être utilisables par tous.

## Installer

Dans Claude Code (terminal `claude`, ou onglet Code de l'application Claude) :

```
/plugin marketplace add MatthieuAlbi/MDU_ClaudeMarket_Public
/plugin install soutien-scolaire@mdu-claude-market
```

Mettre à jour plus tard : `/plugin marketplace update mdu-claude-market`.

## Plugins

### soutien-scolaire

Séance de soutien scolaire en direct avec un collégien (6e à 3e), surtout en maths, mais d'autres
matières sont acceptées. L'élève lit et répond lui-même : Claude repère la vraie cause du blocage
par quelques questions, l'explique pas à pas avec des questions à choix, jusqu'à une réussite sans
aide, puis note le suivi pour le parent. Pas de devoirs faits à sa place.

Mode d'emploi complet pour les parents : [plugins/soutien-scolaire/README.md](plugins/soutien-scolaire/README.md).

**Mise en route (parent)**
1. Créer un dossier dédié, par exemple `Documents\Soutien-<prénom>`.
2. Ouvrir Claude Code dans ce dossier (c'est là que s'écrivent le profil, le journal et les fiches
   à imprimer).
3. Lancer `/soutien` (ou `/soutien-scolaire:soutien`), éventuellement suivi du sujet :
   `/soutien les équations ça coince`.
4. Après la première séance, compléter `profil.md` (classe, chapitres en cours, difficultés
   connues, ce qui marche avec l'enfant) : les séances suivantes seront mieux ciblées.

Claude demandera l'autorisation d'écrire dans le dossier : l'accepter pour garder le suivi. Toutes
les données restent sur l'ordinateur, dans ce dossier ; aucun nom n'y est écrit.

### soutien-scolaire-en-ligne

La même séance, avec le suivi tenu par une application en ligne (connecteur MCP) au lieu de fichiers
sur le poste : utilisable aussi en mode discussion de Claude. Il faut une **clé d'accès** au serveur,
donnée par la personne qui l'héberge. Mode d'emploi :
[plugins/soutien-scolaire-en-ligne/README.md](plugins/soutien-scolaire-en-ligne/README.md).

## Extensions Claude Desktop

### Caméra document

Claude regarde lui-même la feuille posée sous une caméra document USB (un visualiseur, par exemple
l'INSWAN INS-2) : la leçon recopiée en classe, une copie, un exercice du cahier. Il suffit de dire
« prends une photo » ou « montre-moi la feuille ». Sans fichier à joindre, Claude voit directement
l'image. Il peut aussi l'enregistrer dans `Images\CamDocCapture`, et refaire la mise au point si
elle est floue (le moteur de la caméra fait un peu de bruit pendant environ 35 s). Windows uniquement.

**Installer**
1. Télécharger `camera-document-<version>.mcpb` dans les
   [Releases](https://github.com/MatthieuAlbi/MDU_ClaudeMarket_Public/releases/latest).
2. Dans Claude Desktop, ouvrir les **Paramètres** et taper « Extensions » dans leur barre de
   recherche. Le double-clic sur le fichier ne marche pas.
3. Cliquer sur **Installer une extension…**, choisir le fichier téléchargé, puis **Installer**.
4. Brancher la caméra. Si elle ne s'appelle pas « Document… » dans Windows, indiquer une partie de son
   nom dans le réglage **Caméra** de l'extension. Sinon, c'est la caméra de plus haute résolution qui
   est prise.
5. Sur la même page, dans **Autorisations des outils**, régler le groupe **Outils en lecture seule**
   sur **Toujours autoriser**. Sinon, Claude demandera la permission à chaque photo. Ce groupe ne
   contient que *Regarder camera*, qui n'enregistre rien.

Ensuite, dans une nouvelle conversation (onglet Chat ou Code), il suffit de dire « prends une photo ».

Le programme n'est pas signé. Si jamais Windows affiche « Windows a protégé votre ordinateur »,
cliquer sur **Informations complémentaires**, puis **Exécuter quand même**. Les images restent sur l'ordinateur
et ne partent que dans la conversation Claude où elles sont demandées.

## Ajouter un plugin à cette marketplace

```
plugins/<nom>/.claude-plugin/plugin.json
plugins/<nom>/skills/<skill>/SKILL.md
```

puis une entrée dans `.claude-plugin/marketplace.json`, et vérifier avec
`claude plugin validate .`.
