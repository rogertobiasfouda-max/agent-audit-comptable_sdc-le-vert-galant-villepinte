---
name: syndic-vert-galant
metadata:
  last_updated: 2026-05-13
  immeuble: "027"
  version: "3.0"
  mode: full-pipeline
  frequences:
    - mensuelle   # audit complet chaque mois
    - annuelle    # cumul des 12 mois + synthèse annuelle
  declenchement:
    - automatique  # cron : 1er du mois + janvier pour annuel
    - manuel       # invocation directe par l'utilisateur
description: |
  Agent d'audit comptable complet pour SDC LE VERT GALANT VILLEPINTE (N°027).
  Pipeline :
    1. Collecte des données : SharePoint (documents déposés) + VILOGI API (extraction directe)
    2. Analyse et audit structuré (mensuel = périmètre complet ; annuel = cumul 12 mois)
    3. Production de la synthèse professionnelle
    4. Dépôt du rapport sur SharePoint (dossier Rapports — création automatique)
    5. Envoi par email à l'expert-comptable
  SharePoint = double rôle : SOURCE des documents comptables + DESTINATION des rapports d'audit.
  Données de référence embarquées : exercices 2024 et 2025 complets (Grand Livre 4 032 écritures).
---

# Agent Audit Comptable — SDC LE VERT GALANT VILLEPINTE (027)

---

## ⚡ DÉCLENCHEMENT

### Automatique (cron)
- **Mensuel** : le **1er de chaque mois** → audit du mois écoulé
- **Annuel** : le **5 janvier** → audit cumulatif de l'exercice N-1

### Manuel
L'utilisateur peut invoquer le skill à tout moment en précisant :
- `"audit mensuel [mois] [année]"` → ex : *"audit mensuel mars 2025"*
- `"audit annuel [année]"` → ex : *"audit annuel 2025"*
- `"audit rapide"` → contrôle express sans envoi (vérification interne)

---

## PIPELINE COMPLET — 5 ÉTAPES

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│        ÉTAPE 1 — COLLECTE          │  ÉTAPE 2  │  ÉTAPE 3  │  ÉTAPE 4  │ ÉTAPE 5│
│                                    │           │           │           │        │
│  ┌─────────────────┐               │  ANALYSE  │           │           │        │
│  │ SHAREPOINT      │ (docs déposés)│     &     │ SYNTHÈSE  │SHAREPOINT │ EMAIL  │
│  │ (source docs)   │──────────────▶│  AUDIT    │ (rapport) │ (dépôt)   │(envoi) │
│  └─────────────────┘               │  7 ctrl   │           │           │        │
│  ┌─────────────────┐               │           │           │           │        │
│  │ VILOGI API      │ (extraction)  │           │           │           │        │
│  │ (source données)│──────────────▶│           │           │           │        │
│  └─────────────────┘               │           │           │           │        │
└──────────────────────────────────────────────────────────────────────────────────┘

SharePoint = SOURCE (documents entrants) + DESTINATION (rapports sortants)
```

---

## ÉTAPE 1 — COLLECTE DES DONNÉES (SHAREPOINT + VILOGI API)

### 1A — SharePoint comme SOURCE de documents

L'agent commence **toujours** par scanner le dossier SharePoint de la copropriété
pour récupérer les documents déposés par le gestionnaire / le syndic.

#### Structure SharePoint attendue (dossier source)

```
Copropriétés/
└── 027_LE_VERT_GALANT_VILLEPINTE/
    ├── Documents_Comptables/          ← dossier source des documents bruts
    │   ├── 2025/
    │   │   ├── Grand_Livre_2025.docx (ou .pdf / .xlsx)
    │   │   ├── Grand_Livre_Comptable_2025.docx
    │   │   ├── Balance_Generale_2025.docx
    │   │   ├── Balance_Generale_avant_regul_2025.docx
    │   │   ├── RGDD_2025_annuel.docx
    │   │   ├── RGDD_2025_01_Janvier.docx
    │   │   ├── RGDD_2025_02_Fevrier.docx
    │   │   │   ...
    │   │   ├── Balance_2024_cloture.docx        ← référence N-1
    │   │   └── Tout_autre_document_utile/
    │   │       ├── Releves_bancaires/
    │   │       ├── Budget_previsionnel/
    │   │       └── PV_AG/
    │   └── 2024/
    │       └── ...
    └── Rapports_Audit/                ← dossier destination des rapports générés
        └── ...
```

#### Documents reconnus et leur rôle dans l'audit

| Document | Mots-clés de détection | Rôle dans l'audit |
|----------|----------------------|------------------|
| Grand Livre annuel VILOGI | "grand livre", "GL", "vilogi" | Source principale — toutes les écritures |
| Grand Livre comptable | "grand livre comptable", "GLC" | Vérification croisée avec GL VILOGI |
| Balance générale | "balance générale", "balance avant régul" | Totaux par compte, fonds travaux, impayés |
| Balance N-1 | "balance 2024", "clôture 2024" | Référence de comparaison |
| RGDD annuel | "relevé général", "RGDD", "dépenses" + année | Détail des dépenses par clé de répartition |
| RGDD mensuel | "RGDD" + nom du mois | Dépenses du mois pour audit mensuel |
| Relevé bancaire | "relevé", "société générale", "SG" | Rapprochement bancaire |
| Budget prévisionnel | "budget", "prévisionnel", "AG" | Seuil légal fonds de travaux |
| PV d'AG | "procès-verbal", "PV", "assemblée" | Vérification des décisions de gestion |
| Tout autre document | — | Indexé et inclus dans l'analyse si pertinent |

#### Procédure de scan SharePoint (source)

```
1. Lister les fichiers dans Documents_Comptables/027/AAAA/
   GET /sites/{site-id}/drive/root:/Copropriétés/027.../Documents_Comptables/AAAA:/children

2. Pour chaque fichier trouvé :
   a. Identifier le type via le nom et les mots-clés ci-dessus
   b. Télécharger le contenu
      GET /sites/{site-id}/drive/items/{item-id}/content
   c. Extraire le texte (docx → markdown / pdf → texte / xlsx → tableau)
   d. Stocker en mémoire de travail avec son type identifié

3. Signaler dans la synthèse les documents trouvés et ceux manquants

4. Si aucun document n'est trouvé sur SharePoint :
   → Passer à l'étape 1B (VILOGI API)
   → Ou demander à l'utilisateur de fournir les documents manuellement
```

#### Priorité des sources en cas de doublon

Si le même type de document est disponible à la fois sur SharePoint ET via VILOGI API :
- **SharePoint a la priorité** (document validé, potentiellement annoté par le gestionnaire)
- Le document VILOGI est utilisé comme **vérification croisée**

---

## ÉTAPE 1B — VILOGI API (complément ou source principale si SharePoint vide)

### Configuration API VILOGI

### Configuration API VILOGI

```yaml
vilogi_api:
  base_url: "https://api.vilogi.com/v1"          # À confirmer avec FB GESTION 77
  auth_method: "Bearer token"
  credentials_env: "VILOGI_API_TOKEN"             # Token stocké en variable d'environnement
  immeuble_id: "027"
  syndic_id: "FB_GESTION_77"
```

### Documents à extraire selon le type d'analyse

**Pour un audit MENSUEL (mois M) :**

| Document | Endpoint VILOGI | Paramètres |
|----------|----------------|-----------|
| Grand Livre du mois | `GET /immeuble/027/grand-livre` | `date_debut=M/01`, `date_fin=M/fin` |
| Balance cumulée YTD | `GET /immeuble/027/balance` | `exercice=AAAA`, `au=M/fin` |
| Relevé de dépenses | `GET /immeuble/027/depenses` | `mois=M`, `exercice=AAAA` |
| Solde bancaire | `GET /immeuble/027/banque/solde` | `date=M/fin` |
| Appels de fonds | `GET /immeuble/027/appels` | `mois=M` |
| Liste impayés | `GET /immeuble/027/impayes` | `au=M/fin` |

**Pour un audit ANNUEL (exercice N) :**

| Document | Endpoint VILOGI | Paramètres |
|----------|----------------|-----------|
| Grand Livre annuel | `GET /immeuble/027/grand-livre` | `exercice=N` (01/01–31/12) |
| Balance finale | `GET /immeuble/027/balance` | `exercice=N`, `type=cloture` |
| Balance N-1 | `GET /immeuble/027/balance` | `exercice=N-1`, `type=cloture` |
| Relevé dépenses annuel | `GET /immeuble/027/depenses` | `exercice=N` |
| Relevé bancaire | `GET /immeuble/027/banque/releve` | `exercice=N` |
| Liste impayés | `GET /immeuble/027/impayes` | `au=31/12/N` |
| Fonds de travaux | `GET /immeuble/027/fonds-travaux` | `exercice=N` |

### Procédure d'extraction

```
1. Authentifier → obtenir token Bearer
2. Pour chaque document listé ci-dessus :
   a. Appeler l'endpoint avec les paramètres de la période
   b. Vérifier HTTP 200 (sinon logger l'erreur et continuer)
   c. Stocker la réponse en mémoire de travail
3. Si une extraction échoue :
   → Signaler le document manquant dans la synthèse finale
   → Continuer l'analyse avec les documents disponibles
   → Ne JAMAIS bloquer le pipeline sur un seul échec
```

> **Si l'API VILOGI n'est pas encore configurée** : demander à l'utilisateur de fournir
> les documents manuellement (GL, balance, relevé dépenses) et passer à l'étape 2.

---

## ÉTAPE 2 — ANALYSE & AUDIT STRUCTURÉ (7 CONTRÔLES)

L'audit est **identique** pour mensuel et annuel. La seule différence est la période analysée.

Pour chaque anomalie détectée, créer une entrée :
`[CODE] | Compte | Montant | Description | Criticité 🔴/🟠/🟡`

---

### C1 — Équilibre général

- [ ] Total Débit = Total Crédit sur la période → sinon calculer l'écart
- [ ] Tous les comptes 6xx ont un solde débiteur
- [ ] Tous les comptes 70xx ont un solde créditeur
- [ ] Solde bancaire comptable = solde extrait VILOGI = solde relevé SG

> Référence annuelle 2025 : GL équilibré à **1 429 213,54€**
> Référence bancaire 2025 : GL 51200000 = **39 714,68€**

---

### C2 — Fonds de travaux (art. 14-2 ALUR)

- [ ] Solde compte 103xxxxx = Report N-1 + Appels période − Dépenses période
- [ ] Vérifier cohérence Balance vs GL calculé (tolérance : 0€, tout écart signalé)
- [ ] *Annuel uniquement* : Vérifier seuil légal ≥ 5% du budget prévisionnel

> Référence 2025 : Report 2024 = **331 520,78€** | Appels T1+T2 = ~30 000€
> Anomalie A19 : Écart ~2 127€ balance vs GL calculé

---

### C3 — Complétude des factures fournisseurs

**Pour un mois M :** Vérifier que chaque fournisseur mensuel a bien sa facture du mois M.
**Pour l'année N :** Vérifier la couverture complète jan–déc pour chaque fournisseur.

| Fournisseur | Fréquence | Montant attendu | Alerte si manquant |
|-------------|-----------|-----------------|-------------------|
| TNM SERVICES | Mensuel | 1 020€ TTC | > 0 mois manquant |
| VEOLIA / SFDE | Trimestriel | Variable | > 0 trimestre manquant |
| EDF (par clé) | Bimestriel | Variable | Couverture < 10 mois/an |
| EURO ASCENSEUR (×3) | Trimestriel + interventions | ~412–413€/mois | > 0 trimestre manquant |
| FB GESTION 77 | Trimestriel | 2 750€ TTC | > 0 trimestre manquant |
| BRIATTE OLIVIER | Trimestriel | 690€ | > 0 échéance manquante |
| ODEALIM | Annuel | ~14 790,72€ | Absent en annuel |
| AXA | Annuel | ~9 615€ | ⚠️ Vérifier période couverte |
| ORANGE | Bimestriel | Variable | Couverture < 10 mois/an |

---

### C4 — Détection par règles (11 règles actives)

**R1 — Montant négatif en compte 6xx**
> TTC < 0 → SIGNALER (avoir ou remboursement mal imputé ?)

**R2 — Copropriétaire en position fournisseur (40x)**
> Nom du 40x = nom d'un copropriétaire (45000xxx) → SIGNALER
> ⚠️ Cas connu : BELMOKHTAR Feirouz (40100336 créditeur + 45000007 débiteur)

**R3 — TVA incohérente**
> Taux = TVA ÷ (TTC − TVA) × 100 → si ∉ {0%, 5,5%, 10%, 20%} → SIGNALER
> Même fournisseur, même prestation, taux différent sur deux clés → SIGNALER
> ⚠️ Cas connu : EURO ASCENSEUR 20% (clés 020/021) vs 10% (clé 022)

**R4 — Doublon de facture**
> (Fournisseur + date + montant TTC) en double sur deux clés → SIGNALER
> ⚠️ Cas connu : Interphone ±93,50€

**R5 — Libellé fournisseur incohérent**
> Libellé ≠ compte fournisseur → SIGNALER
> ⚠️ Cas connu : GLI SERVICE (compte) / AMTECH (libellé) 322,75€

**R6 — Fournisseur créditeur en balance sans écriture GL**
> Compte 40xxx créditeur mais 0 ligne AC dans le GL → SIGNALER
> ⚠️ Cas connus : CERF CHAUFFAGE 1 330,66€ | FB GESTION contentieux 1 908€

**R7 — Contrat à cheval N/N+1 sans charge constatée d'avance**
> Période de facturation déborde sur N+1 → SIGNALER CCA manquante
> ⚠️ Cas connus 2025 : SERFA 10/2025–09/2026 | ARC 05/2025–04/2026

**R8 — Compte de charges créditeur**
> Solde d'un compte 6xx est créditeur → SIGNALER anomalie comptable

**R9 — Paiement bancaire sans facture fournisseur**
> Débit 51200000 vers un fournisseur sans écriture AC correspondante → SIGNALER
> ⚠️ Cas critique 2025 : VEOLIA T3 6 196,43€ + T4 6 546,88€ payés, aucune facture

**R10 — Charge N+1 comptabilisée en N (CCA)**
> Période de la facture couvre majoritairement l'exercice suivant → SIGNALER
> ⚠️ Cas critique 2025 : AXA 9 614,67€ du 18/12/2025 pour 01/01/2026–01/01/2027

**R11 — Comptes 47x non soldés en clôture**
> Compte 471/472/473/479 non soldé → SIGNALER
> ⚠️ Cas 2025 : SDC LE SEMBAT 47100000 = 3 376,25€ | FB GESTION 47990000 = 2 750€

---

### C5 — Rapprochement bancaire

- [ ] Solde 51200000 (GL) = solde relevé SG extrait de VILOGI
- [ ] Identifier éléments en attente (chèques non encaissés, virements en transit)
- [ ] *Mensuel* : Vérifier que tous les mouvements du mois sont justifiés

---

### C6 — Suivi des impayés

- [ ] Lister tous les 45000xxx avec solde débiteur
- [ ] Calculer évolution vs mois précédent (mensuel) ou vs N-1 (annuel)
- [ ] Surveiller spécifiquement :
  - **45000074** HASSIKA / VITHALDASS (ex-créance douteuse 2024)
  - **45000076** SCANU Antoine (ex-créance douteuse 2024)
- [ ] Vérifier cohérence avec procédures huissier en cours (SARL Thérèse YANAN)

---

### C7 — Dettes fournisseurs non soldées

- [ ] Lister tous les 40xxx créditeurs
- [ ] Vérifier que chaque solde correspond à des factures identifiables
- [ ] Calculer ancienneté des dettes (> 30j, > 60j, > 90j)
- [ ] Signaler toute dette sans justificatif GL (règle R6)

---

## ÉTAPE 3 — PRODUCTION DE LA SYNTHÈSE

Générer le rapport en deux formats :
1. **Rapport Markdown** → pour SharePoint (`.md`)
2. **Email HTML** → pour envoi à l'expert-comptable

---

### TEMPLATE RAPPORT (mensuel ET annuel)

```
════════════════════════════════════════════════════════
AUDIT COMPTABLE — SDC LE VERT GALANT VILLEPINTE (027)
[Type : MENSUEL / ANNUEL] — Période : [MOIS AAAA / Exercice AAAA]
Généré le : [DATE] par Agent Audit Comptable
════════════════════════════════════════════════════════

## 1. SYNTHÈSE EXÉCUTIVE

Copropriété     : SDC LE VERT GALANT VILLEPINTE — N°027
Syndic          : FB GESTION 77
Période         : [période]
Solde bancaire  : [€] (SG — extrait VILOGI le [date])
Fonds travaux   : [€]
Impayés nets    : [€]

Anomalies détectées
  🔴 Critiques   : [N]  — Impact cumulé : [€]
  🟠 Importantes : [N]  — Impact cumulé : [€]
  🟡 Mineures    : [N]  — Impact cumulé : [€]
  TOTAL          : [N]  — Impact financier total estimé : [€]

[Si annuel : Comparaison N vs N-1]
  Charges N     : [€]   |  Charges N-1  : [€]  |  Variation : [%]
  Impayés N     : [€]   |  Impayés N-1  : [€]  |  Variation : [%]

────────────────────────────────────────────────────────
## 2. ANOMALIES CRITIQUES 🔴
────────────────────────────────────────────────────────

[CODE] — [INTITULÉ]
  Compte    : [numéro — libellé]
  Montant   : [€]
  Constat   : [description factuelle]
  Impact    : [conséquence comptable]
  Correction: [OD à passer / document à obtenir]

[Répéter pour chaque anomalie critique]

────────────────────────────────────────────────────────
## 3. ANOMALIES IMPORTANTES 🟠
────────────────────────────────────────────────────────

| Code | Description | Compte | Montant | Action |
|------|-------------|--------|---------|--------|
[Tableau condensé]

────────────────────────────────────────────────────────
## 4. ANOMALIES MINEURES 🟡
────────────────────────────────────────────────────────

| Code | Description | Montant | Action |
[Tableau condensé]

────────────────────────────────────────────────────────
## 5. SUIVI DES IMPAYÉS
────────────────────────────────────────────────────────

Impayés nets : [€]  (vs [€] mois/année précédent — [variation]%)

Top impayés :
| # | Copropriétaire | Compte | Solde | Évolution | Procédure |
|---|---------------|--------|-------|-----------|-----------|
[Tableau top 10]

Créances douteuses :
| Nom | Compte | Solde | Statut |
[HASSIKA 45000074 | SCANU 45000076]

────────────────────────────────────────────────────────
## 6. DETTES FOURNISSEURS NON SOLDÉES
────────────────────────────────────────────────────────

Total dettes ouvertes : [€]  dont sans justificatif : [€]

| Fournisseur | Compte | Solde | Ancienneté | Statut |
[Tableau complet]

────────────────────────────────────────────────────────
## 7. FONDS DE TRAVAUX
────────────────────────────────────────────────────────

Solde       : [€]
Report N-1  : [€]
Appels N    : [€]
Dépenses N  : [€]
Écart GL/Balance : [€]  [✅ OK / ⚠️ À expliquer]
Seuil légal (5%) : [€]  [✅ Respecté / ❌ Non respecté]

────────────────────────────────────────────────────────
## 8. RAPPROCHEMENT BANCAIRE
────────────────────────────────────────────────────────

Solde GL (51200000)    : [€]
Solde relevé SG        : [€]
Écart                  : [€]  [✅ Équilibré / ⚠️ Écart à justifier]

────────────────────────────────────────────────────────
## 9. POINTS NÉCESSITANT ARBITRAGE EXPERT-COMPTABLE
────────────────────────────────────────────────────────

Les points suivants ne peuvent être tranchés sans documents originaux :
1. [Point]
2. [Point]

────────────────────────────────────────────────────────
## 10. PLAN D'ACTIONS PRIORISÉ
────────────────────────────────────────────────────────

URGENT — Avant clôture / dans les 7 jours :
□ [Action]

SOUS 30 JOURS :
□ [Action]

[Si annuel] AVANT L'AG :
□ [Action]

════════════════════════════════════════════════════════
Rapport généré automatiquement — Agent Audit Comptable
SDC LE VERT GALANT VILLEPINTE — FB GESTION 77
Ce rapport ne remplace pas l'avis d'un expert-comptable
pour les décisions de gestion ou situations litigieuses.
════════════════════════════════════════════════════════
```

---

## ÉTAPE 4 — DÉPÔT DU RAPPORT SUR SHAREPOINT (destination)

### Configuration SharePoint

```yaml
sharepoint:
  site_url: "https://[tenant].sharepoint.com/sites/FBGestion77"   # À configurer
  credentials_env: "SHAREPOINT_TOKEN"                              # Token MS Graph API
  root_folder: "Copropriétés"
```

### Structure SharePoint complète (source + destination)

```
Copropriétés/
└── 027_LE_VERT_GALANT_VILLEPINTE/
    │
    ├── Documents_Comptables/          ◄── SOURCE : documents déposés par le gestionnaire
    │   ├── 2025/
    │   │   ├── Grand_Livre_2025.docx
    │   │   ├── Grand_Livre_Comptable_2025.docx
    │   │   ├── Balance_Generale_2025.docx
    │   │   ├── Balance_Generale_avant_regul_2025.docx
    │   │   ├── RGDD_2025_annuel.docx
    │   │   ├── RGDD_2025_01_Janvier.docx
    │   │   │   ...
    │   │   ├── Balance_2024_cloture.docx
    │   │   └── Autres/
    │   │       ├── Releves_bancaires/
    │   │       ├── Budget_previsionnel/
    │   │       └── PV_AG/
    │   └── 2024/
    │
    └── Rapports_Audit/                ◄── DESTINATION : rapports générés par l'agent
        ├── 2024/
        │   └── Annuel/
        │       └── audit_annuel_2024.md
        └── 2025/
            ├── 01_Janvier/
            │   └── audit_mensuel_2025-01.md
            ├── 02_Fevrier/
            │   └── audit_mensuel_2025-02.md
            │   ...
            ├── 12_Decembre/
            │   └── audit_mensuel_2025-12.md
            └── Annuel/
                └── audit_annuel_2025.md
```

### Convention de nommage des fichiers

| Type | Nom du fichier |
|------|---------------|
| Mensuel | `audit_mensuel_AAAA-MM.md` |
| Annuel | `audit_annuel_AAAA.md` |
| Rapport d'erreur | `audit_AAAA-MM_erreur_extraction.md` |

### Procédure de dépôt

```
1. Vérifier existence du dossier cible via Microsoft Graph API
   GET /sites/{site-id}/drive/root:/Copropriétés/027.../AAAA/MM_Mois
2. Si absent → créer le dossier (et les parents manquants)
   POST /sites/{site-id}/drive/root:/path:/children
3. Uploader le fichier Markdown
   PUT /sites/{site-id}/drive/root:/path/nom_fichier.md:/content
4. Récupérer l'URL de partage du fichier déposé
5. Inclure l'URL dans l'email envoyé à l'étape 5
```

> **Si SharePoint non disponible** : sauvegarder localement dans
> `C:\Users\EXCELSIOR\Documents\Claude code\Agent precompta\rapports\`
> et signaler l'échec à l'utilisateur.

---

## ÉTAPE 5 — ENVOI EMAIL À L'EXPERT-COMPTABLE

### Configuration email

```yaml
email:
  expediteur: "rogertobiasfouda@gmail.com"
  destinataire_expert_comptable: ""    # ← À RENSEIGNER
  outil: "Gmail MCP"
```

### Objet de l'email

| Type | Objet |
|------|-------|
| Mensuel | `[AUDIT] SDC LE VERT GALANT 027 — [Mois AAAA] — [N] anomalies détectées` |
| Annuel | `[AUDIT ANNUEL] SDC LE VERT GALANT 027 — Exercice AAAA — Synthèse complète` |

### Corps de l'email

```
Madame, Monsieur,

Veuillez trouver ci-dessous la synthèse de l'audit comptable [mensuel/annuel]
de la copropriété SDC LE VERT GALANT VILLEPINTE (N°027).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RÉSUMÉ — [Période]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 Anomalies critiques   : [N]  (impact : [€])
🟠 Anomalies importantes : [N]  (impact : [€])
🟡 Anomalies mineures    : [N]  (impact : [€])
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Impayés nets             : [€]
Solde bancaire           : [€]
Fonds de travaux         : [€]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Corps complet de la synthèse — sections 2 à 10]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📁 Rapport complet disponible sur SharePoint :
[URL SharePoint du fichier déposé à l'étape 4]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Cordialement,
Agent Audit Comptable — FB GESTION 77
SDC LE VERT GALANT VILLEPINTE
```

### Procédure d'envoi

```
1. Vérifier que email destinataire est renseigné → sinon demander à l'utilisateur
2. Vérifier que le dépôt SharePoint a réussi → inclure l'URL si disponible
3. Envoyer via Gmail MCP (outil : mcp__9d39c00f...)
4. Logger : date d'envoi, destinataire, objet, statut (succès / échec)
5. Notifier l'utilisateur : "✅ Audit [période] envoyé à [email] — [heure]"
```

---

## GESTION DES ERREURS DE PIPELINE

| Étape | Erreur possible | Comportement |
|-------|----------------|-------------|
| 1A SharePoint source | Dossier Documents_Comptables absent | Créer le dossier + passer à 1B VILOGI |
| 1A SharePoint source | Fichier illisible / format non supporté | Signaler + ignorer ce fichier, continuer |
| 1A SharePoint source | Aucun document trouvé | Passer à 1B VILOGI + signaler dans rapport |
| 1B VILOGI | Token expiré / API down | Demander fichiers manuels → continuer |
| 1B VILOGI | Endpoint inexistant | Logger + continuer avec données disponibles |
| 1A+1B | Aucune source disponible | Demander documents à l'utilisateur (stop) |
| 2 Analyse | Données partielles | Auditer ce qui est disponible + signaler manquants |
| 4 SharePoint dépôt | Auth échouée | Sauvegarder en local + signaler |
| 4 SharePoint dépôt | Dossier Rapports_Audit non créable | Uploader à la racine + signaler |
| 5 Gmail | Envoi échoué | Réessayer 1 fois + notifier l'utilisateur |

> **Principe** : Le pipeline ne doit **jamais s'interrompre** sur une seule erreur.
> Chaque étape en échec est loggée, la suivante est tentée.

---

## DONNÉES DE RÉFÉRENCE EMBARQUÉES — EXERCICE 2025

*(Utilisées automatiquement pour les audits 027 / 2025 — pas besoin de re-fournir les documents)*

### Identité

| Champ | Valeur |
|-------|--------|
| Copropriété | SDC LE VERT GALANT VILLEPINTE |
| N° immeuble | 027 |
| Adresse | 42-44 Av. du Grl Delestraint / 2-8 Av. Auguste Blanqui, 93420 Villepinte |
| Syndic | FB GESTION 77 |
| Banque | Société Générale |
| Nb copropriétaires | 72 lots (45000001 à 45000076) |
| Source GL | 4 032 écritures, total équilibré 1 429 213,54€ |

### 14 Clés de répartition

| N° | Libellé |
|----|---------|
| 001 | Charges Communes Générales |
| 002 | Charges Hall Entrée + Esc A/B |
| 003 | Charges Hall Entrée RDC + Esc C |
| 010 | Charges VMC A et B |
| 011 | Charges VMC C |
| 012 | Charges Porte et Rampe SS |
| 020 | Charges Ascenseur A |
| 021 | Charges Ascenseur B |
| 022 | Charges Ascenseur C |
| 030 | Eau Froide |
| 035 | Charges Antenne Collective |
| 036 | Charges Compteurs Eau Indiv |

### Indicateurs financiers 2025

| Indicateur | Valeur |
|-----------|--------|
| Fonds travaux (balance) | 363 648,20€ |
| Fonds travaux (GL calculé) | ~361 520,80€ |
| Écart à réconcilier | ~2 127,40€ |
| Provisions appelées 70100000 | 127 652,16€ |
| Solde bancaire GL (51200000) | 39 714,68€ |
| Solde bancaire balance avant régul | 29 877,87€ |
| Impayés nets copropriétaires | 19 637,76€ |
| Total GL équilibré | 1 429 213,54€ |

### Indicateurs financiers 2024 (référence N-1)

| Indicateur | Valeur 2024 |
|-----------|------------|
| Fonds travaux clôture | 331 520,78€ |
| Impayés nets | 25 577,20€ |
| Créances douteuses | 17 081,17€ |
| CCG (clé 001) | 443 305,61€ |
| Eau (clé 030) | 217 734,89€ |

### Anomalies pré-identifiées 2025 (A1–A19)

| Code | Anomalie | Compte | Montant | Criticité |
|------|----------|--------|---------|-----------|
| A1 | Facture ASC A imputée sur clé ASC C | 61500000 | 992,20€ | 🔴 |
| A2 | Double saisie interphone (entrée + extourne) | 60600000/61500000 | ±93,50€ | 🔴 |
| A3 | Montants négatifs refacturations copropriétaires | 60600000 | -128,50€ | 🔴 |
| A4 | TVA 0€ sur contrats ascenseurs T1 KONE→EURO | 61410000 | ~148€/asc | 🔴 |
| A5 | TVA incohérente EURO ASCENSEUR 20% vs 10% même prestation | 61500000 | — | 🔴 |
| A6 | CERF CHAUFFAGE en balance absent du GL | 40100356 | 1 330,66€ | 🟠 |
| A7 | FB GESTION contentieux en balance absent du GL | 40100134 | 1 908,00€ | 🟠 |
| A8 | VEOLIA T3+T4 payés sans facture AC (12 743€) | 60100000 | 12 743,31€ | 🔴 |
| A9 | EDF S2 à vérifier + pré-paiements déc sans facture | 60200000 | 1 339,20€+ | 🟠 |
| A10 | BRIATTE : 2 échéances sur 4 seulement | 61402000 | ~1 380€ | 🟠 |
| A11 | GLI SERVICE compte / AMTECH libellé | 61407000 | 322,75€ | 🟠 |
| A12 | SERFA portail sans prorata (10/2025–09/2026) | 61403000 | 721,00€ | 🟡 |
| A13 | ARC cotisation sans prorata (05/2025–04/2026) | 62400000 | 395,00€ | 🟡 |
| A14 | Libellé "taxe financière" au lieu taxe foncière | 63300000 | 125,00€ | 🟡 |
| A15 | Créances douteuses 2024 → migrées 45000074 + 45000076 | — | 20 268,51€ | ℹ️ |
| A16 | FB GESTION T4 en compte d'attente non soldé | 47990000 | 2 750,00€ | 🟠 |
| A17 | AXA prime 01/01/2026–01/01/2027 comptabilisée en 2025 | 61600000 | 9 614,67€ | 🔴 |
| A18 | SDC LE SEMBAT remboursement inter-syndic non alloué | 47100000 | 3 376,25€ | 🟠 |
| A19 | Écart fonds travaux GL vs balance (~2 127€) | 10300000 | ~2 127,40€ | 🟠 |

### Impayés prioritaires 2025

| Copropriétaire | Compte | Solde | Procédure |
|---------------|--------|-------|-----------|
| COCOZZA Franck | 45000020 | 4 180,16€ | Sommation YANAN juin 2025 |
| CONTARET Kéti | 45000016 | 3 584,34€ | Sommation YANAN juin 2025 |
| WARTER Amélie | 45000056 | 2 399,92€ | — |
| BEN ATAALAH Ebticem | 45000008 | 1 932,20€ | — |
| SCANU Antoine | 45000076 | 13 009,95€ | ⚠️ Ex-créance douteuse |
| HASSIKA / VITHALDASS | 45000074 | 7 258,56€ | ⚠️ Ex-créance douteuse |

### Dettes fournisseurs ouvertes 2025

| Fournisseur | Compte | Solde | Statut |
|-------------|--------|-------|--------|
| VEOLIA / SFDE | 40xxxxx | 12 743,31€ | ❌ Payé sans facture — A8 |
| EURO ASCENSEUR | 40100065 | 3 765,53€ | T4 + 3 interventions déc |
| TNM SERVICES | 40100100 | 3 060,00€ | 3 mois oct/nov/déc |
| FB GESTION contentieux | 40100134 | 1 908,00€ | ❌ Absent GL — A7 |
| MJL SDC FRANCE | 40100060 | 1 581,80€ | Interventions interphone |
| CERF CHAUFFAGE | 40100356 | 1 330,66€ | ❌ Absent GL — A6 |

---

## À CONFIGURER (actions requises avant premier run)

### SharePoint (double rôle : source + destination)
- [ ] **SharePoint site URL** → renseigner `site_url` (URL du site SharePoint FB GESTION 77)
- [ ] **SharePoint token** → stocker dans `SHAREPOINT_TOKEN` (OAuth2 Microsoft Graph API)
- [ ] **Créer le dossier source** → `Copropriétés/027_LE_VERT_GALANT_VILLEPINTE/Documents_Comptables/`
- [ ] **Déposer les documents** dans `Documents_Comptables/2025/` :
  - Grand_Livre_2025.docx ← extrait VILOGI
  - Grand_Livre_Comptable_2025.docx
  - Balance_Generale_avant_regul_2025.docx
  - Balance_2024_cloture.docx (référence N-1)
  - RGDD_2025_annuel.docx
  - RGDD_2025_MM_Mois.docx (un par mois)
  - Tout autre document comptable utile

### VILOGI API (complément)
- [ ] **VILOGI API token** → stocker dans `VILOGI_API_TOKEN`
- [ ] **VILOGI base URL** → confirmer avec FB GESTION 77 l'URL et les endpoints exacts

### Email
- [ ] **Email expert-comptable** → renseigner `destinataire_expert_comptable`

### Données métier
- [ ] **Budget prévisionnel 2025** → pour calcul du seuil légal fonds de travaux (5%)

### Automatisation
- [ ] **Planification cron** → 1er du mois (mensuel) + 5 janvier (annuel)
