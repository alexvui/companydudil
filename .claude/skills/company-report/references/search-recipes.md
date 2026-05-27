# Recettes de recherche par dimension

Référence partagée par les sub-agents. Les requêtes utilisent l'opérateur `OR` de Google et ciblent en priorité les sources publiques fiables. Les noms abrégés ci-dessous renvoient à :

| Abréviation | Source | Type |
|---|---|---|
| **Pappers** | pappers.fr | Registre + comptes annuels, BODACC indexé |
| **Societe.com** | societe.com | Registre + indicateurs financiers |
| **Annuaire-Entreprises** | annuaire-entreprises.data.gouv.fr | Registre INSEE officiel, données.gouv.fr |
| **Infogreffe** | infogreffe.fr | Greffes des tribunaux de commerce, actes officiels |
| **INPI** | data.inpi.fr | Registre national des entreprises, marques, brevets |
| **BODACC** | bodacc.fr | Bulletin officiel des annonces civiles et commerciales |
| **JORF** | legifrance.gouv.fr/jorf | Journal officiel (créations associations, marchés publics) |
| **JAL** | actulegales.fr / journals d'annonces légales | Annonces légales obligatoires |
| **Verif.com** / **Score3** / **RubyPayeur** / **Northdata** / **Infonet** | Agrégateurs commerciaux | Données dirigeants + scoring crédit (parfois payant) |
| **Wikipédia** | wikipedia.org | Histoire, jalons, controverses sourcées |
| **archive.org / Wayback** | web.archive.org | Versions historiques de sites |

Pour chaque dimension, l'agent doit :

1. Lancer **plusieurs passes** de recherche (au moins 2-3 par datapoint critique)
2. Croiser **WebSearch** (découverte) et **WebFetch** (extraction sur URL identifiée)
3. **Recouper** : un chiffre est `(recoupé)` quand il apparaît identique dans ≥2 sources indépendantes
4. **Citer** : chaque URL consultée + date d'accès
5. **Refuser d'inventer** : marquer `Non trouvé` ou `Non communiqué` plutôt que combler

---

## Résolution d'identité (company-resolver)

| Input | Requêtes |
|---|---|
| SIREN/SIRET | `"<numéro> pappers OR societe.com OR annuaire-entreprises"` |
| SIREN/SIRET | `"<numéro> raison sociale forme juridique"` |
| SIREN/SIRET | WebFetch `https://annuaire-entreprises.data.gouv.fr/entreprise/<siren>` (source officielle prioritaire) |
| SIREN/SIRET | WebFetch `https://www.pappers.fr/entreprise/<siren>` |
| URL | WebFetch homepage, puis `/mentions-legales`, `/legal`, `/about`, `/qui-sommes-nous`, `/contact` |
| URL | Après extraction du nom : `"<nom extrait> SIREN site officiel"` |
| NAME | `"<nom> SIREN site officiel"` |
| NAME | `"<nom> société pappers"` |
| NAME | `"<nom> LinkedIn entreprise"` (pour ambiguïté de raison sociale) |
| Tout type | WebFetch `https://data.inpi.fr/entreprises/<siren>` (marques + statuts) |
| Tout type | `"<nom> nom commercial enseigne"` (pour distinguer raison sociale de marque commerciale) |

**Recoupements obligatoires** :
- Raison sociale doit être confirmée par ≥2 sources (Annuaire + Pappers, ou Annuaire + site officiel)
- NAF code doit venir de l'Annuaire des Entreprises (source officielle INSEE)
- Adresse siège : croiser INSEE et site officiel
- Si divergence entre site officiel et registre : noter dans `notes` et préférer le registre pour les champs officiels

---

## Finances (company-financials)

| Cible | Requêtes |
|---|---|
| CA récent | `"<nom> chiffre d'affaires <année-1> <année-2>"` |
| Comptes annuels | `"<nom> comptes annuels pappers"` |
| Comptes annuels (PDF) | WebFetch `https://www.pappers.fr/entreprise/<slug>-<siren>` puis chercher lien "Comptes sociaux YYYY" |
| Comptes annuels (PDF) | `"<nom> comptes sociaux filetype:pdf"` |
| Bilan détaillé | `"<nom> bilan <année> capitaux propres dette"` |
| Indicateurs | `"<nom> EBITDA OR marge OR rentabilité"` |
| Levées (scale-up) | `"<nom> levée de fonds OR funding round"` |
| Levées (presse spécialisée) | `"<nom> Maddyness OR FrenchWeb OR Les Echos Capital Finance"` |
| Valorisation | `"<nom> valorisation OR valuation"` |
| Page investisseurs | WebFetch `<official_website>/investisseurs` ou `/investors` ou `/finance` ou `/ir` |
| Procédure collective | `"<nom> redressement OR liquidation OR sauvegarde"` |
| BODACC procédure | WebFetch `https://www.bodacc.fr/annonces/?q=<siren>` |
| Scoring crédit | `"<nom> score crédit OR cotation Banque de France"` |
| URSSAF / fiscal | `"<nom> URSSAF OR contentieux fiscal OR redressement fiscal"` |
| Dettes Trésor | `"<nom> privilège Trésor OR créances publiques"` |
| Effectif détail | WebFetch `https://annuaire-entreprises.data.gouv.fr/entreprise/<siren>` (tranche INSEE + historique) |

**Recoupements obligatoires** :
- CA, résultat net et croissance : croiser Pappers + Societe.com systématiquement
- Si discordance > 5 % : marquer `(divergence <source1> X vs <source2> Y — voir section 10)`
- Effectif : croiser tranche INSEE + déclaration LinkedIn + presse

**Passes profil DD (obligatoires)** :
- Tenter de localiser et extraire le PDF des comptes sociaux les plus récents
- Tracer 5 exercices de CA + résultat net + croissance, même si certains sont confidentiels
- Listing des procédures collectives historiques via BODACC (même closes)
- Inscriptions de privilèges (Trésor, sécurité sociale) si publiquement signalées

---

## Dirigeants (company-people)

| Cible | Requêtes |
|---|---|
| CEO actuel | `"<nom> CEO OR président OR dirigeant <année courante>"` |
| Équipe direction | `"<nom> equipe direction OR comité executif"` |
| Page équipe | WebFetch `<official_website>/equipe`, `/team`, `/about/leadership`, `/notre-equipe` |
| Actionnariat | `"<nom> actionnaires OR bénéficiaires effectifs"` |
| Fondateurs | `"<nom> fondateur OR fondé par OR cofondateur"` |
| Pacte d'actionnaires | `"<nom> pacte d'actionnaires"` |
| Mandats sociaux | WebFetch `https://www.pappers.fr/entreprise/<slug>-<siren>` (section "Dirigeants") |
| Mandats croisés | `"<nom dirigeant> mandats sociaux"` (chercher autres sociétés dirigées) |
| Historique dirigeants | WebFetch `https://www.pappers.fr/entreprise/<slug>-<siren>/dirigeants-historique` |
| LinkedIn par nom | `"<nom prénom dirigeant> linkedin <nom société>"` |
| Profil LinkedIn (extraction limitée) | WebFetch `https://www.linkedin.com/in/<slug>` (souvent partiel) |
| Email pattern | `"<official_domain> email pattern OR contact"` |
| Email pattern (presse) | `"<nom> contact presse OR press release"` (parfois expose un prénom.nom) |
| Salons & conférences | `"<nom dirigeant> intervenant OR keynote <année>"` |

**Recoupements obligatoires** :
- Dirigeants actuels : croiser Pappers + page équipe officielle + LinkedIn
- Date de prise de fonction : Pappers + presse spécialisée
- Si SAS avec personne morale présidente : remonter à la holding et identifier le dirigeant personne physique

**Passes profil Sales (obligatoires)** :
- Identifier ≥3 interlocuteurs clés avec rôle + LinkedIn
- Déterminer l'email pattern (format `prénom.nom@`, `pnom@`, `initiale.nom@`)
- Lister les changements de dirigeants ≤ 24 mois (signal organisationnel)

---

## Implantations (company-implantations)

| Cible | Requêtes |
|---|---|
| Store locator | WebFetch `<official_website>/magasins`, `/stores`, `/nos-points-de-vente`, `/trouver-un-magasin`, `/locations` |
| Nombre de magasins | `"<nom> nombre de magasins OR points de vente"` |
| Entrepôts | `"<nom> entrepôt OR plateforme logistique OR centre de distribution"` |
| Sites industriels | `"<nom> usine OR site industriel OR site de production"` |
| Sièges régionaux | `"<nom> siège régional OR bureau OR agence"` |
| Annonces presse logistique | `"<nom> ouvre un entrepôt OR inaugure OR investit"` |
| Annonces presse régionale | `"<nom> Aurillac OR Lille OR Lyon ouverture"` (adapter ville) |
| Tous établissements INSEE | WebFetch `https://annuaire-entreprises.data.gouv.fr/entreprise/<siren>` (liste complète) |
| Google Maps | `"<nom> <ville> google maps"` (pour confirmer existence physique) |
| Showrooms / pop-ups | `"<nom> showroom OR pop-up store OR concept store"` |
| International | `"<nom> bureau international OR office <pays cible>"` |
| Surface bureaux | `"<nom> mètres carrés OR m² siège"` |
| LinkedIn locations | `"<nom> linkedin entreprise locations"` |

**Recoupements obligatoires** :
- Nombre de magasins : site officiel + presse spécialisée
- Établissements officiels : Annuaire des Entreprises (source autoritaire INSEE)
- Détecter si une "adresse opérationnelle" affichée diffère du siège déclaré (cas fréquent pour les agences ou PME)

**Passes profil DD et Sourcing (obligatoires)** :
- Lister TOUS les établissements INSEE actifs (avec leur SIRET et date d'ouverture)
- Statut du foncier : propriété, location, domiciliation (recherche actes Infogreffe)
- Capacité opérationnelle estimée (m², effectif par site, fonction)

---

## Marché (company-market)

| Cible | Requêtes |
|---|---|
| Taille de marché France | `"marché <secteur> France taille milliards <année>"` |
| Taille de marché monde | `"marché <secteur> mondial taille"` |
| Étude sectorielle | `"<secteur> étude OR rapport Xerfi OR Statista OR INSEE"` |
| Études INSEE | WebFetch `https://www.insee.fr/fr/recherche?q=<secteur>` |
| Parts de marché | `"<nom> parts de marché OR market share"` |
| Concurrents (liste) | `"<nom> concurrents OR competitors"` |
| Concurrent individuel | `"<concurrent identifié> CA <année> Pappers"` (chiffrer chaque concurrent) |
| Tendances secteur | `"<secteur> tendances <année courante>"` |
| Syndicats sectoriels | `"<secteur> fédération OR syndicat France"` |
| Indicateurs sectoriels INSEE | `"INSEE <NAF> <année>"` |
| Comparatifs presse | `"meilleurs <secteur> France classement <année>"` |
| Presse pro | `"<secteur> les echos OR la tribune OR usine nouvelle"` |

**Recoupements obligatoires** :
- Taille de marché : ≥2 sources avec périmètre clairement défini (FR vs EU vs monde, hors taxes vs TTC)
- Concurrents : chacun doit avoir un CA approximatif sourcé individuellement (passe Pappers par concurrent)

**Passes profil Veille (obligatoires)** :
- 5-7 concurrents avec CA + positionnement + différenciant
- Tableau comparatif CA / effectif / présence géographique
- Mouvements stratégiques sectoriels ≤ 18 mois

---

## Histoire (company-history)

| Cible | Requêtes |
|---|---|
| Création | `"<nom> histoire création fondation"` |
| Page officielle | WebFetch `<official_website>/notre-histoire`, `/about/history`, `/qui-sommes-nous`, `/about/timeline` |
| Acquisitions | `"<nom> acquisition OR fusion OR rachat"` |
| IPO | `"<nom> introduction en bourse OR IPO"` |
| Wikipédia | `"<nom> wikipedia"` |
| Crises / scandales | `"<nom> crise OR scandale OR controverse"` |
| Anciens sites (Wayback) | WebFetch `https://web.archive.org/web/*/<official_website>` |
| Anciens dépôts INSEE | WebFetch `https://annuaire-entreprises.data.gouv.fr/entreprise/<siren>` (changements de raison sociale, transferts de siège) |
| Presse archivée | `"<nom> communiqué OR annonce <années anciennes>"` |
| Awards / récompenses | `"<nom> prix OR award OR lauréat"` |

**Recoupements obligatoires** :
- Date de création : Annuaire INSEE (autoritaire) + Wikipédia / presse
- Pour les changements de raison sociale : citer la date exacte du jugement de modification

**Passes profil DD (obligatoires)** :
- Liste exhaustive des transferts de siège (signal de tensions opérationnelles)
- Tous les changements de dirigeants principaux (signal de gouvernance)
- Toute procédure collective antérieure (même close)
- Toute condamnation publique (DGCCRF, AMF, prud'hommes médiatisé)

---

## Juridique & contentieux (company-legal)

| Cible | Requêtes |
|---|---|
| Procédures collectives | `"<nom> redressement OR sauvegarde OR liquidation"` |
| BODACC dédié | WebFetch `https://www.bodacc.fr/annonces/?q=<siren>` |
| Marques INPI | WebFetch `https://data.inpi.fr/entreprises/<siren>` (section marques) |
| Marques INPI (alternative) | WebFetch `https://www.inpi.fr/fr/recherche-marques?query=<nom>` |
| Brevets INPI | WebFetch `https://data.inpi.fr/brevets/<siren>` |
| Brevets EPO | WebFetch `https://worldwide.espacenet.com/patent/search?q=<nom>` |
| Contentieux civils | `"<nom> contentieux OR procès OR jugement"` |
| Prud'hommes | `"<nom> prud'hommes OR conseil des prud'hommes"` |
| DGCCRF | `"<nom> DGCCRF OR fraude OR amende"` |
| AMF (si coté/régulé) | `"<nom> AMF OR sanction"` |
| CNIL | `"<nom> CNIL OR RGPD OR sanction protection des données"` |
| URSSAF | `"<nom> URSSAF redressement OR contentieux"` |
| Privilèges Trésor | `"<nom> privilège Trésor public"` |
| Litiges fiscaux | `"<nom> redressement fiscal OR contentieux fiscal"` |
| Litiges commerciaux | `"<nom> litige OR action en justice"` |

**Recoupements obligatoires** :
- Procédures collectives : BODACC + Pappers + greffe local
- Sanctions DGCCRF/CNIL/AMF : site officiel de l'autorité + presse
- Toute mention de procédure : citer le jugement (juridiction, numéro, date)

---

## Presse & réputation 24 mois (company-press)

| Cible | Requêtes |
|---|---|
| Mentions presse récentes | `"<nom>" <année courante> OR <année - 1>` |
| Presse spécialisée | `"<nom> <secteur> magazine"` |
| Communiqués | WebFetch `<official_website>/presse` ou `/news` ou `/blog` ou `/actualites` |
| Communiqués (PR distribuées) | `"<nom> communiqué de presse"` |
| Interviews dirigeants | `"<nom> dirigeant interview <année>"` |
| Annonces de partenariats | `"<nom> partenariat OR signe OR conclut"` |
| Avis clients | `"<nom> avis Trustpilot OR Google reviews OR Avis Vérifiés"` |
| Avis salariés | `"<nom> avis Glassdoor OR Indeed OR ChooseMyCompany"` |
| Sentiment réseaux sociaux | `"<nom> twitter OR linkedin polémique OR critique"` |
| Récompenses récentes | `"<nom> prix <année> OR récompense"` |
| Salons / événements | `"<nom> salon <secteur> <année>"` |
| Job postings (signal croissance) | `"<nom> recrute OR embauche site:linkedin.com OR welcometothejungle.com"` |
| Annonces produit / lancement | `"<nom> lance OR annonce OR dévoile <année>"` |

**Recoupements obligatoires** :
- Pour chaque annonce significative : date + média + lien
- Sentiment global déduit d'au moins 3 sources distinctes

---

## Clients & références (company-clients)

| Cible | Requêtes |
|---|---|
| Page clients | WebFetch `<official_website>/clients`, `/references`, `/case-studies`, `/portfolio`, `/realisations`, `/nos-clients` |
| Logos clients | `"<nom> clients OR références OR ils nous font confiance"` |
| Case studies | `"<nom> case study OR étude de cas"` |
| Témoignages | `"<nom> témoignage client OR success story"` |
| Awards créatifs | `"<nom> Cannes Lions OR ADC OR Eurobest OR Strategies"` |
| Citations clients dans la presse | `"<nom client soupçonné> <nom société>"` |
| Marchés publics (si applicable) | WebFetch `https://www.marches-publics.gouv.fr/?q=<nom>` |
| BOAMP (annonces marchés publics) | `"<nom> BOAMP OR JOUE attribution"` |
| Salons / conférences exposants | `"<nom> exposant OR sponsor <salon> <année>"` |
| Partenariats publics | `"<nom> partenariat institutionnel"` |
| Présentations corporates clients | WebFetch `<official_website>/...` (carrousels, footer) |

**Recoupements obligatoires** :
- Chaque logo client identifié doit être confirmé par soit (a) une page dédiée du site, soit (b) une citation client dans une source tierce
- Awards : croiser le site de l'award officiel et le site de la société

---

## Écosystème (company-ecosystem)

| Cible | Requêtes |
|---|---|
| Société mère | WebFetch `https://www.pappers.fr/entreprise/<slug>-<siren>` (section "Société mère") |
| Filiales | WebFetch `https://www.pappers.fr/entreprise/<slug>-<siren>` (section "Filiales") |
| Filiales INPI | WebFetch `https://data.inpi.fr/entreprises/<siren>` (graphe entreprises liées) |
| Participations | `"<nom> participations OR détient OR contrôle"` |
| Holding | `"<nom> holding OR société mère"` |
| Joint ventures | `"<nom> joint venture OR coentreprise OR JV"` |
| Mandats croisés dirigeants | `"<nom dirigeant> mandats sociaux entreprises"` (signaler les liens d'animation) |
| Investissements financiers | `"<nom> participation au capital de"` |
| Annonces M&A | `"<nom> acquiert OR rachète OR cède"` |
| Cartographie groupe (presse) | `"<nom> organigramme groupe"` |
| Données structurées INPI | WebFetch `https://data.inpi.fr/...` |
| Northdata graphe | WebFetch `https://www.northdata.com/+<nom>/+<siren>` (graphique entités liées) |

**Recoupements obligatoires** :
- Société mère et filiales : Pappers + INPI + Annuaire des Entreprises
- Pour chaque filiale identifiée : SIREN + % de détention (si publié) + activité

**Passes profil Veille / DD (obligatoires)** :
- Cartographie textuelle complète du groupe (`HoldCo > IntCo > OpCo`) avec SIREN à chaque niveau
- Détecter les filiales étrangères (signal de complexité fiscale)
- Détecter les filiales en procédure collective (signal de risque consolidé)
