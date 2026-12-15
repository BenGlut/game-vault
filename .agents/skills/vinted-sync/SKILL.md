# Skill : synchronisation Vinted

Vinted n'a pas de MCP. On passe par **l'API JSON interne**, depuis un onglet Chrome
déjà authentifié (`mcp__claude-in-chrome__javascript_tool`). Un appel coûte ~200
tokens contre ~1 500 pour une capture d'écran : **toujours préférer l'API**.

## Préparer la session

```
tabs_context_mcp { createIfEmpty: true }        # récupérer un tabId
navigate → https://www.vinted.fr/my_orders      # authentifie le contexte (cookies)
```

## Endpoints utiles (fetch relatif, en-tête `Accept: application/json`)

| Besoin | Endpoint |
|---|---|
| Liste des achats | `/api/v2/my_orders` et `/api/v2/inbox` répondent 404 depuis décembre 2026. La messagerie est passée sur un autre domaine (fetch absolu, `credentials:'include'`) : `https://api.vinted.fr/messaging/main/inbox` (conversations à id UUID, `conversation_type: "order"` pour un achat, `data.inventory_items` = articles, `opposite_users[].data.login_name` = vendeur), puis `https://api.vinted.fr/messaging/main/conversations/<uuid>` (contient `transaction_id`), puis `/api/v2/transactions/<id>` qui répond toujours |
| Montants d'une transaction | `offer.price` (prix accepté), `service_fee` (protection), `total_amount_without_tax` (= offre + protection, **sans le port**). Le port n'apparaît plus dans l'API : lire le **total payé, port compris**, sur la page `https://www.vinted.fr/my_orders` (onglet Achats, `document.body.innerText` après ~2 s), port = total − offre − protection |
| **Détail réel d'une commande** (articles + prix unitaires + vendeur) | `/api/v2/transactions/<transaction_id>` |
| Une annonce | `/api/v2/items/<item_id>` |
| Recherche | `/api/v2/catalog/items?search_text=...&per_page=20&order=newest_first` |
| Favoris | `/api/v2/users/<user_id>/items/favourites` |

La liste `my_orders` ne donne QUE le titre agrégé (« Lot 5 articles ») : il faut
**toujours ouvrir chaque transaction** pour connaître le contenu réel — c'est ainsi
qu'on a détecté un Mario 3D All Stars commandé en double chez deux vendeurs.

## Routine de synchronisation (à lancer régulièrement)

1. Lister les achats, puis récupérer le détail de chacun.
2. Comparer avec `orders.json` : total, vendeur, date, articles, **statut**.
3. Statuts Vinted → statuts GameVault :
   - « Paiement validé » / « Bordereau envoyé au vendeur » → `ordered`
   - « Commande expédiée et en cours d'acheminement » → `fulfilled` (+ `--eta`)
   - « Commande finalisée » / colis reçu → `deliver-order`
   - « Remboursement validé » → `refund-order`
4. **Le total Vinted inclut le port et la protection** : c'est ce total qui va dans
   `--total`, et la somme des prix d'articles doit l'égaler (règle d'intégrité).
   Répartir l'écart au prorata des prix affichés.
5. Appliquer avec `pnpm vault add-order` / `update-order` / `fulfill-order` /
   `deliver-order` / `refund-order`, puis `validate` + `publish`.
6. **Colis qui semble bloqué : ouvrir le suivi AVANT de conclure ou d'écrire au vendeur.**
   `shipment.status` et `shipment.status_updated_at` de l'API ne changent qu'aux étapes
   Vinted (envoyé, livré) : un colis en transit depuis une semaine y paraît figé alors que
   le transporteur a scanné plusieurs étapes. Dans la conversation, bouton
   **« Suivre le colis »** → fenêtre « Suivi du colis » avec chaque scan du transporteur
   (centre de tri, départ…) et la fenêtre de livraison estimée. Vérifier aussi le pays du
   vendeur (en-tête de la conversation) : un envoi depuis le Portugal ou l'Espagne prend
   5 à 8 jours. Ne relancer le vendeur que si ce suivi n'a vraiment aucun scan récent ou si
   la livraison estimée est dépassée.
   Origine : 27/10/2026, lot xdoudoux29 (Portugal) annoncé « bloqué depuis le 20/10 » d'après
   l'API, message inutile au vendeur alors que le suivi montrait des scans les 21, 22 et
   27/10 (benglut : « pense à cliquer sur le suivi du colis »).

## Chasse aux bonnes affaires

- Cibles = wishlist priorité haute (`pnpm vault` → page Recommandations).
- **Priorité aux versions PAL-FR complètes en boîte** (la collection est PAL-FR).
- Vérifier chaque candidat avec `pnpm vault deal --game … --price … --state cib`.
- Le prix à comparer est le **total payé** (article + protection + port).

## Limites strictes

- ✅ Lire, chercher, comparer, **mettre en favori** (réversible, sans engagement).
- ✅ Rédiger les messages de négociation, que benglut envoie lui-même.
- ❌ **Jamais** « Acheter » ni « Faire une offre » : une offre acceptée débite
  immédiatement la carte enregistrée. L'engagement financier reste humain.
- ❌ Ne jamais saisir d'identifiants ni de données de paiement.
