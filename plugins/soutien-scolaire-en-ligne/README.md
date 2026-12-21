# Soutien scolaire en ligne

La même méthode de séance que le plugin `soutien-scolaire`, mais le suivi (élève, matières,
consignes, chapitres, objectifs, observations, séances) est tenu par une **application en ligne**,
à laquelle Claude se branche par un connecteur MCP. Utilisable aussi en **mode discussion** de
Claude (application de bureau ou claude.ai), sans dossier sur le poste.

Deux skills :
- `administration` : avec le parent, inscrire l'élève et décrire son profil ;
- `seance` : la séance avec l'élève.

## Ce qu'il faut
- **Une clé d'accès au serveur**, donnée par la personne qui l'héberge. Sans clé, le serveur refuse
  tout : ce plugin ne sert à rien sans elle.
- Un compte Claude payant (Pro ou plus).

## Brancher
**Mode discussion** (application Claude ou claude.ai) :
1. Paramètres → Connecteurs → Ajouter un connecteur personnalisé :
   - URL : `https://soutien-scolaire.192.99.145.72.sslip.io/mcp`
   - Méthode de connexion : Clé API, envoyée en `Authorization: Bearer` ; coller la clé.
2. Personnaliser → Plugins : ajouter la marketplace `MatthieuAlbi/MDU_ClaudeMarket_Public`, puis
   installer `soutien-scolaire-en-ligne`.

**Claude Code** :
```
/plugin marketplace add MatthieuAlbi/MDU_ClaudeMarket_Public
/plugin install soutien-scolaire-en-ligne@mdu-claude-market
```
puis, dans un terminal, ajouter le connecteur avec la clé :
```
claude mcp add --scope user --transport http soutien-scolaire https://soutien-scolaire.192.99.145.72.sslip.io/mcp --header "X-Api-Key: <la clé>"
```

## Commencer
Dire simplement à Claude ce qui se passe (« ma fille a du mal en maths ») : il inscrit l'enfant en
trois questions et propose une première séance. Le reste (ce qui marche avec l'enfant, ses
difficultés, un but) s'apprend pendant les séances ; « qu'est-ce que tu sais sur ma fille ? »
montre ce qui a été retenu, pour le corriger.
