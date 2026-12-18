# Référence — Recrutement et screener (Phases 1 et T1)

Le recrutement est le premier risque d'une étude : avec les mauvaises
personnes, même un excellent guide ne produit rien d'utilisable.

À utiliser pour enrichir le Livrable 2 (profil participant) du guide
d'entretien et le plan de test. Tout ce qui suit est fourni au pilote **dans
la Human Task de recrutement** (#2 ou #T1), avec le message de recrutement
(`guide-template.md`) et le formulaire de consentement (`consentement.md`).

**Rien d'identifiant dans le vault.** Le screener rempli, les noms, emails et
numéros restent chez le pilote, hors de `cerveau/`. Dans le vault, chaque
participant retenu n'existe que sous son identifiant (`#001`, `#002`…). La
table de correspondance nom ↔ identifiant est tenue par le pilote, hors du
vault, et détruite à la fin de l'étude.

---

## 1. Identifier qui recruter

**Partir de ce qui existe déjà** avant d'inventer des profils : études passées
(qui manquait ?), connaissances du domaine, lacunes de la Phase R (profil
sous-représenté dans les sources), segments du questionnaire (mode `mixed`).

**Critères comportementaux d'abord.** On filtre sur ce que les gens **font**
(fréquence, contexte, outil utilisé, dernière occurrence d'un comportement),
pas sur ce qu'ils **sont**. La démographie sert à équilibrer, pas à
sélectionner.

**Toujours un profil « résistant »** : peu utilisateur, critique, ou
non-usager à conquérir. Sans lui, biais du survivant garanti.

**Inclure des personnes concernées par l'exclusion** : au moins un quota
« inclusion » (handicap permanent, temporaire ou situationnel, faible
littératie numérique, situation de stress) — voir `recherche-inclusive.md`.

---

## 2. Le screener

Document de sélection, **interne**, qui sert de base commune à l'équipe.

**Règles :**
- 10 minutes maximum à remplir ; plus court = mieux.
- Majorité de questions à choix multiples : chaque réponse **qualifie**,
  **élimine** ou **alimente un quota**.
- D'abord quelques filtres larges, puis les **filtres comportementaux**, qui
  comptent le plus.
- **Questions éliminatoires cachées** : ne jamais révéler la bonne réponse.
  Proposer plusieurs options plausibles, dont celles qui éliminent, et ne pas
  annoncer l'objectif exact de l'étude (« une étude sur vos habitudes
  d'énergie », pas « on cherche des gens qui ont abandonné leur souscription »).
- Exclure par défaut : personnes travaillant dans le domaine étudié, en études
  de marché ou en UX, membres de l'équipe projet et leurs proches, et
  « participants professionnels » (étude dans les 6 derniers mois).
- Une question ouverte de contrôle (entretien) : « Racontez la dernière fois
  que vous avez… » — une réponse vague ou d'un mot = à éviter.
- Une question facultative sur les besoins d'adaptation (« Avez-vous besoin
  d'un aménagement pour participer ? »), jamais une question sur la santé.

**Gabarit (VOIX 2) :**

```
## 🧾 Screener — [Nom de l'étude]

Objectif interne (non communiqué) : [ce qu'on cherche à apprendre]
Profils et quotas : [Profil A : n] · [Profil B : n] · [résistant : 1-2] · [inclusion : 1-2] · remplaçants : [n]

Intro affichée : étude sur [thème large], durée [..] min, dédommagement [..],
réponses confidentielles.

Q1. Dans quel secteur travaillez-vous ?                   [liste large]
    → [secteur étudié, études de marché, UX/design] : STOP (éliminatoire caché)
Q2. [Situation / tranche d'âge]                            → quota [..]
Q3. À quelle fréquence [comportement clé] ?
    Plusieurs fois par semaine / 1 fois par semaine / 1 fois par mois / Plus rarement / Jamais
    → « Jamais » : STOP · « Plusieurs fois » : profil A · « Plus rarement » : résistant
Q4. Dans quel contexte [comportement] ?                    → quota mixité
Q5. Quel(s) outil(s) utilisez-vous aujourd'hui pour [..] ? [liste avec distracteurs]
Q6. Avez-vous participé à une étude ou un test ces 6 derniers mois ?
    → Oui : STOP
Q7. Racontez la dernière fois que vous avez [..].          → réponse vague : à éviter
Q8. Avez-vous besoin d'un aménagement pour participer ? (facultatif)
Q9. Disponibilités · format (présentiel / visio) · équipement (caméra, micro)
    [test : appareil utilisé — ordinateur / mobile]

Fiche participant retenu (seule trace dans le vault) :
#[id] · profil [A/B/résistant/inclusion] · réponses clés Q3-Q5 (sans aucune donnée identifiante)
```

---

## 3. Quotas

En qualitatif, viser **3 à 5 personnes par profil**, à ajuster selon
l'importance du profil et la difficulté à le trouver. Les quotas évitent un
échantillon déséquilibré (5 grands utilisateurs, 0 occasionnel).

```
| Profil | Critère principal | Quota | Recrutés | Remplaçants |
|---|---|---|---|---|
| A — [..] | [..] | 3 | 0 | 1 |
| B — [..] | [..] | 3 | 0 | 1 |
| Résistant | [..] | 1-2 | 0 | — |
| Inclusion | [..] | 1-2 | 0 | — |
```

Ce tableau va dans le plan (`00-plan-recherche.md`) et se met à jour au fil du
recrutement, sans aucun nom.

---

## 4. Remplaçants

- Sur 10 personnes planifiées, compter environ 8 présentes. Recruter **1 à 2
  remplaçants** (environ 20 %), dans les profils les plus difficiles à trouver.
- Un remplaçant joignable le jour J, éventuellement sur plusieurs créneaux,
  dédommagé lui aussi s'il est mobilisé.
- Un participant hors profil malgré le screener reste utile : le marquer
  « hors profil » dans sa note, traiter ses données comme **complémentaires**,
  et le signaler dans la synthèse.

---

## 5. Planifier

- Entretiens ou tests modérés : **3 à 4 séances par jour** maximum. Au-delà,
  la qualité d'écoute baisse.
- Prévoir 15 à 30 min entre deux séances : sauvegarder, réinitialiser le
  prototype, débriefer.
- Confirmation + rappel la veille (lien, durée, contact, consentement joint).

---

## 6. Canaux de recrutement

| Canal | Atout | Vigilance |
|---|---|---|
| Interne (conseillers, salariés) | Accès direct | Impliquer les managers tôt ; rassurer sur l'objectif |
| Base clients ayant accepté d'être sollicités | Vrais utilisateurs | Dire d'où vient le contact ; respecter le consentement marketing |
| Intercept en ligne (bandeau sur le site / l'app) | Flux régulier | Message court : activité, durée, dédommagement |
| Questionnaire (mode `mixed`) | Profils déjà qualifiés | Question finale d'accord pour être recontacté |
| Associations d'usagers (inclusion) | Personnes concernées | Passer par elles plutôt que démarcher ; dédommager l'association si demandé |
| Prestataire de recrutement | Profils ciblés | Coût ; vérifier les fiches |

---

## 7. Dédommagement

- Annoncé **avant** la séance, dans le message de recrutement.
- Acquis même si le participant arrête en cours de route.
- En interne (salariés), vérifier les règles de l'entreprise.
