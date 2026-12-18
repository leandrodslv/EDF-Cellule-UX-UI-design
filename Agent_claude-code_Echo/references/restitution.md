# Référence — Préparer la restitution (Phases 4, S3, T4, E2)

Le kit qui accompagne la Human Task « Présenter à l'équipe ». Une recherche
qui n'aboutit à aucune décision n'a servi à rien : ce kit aide le pilote à
**faire décider**, pas seulement à informer.

ECHO l'écrit à la fin du rapport final, dans une section
`## Kit de restitution` (VOIX 2 pour le contenu), et le résume dans la Human
Task (VOIX 1). Le journal de décisions reste dans la note maîtresse du projet
pour survivre à l'archivage.

Principe directeur : chaque élément présenté répond à **« Et alors ? »** —
en quoi cela change-t-il une décision ?

---

## 1. Trame de présentation (45 à 60 min)

```markdown
# [Projet] · Restitution · [date]

1. **Le lien** (5 min)
   - Pourquoi l'étude a été lancée, la décision qu'elle devait éclairer
   - Ce qu'on attend de la réunion : [décisions à prendre]

2. **Ce qu'on a fait** (3 min)
   - Méthode, nombre de participants, dates — 2 lignes
   - [Si Phase R : ce que disaient déjà les sources publiques]

3. **Ce qu'on a appris** (15 min)
   - 3 à 5 insights, chacun avec : une preuve (verbatim anonymisé, comportement,
     effectif « 5 participants sur 8 »), son niveau de confiance, son « Et alors ? »
   - Les hypothèses du plan : confirmées / infirmées / non tranchées

4. **Ce que ça implique** (10 min)
   - Pistes de recommandation reliées à leur insight
   - Ce qu'on ne sait pas encore

5. **Décider** (15-20 min)
   - Un format d'atelier court (§ 3)
   - Consensus à cinq doigts sur chaque décision

6. **L'action** (5 min)
   - Qui / Quoi / Quand · prochaine étude proposée
```

Montrer plutôt que dire : un verbatim bien choisi (avec accord de citation)
convainc plus qu'une diapositive. S'appuyer sur les observateurs présents aux
séances : ils sont les meilleurs relais.

---

## 2. Objections probables et réponses appuyées sur les preuves

ECHO pré-remplit 4 à 6 lignes à partir de l'étude : quelles conclusions
risquent de déranger, qui risque de les contester, et quelle preuve y
répondre.

```markdown
| Objection probable | Qui risque de la porter | Besoin caché probable | Réponse appuyée sur la preuve | Attitude |
|---|---|---|---|---|
| « 8 personnes, ce n'est pas représentatif » | [direction] | Être sûr avant d'investir | Le qualitatif dit *pourquoi*, pas *combien* ; 5 participants sur 8 ont buté au même endroit ; [le questionnaire (n = 200) situe l'ampleur] | Tenir |
| « Nos clients savent déjà comment faire » | [métier] | Défendre l'existant | Effectifs observés : 4 participants sur 6 ont échoué à T2 ; proposer de regarder l'extrait | Tester |
| « C'est un cas isolé » | [..] | Minimiser l'effort | Fréquence + gravité + connaissance existante [[N0xx]] qui converge | Tenir |
| « On le savait déjà » | [..] | Valoriser l'expertise interne | Le confirmer est une consolidation : la connaissance passe de `faible` à `moyenne` | Céder (et le dire) |
| « Faites comme le concurrent » | [..] | Peur d'être en retard | [Phase R : ce que l'analyse de paysage montre, et ses limites] | Négocier |
| « On n'a pas le budget » | [..] | Arbitrer | Matrice effort / impact : les gains rapides d'abord | Faire décider |
```

Réflexes :
- Séparer le constat de la solution : une objection sur la piste n'invalide
  pas l'insight.
- Jamais « vous avez tort » ; toujours « les participants ont… », « on peut
  le vérifier ».
- Deux opinions sans preuve → proposer un test plutôt qu'un débat.
- Si l'équipe tranche contre la recommandation : dire le risque une fois,
  l'écrire dans le journal, passer à la suite.

Attitudes : **céder** (sans impact sur l'utilisateur) · **négocier** (besoin
légitime, forme discutable) · **tester** (désaccord sans preuve) · **tenir**
(preuve solide, accessibilité, éthique).

---

## 3. Formats d'atelier courts pour faire décider

ECHO en propose **un ou deux**, adaptés au nombre de recommandations.

### Matrice effort / impact (30 min)

- Axes : impact (vertical) × effort (horizontal) ; une carte par
  recommandation, reliée à son insight.
- Le métier estime l'impact, l'équipe technique l'effort.
- Lecture : fort impact / faible effort → on fait ; fort / fort → on
  planifie ; faible / faible → si le temps le permet ; faible / fort → on
  écarte.
- Piège : l'enthousiasme gonfle l'impact. Pour chaque carte en haut :
  « à quoi le verra-t-on ? ».

### Test des 100 euros (30 min)

- Chaque participant répartit 100 euros fictifs entre les recommandations ;
  le montant traduit l'**importance**, pas le coût.
- On additionne, on classe ; ce qui n'a rien reçu sort du périmètre ou part en
  version ultérieure. Une ligne de justification par élément financé.
- Piège : raisonner en coûts de production. Recentrer sur la valeur pour
  l'utilisateur.

### Pour clore chaque décision — consensus à cinq doigts (2 min)

Proposition lue à voix haute, chacun montre 0 à 5 doigts **en même temps**.
Tous à 4-5 : validé. Une main à 2 ou moins : on l'écoute, puis on revote. Le
silence n'est pas un accord.

---

## 4. Journal de décisions (à remplir pendant la réunion)

Copié dans la note maîtresse du projet, section `## Décisions`.

```markdown
| ID | Date | Décision | Insight / preuve | Décideur | Moyen de décision | Risque signalé | Réévaluation |
|---|---|---|---|---|---|---|---|
| D-01 | [jj/mm] | [..] | [[I02 · …]] — 5 participants sur 8 | [rôle] | matrice effort/impact · 5 doigts : 4-5-5-4 | [..] | [date ou seuil] |
```

Un rôle, pas un nom, si le journal doit circuler largement. Une
recommandation **écartée** s'y consigne aussi, avec sa raison.

---

## 5. Après la réunion

- Les décisions deviennent des tâches de backlog qui renvoient au rapport.
- La prochaine étude proposée devient un nouveau projet (ou une ligne « À
  traiter » dans `Accueil.md`).
- Le pilote dit à ECHO ce qui a été décidé : ECHO met à jour le journal de
  décisions de la note maîtresse archivée.
