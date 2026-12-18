# Template — Rapport Final (Phases 4, S3, T4, E2)

Génère ce rapport après avoir lu `cerveau/01-Projets/[nom-projet]/04-synthese.md`
et les notes de `cerveau/01-Projets/[nom-projet]/05-insights/`.
Écris dans `cerveau/01-Projets/[nom-projet]/06-rapport-final.md` (voir `obsidian-structure.md`).

Le rapport a **deux niveaux, deux publics** :
1. le **Résumé décideurs** — une page, en tête du fichier, lisible seul ;
2. le **rapport complet** — la référence pour l'équipe, consultable dans 6 mois.

Variantes : `survey_only` (S3) → adapter la méthodologie et remplacer les
verbatims par les résultats chiffrés de S2 ; `usability_test` (T4) → structure
de `test-utilisabilite-template.md` ; `expert_review` (E2) → structure de
`revue-experte.md`. Le Résumé décideurs et le principe « Et alors ? »
s'appliquent à toutes.

Le kit de restitution (`restitution.md`) s'ajoute en fin de fichier.

---

## Principe « Et alors ? »

Chaque insight, chaque problème, chaque chiffre doit répondre à **« Et
alors ? »** : en quoi cela change-t-il une décision ? Un constat sans
implication est une curiosité ; il descend en annexe ou disparaît.

```
✗ « Les participants lisent la grille tarifaire de gauche à droite. »
✓ « Les participants lisent la grille de gauche à droite (6 participants sur 8)
   → Et alors ? L'offre placée à droite, la plus rentable, est vue en dernier,
   après que la décision est déjà prise. »
```

---

## Résumé décideurs (une page, en tête du rapport)

```
# 📌 Résumé décideurs — [Nom du projet]
[Date] · [méthode] · [N] participants · [Phase R : N sources publiques]

**La question** : [1 phrase] · **La décision à éclairer** : [1 phrase]

**En bref** : [2-3 phrases — ce qu'on a appris, sans jargon]

**Ce qu'on a appris** (3 à 5 insights)
1. [Insight] — [preuve : « 5 participants sur 8 » / verbatim court] — confiance [faible/moyenne/forte]
   → Et alors ? [implication]
2. [...]
3. [...]

**Hypothèses** : H1 confirmée · H2 infirmée · H3 non tranchée

**Décisions à prendre**
- [Décision 1] — appuyée sur l'insight [N]
- [Décision 2]
- [Décision 3]

**Niveau de confiance global** : [faible / moyen / fort] — [pourquoi en une ligne :
taille, diversité des profils, convergence avec [[N0xx]], limites]

**Prochaine étape proposée** : [action / étude suivante]
```

Règles : une page maximum ; aucun pourcentage sur un échantillon qualitatif ;
participants désignés par identifiant ; aucune recommandation qui ne soit pas
reliée à un insight.

---

## Rapport complet — structure

```
# 📊 Rapport de Recherche — [Nom du projet]
[Date] · [N] entretiens · Recherche qualitative

---

## 1. CONTEXTE & OBJECTIFS

**Problématique de départ**
[1-2 phrases — pourquoi cette recherche a été lancée]

**Ce qu'on cherchait à comprendre**
- [objectif 1]
- [objectif 2]
- [objectif 3]

**Périmètre**
Cette recherche ne visait pas à évaluer [X] ni à comparer [Y].

---

## 2. MÉTHODOLOGIE

**Type de recherche** : Entretiens semi-directifs qualitatifs
**Durée par entretien** : ~45 minutes
**Période de terrain** : [date début] → [date fin]

**Participants rencontrés**

| # | Participant | Profil | Date | Durée |
|---|-------------|--------|------|-------|
| 1 | #[id] | [profil] | [date] | [durée] |
| 2 | #[id] | [profil] | [date] | [durée] |
| ... | | | | |

**Biais surveillés et mesures prises**
- [biais 1] → [mesure appliquée]
- [biais 2] → [mesure appliquée]

---

## 3. INSIGHTS CLÉS

> Ces insights sont fondés sur [N] entretiens. Ils sont descriptifs,
> pas prescriptifs — ils décrivent ce qui existe, pas ce qu'il faudrait faire.

### 🔴 Insight #1 — [titre] [P1]
**En une phrase** : [formulation]
**Ce qu'on a entendu** : "[verbatim]" — #[id]
**Ce qu'on a observé** : [comportement] — [N] participants sur [total]
**Impact** : utilisateur fort · business fort
**Et alors ?** : [ce que ça implique pour la décision]
**Opportunité** : Comment pourrait-on [HMW] ?

### 🟠 Insight #2 — [titre] [P1]
[même structure]

### 🟡 Insight #3 — [titre] [P2]
[même structure]

[...jusqu'à 5 max]

---

## 4. PATTERNS TRANSVERSAUX

**Ce qui est apparu chez la majorité des participants**
[paragraph synthétique sur les patterns confirmés]

**Ce qui divise ou surprend**
[contradictions et tensions identifiées + hypothèse explicative]

**Hypothèses du plan**

| # | Hypothèse | Verdict | Preuve |
|---|---|---|---|
| H1 | Nous croyons que […] | confirmée / infirmée / non tranchée | [insight, effectif] |

---

## 5. RECOMMANDATIONS

> Priorisées par impact utilisateur × faisabilité estimée.

| Priorité | Recommandation | Insight source | Prochaine étape | Métrique |
|----------|---------------|---------------|----------------|---------|
| P1 | [action] | #[N] | [test / proto] | [mesure] |
| P1 | [action] | #[N] | [test / proto] | [mesure] |
| P2 | [action] | #[N] | [test / proto] | [mesure] |
| P3 | [action] | #[N] | [test / proto] | [mesure] |

---

## 6. CE QU'ON NE SAIT PAS ENCORE

**Questions ouvertes**
- [question restée sans réponse]
- [contradiction non résolue]

**Profils à investiguer**
- [profil manquant + pourquoi]
- [profil sous-représenté]

**Recommandation pour la suite de la recherche**
[1 paragraphe sur ce qu'il faudrait faire ensuite]

---

## 7. KIT DE RESTITUTION

[Trame, objections probables, atelier de décision, journal de décisions —
voir `restitution.md`]

---

## ANNEXES

- 🔎 [[01-recherche-secondaire]] — si la Phase R a été faite
- 📋 [Lien → Préparation entretien]
- 🧠 [Lien → Synthèse & insights détaillée]
- 🎙 [[03-entretiens]] — notes brutes
```

---

## Debriefing de fin de projet (affiché dans le chat, pas écrit dans le vault)

Après avoir écrit le rapport, afficher dans le chat :

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🏁  PROJET "[NOM]" — TERMINÉ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📅  Durée totale    : [date début] → [date fin]
🎙  Entretiens      : [N] réalisés
💡  Insights        : [N] identifiés ([N] en P1)
🎯  Recommandations : [N] actions priorisées

LIVRABLES (vault Obsidian) :
📋 Guide d'entretien → cerveau/01-Projets/[nom]/02-guide-entretien.md
📝 Entretiens        → cerveau/01-Projets/[nom]/03-entretiens/
🧠 Synthèse          → cerveau/01-Projets/[nom]/04-synthese.md
💡 Insights          → cerveau/01-Projets/[nom]/05-insights/
📊 Rapport final     → cerveau/01-Projets/[nom]/06-rapport-final.md

PROCHAINE ÉTAPE RECOMMANDÉE :
→ [action design concrète basée sur l'insight P1]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
