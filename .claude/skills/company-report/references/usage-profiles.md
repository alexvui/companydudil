# Profils de cas d'usage

Quatre profils façonnent le rapport selon le besoin opérationnel de l'utilisateur. Le profil est capturé à l'étape 0 de la skill (`/report <input> --usage=X` ou prompt interactif).

Chaque profil définit :
- **Sections prioritaires** : ordre de lecture optimal du rapport pour ce cas d'usage
- **Sections critiques** : si l'une d'elles est `confidence: low` ou indisponible, le rapport entier est dégradé à `confidence: low`
- **Datapoints obligatoires** : datapoints qui DOIVENT être recherchés, même au prix de passes supplémentaires
- **Angles de section synthèse** : structure de la section finale "Synthèse opérationnelle"
- **Ton** : registre attendu de la rédaction

---

## Profil `dd` — Due diligence / M&A

**Cible** : repreneur, banquier d'affaires, fonds d'investissement, conseil M&A.

**Sections prioritaires (ordre de lecture)** :
1. Finances (3)
2. Juridique & contentieux (5)
3. Dirigeants & actionnariat (2)
4. Écosystème groupe (3bis)
5. Histoire (incluant crises, 9)
6. Implantations (6)
7. Marché & concurrence (7)
8. Clients & références (8)
9. Presse & réputation (10)

**Sections critiques (confiance bloquante)** :
- `company-resolver`
- `company-financials`
- `company-legal`
- `company-ecosystem`

**Datapoints obligatoires (passes multiples imposées)** :
- CA, EBITDA, résultat net sur 5 exercices
- Capitaux propres, endettement, trésorerie
- Liasse fiscale ou comptes annuels PDF si disponible publiquement
- Procédures collectives en cours ou closes (BODACC)
- Contentieux civils, prud'homaux, fiscaux, DGCCRF
- Marques INPI déposées, brevets
- Bénéficiaires effectifs (à la limite du publiquement accessible)
- Filiales et participations détenues
- Société mère / holding parente
- Pacte d'actionnaires si mentionné publiquement
- Procédures de redressement, sauvegardes, liquidations historiques

**Angles de la section synthèse opérationnelle** :
1. **Lecture financière consolidée** — trajectoire, profitabilité, structure de bilan, scoring crédit indicatif
2. **Risques juridiques & passifs latents** — contentieux, procédures, marques contestées, fiscal
3. **Structure capitalistique & gouvernance** — qui décide, pacte, BSPCE, dilutifs en circulation
4. **Walk-through M&A** — valorisation indicative (multiple sectoriel), périmètre cessible vs non cessible, dépendances clients, key persons
5. **BATNA repreneur** — alternatives au deal, scénario reprise à la barre si procédure collective
6. **Conditions suspensives recommandées** — audit complémentaire à demander, garanties d'actif et de passif type

**Ton** : prudent, exhaustif sur les risques, factuel. Toute affirmation chiffrée doit être recoupée par ≥2 sources ou marquée `(source unique)`. Les lacunes sont mises en avant (pas reléguées en section finale).

---

## Profil `sales` — Prospection commerciale

**Cible** : commercial, account executive, partner manager, growth marketer.

**Sections prioritaires (ordre de lecture)** :
1. Dirigeants & actionnariat (2) — qui contacter
2. Presse & réputation 24 mois (10) — quel timing
3. Marché & concurrence (7) — quel pitch
4. Implantations (6) — où sont les bureaux
5. Clients & références (8) — quels logos déjà signés
6. Finances (3) — quelle taille de deal
7. Histoire (9) — quel storytelling cohérent
8. Écosystème (3bis) — qui contacter dans le groupe
9. Juridique & contentieux (5) — pas de signal d'alerte bloquant ?

**Sections critiques (confiance bloquante)** :
- `company-resolver`
- `company-people` (sans interlocuteur identifié, pas de prospection possible)
- `company-implantations` (sans bureau identifié, pas de RDV physique)

**Datapoints obligatoires** :
- Noms + rôles + LinkedIn des dirigeants exécutifs
- Email pattern de l'entreprise (`prénom.nom@…`, `pnom@…`)
- Téléphone standard et adresse opérationnelle (siège peut être domiciliation)
- Effectif récent + tranche de CA récente (taille de deal)
- Signaux d'achat récents : levée de fonds, embauches massives, ouverture de bureau, lancement produit, partenariat
- Concurrents déjà clients du vendeur (mention) ou non (white space)
- Présence aux salons / événements sectoriels récents

**Angles de la section synthèse opérationnelle** :
1. **Interlocuteur cible & circuit de décision** — qui pitcher en priorité, qui valide, hiérarchie probable
2. **Timing & signal d'achat** — fenêtre de tir actuelle (forte/moyenne/faible) avec justifications datées
3. **Argumentaire adapté** — 3 angles pertinents pour cette société spécifique
4. **Concurrence directe sur le compte** — outils déjà en place (mentionnés dans la presse / site / job posts), white space identifié

**Ton** : actionnable, orienté ROI, concis. Privilégier les noms, rôles, dates, montants. Ne pas s'attarder sur l'historique sauf si jalon récent (≤24 mois).

---

## Profil `veille` — Veille concurrentielle / stratégique

**Cible** : strategy team, product manager, founder en benchmarking, équipe corporate development.

**Sections prioritaires (ordre de lecture)** :
1. Marché & concurrence (7) — où ils jouent
2. Clients & références (8) — pour qui ils livrent
3. Presse & réputation (10) — quels mouvements
4. Écosystème (3bis) — quel groupe, quelles synergies
5. Histoire (9) — quelle trajectoire stratégique
6. Implantations (6) — quelle empreinte physique
7. Dirigeants & actionnariat (2) — quelle stabilité
8. Finances (3) — quelle santé
9. Juridique & contentieux (5) — quels signaux faibles

**Sections critiques (confiance bloquante)** :
- `company-resolver`
- `company-market`
- `company-clients`

**Datapoints obligatoires** :
- Positionnement précis (segment + cible client + différenciant revendiqué)
- 5-7 concurrents chiffrés (CA, effectif, positionnement)
- Awards créatifs / techniques / sectoriels reçus sur 24 mois
- Mouvements stratégiques récents : pivot, nouvelle BU, géo, M&A, partenariat
- Clients référencés publiquement (logos, case studies, citations presse)
- Outils tech / stack technique si visible (job posts, blog technique, conférences)
- Présence éditoriale (blog, newsletter, podcast, conférences)

**Angles de la section synthèse opérationnelle** :
1. **Positionnement déclaré vs. positionnement réel** — écart entre la communication et les preuves
2. **Mouvements stratégiques 24 derniers mois** — pivots, M&A, nouvelles offres, recrutements clés
3. **Menaces structurelles** — vents contraires sectoriels, descente d'acteurs plus gros, montée de plus agiles
4. **Opportunités à exploiter** — angles de différenciation, marchés délaissés, dépendances clients exposées

**Ton** : analytique, comparatif, neutre. Privilégier les tableaux comparatifs et les ratios. Citer les concurrents nominativement.

---

## Profil `polyvalent` — Polyvalent (équilibré)

**Cible** : usage transverse, premier rapport sur une entité, briefing préparatoire générique.

**Sections prioritaires (ordre de lecture)** :
Toutes les sections lues dans leur ordre canonique (1 → 13).

**Sections critiques (confiance bloquante)** :
- `company-resolver`
- `company-financials`
- `company-implantations`

**Datapoints obligatoires** :
- L'union des minimums de chaque profil (sans les passes multiples obligatoires).
- Chaque agent vise le standard `medium` au minimum.

**Angles de la section synthèse opérationnelle (4 originaux)** :
1. **Angle prospection commerciale**
2. **Angle due diligence / M&A**
3. **Angle veille concurrentielle**
4. **Angle sourcing fournisseur**

**Ton** : équilibré, factuel. Pas de biais vers un cas d'usage. Format proche de l'ancien rapport mais avec toutes les nouvelles sections de fond.

---

## Comportement de la skill selon le profil

À l'étape 3 (dispatch parallèle), la skill passe à chaque agent **en plus du payload du resolver** :

```yaml
usage_profile: dd | sales | veille | polyvalent
priority_for_this_agent: critical | normal | optional
extra_datapoints_required:
  - "<datapoint 1>"
  - "<datapoint 2>"
```

Les agents critiques `priority: critical` :
- Effectuent au moins 2 passes de recherche par datapoint obligatoire
- Tentent d'accéder à des sources secondaires (BODACC, INPI, archives.org, presse spécialisée)
- Retournent une `confidence: low` si au moins 1 datapoint obligatoire reste introuvable

Les agents `priority: optional` peuvent retourner une section plus courte sans pénalité de confiance globale.

À l'étape 6 (synthèse opérationnelle), la skill utilise les angles définis par le profil.

À l'étape 7 (résumé utilisateur), la skill met en avant les datapoints clés du profil :
- DD : statut juridique + CA + résultat + alertes legal
- Sales : interlocuteur principal + signal d'achat le plus récent + taille
- Veille : positionnement + 2 concurrents principaux + mouvement récent
- Polyvalent : résumé classique (CA, effectif, implantations, confiance)
