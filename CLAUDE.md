# CompanyDueDil — par [ClaudeSkills.fr](https://claudeskills.fr)

Package de skills, sub-agents et slash command pour générer un rapport société complet (13 sections) à partir d'un SIRET, d'une URL ou d'un nom. Invocation : `/report <input> [--usage=dd|sales|veille|polyvalent]`.

## Conventions

- **Langue** : tous les rapports, agents, skills, slash commands et messages de commit sont en français.
- **Sources de données** : exclusivement les outils web natifs du CLI Claude Code (`WebFetch` + `WebSearch`). Pas d'API tierce, pas de clé à configurer.
- **Honnêteté > exhaustivité** : ne jamais inventer un chiffre. Si une donnée manque, l'écrire explicitement dans la section 13 (Lacunes) du rapport.
- **Recoupement systématique** : tout chiffre marquant doit être annoté `(recoupé X + Y)` ou `(source unique)`. Les divergences entre sources sont remontées en section 10 du rapport.
- **Sortie** : tous les rapports vont dans `reports/` au format `YYYY-MM-DD-<slug>--<usage>.md`. Le suffixe `--<usage>` permet de coexister plusieurs versions du rapport (DD, sales, veille, polyvalent) sur la même société à la même date.
- **Pas de dépendances** : le package doit fonctionner sur n'importe quel poste sur lequel le CLI Claude Code est installé, sans setup préalable.

## Cas d'usage

À chaque invocation, l'utilisateur choisit (via `--usage=X` ou prompt interactif) un profil parmi :

- **`dd`** — Due diligence / M&A : priorité finances + juridique + écosystème + historique. Synthèse en 6 angles (financier, risques juridiques, capitalistique, walk-through M&A, BATNA repreneur, conditions suspensives).
- **`sales`** — Prospection commerciale : priorité dirigeants + presse récente + marché + clients. Synthèse en 4 angles (interlocuteur, timing, argumentaire, concurrence sur compte).
- **`veille`** — Veille concurrentielle : priorité marché + clients + presse + écosystème. Synthèse en 4 angles (positionnement réel vs déclaré, mouvements, menaces, opportunités).
- **`polyvalent`** — Équilibré : toutes sections au même niveau, synthèse en 4 angles originaux (prospection, DD, veille, sourcing).

Les profils sont définis dans `.claude/skills/company-report/references/usage-profiles.md`.

## Workflow

L'utilisateur tape `/report <input> [--usage=X]`. La slash command invoque la skill `company-report` qui :

1. **Étape 0** — Capture le cas d'usage (via `--usage=X` ou prompt interactif via `AskUserQuestion`)
2. **Étape 1** — Détecte le type d'input (SIREN/SIRET/URL/NAME)
3. **Étape 2** — Résout l'identité canonique via le sub-agent `company-resolver`
4. **Étape 3** — Dispatche **en parallèle** (en un seul message contenant 9 appels Agent) les 9 sub-agents de recherche, chacun recevant sa priorité ajustée au profil :
   - `company-financials` — CA, résultats, comptes annuels, levées, scoring crédit, procédures collectives
   - `company-people` — dirigeants, actionnariat, mandats croisés, email pattern, LinkedIn
   - `company-implantations` — magasins, entrepôts, sites industriels, bureaux, établissements INSEE
   - `company-market` — taille de marché, concurrents chiffrés individuellement, tendances 24 mois
   - `company-history` — création, jalons horodatés, transferts de siège, awards, crises historiques
   - `company-legal` — procédures collectives, contentieux, sanctions, marques INPI, brevets
   - `company-press` — revue de presse 24 mois, communiqués, signaux d'achat, sentiment
   - `company-clients` — logos clients, case studies, awards récents, marchés publics
   - `company-ecosystem` — société mère, filiales, participations, joint ventures, holding tree
5. **Étape 4** — Détecte les divergences inter-sections (effectif, CA, dirigeant principal, statut juridique, etc.) et active le bandeau d'alerte si conditions remplies (procédure collective, changement de dirigeant récent, etc.)
6. **Étape 5** — Agrège les retours selon `references/report-template.md` (13 sections)
7. **Étape 6** — Rédige la section 11 (Synthèse opérationnelle) adaptée au profil retenu
8. **Étape 7** — Écrit `reports/YYYY-MM-DD-<slug>--<usage>.md` et retourne un résumé court adapté au profil

## Structure du rapport (13 sections)

1. Carte d'identité (incluant chiffres clés recoupés)
2. Dirigeants & actionnariat
3. Finances
   - 3.1 Groupe & écosystème
4. Implantations
5. Juridique & contentieux
6. Marché & concurrence
7. Clients & références
8. Histoire
9. Presse & réputation (24 mois)
10. Recoupement & divergences détectées
11. Synthèse opérationnelle (adaptative au profil)
12. Sources (dédupliquées, groupées par section)
13. Lacunes & limites (bloquantes + par section + méthodologiques)

## Pour ajouter une dimension d'analyse

1. Créer un nouvel agent dans `.claude/agents/company-<dimension>.md` sur le modèle des existants (frontmatter YAML + prompt + format de sortie strict + intégration du `usage_profile` et `priority_for_this_agent` dans le payload)
2. L'ajouter à la liste de dispatch dans `.claude/skills/company-report/SKILL.md` (étape 3, mappage profil → priorité, datapoints obligatoires)
3. Ajouter la section correspondante au template `.claude/skills/company-report/references/report-template.md`
4. Ajouter les recettes de recherche dans `.claude/skills/company-report/references/search-recipes.md`
5. Mettre à jour `.claude/skills/company-report/references/usage-profiles.md` pour intégrer l'agent dans les priorités par profil

## Structure du projet

- `README.md` — page d'accueil GitHub
- `LICENSE` — MIT
- `CLAUDE.md` — ce fichier (consignes pour le CLI Claude Code)
- `.claude/commands/report.md` — slash command `/report` (parsing `--usage=X`)
- `.claude/skills/company-report/SKILL.md` — skill orchestratrice (8 étapes)
- `.claude/skills/company-report/references/usage-profiles.md` — définition des 4 profils
- `.claude/skills/company-report/references/report-template.md` — template du rapport (13 sections)
- `.claude/skills/company-report/references/search-recipes.md` — recettes de recherche par dimension
- `.claude/agents/company-resolver.md` — sub-agent identité (passé en premier)
- `.claude/agents/company-financials.md` — finances
- `.claude/agents/company-people.md` — dirigeants
- `.claude/agents/company-implantations.md` — implantations
- `.claude/agents/company-market.md` — marché & concurrence
- `.claude/agents/company-history.md` — histoire
- `.claude/agents/company-legal.md` — juridique & contentieux
- `.claude/agents/company-press.md` — presse & réputation
- `.claude/agents/company-clients.md` — clients & références
- `.claude/agents/company-ecosystem.md` — écosystème groupe
- `reports/` — rapports générés (output)
