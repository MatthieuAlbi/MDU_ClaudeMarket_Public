# MDU Claude Market

Marketplace de plugins [Claude Code](https://claude.com/claude-code) : des skills du quotidien,
partagées pour être utilisables par tous.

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

## Ajouter un plugin à cette marketplace

```
plugins/<nom>/.claude-plugin/plugin.json
plugins/<nom>/skills/<skill>/SKILL.md
```

puis une entrée dans `.claude-plugin/marketplace.json`, et vérifier avec
`claude plugin validate .`.
