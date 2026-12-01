# retour.senzu.live

Pages neutres vers lesquelles Stripe renvoie le navigateur après une
configuration de compte de paiement (onboarding) ou un paiement, et Supabase
après le lien de confirmation d'inscription. Elles disent seulement de revenir
dans l'app : c'est l'app qui relit l'état réel
(`supabase/proposed/BACKEND_TODO.md`, points 65, 69 et 70).

Pages statiques, en français puis en anglais, sans script, sans ressource
externe, non indexées (`noindex` et `robots.txt`).

Le dossier `legal/` contient aussi la **version web publique des textes
légaux** (lot 56, point 78), elle indexable : voir « Textes légaux » plus bas.

| Adresse | Utilisée par | Quand |
|---|---|---|
| `/onboarding/retour/` | `connect-onboard`, `return_url` | le coach quitte ou termine la configuration chez Stripe |
| `/onboarding/expire/` | `connect-onboard`, `refresh_url` | le lien de configuration a expiré ou a déjà servi |
| `/paiement/retour/` | `create-checkout-session`, `success_url` (point 65, lot 52) | retour de Stripe Checkout après un paiement |
| `/paiement/abandon/` | `create-checkout-session`, `cancel_url` (point 65, lot 52) | retour de Stripe Checkout sans payer |
| `/compte/confirme/` | nouvelle app, `emailRedirectTo` de l'inscription (`lib/core/config/auth_redirects.dart`, point 70, lot 53) | clic sur le lien de l'e-mail de confirmation d'inscription |
| `/legal/…` | stores (politique de confidentialité), bouton « Voir en ligne » de l'app | voir « Textes légaux » |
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
   dossiers `onboarding/`, `paiement/`, `compte/` et `legal/`. Ce `README.md` peut suivre.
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

## Textes légaux (`legal/`)

Pages **générées** à partir des Markdown de l'app (`assets/legal/fr/` et
`assets/legal/en/`). **Ne jamais modifier ces HTML à la main** :
`test/legal_site_test.dart` échoue dès qu'ils ne correspondent plus aux
Markdown.

| Adresse | Contenu |
|---|---|
| `/legal/` | accueil, français et anglais |
| `/legal/fr/` et `/legal/en/` | les trois textes d'une langue |
| `/legal/fr/conditions/` et `/legal/en/terms/` | Conditions d'utilisation, Terms of Use |
| `/legal/fr/confidentialite/` et `/legal/en/privacy/` | Politique de confidentialité, Privacy Policy |
| `/legal/fr/mentions-legales/` et `/legal/en/legal-notice/` | Mentions légales, Legal Notice |

Les adresses sont définies à un seul endroit :
`lib/features/legal/data/legal_web.dart`.

**Adresse à donner aux stores** (Play Console et App Store Connect) :
`https://retour.senzu.live/legal/fr/confidentialite/`, et
`https://retour.senzu.live/legal/en/privacy/` pour les fiches en anglais.

Ces pages sont **indexables** : `robots.txt` ouvre `/legal/` et ferme tout
le reste ; les pages de retour gardent leur `noindex`.

### Après chaque modification d'un texte

Depuis la racine du dépôt de l'app, sous Windows (PowerShell ou Git Bash) :

1. modifier le Markdown dans `assets/legal/fr/` **et** `assets/legal/en/` ;
2. `dart run tool/legal_site.dart` (écrit `sites/retour.senzu.live/legal/`,
   supprime les pages qui ne sont plus produites) ;
3. `flutter test test/legal_site_test.dart test/legal_test.dart` ;
4. relire le diff, puis copier le dossier `legal/` (et `robots.txt` s'il a
   changé) dans le dépôt public Gomat98/retour-senzu, et pousser.

### Si les pages changent d'hôte (par exemple senzu.live)

GitHub Pages ne fait pas de vraie redirection HTTP (pas de 301). Les
adresses données aux stores doivent donc survivre ainsi :

- le nouvel hôte reprend **exactement les mêmes chemins** `/legal/<langue>/<texte>/` ;
- `retour.senzu.live` reste en ligne (Stripe et Supabase en dépendent) ;
- ici, chaque ancienne page devient une page relais sans script :
  `<meta http-equiv="refresh" content="0; url=…">`, `rel="canonical"` vers
  la nouvelle adresse et un lien visible (à faire dans le générateur) ;
- puis on met à jour l'adresse dans les stores et `LegalWeb.origin`.

### Vérifier après la mise en ligne

Ouvrir sur un téléphone, en `https` :

- `https://retour.senzu.live/legal/`
- `https://retour.senzu.live/legal/fr/` et `https://retour.senzu.live/legal/en/`
- les six textes (tableau ci-dessus), en thème clair et en thème sombre ;
- `https://retour.senzu.live/legal/fr/confidentialite` (sans `/` final :
  GitHub ajoute le `/`) ;
- `https://retour.senzu.live/robots.txt`.
