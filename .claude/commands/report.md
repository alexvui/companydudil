---
description: Génère un rapport société complet (carte d'identité, dirigeants, finances, implantations, juridique, marché, clients, histoire, presse, écosystème) à partir d'un SIRET, d'une URL ou d'un nom, avec un profil de lecture adapté au cas d'usage.
argument-hint: <SIRET-ou-URL-ou-nom> [--usage=dd|sales|veille|polyvalent]
---

L'utilisateur demande un rapport société complet sur l'entité : **$ARGUMENTS**

## Parsing de l'argument

L'argument peut contenir :
- Un **input cible** (SIRET, SIREN, URL, ou nom) — obligatoire
- Un **flag de cas d'usage** optionnel : `--usage=dd`, `--usage=sales`, `--usage=veille`, ou `--usage=polyvalent`

Extraire :
- `raw_input` : tout ce qui n'est pas un flag
- `usage_profile` : la valeur du flag `--usage=` si présent, sinon vide

Exemples :
- `/report vetsecurite.com` → `raw_input="vetsecurite.com"`, `usage_profile=""`
- `/report 80365475500039 --usage=dd` → `raw_input="80365475500039"`, `usage_profile="dd"`
- `/report Player One Labs --usage=sales` → `raw_input="Player One Labs"`, `usage_profile="sales"`

## Validation

- Si `raw_input` est vide → demander à l'utilisateur : *« Quel SIRET, URL, ou nom de société dois-je analyser ? »* avant de poursuivre.
- Si `usage_profile` est non vide mais n'appartient pas à `{dd, sales, veille, polyvalent}` → traiter comme vide et laisser la skill demander interactivement.

## Ta tâche

1. Invoque la skill `company-report` en lui passant **à la fois** `raw_input` et `usage_profile`. Si `usage_profile` est vide, la skill demandera elle-même à l'utilisateur via `AskUserQuestion` quel profil utiliser avant de lancer les recherches.

2. Laisse la skill orchestrer :
   - Capture / confirmation du cas d'usage
   - Résolution d'identité (sub-agent `company-resolver`)
   - Dispatch parallèle des 9 sub-agents de recherche (financials, people, implantations, market, history, legal, press, clients, ecosystem) avec leur priorité ajustée au profil
   - Détection des divergences entre sections
   - Agrégation selon le template adapté au profil
   - Écriture du rapport dans `reports/YYYY-MM-DD-<slug>--<usage>.md`

3. À la fin, affiche le résumé court (5-8 lignes) retourné par la skill, avec :
   - Le chemin du fichier généré
   - Les datapoints les plus pertinents pour le profil retenu
   - Les bandeaux d'alerte activés s'il y en a

## Important

- **Ne fais aucune recherche toi-même.** C'est la skill qui pilote tout le pipeline.
- **Ne devine pas le profil.** Si l'utilisateur n'a pas spécifié `--usage=X`, la skill DOIT lui demander explicitement avant de lancer les 9 agents (qui sont coûteux en temps et en token).
- **Respecte le suffixe de fichier `--<profil>`** : c'est ce qui permet de coexister plusieurs versions du rapport sur la même société.
