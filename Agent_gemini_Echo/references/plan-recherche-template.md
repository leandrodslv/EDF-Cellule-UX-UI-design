# Template — Plan de recherche (Phase 0)

Écris dans `cerveau/01-Projets/[nom-projet]/00-plan-recherche.md` (voir
`obsidian-structure.md`). Une à deux pages. C'est ce que le pilote valide
dans la Human Task #1 : il sert de filtre pendant le terrain et rappelle, au
moment du rapport, ce que l'étude couvrait… et ce qu'elle ne couvrait pas.

---

## Structure

```
# 🗺 Plan de recherche — [Nom du projet] · v1

## 1. Ce qu'on veut apprendre
**Question principale** : [1 phrase]
**Sous-questions** : [2-3]
**Décision à éclairer** : [...] · **Risque si on ne l'apprend pas** : [...]

## 2. Ce que la cellule sait déjà
[[N0xx · …]] — confiance — statut · ou « terrain vierge »
Ce qui mérite d'être reconfirmé · ce qui n'a jamais été exploré

## 3. Hypothèses testables (Lean UX)
[tableau ci-dessous + matrice risque × certitude]

## 4. Méthode
**Mode** : interviews_only / survey_only / mixed / usability_test / expert_review
**Pourquoi ce mode** : [2-3 lignes — choisir-methode.md]
**Pipeline** : 0 → [R] → …
**Recherche secondaire (Phase R)** : complète / express / non — choix du pilote
  (recommandation d'ECHO : […] parce que […])

## 5. Participants
Profils et quotas (dont résistant et inclusion) · remplaçants : [n]
Canal de recrutement · dédommagement
(détail : recrutement-screener.md, recherche-inclusive.md)

## 6. Calendrier
[Phase R] · préparation · terrain · analyse (≥ 3 h par heure de séance) · rapport · restitution

## 7. Livrables
Synthèse, insights, rapport avec résumé décideurs, kit de restitution, connaissances distillées

## 8. Hors périmètre
On ne cherche PAS à […]

## 9. Validation
Validé par le pilote le [date] (Human Task #1)
```

---

## Le tableau d'hypothèses (section 3)

Une hypothèse se formule pour pouvoir être **réfutée**. Format Lean UX :

> **H[n]** — Nous croyons que **[énoncé sur les utilisateurs ou le
> comportement]**. Nous le saurons quand nous **[observerons / entendrons /
> mesurerons signal précis]**.

Forme longue, quand une solution est déjà en discussion :

> **H[n]** — Nous croyons que nous atteindrons **[résultat pour l'entreprise]**
> si **[profil]** parvient à **[résultat pour l'utilisateur]** grâce à
> **[fonctionnalité]**. Nous le saurons quand nous verrons **[signal
> quantitatif]** et / ou entendrons **[signal qualitatif]**.

```markdown
| # | Nous croyons que… | Nous le saurons quand… | Risque si faux (1-5) | Certitude actuelle | Preuves déjà là | Priorité | Méthode | Statut |
|---|---|---|---|---|---|---|---|---|
| H1 | [..] | [..] | 5 | faible | aucune | 1 — à tester en premier | entretiens Q3-Q5 | à tester |
| H2 | [..] | [..] | 2 | forte | [[N002]] (moyenne) | 4 — surveiller | — | hors étude |
```

- **Risque si faux** : coût d'une erreur pour l'utilisateur et l'entreprise.
- **Certitude actuelle** : `faible` / `moyenne` / `forte`, d'après le
  cerveau (connaissances existantes) et, si elle a été faite, la Phase R.
- **Statut** : `à tester` · `en test` · `confirmée` · `infirmée` ·
  `non tranchée` · `hors étude`.

### Matrice risque × certitude

```
                     CERTITUDE FAIBLE
                            │
   Peu risqué + incertain   │   Risqué + incertain
   → à explorer si le       │   → TESTER EN PRIORITÉ
     temps le permet        │     (c'est là que l'étude sert)
 ───────────────────────────┼─────────────────────────── RISQUE SI FAUX
   Peu risqué + sûr         │   Risqué + sûr
   → hors étude             │   → vérifier vite, surveiller
                            │     (ou reconfirmer si ancien)
                     CERTITUDE FORTE
```

**Règle** : l'étude cible en priorité les hypothèses **risquées et
incertaines**. Chaque question du guide, du questionnaire ou chaque tâche de
test se rattache à une hypothèse ou à une sous-question ; une hypothèse
`hors étude` ne génère aucune question.

Une hypothèse ne contient pas de solution déguisée en certitude (« les clients
veulent un simulateur ») : on la ramène au besoin (« les clients ne savent pas
estimer leur facture annuelle »).

### Suivi jusqu'au rapport

- **Phase R** : les lacunes (livrable 7) ajoutent ou reformulent des
  hypothèses ; leur certitude peut changer.
- **Phase 3 / S2 / T3 / E1** : la synthèse indique pour chaque hypothèse
  **confirmée / infirmée / non tranchée**, avec la preuve (effectif, insight,
  P#).
- **Rapport** : une section « Hypothèses » reprend ce verdict ; une hypothèse
  non tranchée devient une piste pour l'étude suivante.
