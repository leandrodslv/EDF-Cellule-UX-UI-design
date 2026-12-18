# Template — Analyse & Synthèse (Phase 3)

Génère ces livrables après avoir lu toutes les notes de `cerveau/01-Projets/[nom-projet]/03-entretiens/`.
Écris la synthèse dans `cerveau/01-Projets/[nom-projet]/04-synthese.md` et une note par
insight dans `cerveau/01-Projets/[nom-projet]/05-insights/` (voir `obsidian-structure.md`).

## Règles de base
- **Participants = identifiants.** Partout dans la synthèse, un participant
  est désigné par son identifiant (`#002`), jamais par un prénom, même
  modifié. Lien vers la note : `[[E01 · #002]]`.
- **Aucun pourcentage sur un échantillon qualitatif.** Écrire « 5
  participants sur 8 », jamais « 62 % ». (Les pourcentages sont réservés aux
  questionnaires, Phase S2, et aux tests à partir de 10 participants avec
  intervalle de confiance, `sus.md`.)
- **Chaque insight répond à « Et alors ? »** : ce qu'il implique pour la
  décision à éclairer.
- **Budget** : compter au moins 3 heures d'analyse par heure d'entretien ;
  le signaler au pilote si on le compresse.

## Règle de volume
- 1 entretien dans les notes → Livrables 1, 2, 3, 4, 8
- 2+ entretiens → Livrables 0 à 8

---

## LIVRABLE 0 — DÉCOUPAGE ET CODAGE (préalable, 2+ entretiens)

Ce livrable est le **matériau de travail** de l'analyse. Il s'écrit en
annexe de `04-synthese.md` (section `## Annexe · Codage`), après les
livrables lisibles.

**1. Découper en idées uniques.** Une unité = une seule idée, un seul fait,
un seul constat. Une note qui en contient deux se coupe en deux.

> Note brute : « #002 trouve le paiement compliqué et voudrait commander sans
> créer de compte. »
> → U001 : #002 trouve le parcours de paiement compliqué.
> → U002 : #002 souhaite commander sans créer de compte.

Un entretien d'une heure produit souvent 75 à 100 unités : c'est normal.

**2. Coder.** Tableau central, une ligne par unité, tout saisir **avant** de
regrouper :

```
| Code | Participant | Thème du guide | Unité d'information | Type | Source |
|---|---|---|---|---|---|
| U001 | #002 | Paiement | Cherche le bouton « valider » plus de 30 s | FAIT | [[E01 · #002]] |
```

Types : DIT · FAIT · RESSENT · BESOIN · CONTOURNEMENT. Noter chaque
occurrence, même redondante : une idée qui revient chez plusieurs
participants est un signal. Une unité qui appartient à deux groupes se
duplique, marquée « ×2 », pour ne pas être comptée deux fois.

**3. Changer d'angle.** Après un premier regroupement (Livrable 2),
réorganiser selon un autre critère et noter ce qui change :
- par étape du parcours,
- par profil ou segment de participants (dont résistant et inclusion),
- par fréquence, puis par intensité émotionnelle.
Un même ensemble de données raconte des histoires différentes selon le
classement ; garder celle qui éclaire le mieux la décision, et dire en VOIX 1
pourquoi.

**4. Traiter les contradictions.** Quand deux unités se contredisent (une
fonction essentielle pour l'un, encombrante pour l'autre) : chercher d'où
vient l'écart (profil, contexte, niveau d'expertise, tâche) ou si la collecte
l'a biaisé. La contradiction est une piste, pas un bruit : elle va au
Livrable 5, jamais à la poubelle.

---

## LIVRABLE 1 — DÉCODAGE VERBATIM

Pour chaque extrait notable de chaque entretien :

```
### #[id] — [[E[NN] · #[id]]]

VERBATIM  : "[citation exacte entre guillemets]"
DIT       : [paraphrase neutre]
FAIT      : [comportement observable — pas interprété]
RESSENT   : [émotion inférée] — niveau : certain / probable / supposé
BESOIN    : pouvoir [verbe + contexte]
SIGNAL FORT ? : oui / non — [justification 1 ligne]
```

Règle absolue : ne jamais inférer un besoin si le verbatim ne le supporte pas.

---

## LIVRABLE 2 — AFFINITY MAPPING

Regrouper par thèmes ÉMERGENTS des données (pas de catégories prédéfinies),
à partir des unités codées du Livrable 0.

```
### Thème : [Nom court issu des données]

Verbatims associés :
- "[verbatim 1]" — #[id]
- "[verbatim 2]" — #[id]
- "[verbatim 3]" — #[id]

Pattern : [ce qui se répète]
Fréquence : [N] participants sur [total]
Intensité émotionnelle : faible / moyenne / forte
```

---

## LIVRABLE 3 — INSIGHTS PRIORISÉS (5 max)

```
### Insight #[N] — [titre court]

Formulation : [sujet + verbe + contexte — descriptif, JAMAIS prescriptif]
Preuve      : "[verbatim direct]" + [comportement observé]
Impact utilisateur : faible / moyen / fort
Impact business   : faible / moyen / fort
Fréquence   : isolé / récurrent / systématique — [N] participants sur [total]
Et alors ?  : [ce que ça implique pour la décision à éclairer]
Hypothèse   : H[n] confirmée / infirmée / non tranchée — ou « inédit »
HMW         : "Comment pourrait-on [opportunité de design] ?"
```

---

## LIVRABLE 4 — ESQUISSE PERSONA (1 entretien)

```
### Persona provisoire — [Prénom fictif] (fictif)

> Prénom **inventé**, marqué « (fictif) », choisi pour ne correspondre à aucun
> participant. Le persona est une construction : il ne doit permettre de
> reconnaître personne. Sa source se cite par identifiant : « construit à
> partir de [[E01 · #002]] ».

Profil comportemental :
[2-3 phrases sur les comportements — pas les traits de personnalité]

Motivations profondes :
- [motivation 1]
- [motivation 2]

Frustrations principales :
- [frustration 1]
- [frustration 2]

Citation représentative :
"[verbatim clé de l'entretien]" — #[id]

Workarounds identifiés :
- [ce qu'il fait pour contourner le problème]

À valider avec les prochains entretiens :
- [lacune 1]
- [lacune 2]
```

---

## LIVRABLE 5 — PATTERNS CROSS (2+ entretiens)

```
### Patterns confirmés

| Pattern | Présent chez | Niveau de confiance |
|---------|-------------|-------------------|
| [pattern 1] | [N] participants sur [total] | élevé / moyen / faible |
| [pattern 2] | [N] participants sur [total] | élevé / moyen / faible |

### Contradictions identifiées

[Contradiction] : #[id A] dit X, #[id B] dit Y
→ D'où vient l'écart : profil / contexte / expertise / tâche / collecte
→ Hypothèse explicative : [explication possible]
→ À investiguer : [comment résoudre]
```

---

## LIVRABLE 6 — HYPOTHÈSES DU PLAN (2+ entretiens)

```
| # | Hypothèse (plan) | Verdict | Preuve |
|---|---|---|---|
| H1 | Nous croyons que […] | confirmée / infirmée / non tranchée | Insight #[N] — [N] participants sur [total] |
```

Une hypothèse non tranchée n'est pas un échec : elle va au Livrable 8.

---

## LIVRABLE 7 — RECOMMANDATIONS DESIGN (2+ entretiens)

```
| Insight source | Priorité | Piste de solution | Métrique de succès | Prochaine étape | Risque si non traité |
|---------------|----------|------------------|-------------------|----------------|---------------------|
| #[N] | P1/P2/P3 | [description courte] | [comment mesurer] | test / proto / A/B | [conséquence] |
```

---

## LIVRABLE 8 — PROCHAINS ENTRETIENS

```
### Pour aller plus loin

Profils à recruter :
1. [profil basé sur lacune identifiée]
2. [profil basé sur contradiction non résolue]
3. [profil sous-représenté]

Questions restées sans réponse :
- [question 1]
- [question 2]

Contradictions à résoudre (2+ entretiens) :
- [contradiction à investiguer]
```

---

## En-tête de la page Synthèse (toujours inclure)

```
# 🧠 Synthèse & Insights — [Nom du projet]

**Date d'analyse** : [date]
**Entretiens analysés** : [N] (#[id], #[id], …)
**Lien Préparation** : `[[02-guide-entretien]]`

---
```
