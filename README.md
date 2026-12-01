# BeautyByAmbre : site statique

Un seul fichier `index.html` (HTML + CSS + JavaScript, photos incluses). Aucun backend, aucune base de données, aucune variable d'environnement, aucune étape de build.

## Déployer sur Vercel
1. Créer un dépôt GitHub (ex. `beautybyambre`) et y envoyer `index.html` et `vercel.json`.
2. Sur vercel.com : Add New > Project > importer le dépôt.
3. Framework Preset : **Other**. Build Command et Output Directory : laisser vides. Cliquer sur Deploy.
   (Alternative sans GitHub : `npm i -g vercel` puis `vercel --prod` dans ce dossier.)

## Brancher le nom de domaine
1. Vercel > Project > Settings > Domains > ajouter `votredomaine.fr` (et `www.votredomaine.fr`).
2. Chez le registrar (OVH, Gandi, etc.), ajouter les enregistrements DNS indiqués par Vercel. En général :
   - `A` pour `@` : `76.76.21.21`
   - `CNAME` pour `www` : `cname.vercel-dns.com`
   (utiliser les valeurs affichées par Vercel si elles diffèrent)
3. Attendre la propagation (quelques minutes à quelques heures). Le HTTPS est activé automatiquement.

## À compléter dans index.html avant la mise en ligne
Rechercher `[` dans le fichier :
- nom de famille d'Ambre (mentions légales)
- numéro SIRET
- hébergeur (Vercel Inc., 440 N Barranca Ave #4133, Covina, CA 91723, États-Unis)

## Modifier le site
Éditer `index.html`, puis envoyer sur GitHub : Vercel redéploie automatiquement.
