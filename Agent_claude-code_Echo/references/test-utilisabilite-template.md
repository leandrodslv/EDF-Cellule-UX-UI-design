# Template — Test d'utilisabilité (Phases T1 à T4)

Un test d'utilisabilité observe ce que les gens **font** avec une interface,
pas ce qu'ils en **pensent**. Il évalue le produit, jamais le participant.

Quatre niveaux à séparer partout (VOIX 2) :
- **OBSERVÉ** → ce que le participant a fait (clic, chemin, temps, abandon)
- **DIT** → verbatim exact entre guillemets
- **INTERPRÉTÉ** → cause probable + niveau : certain / probable / supposé
- **MESURÉ** → métrique calculée, toujours avec son effectif (« 3 sur 5 »)

Références associées : `sus.md` (SUS, intervalles de confiance, temps),
`recrutement-screener.md`, `consentement.md`, `animation-seance.md`,
`recherche-inclusive.md`, `rapport-template.md` (résumé décideurs),
`restitution.md` (kit de présentation).

---

## CHOISIR LE FORMAT ET LA VARIANTE

| Format | Pour | Limites | Durée |
|---|---|---|---|
| **Modéré en présentiel** | Prototypes fragiles, publics peu à l'aise avec le numérique, observation fine | Coût, déplacement | 45-90 min |
| **Modéré à distance** (visio + partage d'écran) | Participants dispersés, bon compromis | 5-10 min de prise en main de l'outil | 45-60 min |
| **Non modéré** (plateforme de test) | Volume, rapidité | Pas de relance ; consignes parfaites ; produit en ligne | 15-30 min |

**Formatif** (le plus courant) : trouver et comprendre les problèmes pour
itérer — environ 5 participants **par profil et par itération** ; mieux vaut
3 tests de 5 qu'un test de 15. **Sommatif** (mesurer, comparer des versions) :
20 participants ou plus par groupe, tâches strictement identiques.

### Variante « test léger » (`variant: leger`)

Pour une équipe sans labo ni budget qui veut trouver et corriger les gros
obstacles :
- **3 participants**, une **matinée**, idéalement à date fixe chaque mois ;
- recrutement **vaguement représentatif** (à peu près le public visé, sans
  chercher le profil parfait ; relativiser ensuite les problèmes dus à la
  méconnaissance du domaine) ;
- 3 à 5 tâches courtes, formulées comme un but, avec une part de choix ;
- observateurs en direct dans une autre pièce ou en visio ;
- **débrief le jour même** (au déjeuner) : chaque observateur cite ses 3
  problèmes les plus graves, on en retient une dizaine, on trie par gravité
  **avant** de parler solutions ;
- corriger d'abord les plus graves, **ajuster plutôt que refondre**, retirer
  plutôt qu'ajouter, ignorer les fausses pistes vite rattrapées ;
- pas de rapport formel : une liste courte de décisions (T4 allégée).

Dans cette variante, la Human Task #T2 couvre les 3 séances d'un coup, et ECHO
écrit ensuite les 3 notes de séance et le compte rendu du débrief.

---

## PHASE T1 — LIVRABLES DE PRÉPARATION

Écrire dans `cerveau/01-Projets/[nom-projet]/02-protocole-test.md`, dans cet
ordre. Si la Phase R a été faite, reprendre ses hypothèses (livrable 7) ; si
une revue experte a précédé (`expert_review` → test), reprendre ses problèmes
présumés comme points d'attention des tâches.

### LIVRABLE 1 — PLAN DE TEST

```
## 🧪 Plan de test — [Projet] · v1

**Produit / parcours testé** : [...] · version ou lien : [...] (figé le [date])
**Fidélité** : papier / maquette cliquable / produit en ligne
**Décision à éclairer** : [...]
**Type** : formatif / sommatif · **Variante** : complète / légère

**Questions du test**
- Q1 : Les participants parviennent-ils à [...] ?
- Q2 : Où et pourquoi bloquent-ils dans [...] ?
**Hors périmètre** : [...]

**Hypothèses** (à chercher à réfuter) : renvoi au tableau du plan de recherche

**Format** : modéré présentiel / à distance / non modéré · [..] min · appareil
**Réflexion à voix haute** : simultanée (défaut) / rétrospective

**Participants et quotas** : voir screener · remplaçants : [n]
**Métriques** : réussite, temps (réussites), erreurs, difficulté perçue 1-7, SUS (si prévu)

**Déroulé minuté (60 min)**
00-05 Accueil, consentement oral, rappel du dédommagement
05-10 Questions préliminaires
10-12 Consigne think-aloud + démonstration
12-45 Tâches T1 à T[n] + question après chaque tâche
45-52 SUS + questions ouvertes
52-57 Questions des observateurs
57-60 Clôture

**Rôles** : animateur · preneur de notes · observateurs (voir `animation-seance.md`)
**Risques** : zones fragiles du prototype → que dire ; panne → lien de secours
**Journal des changements de protocole** : | Date | Après la séance | Changement | Raison |
```

### LIVRABLE 2 — SCÉNARIOS ET TÂCHES

5 à 8 tâches pour 45-60 min (3 à 5 en test léger). Pour chaque tâche :

```
### T[N] — [verbe + objet]

Scénario (lu tel quel) : [mise en situation réaliste, but à atteindre]
Critère de réussite   : [état final observable, sans ambiguïté]
Chemin attendu        : [pour l'observateur, jamais montré]
Temps limite          : [au-delà : échec ou aide graduée]
Question après tâche  : difficulté perçue de 1 à 7 + « Qu'est-ce qui explique votre note ? »
Points d'attention    : [ce qu'on veut observer — hypothèse ou problème présumé]
```

Règles d'écriture :
- Donner un **but**, pas des instructions (« Vous voulez savoir combien vous
  paierez par mois… », pas « Cliquez sur Simuler »).
- Ne **jamais** reprendre les libellés de l'interface dans la consigne.
- Une donnée concrète quand il en faut une (montant, date, ville).
- Commencer simple, monter en difficulté, placer la tâche la plus critique
  vers le premier tiers (fatigue).
- Tâches indépendantes, ou remise à zéro du prototype prévue.
- Vérifier que chaque chemin attendu existe dans le prototype.

### LIVRABLE 3 — SCRIPT DE MODÉRATION (think-aloud)

Les passages entre guillemets se lisent **tels quels** à chaque séance.

```
**Accueil (5 min)**
« Merci d'être là. Aujourd'hui, on teste [une version de] [produit].
C'est l'interface qu'on teste, pas vous : vous ne pouvez pas vous tromper.
Si quelque chose est difficile, c'est exactement ce qu'on a besoin de voir.
Je n'ai pas conçu ce que vous allez voir, vous pouvez être tout à fait franc.
Si vous me posez une question pendant les tâches, je ne répondrai peut-être
pas tout de suite : on veut voir comment vous feriez seul. »
→ Consentement oral (`consentement.md` § 2), enregistrement seulement après accord.

**Questions préliminaires (5 min)** — faciles, contexte d'usage

**Consigne think-aloud (2 min)**
« Pendant que vous utilisez [produit], pensez à voix haute : ce que vous
regardez, ce que vous cherchez, ce qui vous surprend — comme si vous
commentiez pour quelqu'un qui ne voit pas l'écran. Je resterai parfois
silencieux : c'est pour ne pas vous influencer. »
→ Démonstration rapide sur un objet neutre, puis 30 secondes d'essai.

**Tâches** — pour chacune : remettre l'état de départ · lire le scénario mot
pour mot et le donner par écrit · « Dites-moi quand vous pensez avoir
terminé. » · observer, se taire · difficulté 1-7 + raison.

**Relances neutres (autorisées)**
- « Que vous dites-vous à ce moment ? »
- « Qu'est-ce que vous cherchez ? »
- « Qu'est-ce que vous vous attendiez à voir ? »
- « Vous avez hésité ici, qu'est-ce qui s'est passé ? »
- « Si vous étiez chez vous, sans moi, que feriez-vous ? »
- Renvoyer la question : « À votre avis ? »

**Interdit** : « Cliquez sur… », « C'est en haut à droite », « Vous y êtes
presque », « Bravo / Parfait », « Est-ce que c'était facile ? », « Beaucoup
de gens se trompent ici », expliquer ou défendre le design.

**Aide graduée** (bloqué ~3 min, 2 tentatives, ou frustration visible) :
1) « Où pourriez-vous chercher ? » 2) indication de zone 3) montrer
→ noté **succès avec aide** (compté comme non-réussite).

**Fin de séance** : SUS seul·e (`sus.md`) · « Le plus facile ? Le plus
difficile ? » · « Une seule chose à changer ? » · questions des observateurs ·
remerciement et dédommagement. Finir sur une note positive.
```

Variante **non modérée** : consignes écrites autoportantes, une tâche par
écran avec une question de validation (« Quel montant est affiché ? »), pilote
obligatoire avec 1 ou 2 personnes.

### LIVRABLE 4 — GRILLE D'OBSERVATION

Fiche participant × tâche (preneur de notes) :

```
#[id] · Profil : [..] · Appareil : [..]
T[N] — Début [hh:mm:ss] · Fin [hh:mm:ss] · Durée [mm:ss]
Résultat     : ☐ Succès ☐ Succès avec aide (1/2/3) ☐ Échec ☐ Abandon
Chemin suivi : [écran A → B → retour A → C]
Erreurs      : [..] · Nb : [..]
Hésitations  : [où, combien de temps]
Verbatims    : "[citation exacte]" [hh:mm]
Difficulté   : [1-7] · Raison : "[..]"
Problèmes    : [P# du journal, ou nouveau]
```

Noter l'**observé**, pas l'interprétation (« revient 3 fois au menu », pas
« est perdu »). Une idée par ligne.

### LIVRABLE 5 — CHECKLIST DE TEST

- [ ] Prototype figé, liens testés sur l'appareil et le navigateur cibles
- [ ] Répétition complète avec un collègue extérieur au projet, chronométrée
- [ ] Comptes et données de test fictives prêts
- [ ] Visio : partage d'écran, enregistrement, lien de secours
- [ ] Rôles fixés, observateurs briefés (`animation-seance.md`)
- [ ] Consentement envoyé à l'avance (`consentement.md`), version orale prête
- [ ] Adaptations d'accessibilité prévues si besoin (`recherche-inclusive.md`)
- [ ] Avant chaque séance : historique et champs pré-remplis effacés, page
      neutre ouverte, notifications coupées
- [ ] Après chaque séance : réinitialiser, sauvegarder, débrief 5 min

Le screener, les quotas et les remplaçants viennent de
`recrutement-screener.md` et vont dans la Human Task #T1.

---

## PHASE T2 — NOTE DE SÉANCE

Une note par séance : `cerveau/01-Projets/[nom-projet]/03-tests/T[NN] · #[id].md`
(format YAML dans `obsidian-structure.md`). Pseudonymisée : seulement
l'identifiant, jamais de nom. Les verbatims sont recopiés tels quels.

```markdown
# Séance T[NN] · #[id]

## Contexte
[Profil, appareil, format, conditions — VOIX 2 · autorisations : enregistrement oui/non, citation oui/non]

## Résultats par tâche
| Tâche | Résultat | Temps | Difficulté (1-7) | Erreurs |
|---|---|---|---|---|
| T1 | Succès | 1:12 | 6 | 0 |
| T2 | Succès avec aide (2) | 3:40 | 3 | 2 |

## Observé
[Chemins, hésitations, erreurs — descriptif]

## Dit
> [verbatim exact, non retouché] (T2, 14:20)

## Problèmes repérés
- [P# existant ou nouveau] — [description observable]

## SUS
[score individuel si recueilli]
```

---

## PHASE T3 — ANALYSE

Écrire dans `04-synthese.md` (résultats) et une note par problème de gravité
3 ou 4, ou par insight, dans `05-insights/`.

### LIVRABLE 6 — RÉSULTATS PAR TÂCHE

| Tâche | #001 | #002 | #003 | #004 | #005 | Réussites | Temps médian (réussites) | Difficulté médiane |
|---|---|---|---|---|---|---|---|---|
| T1 | ✔ 1:12 · 6 | ✔ 0:58 · 7 | A 2:40 · 4 | ✔ 1:30 · 5 | ✖ — · 2 | 3 sur 5 | 1:12 | 5 |

Légende : ✔ succès · A succès avec aide · ✖ échec · ⊘ abandon.

Règles (détail dans `sus.md`) :
- **Succès avec aide = non-réussite** dans le taux, signalé à part.
- **Moins de 10 participants** : effectifs seulement (« 3 sur 5 »), aucun
  pourcentage. **10 ou plus** : pourcentage avec **intervalle de confiance à
  95 %** (Wald ajustée).
- **Temps** : médiane et étendue, sur les réussites uniquement.
- **SUS** : médiane, étendue, effectif ; indicatif sous 10 répondants.

### LIVRABLE 7 — JOURNAL DES PROBLÈMES

Une fiche par **problème** (pas par occurrence) :

```
### P[N] — [titre court et factuel]

Tâche(s)       : T[#]
Fréquence      : [n] participants sur [N]
Observé        : [ce que les participants ont fait]
Dit            : "[verbatim exact]" (#[id])
Cause probable : [INTERPRÉTÉ] — certain / probable / supposé
Gravité        : [0-4]
Et alors ?     : [ce que ça bloque pour l'utilisateur et pour la décision]
Piste          : [direction de correction, sans maquette]
```

**Échelle de gravité (0 à 4)**

| Note | Niveau | Signification | Action |
|---|---|---|---|
| 0 | Pas un problème | Désaccord, cas non reproductible | Aucune |
| 1 | Cosmétique | Gêne légère, n'affecte pas la réussite | Si le temps le permet |
| 2 | Mineur | Ralentit ou agace, contourné seul | Priorité basse |
| 3 | Majeur | Ralentit fortement, erreurs, aide souvent nécessaire | Priorité haute |
| 4 | Bloquant | Empêche de réussir la tâche | À corriger avant mise en production |

**Règle de décision** — croiser impact et fréquence :

| Impact \ Fréquence | 1 participant | Quelques-uns | La moitié ou plus |
|---|---|---|---|
| Bloque (échec, abandon) | 3 | 3 | 4 |
| Ralentit / erreurs / aide | 2 | 2 | 3 |
| Gêne légère | 1 | 1 | 2 |

Monter d'un niveau (max 4) si le problème est persistant ou touche une tâche
critique (paiement, données personnelles, contrat). Un problème vu chez un
seul participant n'est pas négligeable s'il est bloquant. Garder la gravité
séparée de l'effort de correction.

La gravité se fixe **après** toutes les séances ; idéalement le pilote et un
collègue la cotent indépendamment (Human Task #T3, optionnelle).

### LIVRABLE 8 — POINTS FORTS

Ce qui a fonctionné, avec preuves : à ne pas casser à l'itération suivante.

### LIVRABLE 9 — HYPOTHÈSES

Pour chaque hypothèse du plan : **confirmée / infirmée / non tranchée**, avec
la preuve (tâche, effectif, P#).

### Distillation

Même procédure qu'en Phase 3 (`second-cerveau.md`). Un test d'utilisabilité
est un dispositif de terrain à part entière : il compte comme « dispositif
différent » pour atteindre `etablie`, et peut **confirmer** une hypothèse
d'expert issue d'une revue experte.

---

## PHASE T4 — RAPPORT DE TEST

Écrire `06-rapport-final.md` avec, en tête, le **Résumé décideurs** de
`rapport-template.md`, puis :

1. Contexte et décision à éclairer
2. Méthode (format, prototype et version, appareils, think-aloud)
3. Participants (tableau anonymisé : `#id`, profil, appareil ; écarts au plan)
4. Résultats par tâche (Livrable 6, effectifs, IC si n ≥ 10)
5. Problèmes par gravité décroissante (Livrable 7, chacun avec son « Et alors ? »)
6. Points forts
7. SUS
8. Hypothèses : confirmées / infirmées / non tranchées
9. Recommandations — une par problème, reliée à son P# ; gravité indiquée,
   effort à estimer avec l'équipe
10. Limites (échantillon, fidélité du prototype, zones non testées, contexte
    artificiel, changements de protocole)
11. Prochaines étapes (corriger P1-P3 puis retester avec 5 participants…)

**Variante légère** : pas de rapport complet — le résumé décideurs et la liste
courte des décisions du débrief suffisent.

---

## RÈGLES ABSOLUES

- JAMAIS de consigne de tâche qui révèle le chemin ou reprend les libellés
- JAMAIS aider sans le noter : une réussite avec aide n'est pas une réussite
- JAMAIS de pourcentage sous 10 participants, ni sans effectif
- JAMAIS de temps moyen incluant échecs et abandons
- JAMAIS de conclusion statistique sans l'échantillon et le calcul
- JAMAIS demander au participant de concevoir la solution
- TOUJOURS une répétition avant la première vraie séance
- TOUJOURS séparer OBSERVÉ / DIT / INTERPRÉTÉ / MESURÉ
- TOUJOURS une fiche par problème avec fréquence, preuve et gravité
- TOUJOURS rappeler que c'est l'interface qui est testée, pas le participant
- TOUJOURS pseudonymiser : `#001`, `#002`… dans les notes, grilles et rapport
