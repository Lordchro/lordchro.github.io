# HANDOFF — Portfolio lordchro.github.io

Dernière mise à jour : 12/12/2026

## État du projet
- Site statique mono-fichier : `index.html` (HTML/CSS/JS inline, aucune dépendance externe).
- Déploiement : GitHub Pages (`lordchro.github.io`).
- Thème : dark (variables CSS dans `:root`), responsive via CSS Grid `auto-fit/minmax(280px, 1fr)`.

## Dernier changement (12/12/2026)
Ajout d'une 4ᵉ carte projet dans la section **💼 Projets** (`#projets`) :

**SaaS Multi-Tenant — Devis & Interventions IA**
- Description : application métier B2B (notes terrain → devis chiffrés via pipeline IA structuré JSON Schema, isolation multi-tenant, catalogue VRD, export PDF, abonnements Free/Pro).
- Badges : Next.js 16, TypeScript, PostgreSQL, Prisma, IA Locale / Structured Outputs, Stripe, PDF.
- Démo : https://devis-chantier-ia.vercel.app (bouton « Démo instantanée 1-clic → », `btn-primary`).
- Code : https://github.com/Lordchro/devis-chantier-ia (bouton « Code source », `btn-secondary`).
- Structure identique aux cartes existantes : `div.card > h3 + .badge-row + p + .card-actions`, tous les liens externes avec `target="_blank" rel="noopener noreferrer"`.

## Vérifications effectuées
- Équilibre des balises : 19 `<div>` / 19 `</div>`.
- 8 liens externes, tous avec `target="_blank" rel="noopener noreferrer"`.
- Responsive : la carte réutilise les classes existantes (`projects-grid`, `card-actions` avec `flex-wrap`, media query ≤600px) — comportement desktop (3 colonnes auto-fit) et mobile (empilement) garanti sans nouveau CSS.
- Langue : le site est monolingue (français), la carte suit la même langue.

## Conventions à respecter pour tout futur ajout
1. Ne pas ajouter de framework ni de fichier externe — tout reste dans `index.html`.
2. Une carte projet = `div.card` dans `.projects-grid`, avec `h3`, `.badge-row` (badges `<span class="badge">`), `p` descriptif, `.card-actions` (bouton démo `btn-primary` + bouton code `btn-secondary`).
3. Tous les liens externes : `target="_blank" rel="noopener noreferrer"`.
4. Mettre à jour ce fichier `HANDOFF.md` après chaque modification.