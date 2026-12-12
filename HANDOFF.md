# HANDOFF — Portfolio lordchro.github.io

Dernière mise à jour : 12/12/2026

## État du projet
- Site statique mono-fichier : `index.html` (HTML/CSS/JS inline, aucune dépendance externe).
- Déploiement : GitHub Pages (`lordchro.github.io`).
- Thème : dark (variables CSS dans `:root`), responsive via CSS Grid `auto-fit/minmax(280px, 1fr)`.

## Dernier changement (12/12/2026 — ter)
Alignement des 3 URL LinkedIn sur l'URL canonique fournie par le propriétaire, **avec le `/` final** :
`https://www.linkedin.com/in/romaric-takoubo-42b855338/`
(seuls les 3 attributs `href` ont changé ; design, icônes et attributs inchangés).

⚠️ **Piège PowerShell à éviter** : ne pas modifier ce fichier avec `Get-Content`/`Set-Content` de Windows PowerShell 5.1 — la lecture sans BOM en encodage ANSI **casse les caractères accentués et emoji** (double-encodage UTF-8). Utiliser l'éditeur de VS Code, ou `[System.IO.File]::ReadAllText($p, [Text.Encoding]::UTF8)` + `WriteAllText` avec `UTF8Encoding($false)` (sans BOM).

## Dernier changement (12/12/2026 — bis)
Ajout du lien/profil **LinkedIn** dans 3 emplacements :

1. **Hero** (`header.hero .actions`) : bouton `btn btn-secondary` « LinkedIn » avec icône SVG inline (18×18, viewBox 0 0 24 24, `fill: currentColor` via `.btn svg`), placé après « Me contacter ».
2. **Contact** (`#contact .links-row`) : bouton identique au lien GitHub existant, libellé « LinkedIn — Romaric Takoubo », juste après le lien GitHub.
3. **Footer** : nouveau paragraphe `.footer-social` au-dessus du copyright, lien discret (icône SVG 14×14 + texte), avec CSS ajouté : `footer a` (couleur muted, hover → `var(--accent)`), `footer a:hover`, `footer svg`, `.footer-social`.

**Règles respectées sur les 3 liens** : `target="_blank" rel="noopener noreferrer"`, `aria-label="LinkedIn"`, SVG `aria-hidden="true"`.

**Note multilingue** : le site est monolingue (français) — aucun système i18n n'existe, rien à traduire. Le libellé « LinkedIn » est identique en FR/EN.

**Responsive** : aucun nouveau layout — réutilisation de `.actions` / `.links-row` (flex + `flex-wrap`) ; le footer reste centré. Desktop et mobile OK sans media query supplémentaire.

## Historique — 12/12/2026
Ajout d'une 4ᵉ carte projet dans la section **💼 Projets** (`#projets`) :

**SaaS Multi-Tenant — Devis & Interventions IA**
- Description : application métier B2B (notes terrain → devis chiffrés via pipeline IA structuré JSON Schema, isolation multi-tenant, catalogue VRD, export PDF, abonnements Free/Pro).
- Badges : Next.js 16, TypeScript, PostgreSQL, Prisma, IA Locale / Structured Outputs, Stripe, PDF.
- Démo : https://devis-chantier-ia.vercel.app (bouton « Démo instantanée 1-clic → », `btn-primary`).
- Code : https://github.com/Lordchro/devis-chantier-ia (bouton « Code source », `btn-secondary`).
- Structure identique aux cartes existantes : `div.card > h3 + .badge-row + p + .card-actions`, tous les liens externes avec `target="_blank" rel="noopener noreferrer"`.

## Vérifications effectuées
- Équilibre des balises : 19 `<div>` / 19 `</div>`.
- 11 liens externes (dont 3 LinkedIn), tous avec `target="_blank" rel="noopener noreferrer"`.
- 14 balises `<a>` ouvrantes = 14 fermantes ; 19 `<div>` / 19 `</div>`.
- Responsive : la carte réutilise les classes existantes (`projects-grid`, `card-actions` avec `flex-wrap`, media query ≤600px) — comportement desktop (3 colonnes auto-fit) et mobile (empilement) garanti sans nouveau CSS.
- Langue : le site est monolingue (français), la carte suit la même langue.

## Conventions à respecter pour tout futur ajout
1. Ne pas ajouter de framework ni de fichier externe — tout reste dans `index.html`.
2. Une carte projet = `div.card` dans `.projects-grid`, avec `h3`, `.badge-row` (badges `<span class="badge">`), `p` descriptif, `.card-actions` (bouton démo `btn-primary` + bouton code `btn-secondary`).
3. Tous les liens externes : `target="_blank" rel="noopener noreferrer"`.
4. Mettre à jour ce fichier `HANDOFF.md` après chaque modification.