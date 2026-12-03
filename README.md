# La Caissière — MVP Web

## Contenu
- `index.html` : interface web responsive, caisse, catalogue produits/services, mouvements de stock, ventes et dépenses.
- `schema.sql` : structure PostgreSQL Supabase et politiques RLS de première version.

## Démarrage
1. Créez un projet Supabase.
2. Dans Supabase > SQL Editor, exécutez tout le fichier `schema.sql`.
3. Dans Project Settings > API, copiez le Project URL et la clé publique `anon` / `publishable`.
4. Ouvrez `index.html` dans un navigateur, collez ces deux valeurs et enregistrez.
5. Créez le compte administrateur puis connectez-vous.

## Important
- Cette livraison est un MVP fonctionnel connecté à Supabase, pas encore une application SaaS multi-entreprises prête à commercialiser.
- La clé publique Supabase peut être utilisée côté navigateur uniquement avec RLS activé. Ne mettez jamais la clé `service_role` dans le navigateur.
- La vente actuelle est enregistrée en plusieurs requêtes côté client. Avant usage réel en caisse, il faut remplacer la validation par une fonction SQL transactionnelle (RPC) pour garantir l'atomicité vente + lignes + décrémentation du stock.
- Les rôles (admin, caissier, comptable), clients, fournisseurs, achats, retours, factures PDF, clôture de caisse, journal d'audit et sauvegardes automatiques sont les prochaines étapes.
- Le SQL ci-joint donne un accès partagé à tous les utilisateurs authentifiés du projet. Pour plusieurs commerces/clients, il faut d'abord ajouter une séparation par organisation et des politiques RLS par organisation.
