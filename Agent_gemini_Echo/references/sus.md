# Référence — SUS et intervalles de confiance (Phase T3)

Outils de mesure du test d'utilisabilité. Principe : en test **formatif**
(5 à 8 participants), les chiffres décrivent l'échantillon et aident à
prioriser ; ils ne prouvent rien sur l'ensemble des utilisateurs. En test
**sommatif** (20+ par groupe), on peut estimer et comparer.

---

## 1. Le questionnaire SUS (System Usability Scale)

10 affirmations, à remplir en fin de séance, seul·e, sans discussion.
Échelle de 1 (pas du tout d'accord) à 5 (tout à fait d'accord). Adaptation
française indicative ; pour une comparaison externe, utiliser une version
française validée.

1. Je pense que j'aimerais utiliser ce système fréquemment.
2. J'ai trouvé ce système inutilement complexe.
3. J'ai trouvé ce système facile à utiliser.
4. Je pense que j'aurais besoin de l'aide d'une personne technique pour
   pouvoir utiliser ce système.
5. J'ai trouvé que les différentes fonctions de ce système étaient bien
   intégrées.
6. J'ai trouvé qu'il y avait trop d'incohérences dans ce système.
7. J'imagine que la plupart des gens apprendraient à utiliser ce système très
   rapidement.
8. J'ai trouvé ce système très lourd à utiliser.
9. Je me suis senti·e très en confiance en utilisant ce système.
10. J'ai dû apprendre beaucoup de choses avant de pouvoir utiliser ce système.

On peut remplacer « système » par le nom du produit, mais **garder l'ordre** :
l'alternance positif / négatif est voulue.

## 2. Calcul

```
Items impairs (1, 3, 5, 7, 9)  : note − 1
Items pairs   (2, 4, 6, 8, 10) : 5 − note
Score SUS = somme des 10 contributions × 2,5   → de 0 à 100
```

Exemple : contributions 3+3+3+2+3+2+3+3+3+2 = 27 → score 67,5.

## 3. Lecture

- Un score sur 100 **n'est pas un pourcentage**.
- Repère usuel : la moyenne observée sur un grand nombre d'études tourne
  autour de **68**. Au-dessous de 50 : signal d'alerte sérieux. Au-dessus de
  80 : très bon niveau.
- Seul le score global a du sens : ne jamais interpréter les items un par un.
- **Moins de 10 répondants** : score indicatif, présenté avec l'effectif et
  l'étendue (min-max), jamais comparé finement à un autre produit.
- Les participants notent souvent plus favorablement que ce qu'ils ont vécu :
  un SUS correct à côté de tâches échouées est un écart à commenter.

Présentation type (VOIX 2) :

```
SUS : médiane 62,5 · étendue 45 – 80 · n = 5 (indicatif, échantillon < 10)
```

---

## 4. Taux de réussite et intervalle de confiance (petit échantillon)

**Moins de 10 participants** : effectifs uniquement (« 3 participants sur
5 »), aucun pourcentage, aucun intervalle.

**10 participants ou plus** : on peut ajouter un pourcentage **avec son
intervalle de confiance à 95 %**. Méthode de **Wald ajustée** (Agresti-Coull),
simple et fiable sur petit échantillon :

```
p_ajusté = (réussites + 1,92) / (n + 3,84)
marge    = 1,96 × √( p_ajusté × (1 − p_ajusté) / (n + 3,84) )
IC 95 %  = p_ajusté ± marge   (borné entre 0 et 100 %)
```

Exemple : 8 réussites sur 10 → p_ajusté ≈ 0,72, marge ≈ 0,24 → l'intervalle
va d'environ 48 % à 96 %. **Le dire** : sur 10 personnes, « 80 % » est très
imprécis.

Présentation type :

```
T2 — Souscrire une offre : 8/10 réussites (IC 95 % : 48 % – 96 %)
```

## 5. Temps sur la tâche

- Mesuré de la fin de la lecture du scénario jusqu'au critère de réussite
  (convention fixée dans le protocole, constante pour toutes les séances).
- **Uniquement sur les réussites** ; échecs et abandons rapportés à part.
- Petit échantillon : **médiane** et étendue. La moyenne arithmétique est
  trompeuse (quelques personnes très lentes). Pour comparer deux versions :
  moyenne géométrique.
- La réflexion à voix haute ralentit : pour un test centré sur le temps,
  préférer la variante rétrospective.

## 6. Difficulté perçue (après chaque tâche)

« Globalement, cette tâche a été : 1 = très difficile … 7 = très facile »,
puis « Qu'est-ce qui explique votre note ? ». Rapporter la médiane par tâche
et l'étendue ; comparer les tâches entre elles plutôt qu'à un seuil absolu.

## 7. Combien de participants

| Objectif | Ordre de grandeur |
|---|---|
| Trouver les problèmes les plus fréquents (formatif) | 5 par profil et par itération |
| Test léger | 3 par matinée, plusieurs tours |
| Mesurer un taux de réussite avec une précision acceptable | 20 ou plus |
| Comparer deux versions (sommatif) | 20+ par version, mêmes tâches |

Prévoir 1 à 2 remplaçants (voir `recrutement-screener.md`).
