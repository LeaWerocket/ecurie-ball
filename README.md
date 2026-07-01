# L'Écurie Ball — Site vitrine

Site vitrine multipage (HTML/CSS/JS statique, sans framework) pour **L'Écurie Ball**, parc de paintball, gelball et salle de casse à Malincourt (59).

Design « studio » sur mesure : base sombre boisée, signature orange (paint splatter), typographie industrielle (Big Shoulders Display + Hanken Grotesk). Fidèle à l'identité réelle de la marque (stencil tactique + orange), en version haut de gamme.

---

## 1. Structure du projet

```
/
├── index.html                  → Accueil
├── services.html               → Vue d'ensemble des activités
├── service-paintball.html      → Page service : Paintball
├── service-gelball.html        → Page service : Gelball
├── service-salle-de-casse.html → Page service : Salle de casse
├── tarifs.html                 → Tous les tarifs
├── galerie.html                → Galerie photos
├── avis.html                   → Avis / témoignages
├── a-propos.html               → À propos / l'entreprise
├── contact.html                → Contact + formulaire + carte
├── mentions-legales.html       → Mentions légales (à compléter)
├── sitemap.xml                 → Plan du site (SEO)
├── robots.txt                  → Directives robots + sitemap
├── llms.txt                    → Fiche pour moteurs IA / LLM
├── README.md                   → Ce fichier
└── assets/
    ├── css/style.css           → Feuille de styles unique et partagée
    ├── js/main.js              → Interactions (menu, révélations, année)
    └── img/                    → Images optimisées + logo/favicon
```

> Les fichiers JPEG d'origine (fournis par le client, noms type `4666...n.jpg`) sont restés à la racine. Ils ont été **copiés et renommés proprement dans `assets/img/`**. Vous pouvez supprimer les originaux de la racine une fois le site validé.

---

## 2. Mise en ligne (déploiement)

Le site est 100 % statique : aucun serveur ni base de données requis.

### Option A — Hébergement mutualisé (OVH, o2switch, Hostinger…)
1. Connectez-vous à votre espace d'hébergement (FTP ou gestionnaire de fichiers).
2. Envoyez **tout le contenu du dossier** (y compris `assets/`) à la racine web (souvent `www/` ou `public_html/`).
3. Vérifiez que `index.html` est bien à la racine.
4. Le site est en ligne sur votre nom de domaine.

### Option B — Netlify / Vercel / Cloudflare Pages (gratuit)
1. Glissez-déposez le dossier sur https://app.netlify.com/drop (Netlify) — le site est publié en quelques secondes.
2. Pour un vrai domaine, configurez `www.lecurieball.fr` dans les réglages du service.

### Après mise en ligne
- Remplacez partout l'URL `https://www.lecurieball.fr/` si le domaine final diffère (balises `canonical`, Open Graph, `sitemap.xml`, `llms.txt`, JSON-LD).
- Déposez `sitemap.xml` dans la **Google Search Console** et la **Bing Webmaster Tools**.
- Créez / mettez à jour la fiche **Google Business Profile** (ex-Google My Business) pour le référencement local.

---

## 3. SEO & performance intégrés

- `<title>` + `<meta description>` uniques sur chaque page.
- Un seul `<h1>` par page, hiérarchie `h2/h3` cohérente, HTML sémantique.
- Balises **Open Graph** + **Twitter Card** sur toutes les pages.
- `<link rel="canonical">` sur chaque page.
- **JSON-LD** : `SportsActivityLocation` (accueil + contact), `Service` + `FAQPage` (pages activités), `BreadcrumbList` (toutes les sous-pages).
- `alt` descriptifs sur toutes les images ; `loading="lazy"` sauf visuels hero ; `width`/`height` explicites.
- Polices Google Fonts en `preconnect` + `display=swap` ; CSS unique ; JS minimal en `defer`.
- `sitemap.xml`, `robots.txt` et `llms.txt` fournis.
- Accessibilité : lien d'évitement, focus visibles, contrastes soignés, `prefers-reduced-motion` respecté.

---

## 4. Personnalisation rapide

- **Couleurs** : variables CSS en haut de `assets/css/style.css` (`--orange`, `--cyan`, `--crimson`…).
- **Polices** : `--font-display` et `--font-body` dans le même bloc `:root`.
- **Coordonnées / téléphone** : rechercher `07 81 93 22 20` / `+33781932220` et `contact@lecurieball.fr` dans les fichiers HTML.
- **Chaque activité** possède une couleur d'accent via la classe `theme-paintball` / `theme-gelball` / `theme-casse` sur `<body>`.

---

## 5. À FAIRE avant mise en ligne — voir la liste « À fournir / valider » ci-dessous.
Le formulaire de contact et les avis notamment nécessitent une action.

---

## ✅ À FOURNIR / VALIDER (handoff webdesigner)

### Informations à confirmer
- [ ] **E-mail officiel** : `contact@lecurieball.fr` est un *placeholder*. Confirmer l'adresse réelle et la remplacer partout.
- [ ] **Horaires précis** : affiché « Ouvert 7j/7 sur réservation ». À préciser si créneaux fixes.
- [ ] **Coordonnées GPS exactes** : le JSON-LD utilise lat `50.0876` / lon `3.4022` (approx. Malincourt). À vérifier pour le référencement local.
- [ ] **Comptes réseaux sociaux** : liens Instagram (`instagram.com/lecurieball`) et TikTok (`tiktok.com/@lecurieball`) supposés d'après le pseudo `@lecurieball` du flyer — **à vérifier** (le lien Facebook fourni est correct).
- [ ] **Âge / conditions salle de casse** et **tarifs** : actuellement « sur réservation ». Fournir grille de prix + âge minimum si défini.
- [ ] **Nom de domaine final** : remplacer `www.lecurieball.fr` si différent (voir §2).

### Actions techniques
- [ ] **Formulaire de contact** : `contact.html` pointe vers `https://formspree.io/f/VOTRE-ID`. Créer un compte (Formspree, EmailJS ou script PHP) et remplacer l'`action`. Sans cela, le formulaire n'envoie rien.
- [ ] **Avis clients** : les 6 témoignages de `avis.html` (et les 3 de l'accueil) sont des **exemples réalistes**, pas de vrais avis. Les remplacer par les avis Google réels avant publication. Ne pas ajouter de balisage `AggregateRating` tant que les avis ne sont pas authentiques (risque de sanction Google).
- [ ] **Mentions légales** : `mentions-legales.html` contient des champs `[à compléter]` (forme juridique, SIRET, éditeur, hébergeur, date). Obligatoire légalement.

### Visuels
- [ ] **Photos de la salle de casse** : le client n'en avait pas. Des **images d'illustration libres de droits** (Pexels) ont été utilisées à titre temporaire :
  - `assets/img/casse-windshield.jpg`, `casse-room.jpg`, `casse-sledge.jpg`, `casse-window.jpg`
  - **À remplacer par de vraies photos** de l'espace dès qu'il est équipé.
- [ ] **Photo à écarter** : le fichier source `545811810_...n.jpg` (joueur avec fumigène) est une **image stock filigranée « Dreamstime »** — non utilisée dans le site, à ne pas réutiliser.
- [ ] **Logo vectoriel** : aucun logo fourni. Un **favicon + wordmark typographique** (« L'ÉCURIE BALL ») a été créé (`assets/img/favicon.svg`). Fournir le logo officiel (gold/stencil des flyers) en SVG ou PNG transparent pour le remplacer dans le header/footer.
- [ ] **Optimisation images** : les photos client sont en JPEG lourd (jusqu'à ~900 Ko). Pour viser Lighthouse ≥ 90, les **convertir en WebP** et les redimensionner (ex. hero ≤ 1800 px de large). Outils : Squoosh, `cwebp`, ou plugin d'hébergeur.

### Contenu rédactionnel
- [ ] Les textes « À propos » évoquent l'histoire du lieu de façon générale. **Valider / enrichir** avec les vraies infos (date de création, équipe, anecdote du bus taggé).
- [ ] Vérifier la liste des communes de la zone d'intervention (`a-propos.html`).
