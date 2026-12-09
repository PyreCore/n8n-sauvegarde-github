# n8n-sauvegarde-github

Workflow n8n qui **sauvegarde automatiquement tes workflows dans un dépôt GitHub**, à intervalles réguliers, sans information personnelle.

À chaque exécution, il lit un workflow n8n, retire les données sensibles (propriétaire, projet, références d'identifiants) et enregistre le résultat dans un fichier JSON du dépôt. Chaque sauvegarde devient un commit : tu gardes l'historique complet des modifications de ton workflow.

## À quoi ça sert

- Garder une copie de ses workflows en dehors de n8n, au cas où l'installation serait perdue.
- Suivre l'évolution d'un workflow dans l'historique des commits.
- Partager un workflow publiquement sans exposer ses identifiants.
- Fonctionner avec la version gratuite de n8n : la synchronisation Git intégrée de n8n n'est pas nécessaire.

## Fonctionnement

```
Schedule Trigger → n8n (Get a workflow) → Code (filtrage) → GitHub (Edit a file)
```

| Nœud | Rôle |
|---|---|
| **Schedule Trigger** | Lance la sauvegarde à l'heure choisie (par exemple toutes les 6 heures). |
| **n8n — Get a workflow** | Lit le workflow à sauvegarder via l'API de n8n. |
| **Code** | Garde seulement le nom, les nœuds, les connexions et les réglages. Retire propriétaire, projet et identifiants. |
| **GitHub — Edit a file** | Écrit le fichier JSON dans le dépôt, avec un message de commit daté. |

Un **Manual Trigger** peut être ajouté à côté du Schedule Trigger pour lancer une sauvegarde à la main.

## Ce qu'il faut préparer

1. **Un dépôt GitHub** qui recevra les sauvegardes (par exemple `n8n-tri-mails-filieres`).
2. **Un jeton GitHub restreint** : GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*.
   - *Repository access* : **Only select repositories**, puis ton dépôt.
   - *Permissions → Repository permissions → Contents* : **Read and write**.
   - Copie le jeton (`github_pat_…`) tout de suite : il ne s'affiche qu'une fois.
3. **Une clé d'API n8n** : dans n8n, *Settings → n8n API → Create an API key*.

> Ces deux clés se collent uniquement dans les **identifiants de n8n**. Ne les écris jamais dans un fichier du dépôt, un README ou une capture d'écran.

## Mise en place

1. Importer le workflow : ouvrir `sauvegarde_github.json`, copier son contenu, puis le coller (`Ctrl + V`) dans un workflow vide de n8n.
2. Dans le nœud **n8n**, créer l'identifiant :
   - *API Key* : ta clé d'API n8n.
   - *Base URL* : `http://localhost:5678/api/v1`.
   - Choisir le workflow à sauvegarder dans le champ **Workflow**.
3. Dans le nœud **GitHub**, créer l'identifiant (méthode *Access Token*) avec ton jeton, puis remplir :

| Champ | Valeur |
|---|---|
| Repository Owner | `VOTRE_UTILISATEUR_GITHUB` |
| Repository Name | `VOTRE_DEPOT` |
| File Path | `workflow/mon_workflow.json` |
| File Content (mode *Expression*) | `{{ JSON.stringify($json, null, 2) }}` |
| Commit Message (mode *Expression*) | `Sauvegarde automatique du {{ $now.toFormat('yyyy-MM-dd HH:mm') }}` |

4. Régler le **Schedule Trigger**.
5. Première sauvegarde : mettre l'opération du nœud GitHub sur **Create**, cliquer sur *Execute workflow*, puis la repasser sur **Edit** pour les sauvegardes suivantes.
6. Publier le workflow (*Publish*) pour que la planification soit active.

### Horaires possibles

| Souhait | Réglage du Schedule Trigger |
|---|---|
| Toutes les 6 heures | *Hours*, *Hours Between Triggers* : `6` |
| Chaque jour à 6 h | *Days*, *Trigger at Hour* : `6` |
| À 6 h et à 18 h | *Custom (Cron)* : `0 6,18 * * *` |

## Code du nœud de filtrage

Nœud **Code**, mode *Run Once for Each Item*, langage JavaScript :

```javascript
const w = $input.item.json;
const nodes = (w.nodes || []).map(n => {
  const { credentials, ...reste } = n;
  return reste;
});
return {
  json: {
    name: w.name,
    nodes,
    connections: w.connections,
    settings: w.settings || {},
    pinData: {},
  },
};
```

Ce filtre est important : l'API de n8n renvoie aussi le propriétaire du workflow, le nom du projet (qui peut contenir un nom et une adresse mail) et les références d'identifiants. Sans filtre, ces informations se retrouveraient dans le dépôt.

## Après un import

- Reconnecter les identifiants (Gmail, GitHub, etc.) dans chaque nœud concerné : les références d'identifiants ne sont pas sauvegardées.
- Dans les nœuds Gmail, reselectionner les libellés : leurs identifiants sont propres à chaque boîte mail.

## Dépannage

| Problème | Cause probable |
|---|---|
| `Parameter "Workflow" is required` | Le champ *Workflow* du nœud n8n est vide : choisir le workflow dans la liste. |
| `Bad credentials` | Jeton GitHub mal collé ou expiré : en créer un nouveau. |
| `Not Found` ou `Resource not accessible` | Nom du dépôt incorrect, ou jeton sans accès à ce dépôt. |
| `file already exists` | Le fichier existe déjà : passer l'opération sur **Edit**. |
| Erreur sur *Edit* alors que le fichier n'existe pas | Faire une première sauvegarde avec **Create**. |
| La sauvegarde ne se lance pas à l'heure prévue | Le workflow n'est pas publié, ou n8n est fermé. Vérifier aussi le fuseau horaire dans les réglages du workflow. |

## Limites

- n8n doit être **ouvert** (et l'ordinateur allumé) à l'heure prévue pour que la sauvegarde ait lieu.
- Si le workflow n'a pas changé depuis la dernière sauvegarde, GitHub peut ne pas créer de nouveau commit.
- Une donnée personnelle envoyée par erreur dans un commit **reste visible dans l'historique** du dépôt, même après correction. Dans ce cas, supprimer puis recréer le dépôt.

## Sécurité

- Ne jamais ajouter au dépôt : jeton GitHub, clé d'API n8n, mot de passe, adresse mail réelle.
- Avant de rendre un dépôt public, chercher dans chaque fichier (`Ctrl + F`) : `@gmail`, `github_pat`, `token`, `password`, `apiKey`, `credentials`. Il ne doit y avoir aucun résultat.
- Limiter le jeton GitHub à un seul dépôt, avec la seule permission *Contents : Read and write*, et lui donner une durée de vie limitée.

## Projet associé

[n8n-tri-mails-filieres](https://github.com/PyreCore/n8n-tri-mails-filieres) : workflow de tri automatique de courriels par filière et par niveau avec n8n, sauvegardé par ce workflow.

## Auteur

PyreCore
