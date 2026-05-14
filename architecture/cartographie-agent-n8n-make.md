# Cartographie Technique — Agent Audit Comptable Copropriété
## SDC LE VERT GALANT VILLEPINTE (027)
### Plateformes : N8N & Make (Integromat)

---

## VUE GLOBALE DU PIPELINE

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         TRIGGERS (déclenchement)                            │
│   ┌──────────────────┐          ┌──────────────────┐                        │
│   │  CRON SCHEDULER  │          │  WEBHOOK MANUEL  │                        │
│   │  • 1er du mois   │          │  • URL publique  │                        │
│   │  • 5 janvier     │          │  • POST JSON     │                        │
│   └────────┬─────────┘          └────────┬─────────┘                        │
│            └──────────────┬──────────────┘                                  │
└───────────────────────────┼─────────────────────────────────────────────────┘
                            ↓
┌───────────────────────────────────────────────────────────────────────────── ┐
│                    ÉTAPE 1 — COLLECTE DES DONNÉES                            │
│                                                                              │
│  ┌─────────────────────────────────┐   ┌──────────────────────────────────┐ │
│  │  1A — SHAREPOINT (source docs)  │   │  1B — VILOGI API (extraction)    │ │
│  │                                 │   │                                  │ │
│  │  • Lister fichiers dossier      │   │  • Auth Bearer token             │ │
│  │  • Télécharger chaque document  │   │  • GET Grand Livre               │ │
│  │  • Identifier le type de doc    │   │  • GET Balance                   │ │
│  │  • Extraire le texte brut       │   │  • GET Dépenses                  │ │
│  │  • Priorité si doublon avec 1B  │   │  • GET Impayés                   │ │
│  └──────────────┬──────────────────┘   └────────────────┬─────────────────┘ │
│                 └──────────────────┬───────────────────-┘                   │
│                                    ↓                                         │
│              ┌─────────────────────────────────────┐                        │
│              │  AGRÉGATEUR — Fusion des sources     │                        │
│              │  • Déduplication (SharePoint > API)  │                        │
│              │  • Vérification complétude docs      │                        │
│              │  • Rapport des sources manquantes    │                        │
│              └─────────────────────┬───────────────┘                        │
└────────────────────────────────────┼───────────────────────────────────────-┘
                                     ↓
┌────────────────────────────────────────────────────────────────────────────-─┐
│                    ÉTAPE 2 — ANALYSE & AUDIT (Claude AI)                     │
│                                                                               │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐ │
│  │ C1 Équilibre  │  │ C2 Fonds      │  │ C3 Factures   │  │ C4 Règles     │ │
│  │   général     │  │   travaux     │  │   fournisseurs│  │   R1→R11      │ │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘ │
│          │                  │                   │                  │         │
│  ┌───────┴───────┐  ┌───────┴───────┐  ┌───────┴───────┐          │         │
│  │ C5 Rapproch.  │  │ C6 Impayés    │  │ C7 Dettes     │          │         │
│  │   bancaire    │  │ copropriétaires│  │  fournisseurs │          │         │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘          │         │
│          └──────────────────┴───────────────────┴──────────────────┘         │
│                                    ↓                                          │
│              ┌─────────────────────────────────────┐                         │
│              │  CONSOLIDATION DES ANOMALIES         │                         │
│              │  • Classement 🔴🟠🟡                 │                         │
│              │  • Calcul impact financier           │                         │
│              │  • Comparaison N vs N-1              │                         │
│              └─────────────────────┬───────────────┘                         │
└────────────────────────────────────┼────────────────────────────────────────-┘
                                     ↓
┌────────────────────────────────────────────────────────────────────────────── ┐
│                    ÉTAPE 3 — SYNTHÈSE (Claude AI)                             │
│   • Génération rapport 10 sections (Markdown)                                 │
│   • Génération version email (HTML)                                           │
└────────────────────────────────────┬─────────────────────────────────────────┘
                                     ↓
              ┌──────────────────────┴──────────────────────┐
              ↓                                              ↓
┌─────────────────────────┐                    ┌────────────────────────────┐
│  ÉTAPE 4 — SHAREPOINT   │                    │  ÉTAPE 5 — EMAIL GMAIL     │
│  (dépôt rapport)        │                    │  (expert-comptable)        │
│  • Créer dossier si     │                    │  • Objet dynamique         │
│    absent               │                    │  • Corps HTML synthèse     │
│  • Upload .md           │                    │  • URL SharePoint incluse  │
│  • Récupérer URL        │──── URL ──────────▶│  • Envoi + confirmation    │
└─────────────────────────┘                    └────────────────────────────┘
              ↓                                              ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ÉTAPE 6 — NOTIFICATION & LOGS                            │
│   • Notification utilisateur (email / Slack / Teams)                        │
│   • Log d'exécution (date, durée, nb anomalies, statut chaque étape)        │
│   • Alerte si erreur critique (pipeline incomplet)                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## CARTOGRAPHIE N8N

### Vue des workflows N8N

L'agent est décomposé en **3 workflows distincts** pour la modularité et la maintenabilité.

---

### WORKFLOW 1 — ORCHESTRATEUR PRINCIPAL

```
[Schedule Trigger]──────────────────────────────────────────────────────────┐
    • Cron mensuel : 0 6 1 * *  (1er du mois à 6h00)                        │
    • Cron annuel  : 0 8 5 1 *  (5 janvier à 8h00)                          │
                                                                             │
[Webhook Trigger]                                                            │
    • Method : POST                                                          │
    • Path   : /audit-copro                                                  │
    • Body   : { "type": "mensuel|annuel", "mois": "MM", "annee": "AAAA" }  │
                                                                             │
        ↓                                                                    │
[IF Node] — Déterminer le type d'analyse                                    │
    • Condition : {{ $json.type }} == "annuel"                               │
    • True  → paramètres annuel (01/01/AAAA – 31/12/AAAA)                  │
    • False → paramètres mensuel (01/MM/AAAA – fin/MM/AAAA)                │
        ↓
[Set Node] — Initialiser les variables globales
    • immeuble_id    = "027"
    • periode_debut  = calculé selon type
    • periode_fin    = calculé selon type
    • type_audit     = "mensuel" | "annuel"
    • timestamp_run  = {{ new Date().toISOString() }}
        ↓
[Execute Workflow Node] → Appel WORKFLOW 2 (Collecte)
        ↓
[Execute Workflow Node] → Appel WORKFLOW 3 (Analyse + Synthèse)
        ↓
[Microsoft SharePoint Node] — Upload rapport
    • Operation  : Upload File
    • Site       : {{ $env.SHAREPOINT_SITE_URL }}
    • Folder     : Copropriétés/027/Rapports_Audit/{{ annee }}/{{ mois_dossier }}
    • File name  : audit_{{ type }}_{{ annee }}-{{ mois }}.md
    • Content    : {{ $json.rapport_markdown }}
        ↓
[HTTP Request Node] — Récupérer URL SharePoint du fichier
    • Method : GET (Microsoft Graph API)
    • URL    : {{ sharepoint_file_url }}/createLink
        ↓
[Gmail Node] — Envoi email expert-comptable
    • To      : {{ $env.EMAIL_EXPERT_COMPTABLE }}
    • Subject : [AUDIT {{ type | upper }}] SDC LE VERT GALANT 027 — {{ periode }} — {{ nb_anomalies }} anomalies
    • Body    : {{ $json.rapport_html }}
    • Type    : HTML
        ↓
[Slack Node] (optionnel) — Notification interne
    • Channel : #audit-copro
    • Message : ✅ Audit {{ type }} {{ periode }} terminé — {{ nb_anomalies_critiques }} critiques
        ↓
[Postgres / Airtable Node] — Log d'exécution
    • date_run, type, periode, nb_anomalies, statut, duree_ms, url_rapport
```

---

### WORKFLOW 2 — COLLECTE DES DONNÉES

```
[Execute Workflow Trigger] — Reçoit les paramètres de l'orchestrateur
        ↓
┌───────────────────────────────────────────────────┐
│              BRANCHE A — SHAREPOINT               │
│                                                   │
│  [Microsoft SharePoint Node]                      │
│      • Operation : List Folder                    │
│      • Path : Documents_Comptables/{{ annee }}/   │
│        ↓                                          │
│  [IF Node] — Des fichiers existent ?              │
│      • True  → continuer                          │
│      • False → brancher sur VILOGI uniquement     │
│        ↓                                          │
│  [Loop Over Items Node]                           │
│      Pour chaque fichier trouvé :                 │
│        ↓                                          │
│  [Microsoft SharePoint Node]                      │
│      • Operation : Download File                  │
│      • File ID  : {{ $json.id }}                  │
│        ↓                                          │
│  [Code Node] — Identifier le type de document     │
│      • Détecter : GL / Balance / RGDD / Relevé    │
│      • Extraire le texte brut (docx → string)     │
│      • Retourner : { type, contenu, nom_fichier } │
└───────────────────┬───────────────────────────────┘
                    │
┌───────────────────┴───────────────────────────────┐
│              BRANCHE B — VILOGI API               │
│                                                   │
│  [HTTP Request Node] — Auth VILOGI                │
│      • URL    : {{ $env.VILOGI_BASE_URL }}/auth   │
│      • Method : POST                              │
│      • Body   : { client_id, client_secret }      │
│      • Output : access_token                      │
│        ↓                                          │
│  [HTTP Request Node] — Grand Livre                │
│      • GET /immeuble/027/grand-livre              │
│      • Params : date_debut, date_fin              │
│        ↓                                          │
│  [HTTP Request Node] — Balance                    │
│      • GET /immeuble/027/balance                  │
│        ↓                                          │
│  [HTTP Request Node] — Dépenses                   │
│      • GET /immeuble/027/depenses                 │
│        ↓                                          │
│  [HTTP Request Node] — Impayés                    │
│      • GET /immeuble/027/impayes                  │
│        ↓                                          │
│  [HTTP Request Node] — Solde bancaire             │
│      • GET /immeuble/027/banque/solde             │
│        ↓                                          │
│  [HTTP Request Node] — Fonds de travaux           │
│      • GET /immeuble/027/fonds-travaux            │
└───────────────────┬───────────────────────────────┘
                    ↓
         [Merge Node] — Fusionner Branche A + B
             • Mode : Merge by Position
             • Priorité SharePoint si doublon
                    ↓
         [Code Node] — Agréger et valider
             • Vérifier complétude des docs
             • Signaler les manquants
             • Structurer le contexte final pour Claude
                    ↓
         [Return to Orchestrateur]
```

---

### WORKFLOW 3 — ANALYSE & SYNTHÈSE (Claude AI)

```
[Execute Workflow Trigger]
        ↓
[Anthropic Chat Model Node] — C1 Équilibre général
    • Model  : claude-opus-4-5 (ou claude-sonnet-4-5)
    • System : "Tu es expert-comptable spécialisé copropriété..."
    • Prompt : Contrôle C1 + données GL
    • Output : { anomalies_C1[], statut_equilibre }
        ↓
[Anthropic Chat Model Node] — C2 Fonds de travaux
    • Prompt : Contrôle C2 + solde 103xxxxx
    • Output : { solde_FT, ecart, alerte_seuil_legal }
        ↓
[Anthropic Chat Model Node] — C3 Complétude factures
    • Prompt : Contrôle C3 + liste fournisseurs attendus
    • Output : { factures_manquantes[], fournisseurs_ok[] }
        ↓
[Anthropic Chat Model Node] — C4 Règles R1→R11
    • Prompt : 11 règles de détection + données GL complet
    • Output : { anomalies_detectees[], codes[], montants[] }
        ↓
[Anthropic Chat Model Node] — C5 Rapprochement bancaire
    • Prompt : Contrôle C5 + soldes GL vs relevé
    • Output : { ecart_bancaire, elements_en_attente[] }
        ↓
[Anthropic Chat Model Node] — C6 Impayés
    • Prompt : Contrôle C6 + liste 45000xxx
    • Output : { impayes_liste[], evolution_vs_N1, alertes[] }
        ↓
[Anthropic Chat Model Node] — C7 Dettes fournisseurs
    • Prompt : Contrôle C7 + liste 40xxx
    • Output : { dettes_liste[], sans_justificatif[], total }
        ↓
[Code Node] — Consolider toutes les anomalies
    • Fusionner C1 à C7
    • Classer par criticité 🔴🟠🟡
    • Calculer impact financier total
    • Préparer données pour synthèse
        ↓
[Anthropic Chat Model Node] — Génération synthèse finale
    • Prompt : Template 10 sections + toutes les anomalies consolidées
    • Output : { rapport_markdown, rapport_html, resume_executif }
        ↓
[Return to Orchestrateur]
```

---

### WORKFLOW 4 — GESTION DES ERREURS (Error Handler)

```
[Error Trigger Node] — Capte toute erreur des 3 workflows
        ↓
[Switch Node] — Identifier l'étape en erreur
    • Étape 1A SharePoint source → fallback VILOGI uniquement
    • Étape 1B VILOGI           → continuer avec docs SharePoint
    • Étape 1A+1B               → demander docs manuels → STOP
    • Étape 2 Claude            → retry 1 fois (30s) → STOP si échec
    • Étape 4 SharePoint dépôt  → sauvegarder local → continuer email
    • Étape 5 Gmail             → retry 1 fois → notifier utilisateur
        ↓
[Gmail Node] — Alerte erreur pipeline
    • To      : rogertobiasfouda@gmail.com
    • Subject : ⚠️ ERREUR Pipeline Audit 027 — {{ etape_erreur }}
    • Body    : Détail de l'erreur + logs
        ↓
[Postgres / Airtable Node] — Log erreur
```

---

### NOEUDS N8N NÉCESSAIRES (liste exhaustive)

| Catégorie | Nœud N8N | Usage |
|-----------|----------|-------|
| **Trigger** | Schedule Trigger | Cron mensuel + annuel |
| **Trigger** | Webhook | Déclenchement manuel |
| **Trigger** | Error Trigger | Gestion des erreurs |
| **Trigger** | Execute Workflow Trigger | Communication inter-workflows |
| **Logique** | IF | Conditions (type audit, docs présents) |
| **Logique** | Switch | Routing multi-cas (erreurs) |
| **Logique** | Set | Initialiser / transformer variables |
| **Logique** | Code (JavaScript) | Extraction texte, agrégation, calculs |
| **Logique** | Merge | Fusionner branches SharePoint + VILOGI |
| **Logique** | Loop Over Items | Itérer sur fichiers SharePoint |
| **Logique** | Execute Workflow | Appels inter-workflows |
| **IA** | Anthropic Chat Model (×8) | 7 contrôles + 1 synthèse finale |
| **IA** | AI Agent (optionnel) | Mode agent autonome pour l'analyse |
| **Stockage** | Microsoft SharePoint | Lister / télécharger / uploader fichiers |
| **HTTP** | HTTP Request (×6+) | VILOGI API (auth + 6 endpoints) |
| **HTTP** | HTTP Request | Microsoft Graph API (URL partage) |
| **Email** | Gmail | Envoi synthèse expert-comptable |
| **Email** | Gmail | Alertes erreurs pipeline |
| **Notification** | Slack (optionnel) | Notifications internes |
| **Notification** | Microsoft Teams (optionnel) | Notifications internes |
| **Base de données** | Postgres / Airtable / Google Sheets | Logs d'exécution |
| **Credentials** | — | VILOGI token, SharePoint OAuth2, Gmail OAuth2 |

---

---

## CARTOGRAPHIE MAKE (Integromat)

### Vue des scénarios Make

L'agent est décomposé en **3 scénarios** interconnectés.

---

### SCÉNARIO 1 — ORCHESTRATEUR

```
[1. Schedule — Déclencheur planifié]
    • Mensuel : le 1er du mois à 06:00
    • Annuel  : le 5 janvier à 08:00
    OU
[1. Webhooks — Custom Webhook]
    • Reçoit POST : { type, mois, annee }

        ↓
[2. Tools — Set Variable]
    • Initialiser : immeuble_id, periode, type_audit, timestamp

        ↓
[3. Flow Control — Router]
    • Route 1 : type == "mensuel" → paramètres mois M
    • Route 2 : type == "annuel"  → paramètres 01-12

        ↓
[4. Scenarios — Call a Scenario] → Scénario 2 (Collecte)
    Input  : { immeuble_id, periode_debut, periode_fin, type }
    Output : { documents[], sources_manquantes[] }

        ↓
[5. Scenarios — Call a Scenario] → Scénario 3 (Analyse)
    Input  : { documents[], contexte }
    Output : { rapport_md, rapport_html, nb_anomalies, anomalies[] }

        ↓
[6. Microsoft SharePoint — Create a Folder]
    • Drive   : SharePoint site
    • Path    : Copropriétés/027/Rapports_Audit/{{ annee }}/{{ mois_dossier }}
    • Skip if exists : Yes

        ↓
[7. Microsoft SharePoint — Upload a File]
    • Folder  : (créé à l'étape 6)
    • Name    : audit_{{ type }}_{{ annee }}-{{ mois }}.md
    • Content : {{ rapport_md }}

        ↓
[8. Microsoft SharePoint — Create a Sharing Link]
    • Item ID : {{ file_id }}
    • Type    : view

        ↓
[9. Gmail — Send an Email]
    • To      : {{ EMAIL_EXPERT_COMPTABLE }}
    • Subject : [AUDIT {{ type | upper }}] SDC LE VERT GALANT 027 — {{ nb_anomalies }} anomalies
    • Content : {{ rapport_html }} + lien SharePoint
    • Type    : HTML

        ↓
[10. Gmail — Send an Email] (confirmation utilisateur)
    • To      : rogertobiasfouda@gmail.com
    • Subject : ✅ Audit {{ type }} {{ periode }} terminé
    • Content : Résumé + lien SharePoint

        ↓
[11. Google Sheets / Airtable — Add a Row] (log)
    • date_run, type, periode, nb_anomalies, statut, url_rapport
```

---

### SCÉNARIO 2 — COLLECTE DES DONNÉES

```
[1. Webhooks — Custom Webhook] (appelé par Scénario 1)

        ↓
┌──────────────────────────────────────────────────────────┐
│             BRANCHE A — SHAREPOINT (source)              │
│                                                          │
│  [2. Microsoft SharePoint — List Folder Contents]        │
│      Path : Copropriétés/027/Documents_Comptables/{{ annee }} │
│        ↓                                                 │
│  [3. Flow Control — Router]                              │
│      Route 1 : fichiers trouvés > 0                      │
│      Route 2 : aucun fichier → aller branche B seule     │
│        ↓                                                 │
│  [4. Flow Control — Iterator]                            │
│      Itérer sur chaque fichier                           │
│        ↓                                                 │
│  [5. Microsoft SharePoint — Download a File]             │
│      File ID : {{ item.id }}                             │
│        ↓                                                 │
│  [6. Tools — Set Variable]                               │
│      Identifier type : GL / Balance / RGDD / Autre       │
│      Extraire texte brut selon extension (.docx/.pdf)    │
│        ↓                                                 │
│  [7. DocParser / Adobe PDF Services] (si PDF)            │
│      Extraire texte du PDF                               │
│        ↓                                                 │
│  [8. Flow Control — Aggregator]                          │
│      Regrouper tous les docs SharePoint                  │
└────────────────────┬─────────────────────────────────────┘
                     │
┌────────────────────┴─────────────────────────────────────┐
│             BRANCHE B — VILOGI API                       │
│                                                          │
│  [9. HTTP — Make a Request] — Auth VILOGI                │
│      POST {{ VILOGI_URL }}/auth                          │
│      Body : { client_id, client_secret }                 │
│        ↓                                                 │
│  [10. HTTP — Make a Request] — Grand Livre               │
│      GET /immeuble/027/grand-livre?debut=...&fin=...     │
│        ↓                                                 │
│  [11. HTTP — Make a Request] — Balance                   │
│  [12. HTTP — Make a Request] — Dépenses                  │
│  [13. HTTP — Make a Request] — Impayés                   │
│  [14. HTTP — Make a Request] — Solde bancaire            │
│  [15. HTTP — Make a Request] — Fonds de travaux          │
│        ↓                                                 │
│  [16. Flow Control — Aggregator]                         │
│      Regrouper toutes les réponses VILOGI                │
└────────────────────┬─────────────────────────────────────┘
                     ↓
         [17. Flow Control — Array Aggregator]
             Fusionner SharePoint + VILOGI
             Priorité : SharePoint > VILOGI si doublon
                     ↓
         [18. Tools — Set Variable]
             Vérifier complétude, noter manquants
                     ↓
         [19. Webhooks — Respond to a Webhook]
             Retourner { documents[], manquants[] } au Scénario 1
```

---

### SCÉNARIO 3 — ANALYSE & SYNTHÈSE

```
[1. Webhooks — Custom Webhook]

        ↓
[2. Anthropic (Claude) — Send Message] — C1 Équilibre
    System : "Expert-comptable copropriété, plan comptable 2005..."
    User   : "Contrôle C1 — Vérifier équilibre général : {{ GL_data }}"
    Output : { anomalies_C1, statut }

        ↓
[3. Anthropic (Claude) — Send Message] — C2 Fonds travaux
[4. Anthropic (Claude) — Send Message] — C3 Factures
[5. Anthropic (Claude) — Send Message] — C4 Règles R1-R11
[6. Anthropic (Claude) — Send Message] — C5 Banque
[7. Anthropic (Claude) — Send Message] — C6 Impayés
[8. Anthropic (Claude) — Send Message] — C7 Dettes

        ↓
[9. Tools — Set Variable]
    Consolider toutes les anomalies C1→C7
    Classement 🔴🟠🟡
    Calcul impact financier total

        ↓
[10. Anthropic (Claude) — Send Message] — Synthèse finale
    System : Prompt système complet du skill syndic-vert-galant
    User   : "Génère le rapport complet 10 sections en Markdown
              puis en HTML à partir de ces anomalies : {{ anomalies }}"
    Output : { rapport_markdown, rapport_html, resume }

        ↓
[11. Webhooks — Respond to a Webhook]
    Retourner { rapport_md, rapport_html, nb_anomalies, resume }
    au Scénario 1
```

---

### SCÉNARIO 4 — GESTION DES ERREURS

```
[1. Webhooks — Custom Webhook] (erreurs renvoyées par les scénarios 1-3)

        ↓
[2. Flow Control — Router]
    • Erreur SharePoint source → déclencher collecte VILOGI seule
    • Erreur VILOGI            → continuer avec docs SharePoint
    • Erreur Claude            → retry après 30s
    • Erreur SharePoint dépôt  → sauvegarder Google Drive fallback
    • Erreur Gmail             → retry + notification utilisateur

        ↓
[3. Gmail — Send an Email] — Alerte erreur
    To      : rogertobiasfouda@gmail.com
    Subject : ⚠️ ERREUR Pipeline Audit 027 — {{ etape }}
    Body    : Détail + logs

        ↓
[4. Google Sheets — Add a Row] — Log erreur
    date, etape, message_erreur, statut_pipeline
```

---

### MODULES MAKE NÉCESSAIRES (liste exhaustive)

| Catégorie | Module Make | Usage |
|-----------|-------------|-------|
| **Trigger** | Schedule | Cron mensuel + annuel |
| **Trigger** | Webhooks — Custom Webhook | Déclenchement manuel + inter-scénarios |
| **Trigger** | Webhooks — Respond to a Webhook | Retour données inter-scénarios |
| **Logique** | Flow Control — Router | Conditions et branchements |
| **Logique** | Flow Control — Iterator | Boucle sur fichiers SharePoint |
| **Logique** | Flow Control — Array Aggregator | Fusion résultats |
| **Logique** | Flow Control — Repeater | Retry sur erreur |
| **Logique** | Tools — Set Variable | Variables et transformations |
| **Logique** | Tools — Parse JSON | Parser réponses API |
| **Logique** | Scenarios — Call a Scenario | Appels inter-scénarios |
| **IA** | Anthropic (Claude) — Send Message (×8) | 7 contrôles + 1 synthèse |
| **IA** | OpenAI — Create a Completion (backup) | Si Anthropic indisponible |
| **Stockage** | Microsoft SharePoint — List Folder Contents | Scanner docs source |
| **Stockage** | Microsoft SharePoint — Download a File | Télécharger docs |
| **Stockage** | Microsoft SharePoint — Upload a File | Déposer rapport |
| **Stockage** | Microsoft SharePoint — Create a Folder | Créer structure |
| **Stockage** | Microsoft SharePoint — Create a Sharing Link | URL rapport |
| **Stockage** | Google Drive (fallback) | Si SharePoint indisponible |
| **HTTP** | HTTP — Make a Request (×6+) | VILOGI API |
| **HTTP** | HTTP — Make a Request | Microsoft Graph API |
| **Email** | Gmail — Send an Email (×2) | Expert-comptable + utilisateur |
| **Notification** | Slack (optionnel) | Alertes internes |
| **Notification** | Microsoft Teams (optionnel) | Alertes internes |
| **Logs** | Google Sheets — Add a Row | Logs d'exécution |
| **Logs** | Airtable — Create a Record (alternatif) | Logs enrichis |
| **PDF** | DocParser / PDF.co | Extraction texte PDF si nécessaire |

---

## COMPARAISON N8N vs MAKE

| Critère | N8N | Make |
|---------|-----|------|
| **Hébergement** | Self-hosted (cloud ou serveur perso) | Cloud uniquement |
| **Coût** | Gratuit si self-hosted | Freemium (opérations limitées) |
| **Nœud Claude / Anthropic** | ✅ Natif (Anthropic Chat Model) | ✅ Module Anthropic |
| **SharePoint** | ✅ Natif | ✅ Natif |
| **Gmail** | ✅ Natif | ✅ Natif |
| **VILOGI API** | HTTP Request (manuel) | HTTP Request (manuel) |
| **Inter-workflows** | Execute Workflow | Call a Scenario |
| **Gestion erreurs** | Error Trigger dédié | Error Handler par scénario |
| **Debug / logs** | Interface N8N + logs natifs | Interface Make + logs natifs |
| **Complexité setup** | ⭐⭐⭐ (moyen-élevé) | ⭐⭐ (moyen) |
| **Limite volume données** | Élevée (self-hosted = illimité) | Dépend du plan (opérations/mois) |
| **Recommandation** | ✅ Préféré pour volume important | ✅ Plus simple pour démarrer |

---

## CREDENTIALS ET SECRETS NÉCESSAIRES

| Secret | Plateforme | Utilisé dans |
|--------|------------|-------------|
| `VILOGI_API_TOKEN` | N8N Credentials / Make Connections | Étape 1B — tous les endpoints |
| `VILOGI_BASE_URL` | Variable d'environnement | Étape 1B |
| `SHAREPOINT_OAUTH2` | N8N Credentials / Make Connections | Étapes 1A + 4 |
| `SHAREPOINT_SITE_URL` | Variable | Étapes 1A + 4 |
| `ANTHROPIC_API_KEY` | N8N Credentials / Make Connections | Étape 2 (×8 appels) |
| `GMAIL_OAUTH2` | N8N Credentials / Make Connections | Étape 5 |
| `EMAIL_EXPERT_COMPTABLE` | Variable | Étape 5 |
| `SLACK_WEBHOOK` (optionnel) | Variable | Notifications |
| `AIRTABLE_API_KEY` (optionnel) | N8N / Make | Logs |

---

## DONNÉES ÉCHANGÉES ENTRE LES ÉTAPES

### Format du paquet de données (inter-workflows/scénarios)

```json
{
  "contexte": {
    "immeuble_id": "027",
    "copropriete": "SDC LE VERT GALANT VILLEPINTE",
    "type_audit": "mensuel | annuel",
    "periode_debut": "2025-03-01",
    "periode_fin": "2025-03-31",
    "timestamp_run": "2025-04-01T06:00:00Z"
  },
  "documents": {
    "grand_livre": "..texte extrait..",
    "balance": "..texte extrait..",
    "rgdd": "..texte extrait..",
    "balance_n1": "..texte extrait..",
    "releve_bancaire": "..texte extrait..",
    "autres": ["..doc1..", "..doc2.."]
  },
  "sources_manquantes": ["budget_previsionnel", "releve_bancaire"],
  "anomalies": [
    {
      "code": "A17",
      "description": "AXA prime 2026 comptabilisée en 2025",
      "compte": "61600000",
      "montant": 9614.67,
      "criticite": "critique",
      "correction": "Extourner en CCA, rattacher à 2026"
    }
  ],
  "rapport_markdown": "# Audit...",
  "rapport_html": "<h1>Audit...</h1>",
  "resume": {
    "nb_critiques": 6,
    "nb_importantes": 7,
    "nb_mineures": 3,
    "impact_financier_total": 35842.65,
    "impayes_nets": 19637.76,
    "solde_bancaire": 39714.68,
    "fonds_travaux": 363648.20
  },
  "sharepoint_url_rapport": "https://...",
  "statut_pipeline": {
    "etape_1a_sharepoint": "ok | erreur | vide",
    "etape_1b_vilogi": "ok | erreur",
    "etape_2_audit": "ok | partiel | erreur",
    "etape_4_sharepoint_depot": "ok | erreur",
    "etape_5_email": "ok | erreur"
  }
}
```

---

## RECOMMANDATION FINALE

```
Pour démarrer rapidement    → Make (configuration plus simple, pas de serveur)
Pour usage en production    → N8N self-hosted (volume illimité, contrôle total)
Pour les deux à la fois     → N8N principal + Make en backup automatique
```

**Ordre de mise en place suggéré :**
1. Configurer les credentials (SharePoint, Gmail, Anthropic)
2. Tester VILOGI API (vérifier endpoints avec FB GESTION 77)
3. Créer la structure SharePoint (dossiers source + destination)
4. Construire Scénario/Workflow 2 (collecte) — tester avec docs 2025
5. Construire Scénario/Workflow 3 (analyse Claude) — tester avec données réelles
6. Assembler l'orchestrateur (Scénario 1)
7. Configurer les erreurs (Scénario 4)
8. Activer le cron et valider sur un premier run réel
