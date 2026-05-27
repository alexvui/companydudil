# Template du rapport société

Ce template est utilisé par la skill `company-report` pour assembler le rapport final. Les `{{placeholders}}` sont remplis depuis :
- la sortie du sub-agent `company-resolver` (section 1)
- les sorties des 9 sub-agents de recherche (sections 2 à 10)
- la skill elle-même (sections 11, 12, 13 + ordre adapté au cas d'usage)

## Convention de recoupement

Tout chiffre marquant doit être annoté de sa solidité :

- `11,06 M€ (recoupé Pappers + Societe.com)` — recoupé par ≥2 sources indépendantes
- `11,06 M€ (Pappers, source unique)` — source unique fiable
- `~30 collaborateurs (presse, non recoupé registre)` — source secondaire, non confirmée par registre officiel
- `~30 collaborateurs (estimation LinkedIn)` — estimation à partir d'une source non officielle

Pour les datapoints critiques d'une section, la confiance baisse d'un cran à chaque source unique non recoupée.

## Convention d'ordre des sections

L'ordre canonique des sections est celui décrit ci-dessous (1 → 13). Selon le `usage_profile` retourné par l'utilisateur :

- `polyvalent` → ordre canonique
- `dd` / `sales` / `veille` → un encart `> Lecture recommandée pour ce profil` est inséré en tête du rapport avec l'ordre prioritaire défini dans `usage-profiles.md`. Les sections elles-mêmes restent dans l'ordre canonique pour permettre la navigation par numéro de section.

---

```markdown
# Rapport société — {{canonical_name}}

> Généré le {{date}} via `/report {{input}} --usage={{usage_profile}}` · Confiance globale : {{confiance_globale}}
> SIREN {{siren_ou_NA}} · NAF {{naf_code}} ({{naf_label}})
>
> **Profil de lecture : {{usage_profile}}** — {{usage_profile_one_liner}}
> Lecture recommandée : {{ordre_sections_du_profil}}

{{bandeau_alerte_si_procédure_collective_ou_redressement}}

## Synthèse 30 secondes

- **Statut** : {{forme_juridique}} · {{effectif_resumé}} · {{ca_recent_resumé}}
- **Dirigeant principal** : {{principal_dirigeant_avec_role}}
- **Position** : {{positionnement_marche_une_ligne}}
- **Signal le plus récent** : {{evenement_recent_horodate}}
- **Confiance** : {{confiance_globale}} ({{nb_sections_critiques_low}} sections critiques `low` sur {{nb_sections_critiques_total}})

---

## 1. Carte d'identité

| Champ | Valeur |
|---|---|
| Raison sociale | {{canonical_name}} (anc. {{ancienne_denomination_si_applicable}}) |
| Forme juridique | {{legal_form}} |
| SIREN | {{siren_ou_NA}} |
| SIRET du siège | {{siret_siège}} |
| Code NAF | {{naf_code}} — {{naf_label}} |
| Date de création | {{date_creation}} |
| Capital social | {{capital_social}} |
| Siège social | {{headquarters_address}} |
| Adresse opérationnelle | {{adresse_op_si_distincte}} |
| Site officiel | {{official_website}} |
| Pays | {{country}} |
| Groupe parent | {{group_parent_ou_tiret}} |
| Marques déposées | {{nb_marques_inpi}} ({{principale_marque_avec_validite}}) |
| Statut juridique courant | {{statut_courant_ex_in_bonis_redressement_etc}} |

**Chiffres clés synthétiques** (extraits des sections détaillées, avec recoupement) :

- CA {{année_la_plus_récente}} : {{ca_synthèse_avec_recoupement}}
- Résultat net {{année}} : {{rn_synthèse_avec_recoupement}}
- Effectif : {{effectif_synthèse_avec_recoupement}}
- Implantations : {{implantations_synthèse}}
- Clients de référence : {{nb_clients_références}} identifiés

## 2. Dirigeants & actionnariat

{{section_company_people}}

## 3. Finances

{{section_company_financials}}

### 3.1 Groupe & écosystème

{{section_company_ecosystem}}

## 4. Implantations

{{section_company_implantations}}

## 5. Juridique & contentieux

{{section_company_legal}}

## 6. Marché & concurrence

{{section_company_market}}

## 7. Clients & références

{{section_company_clients}}

## 8. Histoire

{{section_company_history}}

## 9. Presse & réputation (24 derniers mois)

{{section_company_press}}

## 10. Recoupement & divergences détectées

> Cette section est rédigée par la skill après agrégation des 9 agents. Elle pointe les contradictions entre sources et entre sections.

{{table_divergences_si_applicable}}

S'il n'y a aucune divergence majeure : *« Aucune divergence majeure détectée entre les sections. Les chiffres clés sont cohérents entre les agents. »*

## 11. Synthèse opérationnelle

> Section adaptative selon le profil de lecture ({{usage_profile}}). Les angles ci-dessous suivent les recommandations de `usage-profiles.md`.

{{angles_synthèse_adaptés_au_profil}}

## 12. Sources

{{liste_dédupliquée_des_urls_citées_par_les_agents_groupées_par_section}}

## 13. Lacunes & limites du rapport

Liste des informations recherchées mais non trouvées ou incertaines. Permet à l'utilisateur de savoir où creuser manuellement.

### Lacunes bloquantes (datapoints critiques manquants pour le profil)
{{lacunes_bloquantes_du_profil}}

### Lacunes par section
{{lacunes_agrégées_par_section}}

### Limites méthodologiques
- Toutes les recherches utilisent exclusivement les outils web natifs (`WebFetch` et `WebSearch`). Pas d'accès API à Pappers, Infogreffe, BODACC structuré, INPI, LinkedIn Sales Navigator, etc. — les datapoints obtenus sont ce qui apparaît dans les versions publiques de ces sites.
- Les pages derrière paywall (Xerfi, Statista, Les Échos Pro, certaines presses régionales) sont citées mais leur contenu n'est pas extrait.
- LinkedIn renvoie souvent un contenu partiel via WebFetch (anti-scraping). Les profils dirigeants reposent sur des extraits indirects.
- Le registre des bénéficiaires effectifs (RBE) est restreint depuis le 31/07/2024 : la répartition fine du capital n'est plus accessible publiquement.

---

*Rapport généré par **CompanyDueDil** — [ClaudeSkills.fr](https://claudeskills.fr).*
```

## Bandeau d'alerte (si applicable)

Inséré en tête du rapport, juste après la barre meta, **si et seulement si** une des conditions suivantes est remplie (détectée par la skill en fin d'agrégation) :

- Procédure collective en cours mentionnée par `company-legal` ou `company-financials`
- Cessation de paiements datée ≤ 12 mois
- Changement de dirigeant principal ≤ 6 mois
- Divergence majeure entre 2 sections sur un datapoint critique (CA ou effectif > 30 % d'écart)

Format :

```markdown
> ⚠️ **ALERTE : {{titre_alerte}}** — {{description_une_ligne}}. Voir section {{N}} pour le détail.
```

## Encart "Lecture recommandée pour ce profil"

Inséré en tête du rapport, sous la barre meta. Format :

```markdown
> 📋 **Lecture recommandée pour le profil `{{usage_profile}}`** :
> {{liste_numérotée_des_sections_dans_l_ordre_prioritaire_du_profil}}
>
> Les sections sont conservées dans l'ordre canonique ci-dessous pour permettre la navigation. Pour le résumé adapté à votre cas d'usage, sauter directement à la **section 11 (Synthèse opérationnelle)**.
```
