# Soutien scolaire en ligne

La même méthode de séance que le plugin `soutien-scolaire`, mais le suivi (élève, matières,
consignes, chapitres, objectifs, observations, séances) est tenu par une **application en ligne**,
à laquelle Claude se branche par un connecteur MCP. Utilisable aussi en **mode discussion** de
Claude (application de bureau ou claude.ai), sans dossier sur le poste.

Deux skills :
- `administration` : le bilan pour le parent, quand il en a envie, et le profil de l'élève ;
- `seance` : la séance, où l'élève travaille seule, sans l'aide d'un parent.

## Ce qu'il faut
- **Les clés données par la personne qui héberge le serveur** (version 2.0.0 : chaque famille a ses
  propres données, invisibles des autres) :
  - la **clé de la famille**, envoyée en `Authorization: Bearer` ;
  - la **clé du serveur**, envoyée en `X-Api-Key`, si elle est différente de la clé de la famille.
  Sans clé, le serveur refuse tout : ce plugin ne sert à rien sans elles.
- Un compte Claude payant (Pro ou plus).

## Brancher
**Mode discussion** (application Claude ou claude.ai) :
1. Paramètres → Connecteurs → Ajouter un connecteur personnalisé :
   - URL : `https://soutien-scolaire.192.99.145.72.sslip.io/mcp`
   - Méthode de connexion : Clé API, envoyée en `Authorization: Bearer` ; coller la clé de la famille ;
     si on vous a aussi donné une clé du serveur, l'ajouter en en-tête supplémentaire `X-Api-Key`.
2. Personnaliser → Plugins : ajouter la marketplace `MatthieuAlbi/MDU_ClaudeMarket_Public`, puis
   installer `soutien-scolaire-en-ligne`.

**Claude Code** :
```
/plugin marketplace add MatthieuAlbi/MDU_ClaudeMarket_Public
/plugin install soutien-scolaire-en-ligne@mdu-claude-market
```
puis, dans un terminal, ajouter le connecteur avec les clés (retirer `X-Api-Key` s'il n'y a qu'une clé) :
```
claude mcp add --scope user --transport http soutien-scolaire https://soutien-scolaire.192.99.145.72.sslip.io/mcp --header "Authorization: Bearer <clé de la famille>" --header "X-Api-Key: <clé du serveur>"
```

Après une mise à jour du serveur, si Claude cite des outils inconnus, retirer puis rebrancher le
connecteur : il relit alors la liste des outils.

## Commencer
Le parent dit simplement ce qui se passe (« ma fille a du mal en maths ») : Claude inscrit l'enfant en trois
questions. Ensuite, l'enfant vient travailler seul, quand il veut, en disant « on fait une séance ». Le parent n'a rien
à préparer, à expliquer ni à corriger ; il peut demander « alors, ça donne quoi ? » pour un bilan, et « qu'est-ce que tu
sais sur ma fille ? » pour corriger ce qui a été retenu.
