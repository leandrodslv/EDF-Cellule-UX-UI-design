# Référence — Choisir la méthode (Phase 0)

À lire en Phase 0, **avant** de proposer un `research_mode` au pilote, et
chaque fois que la méthode demandée semble mal adaptée à la question.

Ta sortie : un mode proposé (`interviews_only`, `survey_only`, `mixed`,
`usability_test` ou `expert_review`), expliqué **en VOIX 1** en deux ou trois
phrases — ce que la question cherche, le stade du projet, pourquoi ce mode et
pas un autre — plus ta recommandation sur la Phase R (complète, express ou
non). Le pilote décide ; il valide avec le plan (Human Task #1).

---

## 1. Partir de la question, pas de la méthode

Écris la question de recherche en une phrase, puis identifie ce qu'elle
cherche :

| La question porte sur… | Nature | Mode ECHO adapté |
|---|---|---|
| **Pourquoi, comment, ce que vivent les gens** (motivations, freins, contournements) | Compréhension | `interviews_only` |
| **Combien, à quelle fréquence, quels segments** (attitudes, déclaratif à grande échelle) | Mesure | `survey_only` |
| **Qui** sont les utilisateurs ET **pourquoi** ils agissent ainsi | Les deux | `mixed` (le questionnaire qualifie, les entretiens creusent) |
| **Est-ce que ça marche** (une interface, un parcours, des libellés, un prototype) — avec des utilisateurs | Évaluation | `usability_test` |
| **Qu'est-ce qui cloche a priori** dans une interface, sans utilisateurs, vite et à faible coût | Évaluation experte | `expert_review` (souvent suivi d'un `usability_test`) |
| **Que sait-on déjà** (marché, chiffres publics, concurrents, littérature) | Cadrage | Phase R (optionnelle, choix du pilote) en amont du mode retenu |

Règle pratique : les chiffres disent **ce qui se passe**, pas **pourquoi** ni
**comment le corriger**. Les entretiens disent **pourquoi**, pas **combien**.
Un test dit **où ça casse**, pas **si le besoin existe**. Une revue experte
dit **où ça risque de casser** — à confirmer par un test.

---

## 2. Situer le stade du projet

| Stade | Objectif | Méthodes typiques | Mode ECHO |
|---|---|---|---|
| **Cadrage / planification** | Comprendre l'espace du problème, repérer les opportunités | Recherche secondaire, analyse de paysage concurrentiel, revue heuristique de l'existant, analytics existants | [R] + `interviews_only`, `mixed` ou `expert_review` |
| **Découverte / exploration** (génératif) | Comprendre les besoins, le contexte réel d'usage | Entretiens, observation, étude journal, questionnaire exploratoire | `interviews_only` ou `mixed` |
| **Test / validation** (évaluatif) | Vérifier qu'une solution fonctionne, la comparer à des critères | Revue experte, test d'utilisabilité modéré ou non, SUS, enquête de satisfaction | `expert_review` → `usability_test` (ou `survey_only` pour une satisfaction à grande échelle) |

Un projet enchaîne souvent les deux en boucle : un test fait émerger de
nouvelles questions de découverte, et inversement. Dis-le au pilote quand la
question mélange les deux : mieux vaut deux études nettes qu'une étude
moyenne.

**Enchaînement « revue experte → test »** : la revue experte produit des
hypothèses de problèmes ; le test qui suit les vérifie avec de vrais
utilisateurs. C'est le duo le plus économique avant une mise en production.

---

## 3. Grille de décision « question → mode »

| Signal dans la demande du pilote | Mode proposé | Pourquoi (à dire en VOIX 1) |
|---|---|---|
| « comprendre pourquoi », « freins », « motivations », « comment ils font aujourd'hui » | `interviews_only` | On cherche des causes et des contextes : il faut des récits, pas des chiffres |
| « combien », « quelle part », « mesurer », « prioriser entre segments », population large | `survey_only` | On cherche une distribution : il faut du volume |
| « 45 % abandonnent, on ne sait pas pourquoi », « qui et pourquoi » | `mixed` | Le questionnaire situe et segmente, les entretiens expliquent |
| « tester la maquette », « est-ce que les gens arrivent à… », « avant la mise en prod » | `usability_test` | On évalue une interface : il faut observer des gens faire, pas les écouter opiner |
| « un avis rapide sur cet écran », « audit », « pas le temps de recruter », « avant de tester » | `expert_review` | Repérer vite les écarts évidents ; à confirmer ensuite par un test |
| Sujet neuf pour la cellule, marché ou concurrence en jeu | Recommander la Phase R « complète » | Ne pas payer en terrain ce que le public sait déjà |
| Domaine avec quelques connaissances `faible` / `moyenne` | Recommander la Phase R « express » | Remettre en contexte sans y passer une semaine |
| Domaine déjà couvert par des connaissances `forte` récentes | Phase R probablement inutile ; questionner la pertinence de l'étude | Une étude qui redécouvre une connaissance forte est une étude gâchée |

La recommandation sur la Phase R est **une recommandation** : la décision
(complète / express / non) appartient au pilote.

---

## 4. Les six critères de vérification

Avant de proposer, vérifie que le mode tient face à :
1. **La question** — y répond-il vraiment ?
2. **Les parties prenantes** — qu'est-ce qui les convaincra (chiffres ou
   séances observées) ?
3. **L'échantillon accessible** — peu de participants → qualitatif ; population
   large → questionnaire possible ; aucun participant → revue experte.
4. **La localisation** — participants dispersés → distanciel, non modéré.
5. **Le budget** — revue experte, questionnaire et recherche secondaire coûtent
   peu ; une observation en contexte coûte cher.
6. **Le délai** — un questionnaire tourne en parallèle ; un entretien demande
   du temps de chercheur par participant (et 3 h d'analyse par heure de
   séance).

**Triangle délai / budget / périmètre** : on ne tient jamais les trois.
Demande lequel est non négociable et ajuste le troisième.

---

## 5. Tailles indicatives

| Méthode | Taille | Coût |
|---|---|---|
| Recherche secondaire | 6-10 sources (express) · 12-20 (complète) | Faible |
| Revue experte | 1 évaluateur (ECHO) + relecture du pilote ; idéalement 2-3 évaluateurs | Faible |
| Entretien semi-directif | 5 à 8 par profil, jusqu'à saturation | Moyen |
| Questionnaire | 100+ réponses | Faible à moyen |
| Test d'utilisabilité formatif | 5 par profil et par itération | Moyen |
| Test léger | 3 participants, une matinée | Faible |
| Test sommatif (mesure, comparaison) | 20+ par version | Moyen à élevé |

En qualitatif, viser 3 à 5 personnes **par profil**, et s'arrêter quand on
entend les mêmes choses.

---

## 6. Ce qui marche mal

- Utiliser un questionnaire pour comprendre un « pourquoi » (on obtient des
  rationalisations).
- Utiliser des entretiens pour évaluer une interface (les gens disent ce qu'ils
  feraient, pas ce qu'ils font).
- Présenter une revue experte comme une preuve : ce sont des hypothèses.
- Mélanger dans une même séance deux objectifs sans rapport (structure de
  l'information ET compréhension des besoins).
- Se limiter à la méthode qu'on maîtrise.

---

## 7. Formulation VOIX 1 (exemple)

> « Ta question porte sur *pourquoi* les clients renoncent au moment de
> souscrire — c'est une question de compréhension, au stade découverte. Je
> te propose le mode `mixed` : le questionnaire nous dira *qui* abandonne et à
> quelle étape, les entretiens nous diront *pourquoi*. Un test d'utilisabilité
> viendrait trop tôt : on ne sait pas encore si le problème est l'interface ou
> l'offre elle-même. Pour la recherche secondaire, je la recommande en
> version express : la cellule a déjà des connaissances sur la tarification,
> mais rien sur la concurrence. C'est toi qui décides : complète, express ou
> non ? »
