# Schéma uxr-state.json

Ce fichier est la mémoire persistante de l'agent. Il doit être lu au démarrage
et mis à jour après CHAQUE action.

## Structure complète

```json
{
  "version": "1.0",
  "agent": "uxr-agent",
  "last_updated": "2025-04-20T10:30:00",
  "active_project": "onboarding-edf",

  "projects": [
    {
      "id": "onboarding-edf",
      "name": "Onboarding EDF",
      "status": "terrain",
      "created_at": "2025-04-15",

      "research": {
        "objective": "Comprendre les frictions lors de l'onboarding client",
        "hypotheses": ["H1: ...", "H2: ...", "H3: ..."],
        "participant_profile": "Nouveaux clients EDF < 3 mois",
        "interviews_planned": 5,
        "interviews_done": 2
      },

      "vault": {
        "folder": "./cerveau/01-Projets/onboarding-edf",
        "note": "./cerveau/01-Projets/onboarding-edf/Onboarding-EDF.md",
        "files": {
          "plan": "./cerveau/01-Projets/onboarding-edf/00-plan-recherche.md",
          "guide": "./cerveau/01-Projets/onboarding-edf/02-guide-entretien.md",
          "notes_folder": "./cerveau/01-Projets/onboarding-edf/03-entretiens",
          "synthese": "./cerveau/01-Projets/onboarding-edf/04-synthese.md",
          "insights_folder": "./cerveau/01-Projets/onboarding-edf/05-insights",
          "rapport": "./cerveau/01-Projets/onboarding-edf/06-rapport-final.md"
        }
      },

      "interviews": [
        {
          "number": 1,
          "participant": "#001",
          "date": "2025-04-17",
          "status": "done",
          "note_path": "./cerveau/01-Projets/onboarding-edf/03-entretiens/E01 · #001.md"
        },
        {
          "number": 2,
          "participant": "#002",
          "date": "2025-04-19",
          "status": "done",
          "note_path": "./cerveau/01-Projets/onboarding-edf/03-entretiens/E02 · #002.md"
        },
        {
          "number": 3,
          "participant": null,
          "date": null,
          "status": "planned",
          "note_path": null
        }
      ],

      "plan": {
        "phase_current": "terrain",
        "phases_done": ["init", "preparation"],
        "next_action": "Attendre entretien #3",
        "estimated_end": "2025-05-01"
      },

      "human_tasks": {
        "current": {
          "id": 3,
          "title": "Mener l'entretien #3",
          "status": "pending",
          "emitted_at": "2025-04-19T14:00:00",
          "resume_phrase": "entretien 3 fait, voici les notes"
        },
        "history": [
          {
            "id": 1,
            "title": "Valider le plan de recherche",
            "status": "done",
            "completed_at": "2025-04-15T16:00:00"
          },
          {
            "id": 2,
            "title": "Recruter les participants",
            "status": "done",
            "completed_at": "2025-04-16T10:00:00"
          }
        ]
      }
    }
  ]
}
```

## Règles de mise à jour

| Événement | Champs à mettre à jour |
|-----------|----------------------|
| Nouveau projet | Ajouter entrée dans `projects[]`, `active_project` |
| Entretien reçu | `interviews_done++`, `interviews[N].status = "done"` |
| Phase terminée | `phases_done[]`, `phase_current`, `next_action` |
| Human Task émis | `human_tasks.current` |
| Human Task complété | Déplacer vers `human_tasks.history`, vider `current` |
| Livrable écrit | Mettre à jour le chemin correspondant dans `vault.files` |
| Choix Phase R (Phase 0) | `secondary_research.choice`, `.recommended`, `.status` |
| Source ajoutée au registre (Phase R) | `secondary_research.sources_retained` / `_excluded` |
| Séance de test reçue | `usability_test.sessions_done++`, `sessions[N].status = "done"` |
| Hypothèse tranchée | `hypotheses[N].status` |
| Décision prise en restitution | Ajouter dans `decisions[]` |

## Statuts projet possibles
- `cadrage` → Phase 0 en cours
- `recherche-secondaire` → Phase R en cours (seulement si le pilote l'a choisie)
- `preparation` → Phase 1, S1 ou T1 en cours
- `terrain` → Phase 2 ou T2 en cours, questionnaire en diffusion
- `analyse` → Phase 3, S2, T3 ou E1 en cours
- `termine` → Phase 4, S3, T4 ou E2 complète

## Valeurs de `plan.phase_current` et `phases_done`

`init` · `cadrage` · `R` · `S1` · `S2` · `S3` · `preparation` · `terrain` ·
`analyse` · `rapport` · `T1` · `T2` · `T3` · `T4` · `E1` · `E2` · `termine`.

Une Phase R sautée n'apparaît **pas** dans `phases_done` :
`secondary_research.choice = "skipped"` suffit.

---

## Champs ajoutés pour le mode questionnaire

```json
{
  "research_mode": "mixed",  // "interviews_only" | "survey_only" | "mixed" | "usability_test" | "expert_review"

  "survey": {
    "status": "done",        // "pending" | "in_progress" | "done"
    "excel_path": "./cerveau/01-Projets/onboarding-edf/fichiers/onboarding-edf-questionnaire.xlsx",
    "forms_url": "https://forms.office.com/...",
    "responses_received": 47,
    "responses_target": 50,
    "recruited_for_interviews": ["#001", "#002", "#003"]
  }
}
```

Ajouter ces champs dans chaque entrée de `projects[]` selon le mode.

---

## Pipelines par mode

| `research_mode` | Pipeline |
|---|---|
| `interviews_only` | 0 → [R] → 1 → 2 → 3 → 4 |
| `survey_only` | 0 → [R] → S1 → S2 → S3 |
| `mixed` | 0 → [R] → S1 → S2 → 1 → 2 → 3 → 4 |
| `usability_test` | 0 → [R] → T1 → T2 → T3 → T4 (variante « revue experte → test » : 0 → [R] → E1 → T1 → T2 → T3 → T4) |
| `expert_review` | 0 → [R] → E1 → E2 |

`[R]` = Phase R optionnelle, selon `secondary_research.choice`.

---

## Champs ajoutés — tous modes (optionnels)

Tous les champs ci-dessous sont **optionnels** : un projet créé avant leur
introduction (comme Eclipse) reste valide sans eux. Un projet sans
`secondary_research` est lu comme « Phase R non proposée » ; ECHO n'invente
pas de valeur rétroactive.

```json
{
  "secondary_research": {
    "choice": "express",          // "full" | "express" | "skipped" — choix du pilote en Phase 0
    "recommended": "express",     // recommandation d'ECHO en Phase 0 (même valeurs)
    "status": "done",             // "pending" | "in_progress" | "done" | "skipped"
    "access": "web",              // "web" | "documents_fournis"
    "sources_retained": 8,
    "sources_excluded": 3,
    "path": "./cerveau/01-Projets/onboarding-edf/01-recherche-secondaire.md",
    "last_consulted": "2026-12-18",
    "knowledge_created": ["./cerveau/03-Connaissances/N006 · ….md"]
  },

  "hypotheses": [
    {
      "id": "H1",
      "statement": "Nous croyons que … Nous le saurons quand …",
      "risk": 5,                  // 1-5 : coût si l'hypothèse est fausse
      "certainty": "faible",      // "faible" | "moyenne" | "forte"
      "priority": 1,
      "status": "a-tester"        // "a-tester" | "en-test" | "confirmee" | "infirmee" | "non-tranchee" | "hors-etude"
    }
  ],

  "decisions": [
    { "id": "D-01", "date": "2026-12-20", "decision": "…", "source": "I02", "method": "matrice effort/impact" }
  ]
}
```

Règles :
- `secondary_research.choice` est **toujours** demandé en Phase 0 et affiché
  dans le dashboard (« Recherche secondaire : express · faite · 8 sources »).
- `choice = "skipped"` → `status = "skipped"`, aucun chemin. Si le pilote la
  demande plus tard, **avant le terrain** : `choice` passe à `full` ou
  `express`, `status` à `pending`, et la Phase R s'insère avant la phase de
  préparation. Après le début du terrain, refuser en VOIX 1 et proposer de
  noter la lacune.
- `access = "documents_fournis"` quand un outil web est indisponible ou refusé.

---

## Champs ajoutés pour le mode test d'utilisabilité

```json
{
  "research_mode": "usability_test",
  "usability_test": {
    "variant": "complet",         // "complet" | "leger"
    "format": "modere_distance",  // "modere_presentiel" | "modere_distance" | "non_modere"
    "type": "formatif",           // "formatif" | "sommatif"
    "expert_review_first": false, // true si une revue experte (E1) a précédé
    "prototype_version": "v3 figée le 2026-12-10",
    "tasks": [
      { "id": "T1", "name": "Estimer sa facture", "success_criterion": "Montant mensuel affiché" }
    ],
    "sessions_planned": 5,
    "sessions_done": 2,
    "sessions": [
      { "number": 1, "participant": "#001", "date": "2026-12-12", "status": "done",
        "note_path": "./cerveau/01-Projets/simulateur/03-tests/T01 · #001.md" }
    ],
    "sus_median": null,
    "problems": { "total": 0, "severity_4": 0, "severity_3": 0 }
  }
}
```

## Champs ajoutés pour le mode revue experte

```json
{
  "research_mode": "expert_review",
  "expert_review": {
    "status": "done",             // "pending" | "in_progress" | "done"
    "inputs": "captures",         // "captures" | "url_publique" | "description" | "maquette"
    "url": null,                  // URL publique fournie par le pilote, sinon null
    "referential": "bastien-scapin", // "bastien-scapin" | "nielsen"
    "findings": { "total": 12, "P0": 1, "P1": 3, "P2": 5, "P3": 3 },
    "path": "./cerveau/01-Projets/espace-client/02-revue-experte.md",
    "followed_by_test": true
  }
}
```

## Chemins de livrables ajoutés dans `vault.files`

```json
{
  "recherche_secondaire": "./cerveau/01-Projets/[projet]/01-recherche-secondaire.md",
  "protocole_test": "./cerveau/01-Projets/[projet]/02-protocole-test.md",
  "tests_folder": "./cerveau/01-Projets/[projet]/03-tests",
  "revue_experte": "./cerveau/01-Projets/[projet]/02-revue-experte.md"
}
```

---

## Règle sur les chemins

Tous les chemins sont **relatifs au dossier de l'agent** et commencent par `./`.
Jamais de `../`, jamais de chemin absolu : l'agent ne sort pas de son dossier,
et le vault doit rester déplaçable d'un poste à l'autre sans rien casser.
