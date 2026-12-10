# Quest Tracker

[English](README.md) · **Français**

Transforme tes habitudes quotidiennes en jeu. Coche tes **quêtes quotidiennes**, gagne de l'**XP**, monte de niveau, garde ta **série** (streak) en vie et grimpe les **rangs** d’Iron à Radiant.

C'est un seul fichier HTML : pas de compte, pas de serveur, rien à installer. Tes données restent dans ton navigateur.

**Démo en ligne : [mufinking.github.io/Quest-tracker](https://mufinking.github.io/Quest-tracker/)**

<img src="screenshots/dashboard.png" alt="Tableau de bord de Quest Tracker : série, niveau, rang, quêtes du jour et 28 derniers jours" width="800">

## Fonctionnalités

- **Quêtes quotidiennes** : des habitudes à refaire chaque jour, chacune rapporte de l'XP. Elles se remettent à zéro à minuit.
- **Série** 🔥 : une journée compte quand tu fais au moins **70 %** de tes quêtes. Tous les 7 jours d'affilée, tu gagnes un **gel** ❄️, utilisé automatiquement un jour raté pour sauver ta série.
- **Niveaux** : l'XP des quêtes et des objectifs te fait monter de niveau.
- **Rangs et Elo** : ton Elo bouge chaque jour (100 % : +30, ≥ 70 % : +15, ≥ 50 % : 0, en dessous : −20), de ⚙️ Iron à ☀️ Radiant.
- **Objectifs** : des buts ponctuels avec catégories (📚 School, 🎯 Personal, 🎬 Movies, ou les tiennes), filtres et tri.
- **Graphique de progression** : XP du jour, XP totale, % de complétion, Elo ou série sur 7 jours, 30 jours, 3 mois, 1 an, depuis le début ou entre deux dates.
- **Carte des 28 derniers jours**.
- **Sauvegarde** : exporte et importe tes données en fichier JSON.
- Marche sur téléphone et ordinateur, et peut s'ajouter à l'écran d'accueil.

L'interface du site est en anglais.

<img src="screenshots/progress.png" alt="Graphique de progression et objectifs avec catégories" width="800">

<img src="screenshots/mobile.png" alt="Quest Tracker sur téléphone" width="300">

## L'essayer en local

Télécharge le dépôt (**Code → Download ZIP**) et ouvre `index.html` dans ton navigateur. C'est tout.

## L'héberger gratuitement

Quest Tracker est un site statique (un fichier HTML et deux images), donc n'importe quel hébergeur statique gratuit fait l'affaire. Pas besoin d'avoir ton propre serveur. Choisis **une** de ces options :

### Option 1 : GitHub Pages (le plus simple si tu as un compte GitHub)

1. **Fork** ce dépôt (bouton en haut à droite de cette page), ou crée ton propre dépôt et mets-y `index.html`, `quest-tracker-icon.png` et `apple-touch-icon.png`.
2. Dans ton dépôt, ouvre **Settings → Pages**.
3. Dans **Build and deployment**, mets **Source** sur **Deploy from a branch**, choisis la branche `main` et le dossier `/ (root)`, puis **Save**.
4. Attends une minute. Ton site est en ligne sur `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

À chaque modification d'un fichier du dépôt, le site se met à jour tout seul.

### Option 2 : Netlify Drop (glisser-déposer, pas de compte pour commencer)

1. Télécharge ce dépôt en ZIP et décompresse-le.
2. Va sur [app.netlify.com/drop](https://app.netlify.com/drop).
3. Glisse le dossier décompressé sur la page.
4. Tu obtiens un lien du type `https://nom-au-hasard.netlify.app`. Crée un compte gratuit pour garder le site en ligne et changer son nom.

### Option 3 : Cloudflare Pages

1. Crée un compte gratuit sur [Cloudflare](https://dash.cloudflare.com).
2. Ouvre **Workers & Pages → Create → Pages**.
3. Soit tu **envoies** le dossier directement, soit tu **connectes ton fork GitHub** (pas de commande de build, dossier de sortie `/`).
4. Ton site est en ligne sur `https://<nom-du-projet>.pages.dev`.

### Option 4 : Vercel

1. Crée un compte gratuit sur [Vercel](https://vercel.com) avec ton compte GitHub.
2. **Add New → Project**, importe ton fork, laisse tous les réglages par défaut et clique sur **Deploy**.
3. Ton site est en ligne sur `https://<nom-du-projet>.vercel.app`.

Les noms des menus de ces sites changent de temps en temps ; les étapes restent à peu près les mêmes.

### L'ajouter à l'écran d'accueil du téléphone

Ouvre le lien de ton site sur ton téléphone, puis :

- **iPhone (Safari)** : bouton Partager → **Sur l'écran d'accueil**.
- **Android (Chrome)** : menu ⋮ → **Ajouter à l'écran d'accueil**.

Il s'ouvre ensuite comme une appli, avec sa propre icône.

## Tes données

- Tout est enregistré dans le **stockage local de ton navigateur** (`localStorage`). Rien n'est envoyé à un serveur, pas même à l'hébergeur que tu as choisi.
- Les données sont **propres à chaque navigateur et appareil** : ton téléphone et ton ordinateur ne partagent pas ta progression. Utilise **Export backup** sur l'un et **Import backup** sur l'autre pour la transférer.
- Effacer les données du navigateur efface ta progression, alors **exporte une sauvegarde** de temps en temps.

## Licence

[MIT](LICENSE)
