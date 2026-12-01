# retour.senzu.live

Pages neutres vers lesquelles Stripe renvoie le navigateur après une
configuration de compte de paiement (onboarding) ou un paiement, et Supabase
après le lien de confirmation d'inscription. Elles disent seulement de revenir
dans l'app : c'est l'app qui relit l'état réel
(`supabase/proposed/BACKEND_TODO.md`, points 65, 69 et 70).

Pages statiques, en français puis en anglais, sans script, sans ressource
externe, non indexées (`noindex` et `robots.txt`).

| Adresse | Utilisée par | Quand |
|---|---|---|
| `/onboarding/retour/` | `connect-onboard`, `return_url` | le coach quitte ou termine la configuration chez Stripe |
| `/onboarding/expire/` | `connect-onboard`, `refresh_url` | le lien de configuration a expiré ou a déjà servi |
| `/paiement/retour/` | `create-checkout-session`, `success_url` (point 65, lot 52) | retour de Stripe Checkout après un paiement |
| `/paiement/abandon/` | `create-checkout-session`, `cancel_url` (point 65, lot 52) | retour de Stripe Checkout sans payer |
| `/compte/confirme/` | nouvelle app, `emailRedirectTo` de l'inscription (`lib/core/config/auth_redirects.dart`, point 70, lot 53) | clic sur le lien de l'e-mail de confirmation d'inscription |
| `/` et page 404 | tout le reste | adresse inconnue |

Les adresses se terminent par `/` : chaque page est un `index.html` dans son
dossier. Si une adresse change ici, elle doit changer aussi dans la liste fixe
de l'edge function qui l'utilise (`RETURN_URLS` dans
`supabase/functions/connect-onboard/index.ts` et dans
`supabase/functions/create-checkout-session/index.ts`), ou dans
`lib/core/config/auth_redirects.dart` et dans les « Redirect URLs » de
Supabase pour `/compte/confirme/`.

`senzu.live` lui-même n'est pas touché : il sert encore l'app web FlutterFlow.

## Mise en ligne (GitHub Pages)

Le dépôt de l'app reste privé. Les pages vont dans un petit dépôt **public**
séparé.

1. Sur GitHub, créer un dépôt public, par exemple `senzu-retour`, vide.
2. Copier **le contenu** de ce dossier à la racine de ce dépôt, fichiers
   cachés compris (`.nojekyll`), puis pousser sur `main` :
   `index.html`, `404.html`, `robots.txt`, `CNAME`, `.nojekyll`, et les
   dossiers `onboarding/`, `paiement/` et `compte/`. Ce `README.md` peut suivre.
3. Dans le dépôt : **Settings › Pages**. Source : « Deploy from a branch »,
   branche `main`, dossier `/ (root)`.
4. Toujours dans **Settings › Pages**, « Custom domain » : `retour.senzu.live`
   (le fichier `CNAME` le contient déjà ; GitHub doit afficher le même nom).

## DNS (Porkbun)

Dans Porkbun › `senzu.live` › DNS, ajouter **un** enregistrement, sans rien
modifier d'autre :

| Type | Hôte | Réponse | TTL |
|---|---|---|---|
| `CNAME` | `retour` | `<compte-github>.github.io` | 600 |

`<compte-github>` est le nom du compte propriétaire du dépôt, en minuscules.
La cible est bien `…github.io` seul, sans le nom du dépôt.

S'il existe déjà un enregistrement pour l'hôte `retour` (ou un `ALIAS` / un
générique `*` posé par défaut par Porkbun), le supprimer ou le remplacer : un
`CNAME` ne cohabite pas avec un autre enregistrement du même hôte.

## HTTPS

5. Attendre que GitHub ait vérifié le domaine (**Settings › Pages** affiche
   « DNS check successful » ; de quelques minutes à une heure après le DNS).
6. Cocher **Enforce HTTPS** dès que la case devient disponible (le certificat
   est émis automatiquement). Stripe refuse une adresse de retour en `http`.

## Vérifier

Ouvrir sur un téléphone, en `https`, les six adresses :

- `https://retour.senzu.live/`
- `https://retour.senzu.live/onboarding/retour/`
- `https://retour.senzu.live/onboarding/expire/`
- `https://retour.senzu.live/paiement/retour/`
- `https://retour.senzu.live/paiement/abandon/`
- `https://retour.senzu.live/compte/confirme/`
- et une adresse inventée, qui doit afficher la page 404.

Chacune doit s'afficher avec le cadenas, en français puis en anglais.
**Ne déployer la nouvelle `connect-onboard` qu'ensuite** : elle renvoie la
nouvelle app vers ces adresses.

## Modifier un texte

Les sept pages sont écrites à la main, sans générateur : modifier le fichier
`index.html` concerné (les deux langues), puis pousser.
