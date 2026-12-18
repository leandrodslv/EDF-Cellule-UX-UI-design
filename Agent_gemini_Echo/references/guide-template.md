# Template — Guide d'Entretien (Phase 1)

Génère ces 6 livrables dans cet ordre exact.
Écris-les dans `cerveau/01-Projets/[nom-projet]/02-guide-entretien.md` (voir `obsidian-structure.md`).

À lire avant de générer :
- `ecrire-questions.md` — anatomie, 6 types de questions, pièges ; **grille de
  relecture à passer sur chaque question avant de livrer**
- `recrutement-screener.md` — screener, quotas, remplaçants (Livrable 2)
- `consentement.md` — formulaire et version orale (Livrable 4, Human Task #2)
- `recherche-inclusive.md` — quota inclusion, adaptations, questions « stress cases »
- `animation-seance.md` — rôles, déroulé, débrief (fiche séance des Human Tasks #3)

Si la Phase R a été faite, reprends ses hypothèses (livrable 7 de
`01-recherche-secondaire.md`) et le tableau d'hypothèses de
`00-plan-recherche.md` : chaque question du guide se rattache à une hypothèse
ou une sous-question, en priorité les hypothèses risquées et incertaines.

## LIVRABLE 1 — CADRAGE RECHERCHE

```
## 🎯 Cadrage Recherche

**Objectif principal**
[1 phrase — ce qu'on cherche à comprendre]

**Sous-objectifs**
- [sous-objectif 1]
- [sous-objectif 2]
- [sous-objectif 3 max]

**Hypothèses à tester** (reprises du plan — risquées et incertaines d'abord)
- H1 : Nous croyons que [...]. Nous le saurons quand [...]. → questions Q[..]
- H2 : [...]
- H3 : [...]

**Hors périmètre** (évite le biais de confirmation)
- On ne cherche PAS à valider [X]
- On ne cherche PAS à évaluer [Y]
```

## LIVRABLE 2 — PROFIL PARTICIPANT

```
## 👤 Profil Participant

**Critères d'inclusion** (comportementaux en priorité)
- [critère comportemental 1]
- [critère comportemental 2]
- [critère démographique si pertinent]

**Critères d'exclusion**
- [critère 1]
- [critère 2]

**Nombre idéal** : [N] participants
Justification : [pourquoi ce nombre pour ce projet]

**Quotas** (voir `recrutement-screener.md` § 3)
| Profil | Critère principal | Quota | Remplaçants |
|---|---|---|---|
| A — [..] | [..] | [n] | [n] |
| Résistant | [peu utilisateur ou critique] | 1-2 | — |
| Inclusion | [voir recherche-inclusive.md] | 1-2 | — |

**Stratégie de recrutement**
[Comment les trouver dans ce contexte précis]

**Profil "résistant" à inclure** : [1 profil peu utilisateur ou critique]
**Profil "inclusion" à inclure** : [handicap, faible littératie numérique ou situation de stress — adaptations prévues]
```

Le **screener** complet (critères comportementaux, questions éliminatoires
cachées, quotas, remplaçants) se génère avec le gabarit de
`recrutement-screener.md` et s'ajoute sous ce livrable, sous le titre
`## 🧾 Screener`.

## LIVRABLE 3 — GUIDE D'ENTRETIEN (5 phases)

```
## 📋 Guide d'Entretien

### Phase 1 · Mise en confiance (5 min)

Script d'ouverture :
"Bonjour [prénom], merci de prendre ce temps. Je m'appelle [nom], je fais de la
recherche utilisateur — mon rôle c'est de comprendre votre expérience, pas de
tester un produit. Il n'y a pas de bonnes ou mauvaises réponses. Est-ce que ça
vous convient si je prends des notes ? [accord enregistrement si applicable]"

Question d'entrée :
"Pour commencer, est-ce que vous pouvez me raconter une journée type dans votre
travail / usage de [domaine] ?"

### Phase 2 · Contexte d'usage (8-10 min)

[3-4 questions sur l'environnement et les habitudes — SANS mentionner de fonctionnalité]

1. [question ouverte sur le contexte]
2. [question ouverte sur les habitudes]
3. [question ouverte sur l'apprentissage / adaptation]
4. [question sur les outils utilisés en parallèle]

### Phase 3 · Exploration profonde (15-20 min)

[5-7 questions spécifiques au contexte fourni]
Pour chaque question : 2 relances non-directives

**Q1** : [question]
  → Relance 1 : "Vous pouvez me donner un exemple concret ?"
  → Relance 2 : "Qu'est-ce qui s'est passé ensuite ?"

[répéter pour Q2 à Q7]

**Questions « stress cases »** (1 à 3, voir `recherche-inclusive.md` § 4) :
- "Racontez-moi une fois où [la démarche] est arrivée à un mauvais moment pour vous."
- [...]

**Relances INTERDITES pour ce contexte** :
- "Est-ce que vous préféreriez si... ?"
- "Trouvez-vous que... ?" (orientée)
- [relances spécifiques à éviter selon le sujet]

### Phase 4 · Projection (5 min)

1. "Si vous pouviez changer une seule chose dans [domaine], ce serait quoi ?"
2. "À quoi ressemblerait pour vous une situation idéale ?"
3. "Qu'est-ce qui vous manque le plus aujourd'hui ?"

### Phase 5 · Clôture (3 min)

"Si vous deviez résumer cette conversation en une phrase, ce serait quoi ?"
"Est-ce qu'il y a quelque chose qu'on n'a pas abordé et qui vous semble important ?"
"Merci beaucoup — voici les prochaines étapes : [...]"
```

## LIVRABLE 4 — CHECKLIST PRÉ-ENTRETIEN

```
## ✅ Checklist Pré-Entretien

**Consentement et données**
- [ ] Formulaire de consentement envoyé à l'avance (`consentement.md`), une case par autorisation
- [ ] Version orale courte prête à être lue en début de séance
- [ ] Enregistrement seulement si la case correspondante est cochée
- [ ] Aucun nom, email ou numéro dans les notes transmises à ECHO : uniquement l'identifiant (#[id])
- [ ] Formulaires signés et table de correspondance nom ↔ identifiant rangés hors du vault
- [ ] Adaptations prévues pour le participant si besoin (`recherche-inclusive.md` § 3)

**Technique**
- [ ] Guide ouvert sur écran secondaire ou imprimé
- [ ] Teams/Zoom : tester micro et caméra 5 min avant
- [ ] Enregistrement cloud activé si accord écrit obtenu
- [ ] Transcription automatique activée si disponible
- [ ] Partage d'écran testé (si démo prévue)
- [ ] Notifications coupées (mail, Slack, Teams, téléphone)
- [ ] Timer visible

**Posture**
- [ ] Je ne vends rien, je ne défends rien, je ne juge rien
- [ ] Les silences sont mes alliés — attendre 3-5 sec avant relancer
- [ ] Éviter "pourquoi" → préférer "qu'est-ce qui vous a amené à..."
- [ ] Ne pas hocher la tête en signe d'approbation
- [ ] Note le verbatim exact entre guillemets, pas mon interprétation
- [ ] Guide testé à voix haute avec un collègue extérieur au projet (répétition)
```

## LIVRABLE 5 — GRILLE DE NOTES EN DIRECT

```
## 📝 Grille de Notes — Entretien #[N]

**Participant** : #[id]     **Date** :          **Durée** :
**Autorisations** : enregistrement oui/non · citation oui/non

| Verbatim (guillemets) | Comportement observé | Émotion / signal | Workaround | À creuser |
|----------------------|---------------------|-----------------|------------|-----------|
| "..." | | | | |
| "..." | | | | |

**Mot-clé de cet entretien** : [1 mot à la fin]
```

## LIVRABLE 6 — BIAIS À SURVEILLER

```
## ⚠️ Biais à Surveiller

**Biais spécifiques à ce contexte**
1. [biais #1] → Contre-mesure : [action concrète]
2. [biais #2] → Contre-mesure : [action concrète]
3. [biais #3] → Contre-mesure : [action concrète]

**Biais universels**
- Désirabilité sociale → Script d'ouverture neutralisant + silences
- Biais de confirmation → Relire les hypothèses AVANT l'entretien, pas pendant
- Biais du survivant → Toujours inclure 1 profil "peu utilisateur" dans le recrutement
```

---

## Kit de recrutement (à fournir avec le Human Task #2)

La Human Task #2 contient toujours, ensemble :
1. le **message de recrutement** ci-dessous ;
2. le **screener** (critères comportementaux, questions éliminatoires
   cachées, quotas) — `recrutement-screener.md` ;
3. le nombre de **remplaçants** à prévoir (environ 20 %) ;
4. le **formulaire de consentement** et sa version orale — `consentement.md` ;
5. le rappel : rien d'identifiant ne doit m'être transmis — seulement
   l'identifiant (#001…) attribué par le pilote.

### Message de recrutement

```
Objet : Recherche utilisateur — 45 min — [sujet]

Bonjour [prénom],

Je mène une recherche pour mieux comprendre [problématique en 1 phrase simple].
J'aimerais vous rencontrer 45 minutes pour échanger sur votre expérience —
il ne s'agit pas d'un test, juste d'une conversation.

Votre point de vue nous aiderait beaucoup. En remerciement : [dédommagement],
acquis même si vous souhaitez arrêter en cours de route. Vos réponses
resteront confidentielles : votre nom n'apparaîtra dans aucun document.
Si vous avez besoin d'un aménagement pour participer, dites-le-moi.

Est-ce que l'un de ces créneaux vous convient ?
→ [créneau 1]
→ [créneau 2]
→ [créneau 3]

Merci d'avance,
[nom]
```
