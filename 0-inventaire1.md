INVENTAIRE TECHNIQUE EXHAUSTIF — ODS-ENTREPRISE APRÈS LES PHASES 1 ET 2

Reconstitution documentaire des 55 photographies du rapport inventaire-technique-ods-phases-1-2.md

Note de reconstitution : le présent fichier restitue les 47 sections du rapport photographié, leurs tableaux, leurs schémas et leurs constats lisibles, dans l'ordre documentaire. Il s'agit d'une transcription structurée et reformulée, non d'une copie octet pour octet du Markdown original. Les chevauchements entre photos sont dédupliqués. Les informations absentes, coupées ou insuffisamment lisibles sont signalées ; aucune signature de méthode ni aucun contrat manquant n'est inventé. Les références aux fichiers/lignes et qualifications sont celles de l'auteur du rapport, et non le résultat d'une nouvelle inspection du dépôt d'entreprise. Les empreintes sont conservées sous forme de préfixes quand leur lecture complète n'est pas nécessaire ou certaine. Les valeurs de secrets ne sont pas reproduites.

Produit : extension VS Code organisation-development-standard (ODS-Entreprise), moteur Java, Gateway Spring Boot embarquée, bridge Python Mistral Vibe, persistance SQLite. Commit inventorié : 67d31b8 (branche feat/phase2, 14/12/2026 16:53:06 +0100). D03 activée : la Gateway embarquée bascule sur SQLite avec migration H2 automatique. Date de l'inventaire : 14/12/2026, observations runtime jusqu'à 21:50 UTC selon le rapport. Nature : inventaire factuel uniquement ; aucune correction, aucune modification du code, des configurations, ressources signées, bases de données ou processus. Le rapport est le seul livrable annoncé.

1. Objet, cadre et périmètre de l'inventaire

Le document décrit l'implémentation réelle d'ODS-Entreprise après les Phases 1 (D01–D05) et 2 (D06–D13), sur le commit 67d31b8 et dans l'instance VS Code installée. Il est destiné à un architecte sans accès direct au dépôt ; les affirmations importantes sont associées à des preuves et qualifications.

Périmètre : architecture et processus (7–14), contrats/configuration/gouvernance (15–21), outils natifs/MCP et harnais IA (22–28), SQLite (29–32), parcours et runtime (33–36), synthèses et annexes (37–47). Le rapport photographié présente une numérotation légèrement différente dans sa phrase introductive. Sont exclus : corrections détaillées (renvoi aux fiches de l'audit), évolutions fonctionnelles et réexécution des anciens prompts d'implémentation.

2. Méthode d'investigation et mécanismes de preuve

Cinq canaux non intrusifs :

Lecture statique du code source au commit 67d31b8, arbre Git propre avant et après. Les éléments cités sont annoncés comme lus dans les sources.

Inspection des artefacts disponibles dans .artifacts/ : NORMAL du 13/12, DEBUG du 14/12, datation et comparaison notamment de managed.js.

Observation runtime en lecture seule : journaux d'extension de deux installations, vibe-trace.log, stdout Gateway capturé dans les journaux, sans nouvelle instrumentation.

Inspection SQLite en lecture seule, mode=ro, compatible WAL, sans écriture, checkpoint ou maintenance.

Réutilisation contrôlée de refont/audit-phases-1-2.md : 16 fiches AUD, 383 tests PASS et aucun FAIL lors du replay précédent. Les faits repris sont identifiés comme tels.

Une classe ou propriété présente ne suffit pas à prouver son utilisation runtime. Les faits historiques sont distingués des faits actuels. Les mocks ne sont pas des preuves de bout en bout. Les données non établies sont marquées INCONNU/NON_VÉRIFIABLE. Les noms doivent être vérifiés. Anonymisation des chemins personnels, URL de gouvernance et identifiants ; aucun secret recopié.

3. Grille de qualifications

Qualification

Signification

PROUVÉ_CODE

Comportement établi par lecture du code actuel

PROUVÉ_RUNTIME

Comportement directement observé en exécution (logs, bases, sorties)

PROUVÉ_TEST

Comportement démontré par un test identifié (suite rejouée ou test existant selon le rapport)

PROUVÉ_ARTEFACT

Présence vérifiée dans un artefact compilé (VSIX/JAR)

DOCUMENTÉ_SEULEMENT

Présent uniquement en documentation, non vérifié dans le code

DÉDUIT

Déduction technique argumentée, non démontrée directement

HYPOTHÈSE

Explication restant à vérifier

NON_OBSERVÉ

Comportement non rencontré dans les traces examinées

NON_VÉRIFIABLE

Informations ou accès insuffisants

ABSENT

Absence établie après recherche suffisante

BLOQUÉ

Vérification empêchée par une contrainte identifiée

4. Identité technique de l'environnement étudié

Élément

Valeur établie

Qualification rapportée

Dépôt

bdf-ia-code-assistance, workspace Eclipse

PROUVÉ_RUNTIME

Branche

feat/phase2

PROUVÉ_RUNTIME

Commit

67d31b8, 14/12/2026 16:53:06 +0100

PROUVÉ_RUNTIME

État Git

Arbre propre au début et à la fin

PROUVÉ_RUNTIME

Version produit

0.0.1-SNAPSHOT (vscode-extension/package.json)

PROUVÉ_CODE

VSIX installé

DEBUG construit le 14/12 à 16:33, installé à 16:51, managed.js identique au dépôt, SHA-256 préfixe 390cee9f

PROUVÉ_ARTEFACT

Mode

DEBUG, flag figé au build (tools/build.py:121–144)

PROUVÉ_CODE

NORMAL candidat

.artifacts/bdf-ia-code-assistance-external-0.0.1-SNAPSHOT.vsix, 13/12 05:53, antérieur à D03 active

PROUVÉ_ARTEFACT pour la datation

VS Code

Version utilisée non relevée directement par l'inventaire, engines.vscode = ^1.95.0

NON_VÉRIFIABLE / PROUVÉ_CODE

OS

Windows, Git Bash

PROUVÉ_RUNTIME

Java

Class file v69 (Java 25) constaté pour une application générée (AUD-QUAL-01) ; version exacte du compilateur Maven non vérifiée

PROUVÉ_RUNTIME pour le symptôme

Spring Boot

4.1.2 (parent POM)

PROUVÉ_CODE

SQLite JDBC

3.53.2.1 (ods-gateway)

PROUVÉ_CODE

H2

Scope runtime, source de migration

PROUVÉ_CODE

Python

3.12.6

PROUVÉ_RUNTIME

Mistral Vibe

VIBE_VERSION = "3.0.3" (runtime_bundle.py:15)

PROUVÉ_CODE

Node/npm/TypeScript

Versions exactes non relevées, builds non rejoués dans cet inventaire

NON_VÉRIFIABLE

Fournisseur LLM

Proxy LiteLLM interne, transport API ; alias et modèle visibles dans les audits

PROUVÉ_RUNTIME

Ressources actives

Harnais v10 (24345d61…), politique v18 (b2478ec6…), clé de test local-test-only

PROUVÉ_RUNTIME

Déploiement

deployment.json généré au packaging (runtime_bundle.py:158–161)

PROUVÉ_CODE

Modules Maven : ods-contracts, ods-java-core, ods-gateway. Extension : vscode-extension/. Bridge : scripts/vibe_bridge.py et modules associés.

5. Les quatre objets étudiés : code, VSIX installé, artefacts, ressources signées

Objet

État au 14/12

Preuves rapportées

Code source

Commit 67d31b8, activation SQLite

Git

VSIX DEBUG installé

managed.js identique, D03 active, migration h2_to_sqlite/DONE vers 15:53:30 UTC, bases SQLite initialisées à 18:36 et 18:38

Artefact + runtime

Builds

DEBUG 14/12 à jour ; NORMAL 13/12 STALE ; anciens VSIX du 10/12 et 04/12

Artefacts, dates

Ressources signées

Bundle v10 + politique v18 servis et enregistrés (watermarks) ; signature test, production en attente

Runtime

Le numéro de version identique ne garantit pas l'alignement. La comparaison de contenu porte notamment sur managed.js. Le NORMAL n'a pas été réinspecté intégralement octet par octet ; son caractère obsolète s'appuie sur les dates et l'absence de reconstruction post-D03. Il convient de distinguer preuve de datation et déduction sur le contenu.

6. Référentiel documentaire examiné

Document

Emplacement / observation

Prompt Phase 2 D01–D13

refont/prompt.txt (102 446 octets selon la capture), utilisé comme référentiel, non réexécuté

Audit Phases 1–2

refont/audit-phases-1-2.md (98 139 octets, 16 fiches AUD), faits runtime repris

Suivi de mise en œuvre

refont/suivi-taches/phase2-implementation-tracking.md, phase2-final-report.md, phase2-validation.md, phase2-security-review.md, phase2-signed-resources.md, phase2-sqlite-activation.md, phase2-ui-validation.md, phase2-baseline.md, phase2-progress.md

Contrats de fichiers

refont/suivi-taches/audit-file-contracts.md

Optimisation

optimization-report.md, optimization-benchmark.md, optimization-progress.md

UI

implementation-bouton-envoi-dynamique.md, implementation-plan-execution-epingle.md

Analyse logs

refont/analyse/analyse-phase2-logs-2026-12-14.md, refont/verification-code-logs-2026-12-14.md (chemin à confirmer sur original)

Prompt Phase 1 dédié

NON TROUVÉ ; contenu reconstruit par documents de suivi

audit-architecture-actuelle.md, parcours-qualite-1112-soir.md

NON TROUVÉS dans le dépôt au moment de l'inventaire

Les affirmations historiques « SQLite actif » ou « qualification graphique validée » doivent être rapprochées des preuves du commit actuel. SQLite est resté dormant avant le correctif du 14/12.

PARTIE A — INVENTAIRE STATIQUE DE L'ARCHITECTURE

7. Architecture globale réellement implémentée

7.1 Composants réellement présents

Composant

Chemin / technologie

Responsabilité

Point d'entrée / repère

Extension VS Code

vscode-extension/, TypeScript compilé JS

Cycle de vie des processus, UI, HTTP vers Gateway, IPC vers moteur

src/extension.ts (48 lignes)

Extension Host

Node.js

Exécute extension.ts, managed.ts, gateway.ts, engine.ts, view.ts

package.json → main

WebView

media/view.js, chat.js, review.js, style.css, review.css, ods.svg

5 onglets, chat, revue de diffs

src/view.ts (2555 lignes)

Moteur Java

ods-java-core

Outils workspace, Git, processus, signatures, catalogues de prompts

EngineMain (JSON-RPC stdin/stdout, 234 lignes)

Gateway Java

ods-gateway, Spring Boot 4.1.2, Security, Flyway

Orchestration IA, persistance, quotas, audits, SSE, gouvernance

GatewayApplication

Contrats

ods-contracts

DTO / JSON-RPC / erreurs partagés

—

Bridge Python

scripts/vibe_bridge.py (2229 lignes), runtime_bundle.py, vault_secrets.py, local_analysis.py, start_gateway.py

Transport LLM, processus persistant piloté par Gateway

boucle persistante, dispatch 5 actions

Runtime Vibe

SDK mistral-vibe 3.0.3

Transport fournisseur (voir §12)

bridge

Fournisseur

LiteLLM interne

Inférence distante

HTTPS depuis bridge

SQLite

globalStorage/<extension>/<hash>/gateway.db, WAL

Jobs, réponses, audits, quotas, lectures, watermarks

Store

H2 historique

gateway.mv.db, backup de 95 240 192 octets

Source migration D03 ; plus d'écriture après migration selon observations

H2ToSqliteMigrator

Gouvernance

Java core et Gateway

Chargement/validation ressources, politique, watermark anti-replay, surveillance

SignedDocuments, HarnessBundles, PathGuard, Secrets, GovernanceMain, PolicyService, HarnessProvisioner, HarnessMonitor, HarnessStore, SessionSecurity

Ressources signées

dépôt séparé bdf-ai-harness-config ; ai-project-policy.json + .sig dans projet GitLab de gouvernance

Instructions, skills, agents, tâches, outils, politique

HarnessBundles, PolicyService

Outils natifs

NativeToolRegistry, WorkspaceTools

13 outils exposables au modèle

§22

MCP

ManagedMcpRegistry

Registre MCP

§23

Intégrations

ScanService, LocalScanner, GitLabClient, XrayGraph, RemoteHttp, LOCAL_SBOM, local_analysis.py

Qualité, sécurité, GitLab, Xray, SBOM

—

Build

tools/build.py, runtime_bundle.py, provision.py, check_harness.py

VSIX, deployment.json, vérifications

build.py

Aucun module harness séparé dans ce dépôt : le bundle est dans un dépôt Git distinct. Aucun répertoire ai-policies détecté dans le dépôt principal : la politique est un fichier signé du projet de gouvernance.

7.2 Diagramme d'architecture globale (reconstitué)

flowchart TD
  B[Bundle harnais v10 et politique v18] --> G[Gouvernance: PolicyService, SignedDocuments, HarnessMonitor]
  G -->|Ed25519, watermark| GW[Gateway Spring Boot]
  subgraph VS[VS Code]
    W[WebView 5 onglets] <-->|protocol.ts messages autorisés| E[Extension Host: extension.ts, managed.ts, gateway.ts, engine.ts, view.ts]
  end
  E <-->|HTTP REST et SSE localhost| GW
  E <-->|JSON-RPC stdin/stdout| J[Moteur Java EngineMain]
  J --> P[Workspace: fichiers, Git, processus]
  GW <-->|JSON lignes stdin/stdout| V[Bridge Python / SDK Vibe 3.0.3]
  V <-->|HTTPS API| L[Proxy LiteLLM interne]
  GW --> S[(SQLite gateway.db WAL)]
  GW -. migration .-> H[(H2 gateway.mv.db historique)]
  A[Python auxiliaire local_analysis.py, vault_secrets.py] --> GW

7.3 Diagramme des processus runtime

flowchart TD
  E[VS Code Extension Host] --> G[Gateway active PID 18992 port 61736, 18:38]
  E -. plus connectée .-> O[Gateway orpheline PID 22032 port 61406, 18:36]
  G --> V[Bridge Python persistant]
  G --> M[Moteur Java EngineMain, IPC]

Le dessin runtime du rapport rattache le moteur à la Gateway, alors que le diagramme global et engine.ts le rattachent à l'extension. Il s'agit d'une ambiguïté de représentation à ne pas transformer en preuve de parenté OS. Gateway lancée par managed.ts, port éphémère. Arrêt au rechargement non déterministe : deux ports LISTENING simultanés (AUD-PROC-01).

7.4 Diagramme de persistance

flowchart TD
  S[Gateway Store] --> K[sha256 profileId + NUL + root.uri.toString]
  K --> A[(728409e3… gateway.db: 30 jobs)]
  K --> B[(bab444c1… gateway.db: 1 job)]
  K --> C[(232b9953… gateway.db: 5 jobs)]
  H[(Backup H2 et gateway.mv.db conservés)]
  A --> T[14 tables identiques]
  B --> T
  C --> T

Trois dossiers pour un même workspace ; bases disjointes, voir §29.3 et §32. Les noms de bases sont des préfixes. La première est migrée ; les deux suivantes sont initialisées vierges. La seconde est liée à la Gateway orpheline.

7.5 Diagramme de gouvernance

flowchart TD
  B[Bundle v10] --> HB[HarnessBundles]
  P[Politique v18 signée] --> PS[PolicyService: snapshot 60 s, watermark]
  HB --> SD[SignedDocuments Ed25519]
  SD --> PS
  HP[HarnessProvisioner] --> HB
  RI[RuntimeIntegrity] --> PS
  NT[NativeToolRegistry] --> PS
  HM[HarnessMonitor cycle 60 s] --> HS[HarnessStore: revérification à chaque lecture]
  HM --> SS[SessionSecurity: 8 états]
  PS --> AU[(audit)]

7.6 Diagramme du harnais IA

flowchart LR
  U[Demande WebView] --> E[Extension Host] --> C[GatewayController] --> A[AiService boucle de tours]
  A --> B[ModelBudget: budgets et réservations]
  A --> N[NativeToolRegistry: 13 outils]
  A --> V[VibeProvider] --> P[Bridge Python] --> L[LiteLLM]
  A --> S[Store] --> DB[(SQLite)]
  A --> PC[PromptCatalog: compose, cap 65536]
  A --> CG[Completion Guard et continuations bornées]

7.7 Diagramme des interfaces graphiques

flowchart TD
  subgraph W[WebView media/view.js, chat.js, review.js]
    S[Starter]
    A[AI Chat]
    Q[Quality]
    SE[Security]
    G[Git]
    R[Revue de diffs transversale]
  end
  S --> C[Contrôleurs view.ts, review.ts, reviewView.ts]
  A --> C
  Q --> C
  SE --> C
  G --> C
  R --> C
  C -->|gateway.ts timeout 150 s| GW[Gateway]
  C -->|engine.ts 30 s ou 900 s| M[Moteur Java]

30 types de messages postMessage autorisés dans protocol.ts.

7.8 Diagramme de build et packaging

flowchart TD
  S[Sources Java Maven, TypeScript npm, Python] --> B[tools/build.py 297 lignes]
  B --> A[Compilation Maven et npm: .artifacts]
  B --> R[runtime_bundle.py:158–161: deployment.json]
  R --> RB[Runtime bundle embarqué]
  B --> V[verify_vsix:121–144: flag DEBUG figé]
  V --> P[VSIX NORMAL ou DEBUG]
  P --> I[Installation VS Code]
  B --> T[test_delivery désactivé:182 et 229]
  T --> X[Pas de test de livraison automatique]
  H[check_harness.py: BUNDLE A_externaliser] -. vérification incomplète .-> B

8. Inventaire du code Java — modules, packages et classes

Décompte annoncé : 52 fichiers/classes main, hors .artifacts/ et tests : 2 contracts, 13 core, 37 Gateway ; 26 fichiers de test. L'auteur emploie parfois « classe » pour « fichier source » ; le décompte des types internes et méthodes n'est pas fourni.

8.1 Module ods-contracts (2)

Json.java, OdsException.java (fr/bdf/ext/contracts/, d'après §38.1). Contrats/sérialisation JSON-RPC et erreurs partagés, sans logique métier selon le rapport.

8.2 Module ods-java-core (13)

Classe

Package

Lignes

Responsabilité

EngineMain

runtime

234

Point d'entrée, dispatch JSON-RPC, environ 20 méthodes outillées

WorkspaceTools

runtime

771

Lecture/écriture, offset/limit, SHA-256, recherche, proposition/application, restauration, processus, Git allowlists

GitClone

runtime

—

Clonage Git encadré

ProcessRunner

runtime

—

Exécution locale bornée

PathGuard

security

—

Résolution toRealPath, refus des traversées hors workspace

SignedDocuments

security

410

Vérification Ed25519, politique lignes 128–291

HarnessBundles

security

—

Chargement bundle signé

Secrets

security

—

Accès secrets Vault

GovernanceMain

security

—

Entrée de gouvernance

PromptCatalog

config

400

11 tâches natives, composition, cap 65 536 caractères

PromptSource

config

—

Source des prompts

StarterService

starter

—

Génération de projets

StarterOverrides

starter

—

Overrides de génération

8.3 Module ods-gateway (37 annoncées)

Classe(s)

Package

Lignes

Responsabilité

AiService

ai

1630

Boucle LLM, outils, troncatures, compaction, completion guard, boucles improductives

Store

data

897

Persistance, claims, transactions, quotas, réconciliation, maintenance

VibeProvider

ai

818

Transport bridge, pool, timeouts, mapping erreurs

GatewayController

api

695

27 endpoints REST/SSE

MistralProvider

ai

—

Provider API direct alternatif

MistralStream

ai

—

Streaming SSE fournisseur

ModelProvider

ai

—

Interface provider

ModelBudget

ai

—

Budgets contexte/sortie

ModelSelection

ai

—

Sélection modèle

NativeToolRegistry

ai

—

13 outils natifs (IMPLEMENTATIONS:18–32)

ToolCatalog

ai

—

Schémas d'outils exposés

ManagedProviderRegistry, ManagedAgentRegistry, ManagedMcpRegistry

ai

—

Registres providers/agents/MCP

JobEvents

ai

—

SSE timeout 150 s, maximum 5 flux

RuntimeIntegrity

ai

—

Vérifications intégrité runtime

ErrorHandler

api

—

Mapping erreur métier/HTTP ; 500 générique sans journalisation aux lignes 59–72

GatewayApplication

racine

38

ODS_READY sur WebServerInitializedEvent avant ApplicationRunners

Settings, ConfigurationValidator

racine

—

Configuration et validation démarrage

ContentCipher

data

—

AES-256-GCM avec AAD (gcm1:)

H2ToSqliteMigrator

data

—

Migration H2/SQLite, 12 tables

MigrationGuardFilter, FlywayDialectConfiguration

data

—

Garde migration, dialecte SQLite

LocalSessionFilter, SecurityConfiguration

auth

—

Session locale et Spring Security

PolicyService

policy

—

Politique signée, snapshot 60 s, watermark

HarnessProvisioner

harness

356

Provisionnement harnais

HarnessMonitor

harness

—

Surveillance 60 s (126–129)

HarnessStore

harness

—

Stockage, revérification à chaque lecture

SessionSecurity

harness

—

Machine à 8 états de session

ScanService, LocalAnalysisService, LocalScanner

integration

—

Analyses locales, sorties scanner DISCARD (LocalScanner:68)

GitLabClient, XrayGraph, RemoteHttp

integration

—

Intégrations distantes

Le rapport indique que DTO et quotas complètent le module. La liste visible couvre les noms ci-dessus ; elle ne permet pas de confirmer tous les 37 fichiers individuellement si les noms supplémentaires ne sont pas lisibles. Voir également §38.1.

9. Fiches des classes Java principales

9.1 AiService (ods-gateway, 1630 lignes)

Responsabilité : orchestration du job IA, création de tours, construction des requêtes, outils natifs, troncatures, continuations, compaction et completion guard. Dépendances annoncées : Store, VibeProvider, ModelBudget, NativeToolRegistry, ToolCatalog, PromptCatalog et gouvernance. Pas de champ mutable partagé par requête selon la fiche ; état porté par la base. Un job par thread worker ; transitions via Store et claims gardés/fencing.

L796–799 et L1321–1360 : détection de boucle/improductivité.

L872–899 : traitement de finish_reason=length.

L906–929 : récupération d'appels complets, appels brisés sautés.

L985–1018 : completion guard (PLAN_COMPLETION_GUARD).

L1430–1508 : compaction (CONTEXT_COMPACTED, CONTEXT_SUMMARY_TRUNCATED).

Effets : écritures llm_responses, progress_events, job, read_registry, reservation, audits ; appels VibeProvider et outils moteur.

Tests : suite Maven 179 PASS lors de l'audit de référence, non rejouée ici.

9.2 Store (897 lignes)

Accès SQLite, transactions, claims, quotas, réconciliation et maintenance. guardedClaim L206–266 : claim avec fencing ; completeTurn L362–407 : finalisation transactionnelle ; réservations L691–804 ; reconcile L810–850 ; maintenance @Scheduled L642–658 (expiration leases). Payloads llm_responses et job.result chiffrés AES-256-GCM, préfixe gcm1: constaté.

9.3 VibeProvider (818 lignes)

Dialogue avec bridge Python persistant, pool réutilisé et mapping erreurs. L662–668 : fin stdout sans ligne finale (finalLine == null), destroy(), code de sortie et frame synthétique VIBE_REQUEST_FAILED. L773–815 : mapping ; défaut L810–814 → DEPENDENCY_UNAVAILABLE, message générique « Appel Vibe échoué ; vérifier la connexion et la configuration administrée ». L788–789 : exitCode en DEBUG uniquement. stderr non capturé selon le rapport. Voir AUD-DEP-01.

9.4 GatewayController (695 lignes)

27 endpoints REST et SSE. Contrôles SecurityConfiguration, LocalSessionFilter, audits AGENT_RUN/CHAT ALLOW avant exécution.

9.5 WorkspaceTools (771 lignes)

Lecture complète/partielle, SHA-256, recherche, propositions CREATE/EDIT/REPLACE/DELETE, application, restauration, processus, Git allowlists. PathGuard.resolve utilise toRealPath. Traversées testées, symlink réel non testé. Lecture associée à readRef/empreinte dans read_registry, modification avec preuve valide. La distinction précise entre SHA et référence opaque doit être vérifiée dans le code réel : le rapport utilise parfois une notation abrégée.

9.6 EngineMain (234 lignes)

Dispatch JSON-RPC stdin/stdout, environ 20 méthodes (fichiers, recherche, Git, processus, diagnostics, catalogues). Lancé par extension à la demande ; une requête/une réponse JSON par ligne. Timeouts extension 30 s / 900 s.

10. Inventaire des méthodes Java et mécanismes approfondis

10.1 Méthode d'inventaire

Le rapport annonce un inventaire exhaustif en §38 sous forme classe/méthode/lignes/rôle pour les mécanismes D01–D13, méthodes triviales comptabilisées sans fiche individuelle. Limite de la reconstitution : les photos du §38 montrent les fichiers et 34 preuves, pas une liste exhaustive des signatures de toutes les méthodes. Aucun appelant par réflexion/annotation ne doit être considéré absent sans preuve.

10.2 Chaîne tour LLM (AiService)

GatewayController POST /turns → Store.completeTurn / claim → worker → AiService : contexte (fenêtre récente + registre) → ModelBudget → VibeProvider → réponse → détection troncature ou récupération appels → NativeToolRegistry → IPC moteur → Store → tour suivant ou terminaison (completion guard).

10.3 Chaîne troncature et récupération (D07)

finish_reason=length, contenu vide, reasoning non vide (AUD-FONC-01).

AiService L872–899 qualifie, audit MODEL_TRUNCATION_RECOVERY ou continuation selon cas.

L906–929 : appels JSON incomplets identifiés et sautés ; changes_propose coupé jamais appliqué (jobs 9d177884, 2be53be6).

Continuation bornée, audits MODEL_CONTINUATION, pas de boucle infinie observée.

Sans production utile : MODEL_RESPONSE_TRUNCATED, aucun effet écrit.

10.4 Compaction

AiService L1430–1508 : déclenchement près du budget ; audit PROMPT_CACHE_LOW (22 occurrences dans première base) ; résumé LLM, validation (CONTEXT_SUMMARY_TRUNCATED 1 fois), CONTEXT_COMPACTED 3 fois, préservation des preuves read_registry et content_available. Pas de compaction récursive du résumé selon rapport.

10.5 Registre de lecture / anti-relecture

files_read moteur → SHA-256 → référence retournée au modèle → read_registry (ref, sha256, range_start/end, content_available, provenance TOOL_RESULT, VALID/SUPERSEDED). Modification exige baseHash correspondant ; relecture évitée si contenu disponible et inchangé. SUPERSEDED constaté 8 fois dans première base, 3 fois dans base active du soir.

10.6 Persistance et concurrence

Store.guardedClaim L206–266, owner_instance + claim_generation, lease_until renouvelé par heartbeat. Maintenance L642–658 expire leases ; reconcile L810–850, audit JOB_RESUME_RECONCILED (1 occurrence dans la troisième base).

10.7 Smart Resume

POST resume:true par utilisateur → Store.reconcile → audit JOB_RESUME_RECONCILED → reprise depuis dernière réponse persistée avant effet. Job 349de5fb repris 18:45:39 UTC, SUCCEEDED 18:47:21. La section source attribue ce mécanisme à D05, alors que le cadrage d'origine le rattache principalement à D03 ; ne pas corriger silencieusement les références historiques.

10.8 Transport Vibe

VibeProvider → JSON stdin → dispatch 5 actions → SDK mistral-vibe → proxy LiteLLM → streaming lignes JSON stdout → parse VibeProvider / MistralStream / AiService. Mort du bridge : VIBE_REQUEST_FAILED puis DEPENDENCY_UNAVAILABLE.

10.9 SSE et polling

JobEvents flux /jobs/{id}/events selon notation de cette section, timeout 150 s, max 5 flux. view.ts:934–960 polling adaptatif 250 ms → 1 s, borne 900 s. 162 + 62 erreurs AuthorizationDeniedException sur dispatch ASYNC ; SecurityContext non propagé selon rapport, réponse déjà committed. Polling compense. La route exacte doit être rapprochée du tableau REST §15 (/ai/agents/{id}/events).

10.10 Sécurité Spring

SecurityConfiguration + LocalSessionFilter, session locale ; MigrationGuardFilter bloque pendant migration (MIGRATION_PENDING). Audits AGENT_RUN ALLOW et SESSION SUSPENDED enregistrés par gouvernance.

10.11 Analyses et intégrations

Sonar : ScanService → LocalScanner / local_analysis.py (DEVNULL L29/L123) → résultat chiffré ; échec LOCAL_SONAR en 16 s sans diagnostic.

Xray : XrayGraph → XRAY_REMEDIATION, 97 ALLOW dans première base.

GitLab : GitLabClient et mrReview.ts.

SBOM : LOCAL_SBOM, bom.cdx.json (104 960 octets constatés selon rapport), jobs réussis.

11. Inventaire du code Python

36 fichiers Python annoncés, hors .artifacts/ (environ 370 000 fichiers d'artefacts historiques exclus des décomptes). Qualification PROUVÉ_CODE selon l'auteur.

11.1 Fichiers applicatifs et runtime

Fichier

Lignes

Responsabilité

Lancement

scripts/vibe_bridge.py

2229

Bridge LLM, mode persistant, dispatch 5 actions, SDK mistral-vibe

Gateway / VibeProvider, stdin/stdout

tools/runtime_bundle.py

—

Runtime embarqué, VIBE_VERSION 3.0.3 L15, deployment.json L158–161

Build et import par bridge selon rapport

scripts/vault_secrets.py

175

Récupération des secrets

Bridge/scripts

scripts/local_analysis.py

262

Analyses locales, Sonar, sorties DEVNULL L29/L123

Gateway, jobs LOCAL_*

scripts/start_gateway.py

—

Lancement alternatif Gateway hors extension

Manuel/scripts

11.2 Scripts de build et vérification

Fichier

Rôle

Observation

tools/build.py (297 lignes)

Build VSIX, verify_vsix L121–144

Flag DEBUG figé ; test_delivery désactivé L182/L229

tools/provision.py

Provisionnement environnement

—

tools/check_harness.py

Vérification harnais

BUNDLE="A_externaliser", vérification incomplète sans dépôt/bundle

11.3 Dossier mecanique/

Contient copie locale de ai-project-policy.json et signature ; pas de VSIX selon vérification rapportée. Entrée de gouvernance locale.

11.4 Fonctions clés de vibe_bridge.py

Fonction / bloc

Lignes

Rôle

dispatch

1957–1993

5 actions, complétion, santé, arrêt et actions auxiliaires

openai_payload

616–624

Supprime temperature, renomme max_tokens en max_completion_tokens, force reasoning_effort="none" pour modèles gpt-6* selon le rapport

Paramètres modèle

1767–1770 ; 1803

max_tokens, défaut temperature=0.2

error_code

2082–2110

Normalisation erreurs fournisseur

Boucle persistante

2180–2228

Serveur stdin/stdout, une ligne = requête

Retries

—

429, jusqu'à 2 retries

Les signatures exactes et noms de toutes les fonctions ne figurent pas dans les captures ; le présent fichier ne les extrapole pas.

12. Bridge Python Vibe — analyse approfondie

12.1 Démarrage et cycle de vie

VibeProvider lance python vibe_bridge.py en processus enfant, environnement de déploiement transmis. Mode persistant (L2180–2228). Pool géré côté Gateway, réutilisation entre requêtes ; arrêt Gateway doit entraîner arrêt bridge. Mort inattendue : fin stdout sans ligne finale, VIBE_REQUEST_FAILED puis DEPENDENCY_UNAVAILABLE, code de sortie observable en DEBUG seul, stderr non capturé selon le rapport.

12.2 Protocole Java/Python

stdin/stdout, JSON UTF-8 délimité par lignes.

dispatch 5 actions (L1957–1993) : complétion, santé, arrêt et deux actions auxiliaires décrites comme annulation et statut ; noms littéraux complets non fournis dans les captures.

Streaming par fragments/lignes JSON, marqueur final de statut ; agrégation côté VibeProvider/MistralStream.

Pas de limite explicite du protocole par ligne relevée, taille maximale NON_VÉRIFIABLE.

Timeouts côté VibeProvider ; retries 429 côté bridge (≤2).

Action dédiée à l'annulation ; processus mort est le cas dégénéré constaté.

12.3 Mode persistant et pool

Le rapport décrit un processus persistant par Gateway et des requêtes sérialisées sur stdin. Un pool existe côté Gateway ; sa capacité exacte et son comportement sous concurrence ne sont pas établis. bridge-persistent:false dans application.yml est indiqué comme défaut ; déploiement actif en mode persistant. Chemin non persistant non observé.

12.4 Frontière Vibe : transport seul ou orchestration ?

Selon lecture du code : SDK mistral-vibe 3.0.3 assure authentification, HTTP et streaming fournisseur. Boucle de tours, outils natifs, plan, budgets, compaction, retries de troncature sont côté Java (AiService). Vibe ne connaît pas les outils natifs/registre de lectures/plan en tant qu'orchestrateur. Le bridge traduit certains paramètres (openai_payload) et normalise les erreurs/retries 429. Ce point de traduction est central pour AUD-FONC-01/AUD-PERF-01. Aucun mécanisme natif Vibe d'orchestration n'est observé dans le chemin décrit.

13. Extension VS Code — inventaire TypeScript

16 fichiers TS vscode-extension/src, 6 ressources media, 13 fichiers .cjs de test/outillage annoncés.

13.1 Manifeste package.json

Élément

Valeur

Nom

organisation-development-standard

Version

0.0.1-SNAPSHOT

Activation

onView:ods.workspace

Commandes

3 commandes enregistrées

Vue

1 conteneur WebView

engines.vscode

^1.95.0

Dépendances runtime

Aucune (selon manifeste)

Build

Compilation TS, VSIX par tools/build.py

13.2 Fichiers sources

Fichier

Lignes

Responsabilité / repères

extension.ts

48

Activation, commandes, WebView, dispose, managed.ts

managed.ts

326

Cycle Gateway, dossier sha256(profileId + NUL + URI) L196–200, JDBC L213–217, attente ODS_READY L296–301, arrêt taskkill L309–325

gateway.ts

155

Client HTTP request() L72–111, timeout 150 s, non-OK L106–107 sans debugLog

engine.ts

142

IPC JSON-RPC moteur, 30 s/900 s

view.ts

2555

Contrôleur WebView ; runChat L704–932 (max 50 pas), waitJob L934–960, tool L1133–1487

review.ts, reviewView.ts

—

Revue globale/individuelle, unifiée/côte à côte, acceptation/rejet

policy.ts

—

Politique extension, fail-closed L50–86

presentation.ts

—

5 onglets L34–40

protocol.ts

—

30 types de messages autorisés

debug.ts

—

DEBUG conditionnel, sanitize L45–54

vault.ts

—

6 variables de chiffrement NATUR_VARIABLES L17–24 (nom à vérifier sur original)

diff.ts, correction.ts, correctionPdf.ts, mrReview.ts

—

Diff, correction, PDF et revue MR

13.3 Cycle de vie

Activation à l'ouverture de la vue ; extension.ts enregistre commandes. Premier besoin Gateway : managed.ts calcule le dossier, lance Java Spring Boot avec cwd correspondant, attend ODS_READY, expose URL locale éphémère. Le moteur Java est lancé à la demande via engine.ts. Désactivation/rechargement : dispose et taskkill, arrêt non déterministe constaté (AUD-PROC-01).

13.4 Tests

Le rapport cite 9 fichiers de tests totalisant environ 104 tests (correction 4, features 35, managed 6, policy 3, protocol 5, review 11, ui.spec 23, vault 4, view 13 ; décompte reproduit tel qu'indiqué). Audit de référence : 104 Node PASS et 32 Playwright PASS. Le rapport d'inventaire ne les a pas rejoués.

14. Interfaces graphiques — cartographie complète

14.1 Onglets

Starter, AI (chat), Quality, Security, Git (presentation.ts:34–40), plus revue transversale. Aucun sixième onglet détecté selon rapport.

14.2 Fiche par onglet

Onglet

Fichiers

Contenu et actions

Starter

view.ts, media/view.js, StarterService

Formulaire/options de génération, lancement et progression

AI

view.ts:704–932, media/chat.js

Modèle/mode/tâche, streaming, outils, résultats, plan épinglé, animations ; autorisations, révocation, annulation et reprise

Quality

view.ts, LOCAL_SONAR / SONAR_REMEDIATION / LOCAL_VALIDATE

Scan, affichage issues, remédiation

Security

view.ts, LOCAL_XRAY / XRAY_REMEDIATION / LOCAL_SBOM

Analyse sécurité, SBOM, scan, remédiation et validation

Git

view.ts, mrReview.ts

Statut, MR, actions Git encadrées

Revue

review.ts, reviewView.ts, media/review.js, diff.ts

Diff global/individuel, unifié/côte à côte, acceptation/rejet, historique des lots, diff cumulé, application atomique

14.3 Chaîne utilisateur → résultat

Saisie → bouton chat.js → postMessage validé protocol.ts → view.ts/runChat → gateway.ts POST /api/v1/ai/agents/run → audit/création job 202 → waitJob (SSE/polling) → affichage → WAITING_APPROVAL le cas échéant → revue → application autorisée → SUCCEEDED/FAILED.

14.4 Comportements observés

Polling 250 ms → 1 s compense SSE dégradé. AUD-ERR-01 : échec d'appel interrompt attente côté UI alors que job non terminal côté Gateway ; reprise possible. Après annulation, aucun effet écrit au-delà du dernier point persisté selon le rapport (limite : scénarios observés). Après rechargement, Smart Resume disponible mais jobs d'une base historique différente invisibles. Qualification hôte VS Code BLOQUÉE : journaux et Playwright ne remplacent pas observation GUI réelle.

PARTIE B — CONTRATS, CONFIGURATION ET GOUVERNANCE

15. APIs de la Gateway — endpoints REST et SSE

GatewayController 695 lignes, 27 endpoints annoncés. Les captures regroupent plusieurs routes par famille, sans fournir 27 signatures littérales. Préfixe /api/v1.

15.1 Table des routes visibles

Méthode

Route

Rôle

Retour annoncé

POST

/ai/agents/run

Création job agent (CODE_GENERATION, SONAR_REMEDIATION, XRAY_REMEDIATION…)

202 + jobId

GET

/ai/agents/{id}

État job

200 JSON

POST

/ai/agents/{id}/turns

Soumission d'un tour (stacks, resume)

202

POST

/ai/agents/{id}/tool-results

Résultat d'outil, persistance, déclenchement suite

202

GET

/ai/agents/{id}/events

SSE progression

SSE 150 s

POST

/ai/agents/{id}/cancel

Annulation

200

POST

/ai/agents/{id}/resume

Smart Resume

202

POST

/ai/chat/run

Job CHAT

202

GET

/ai/chat/{id}

État chat

200

GET

/ai/models

Catalogue modèles

200

GET

/ai/policy

Politique effective

200

GET

/ai/harness/*

Prompts, skills, agents, tasks

200

POST/GET

/quality/*, /security/*, /git/*

Familles 13–20 : scans, remédiations, validations, Xray, SBOM, Git

202/200

POST/GET

/starter/*, /settings/*, /health, /metrics

Familles 21–26

200

GET

SSE divers

Notifications globales (27)

SSE

15.2 Contrats représentatifs anonymisés

Les exemples sont représentatifs, non des schémas exhaustifs.

POST /api/v1/ai/agents/run
{"kind":"CODE_GENERATION","prompt":"<demande>","model":"<alias>","mode":"<mode>","task":"<tâche>"}
202 {"jobId":"<uuid>","status":"QUEUED"}

POST /api/v1/ai/agents/{id}/tool-results
{"turnId":"<uuid>","toolCallId":"<id>","name":"files_read","result":{"readRef":"<sha256-ref>","content":"..."}}
202 {"status":"ACCEPTED","nextTurnScheduled":true}

Erreurs : ErrorHandler traduit codes métier en HTTP (DEPENDENCY_UNAVAILABLE → 503 L37, MIGRATION_PENDING, MODEL_RESPONSE_TRUNCATED…). Exception non métier → HTTP 500 INTERNAL_ERROR, correlationId UUID aléatoire, retryable=false, sans journalisation exception L59–72. Extension : gateway.ts L106–107 remonte non-OK à appelant sans debugLog. CorrelationId réponse non persisté ; audit.correlation concerne les décisions de gouvernance. Idempotence : job.request_key + payload_hash, unicité (subject, project_id, kind, request_key), tool-results par toolCallId selon rapport.

15.3 Sessions, conversations, jobs, tours

Job QUEUED → RUNNING → WAITING_APPROVAL / SUCCEEDED / FAILED / CANCELLED / EXPIRED selon transitions. POST turns ; réponse dans llm_responses RECEIVED → PROCESSED. POST tool-results puis tour suivant. SSE et progress_events (TOOL_RESULT, TOOL_ROUND, PLAN_STEP). conversation : payload, revision, expiration ; seulement 1 ligne active constatée dans la troisième base, 0 dans les autres.

16. Communications IPC

Protocole

Transport / format

Corrélation

Timeout / streaming

Erreurs

WebView ↔ Extension Host

postMessage JSON, 30 types autorisés

ID message

progression UI

types dédiés

Extension ↔ Gateway

HTTP localhost port éphémère + SSE, JSON REST

jobId, correlationId erreurs

HTTP 150 s, SSE 150 s, polling 250 ms→1 s

métier, 500 génériques

Extension ↔ moteur

stdin/stdout JSON-RPC lignes

ID RPC

30 s / 900 s, réponse unique

IPC

Gateway ↔ bridge

stdin/stdout JSON lignes, 5 actions

ID requête

timeout VibeProvider, retries 429≤2, fragments

VIBE_REQUEST_FAILED, annulation dédiée

Bridge ↔ Vibe SDK ↔ LLM

HTTPS SDK 3.0.3, JSON fournisseur

ID SDK

streaming SSE fournisseur

error_code L2082–2110

Harnais ↔ MCP

JSON-RPC MCP

ID MCP

non observé

non observé

Tests protocol, UI, Node et Maven cités par le rapport. Pas de contrats exhaustifs de toutes les communications dans les photos.

17. Fichiers de configuration

Fichier / source

Présence

Rôle

gateway.env

Jamais commité selon rapport ; gateway.env.example seul dans dépôt

Template variables

deployment.json

Généré packaging L158–161 runtime_bundle.py, embarqué

Configuration administrée et env Gateway

application.yml

ods-gateway, 86 lignes

Défauts des clés ods.*

Profils Spring

application.yml

Transport/API, persistance

pom.xml

racine + modules

Versions Maven/Boot/SQLite/H2

package.json, tsconfig

présents

Build extension

globalStorage

runtime

Bases et journaux

Config LLM

env deployment + ModelSelection

Fournisseur, modèle, plafonds

Bridge

runtime_bundle.py

Vibe 3.0.3

Quotas

quota, subject_quota, provider_quota + Store L691–804

Plafonds mensuels

Persistance

application.yml, managed.ts L213–217

JDBC SQLite actif

Sécurité

SecurityConfiguration, LocalSessionFilter, MigrationGuardFilter

Session locale, migration

Journaux

debug.ts, ODS_DEBUG

DEBUG/NORMAL

Flag DEBUG

tools/build.py L121–144

Figé au build

18. gateway.env — inventaire des variables

Aucun gateway.env réel dans le dépôt étudié. Variables effectives issues de deployment.json et injectées au lancement. Liste visible :

Variable / famille

Type

Obligatoire

Valeur / rôle

Lecteur

ODS_REQUESTED_OUTPUT_TOKENS

entier

déploiement

16384 déployé ; défaut 81920

ModelBudget, application.yml:62

ODS_SESSION_VERIFY_WAIT_MS

entier

non

3000 déployé

HarnessMonitor

Variable d'authentification Vault

secret

oui

non reproduite

vault_secrets.py

6 variables de chiffrement

secrets

oui

non reproduites

vault.ts:17–24, ContentCipher

Variables LLM (endpoint, clé API, modèle)

URI/secret

oui

masquées

bridge, ModelSelection

ODS_DEBUG / ODS_DEBUG_ENV

booléens

non

diagnostics DEBUG

Gateway

harness-scan-seconds

entier

non

cycle défaut 60 s

HarnessMonitor:126–129

ConfigurationValidator au démarrage. La liste exhaustive des noms de variables de gateway.env.example et de deployment.json n'est pas reproduite dans les captures ; l'inventaire les regroupe par familles. Ne pas considérer cette table comme suffisante pour construire le produit sans les fichiers autorisés originaux.

19. Résolution effective de la configuration

Ordre décrit : paramètres figés au build (DEBUG, deployment.json), env du processus issu de deployment.json, propriétés Spring/défauts du code, paramètres de tâche/politique signée, choix utilisateur. Ce descriptif n'est pas un algorithme général de priorité ; la résolution du plafond est un minimum, voir §26.

Élément

Documenté / code

Déploiement / artefact

Effet observé / transmission

Cap sortie

Politique 81920, défaut application.yml:62 81920

ODS_REQUESTED_OUTPUT_TOKENS=16384

Troncatures à 16384 ; propagation du cap inférée par effet et traduction de payload

thinking

off possible selon politique ; MODEL_CONFIG thinking=off journalisé

non établi

reasoning_content non vide ; transmission réelle au-delà du bridge NON_VÉRIFIABLE ; openai_payload force reasoning_effort none pour gpt-6* selon rapport

temperature

0.2 bridge L1803

—

supprimée pour cibles OpenAI-like

max_tokens

bridge L1767–1770

—

renommé max_completion_tokens

Budget contexte

ModelBudget

—

calcul Gateway

Compaction

context-compaction:false par défaut code

—

audits CONTEXT_COMPACTED x3, active sur certains parcours

Les quatre causes possibles de non-effet de thinking restent ouvertes : propagation, traduction bridge, proxy, capacités modèle. Le rapport qualifie parfois le symptôme « non honoré par backend », mais ne démontre pas à quel étage le paramètre a été perdu ou interprété.

20. ai-harness-config — ressources du harnais

Dépôt séparé bdf-ai-harness-config, structure documentée dans guide/01–03 selon rapport. Bundle v10, watermark ai-harness:ods-ai-harness, hash 24345d61…. Version active PROUVÉ_RUNTIME ; contenu intégral du dépôt séparé NON_VÉRIFIABLE.

Ressource

Consommateur

System prompts / instructions

PromptCatalog (400 lignes, 11 tâches, cap compose 65536)

Skills / agents / tasks

AiService, ModelSelection

Contrats natifs / JSON

ToolCatalog, NativeToolRegistry

Catalogue modèle, budgets, contexte

ModelBudget, ModelSelection

Completion / compaction

AiService

Manifestes / métadonnées

HarnessStore (revérification), HarnessMonitor (60 s)

Chaîne : bundle signé → HarnessBundles → SignedDocuments Ed25519 → HarnessStore (cache/revérification) → PromptCatalog/ToolCatalog → AiService. Invalidation version/watermark ou échec vérification fail-closed. Bundle v10 antérieur au correctif D03 ; aucune divergence fonctionnelle détectée sur mécanismes étudiés, sans accès intégral aux ressources.

21. ai-policies — politiques de gouvernance

Fichier signé ai-project-policy.json + .sig hébergé dans projet GitLab de gouvernance. Pas de dossier ai-policies dans le dépôt principal. Copie locale dans mecanique/. Politique v18, watermark ai-policy:<url-gitlab-gouvernance>, hash b2478ec6….

Élément

Présence rapportée

Politique projet/utilisateur

Projet signé ; pas de politique utilisateur distincte trouvée

Modes/actions/outils

Oui, audits AGENT_RUN ALLOW, CHAT ALLOW

Modèles

ModelSelection

Quotas / budgets

maxOutputTokens=81920

Restrictions Git

D12.11, branches dédiées

Autorisations/AutoApply

Revue sauf AutoApply autorisé

Signatures

Ed25519, watermark anti-replay, snapshot 60 s

Chaîne : GitLab → PolicyService → vérification Ed25519 → décisions audit → gates NativeToolRegistry/AiService. Extension policy.ts L50–86 fail-closed. Dernier snapshot valide conservé lors d'indisponibilité GitLab selon rapport. HARNESS_SYNC ALLOW 3 occurrences première base, 1 troisième.

PARTIE C — INVENTAIRE DES OUTILS ET DU HARNAIS IA

22. Outils natifs — inventaire et contrats

NativeToolRegistry.IMPLEMENTATIONS L18–32 expose 13 outils selon l'inventaire. Seulement 11 noms sont explicitement visibles :

Outil

Rôle

Implémentation annoncée

workspace_list

Liste fichiers

moteur WorkspaceTools

files_read

Lecture complète/partielle, SHA-256, readRef

moteur

search_text

Recherche texte

moteur

project_inspect

Structure/stack

moteur

project_instructions

Instructions projet

moteur

changes_propose

CREATE/EDIT/REPLACE/DELETE

moteur

plan_update

Plan d'exécution

Gateway

process_start

Processus locaux bornés

moteur

ide_diagnostics

Diagnostics IDE

moteur selon tableau

ide_symbols

Symboles IDE

moteur selon tableau

correction_explain

Explication correction

moteur selon tableau

2 complémentaires

Noms renvoyés au registre §38

Noms non disponibles dans les captures

22.2 Contrat exposé au LLM

ToolCatalog sert les schémas du bundle v10. Structure : nom, description, propriétés typées, champs obligatoires/facultatifs, contraintes et valeurs d'opération. Les 13 JSON schemas complets ne sont pas recopiés : dépôt séparé non accessible selon rapport. L'affirmation d'absence de divergence concerne les mécanismes étudiés et non une comparaison intégrale des schémas signés, source et wire.

22.3 Contrat d'exécution

LLM tool_calls → AiService normalisation → NativeToolRegistry (politique, modes/tâches/agents, audits) → IPC via engine.ts / EngineMain → WorkspaceTools + PathGuard → résultat POST tool-results → Store → tour suivant. plan_update est traité côté Gateway. Modification : WAITING_APPROVAL sauf AutoApply autorisé. Timeouts 30/900 s côté extension, bornes ProcessRunner. Pas de retry automatique d'outil annoncé ; fragments brisés sautés D07. Persistance llm_responses/progress_events et read_registry. Idempotence toolCallId et request_key. Annulation job POST cancel ; interruption fine d'un outil en cours non observée.

22.4 Contrats de gestion des fichiers

Mécanisme

Comportement rapporté

Contrôle

Lecture

offset/limit, bornes lignes/caractères

moteur

Contenu tronqué

indicateur, content_available

moteur/registre

SHA-256 / readRef / baseHash

preuve version, modification exige base valide

moteur/registre

MISSING

fichier absent, cas nommé

moteur

CREATE/EDIT/REPLACE/DELETE

contrats distincts, oldText/newText pour EDIT/REPLACE d'après tableau, refus ambiguïtés

WorkspaceTools

Normalisation

AiService avant IPC

Gateway

Référence obsolète

baseHash différent → refus

moteur + registre

planHash

empreinte du plan, mise à jour par plan_update selon formulation du rapport

Gateway

Approbation

sélection lot/individuelle

extension/Gateway

Atomicité / checkpoint / rollback

lots, checkpoint préalable, restore

moteur

Concurrence

claim_generation + baseHash

Gateway/moteur

Attention : les formulations de ce tableau simplifient les contrats. Il faut distinguer le hash du plan d'exécution du hash de proposition à appliquer, et l'opération REPLACE de EDIT. Les schémas signés exacts n'étant pas fournis, ne pas déduire leur équivalence. Anciens formats acceptés : NON_OBSERVÉ dans les logs 13–14/12.

23. Outils MCP

ManagedMcpRegistry existe. Découverte par configuration, initialisation à la demande, JSON-RPC MCP, timeouts/annulation selon rapport. Schémas découverts au runtime, hors catalogue natif signé ; exécution via registre, pas moteur Java. Aucun serveur MCP actif/configuré constaté dans traces 13–14/12, aucun appel MCP observé. Cela ne démontre pas absence de capacité. Outils effectivement observés exclusivement natifs.

24. Cycle de vie complet d'un traitement IA

Séquence rapportée, à distinguer d'une preuve de chaque ordre transactionnel :

WebView → postMessage → view.ts/runChat L704–932 → POST agents/run ou chat/run.

ModelSelection, catalogue signé et choix utilisateur.

Mode/tâche/agent, 11 tâches PromptCatalog.

PolicyService v18, audits AGENT_RUN/CHAT ALLOW.

HarnessBundles v10, revérification HarnessStore.

Contexte : fenêtre récente, registre, historique.

ToolCatalog : schémas autorisés.

ModelBudget : cap effectif 16384.

Store : création job, request_key/payload_hash, QUEUED.

Persistance job, progress_events.

VibeProvider, pool persistant, requête JSON.

Bridge SDK → LiteLLM.

Réception fragments, persistance réponse RECEIVED/PROCESSED avant effet selon D03.

Traitement réponse AiService, troncature.

Extraction tool_calls, appels brisés sautés.

NativeToolRegistry / IPC / WorkspaceTools.

POST tool-results, Store, TOOL_RESULT.

POST turns, PROMPT_APPLIED.

plan_update, PLAN_STEP, planHash.

WAITING_APPROVAL, revue acceptation/rejet.

changes.apply atomique avec checkpoint.

LOCAL_VALIDATE build/tests.

Continuation selon completion guard.

SUCCEEDED/FAILED, codes nommés.

Résultat chiffré job.result, reservation MEASURED.

Affichage final polling/SSE.

Étapes non universelles : validation/revue selon tâche ; reprise possible si attente interrompue ; EXPIRED si lease échu.

25. Construction réelle des requêtes LLM

Composition rapportée (AiService + PromptCatalog) :

System prompt du bundle selon tâche/agent.

Gouvernance/politique.

Instructions globales et technologiques (ex. stacks JAVA).

Prompts spécialisés, skills, agents, tasks.

Demande utilisateur.

Contexte projet (project_inspect, instructions).

Historique/fenêtre récente.

Résultats outils.

Plan courant.

Résumé de compaction le cas échéant.

Instructions de continuation le cas échéant.

Schémas outils.

Préfixe stable annoncé. Aux tours suivants : historique/résultats/plan renvoyés, références de lecture plutôt que tous contenus ; réutilisation des réponses persistées et résumés.

Paramètre

Configuration → Gateway

Gateway → bridge / backend

Preuve / limite

Model

ModelSelection

requête SDK

alias dans audits runtime

Temperature

défaut 0.2 L1803

supprimée openai_payload pour OpenAI-like

code

Max tokens

16384 effectif

max_tokens L1767–1770 → max_completion_tokens

code + troncatures

Context window

ModelBudget

calcul interne

code

Thinking/reasoning

thinking=off journalisé

reasoning_effort=none pour gpt-6* selon code

NON_VÉRIFIABLE au-delà bridge

Stream

oui

SDK streaming

runtime

Tool choice / parallel

selon politique/defaults

détail non fourni

code selon rapport

Stop sequences

NON_OBSERVÉ

—

—

Timeout/retry

150 s Gateway HTTP, 429≤2 bridge, D07 borné

—

code + runtime

Une configuration journalisée ne prouve pas sa transmission. Le plafond est observé par effet ; le wire complet n'est pas reproduit.

26. Raisonnement, budgets, tokens et troncatures (D07–D10)

Budget global ModelBudget, réservations en base reservation (RESERVED/MEASURED), par job/tour.

Plafond sortie = min(cap déploiement, politique, capacité modèle), 16384 effectif contre 81920 politique/capacité signée.

Marge contexte calculée dans ModelBudget ; formule exacte non recopiée dans rapport (renvoi au code/bundle).

Usage fournisseur : input/output/cache/reasoning ; reservation.input_tokens et output_tokens.

AiService L872–899 détecte finish_reason=length ; contenu vide et reasoning non vide → continuation bornée, puis échec nommé.

L906–929 : JSON incomplet sauté, régénération par continuation, pas de réparation hasardeuse.

Terminaison completion guard L985–1018, plan et budget ; boucles L796–799/L1321–1360.

Application incrémentale après approbation par lots ; idempotence toolCallId/request_key.

Anomalies 16384/81920 et thinking=off persistantes dans trois jobs signalés : b27f5921, 9d177884, 2be53be6. Reasoning consomme le budget de completion selon les symptômes et compteurs disponibles ; le rapport n'expose pas le compteur indépendant complet des tokens de raisonnement ni la requête exacte reçue par le proxy. Cause de non-propagation non tranchée.

27. Gestion du contexte, cache et anti-relecture

Fenêtre récente adaptative, historique original persisté llm_responses ; read_registry 16/21/13 lignes dans les trois bases, content_available distingue disponibilité. Relecture légitime si SHA différent ou contenu non disponible ; réutilisation sinon. Compaction L1430–1508, résumés LLM contrôlés (CONTEXT_SUMMARY_TRUNCATED), conservation des références ; contenus hors fenêtre non directement présents dans contexte courant. Préfixe system/instructions stable ; PROMPT_CACHE_LOW détecte baisse. Boucles persistantes indépendantes du contexte. Smart Resume depuis réponses persistées. Exemples qualitatifs de relectures évitées et légitimes ; aucun décompte détaillé par fichier fourni.

28. Orchestration, plan et Completion Guard

Plan persisté via progress_events PLAN_STEP, planHash, identifiants ; plan_update observé même sur une réponse tronquée si arguments complets. PLAN_COMPLETION_GUARD 1 occurrence première base et 3 troisième. Continuations bornées ; max 50 pas côté extension (runChat), bornes D07 Gateway. Détection improductivité L796–799/L1321–1360. Refus/annulations dédiés. Erreurs nommées (MODEL_RESPONSE_TRUNCATED, DEPENDENCY_UNAVAILABLE, LOCAL_SCAN_FAILED, INTERNAL_ERROR), retry transport 429. SUCCEEDED après validation applicable selon rapport ; échec honnête. Distinction appel LLM/tour/job/réussite fonctionnelle.

PARTIE D — INVENTAIRE DE LA PERSISTANCE SQLITE

29. Architecture réelle de la persistance

Élément

Valeur établie / rapportée

Qualification

Driver

sqlite-jdbc 3.53.2.1

PROUVÉ_CODE

Bibliothèque native SQLite

Embarquée dans le driver ; version exacte non relevée

PROUVÉ_ARTEFACT pour présence

URL JDBC

jdbc:sqlite:./gateway.db, relative au cwd, dossier de stockage (managed.ts:213–217)

PROUVÉ_CODE

WAL

Fichiers -wal/-shm présents, WAL en croissance

PROUVÉ_RUNTIME

synchronous / busy timeout

Configuration annoncée ; valeurs effectives exactes NON_VÉRIFIABLE dans ce rapport

NON_VÉRIFIABLE

Transactions

JDBC explicites dans Store

PROUVÉ_CODE

Pool

Spring/JDBC standard ; single-writer logique par claims/fencing selon rapport

PROUVÉ_CODE

Flyway

FlywayDialectConfiguration, table personnalisée ods_sqlite_history

PROUVÉ_CODE + RUNTIME

Migration SQLite

V1 V1__sqlite_initial.sql, une ligne success=1 dans chaque base

PROUVÉ_RUNTIME

Migration H2

H2ToSqliteMigrator, 12 tables ; migration_state h2_to_sqlite/DONE

PROUVÉ_RUNTIME

Sauvegardes

Backup H2 95 240 192 octets, gateway.mv.db historique conservé

PROUVÉ_RUNTIME

Checkpoints

Checkpoints applicatifs avant modifications ; aucun checkpoint WAL forcé durant inventaire

PROUVÉ_CODE

Chiffrement

AES-256-GCM + AAD, llm_responses et job.result préfixe gcm1:

PROUVÉ_CODE + RUNTIME

Emplacement

globalStorage/<extension>/<hash>/gateway.db, trois dossiers

PROUVÉ_RUNTIME

Identité

sha256(profileId + NUL + root.uri.toString()), managed.ts:196–200

PROUVÉ_CODE

Cycle de vie

Base créée au premier démarrage sur dossier, migration H2 si applicable ; checkpoint SQLite interne non inspecté

PROUVÉ_RUNTIME

SQLite réellement actif dans DEBUG installé et les trois bases constatées, preuve par JDBC, WAL et écritures. Le NORMAL du 13/12 est antérieur à activation ; contenu non réinspecté octet par octet (déduction qu'il reste H2, non nouvelle mesure runtime).

29.3 Calcul de l'identité de stockage (détail)

storageFolder = sha256(profileId + '\0' + root.uri.toString())

Repère managed.ts:196–200. La clé dépend de la représentation URI, non d'une identité normalisée stable. Le rapport mentionne variations vscode-remote, file:///, casse, séparateurs et formes de chemin. Des formes différentes peuvent créer des dossiers distincts ; trois bases constatées. Hash bab444c1… reproduit avec URI canonique selon l'auditeur. Les deux autres formes précises n'ont pas été reconstruites ; ne pas supposer que toutes les différences d'URI désignent automatiquement le même workspace. AUD-DUR-01.

30. Inventaire exhaustif des tables SQLite

14 tables identiques dans les trois bases. Schéma relevé par PRAGMA en read-only + migration V1 selon rapport. NN = NOT NULL. Les types et contraintes ci-dessous sont transcrits des captures ; certaines familles de colonnes ne sont pas détaillées avec leurs longueurs dans le tableau original.

30.1 Schéma relevé

Table

Colonnes et contraintes visibles

PK / index

Rôle

job

id VARCHAR(36); subject VARCHAR(128) NN; project_id BIGINT NN; kind VARCHAR(64) NN; request_key VARCHAR(128) NN; payload_hash VARCHAR(64) NN; status VARCHAR(32) NN; created_at VARCHAR(40) NN; result TEXT NN (chiffré); owner_instance VARCHAR(36); lease_until BIGINT NN def 0; claim_generation BIGINT NN def 0

id; job_state; unique(subject, project_id, kind, request_key)

Jobs, idempotence, leases/fencing

llm_responses

id VARCHAR(36); job_id VARCHAR(36) NN; subject VARCHAR(128) NN; state VARCHAR(16) NN; payload TEXT NN (gcm1:); created_at VARCHAR(40) NN

id; llm_responses_job

Réponses LLM persistées avant effet

progress_events

id VARCHAR(36); job_id NN; kind VARCHAR(32) NN; detail VARCHAR(512) NN; created_at NN

id; progress_events_job

TOOL_RESULT, TOOL_ROUND, PLAN_STEP

audit

id VARCHAR(36); created_at NN; subject VARCHAR(128) NN; project_id BIGINT NN; action VARCHAR(64) NN; decision VARCHAR(64) NN; correlation VARCHAR(128) NN; policy_version VARCHAR(256) NN; provider_id VARCHAR(32); model_alias VARCHAR(64); model_id VARCHAR(128)

id; audit_project_time

Gouvernance, décisions, modèles, pas de job_id

read_registry

ref VARCHAR(40); subject NN; project_id NN; job_id NN; path VARCHAR(1024) NN; sha256 VARCHAR(64) NN; range_start BIGINT; range_end BIGINT; content_available BOOLEAN NN; provenance VARCHAR(32) NN; rules_version VARCHAR(64); status VARCHAR(16) NN; created_at NN

ref; read_registry_job, read_registry_lookup

Registre D01, VALID/SUPERSEDED

reservation

id VARCHAR(36); project_id NN; period VARCHAR(7) NN; amount BIGINT NN; state VARCHAR(32) NN; input_tokens BIGINT; output_tokens BIGINT; subject VARCHAR(128); provider_id VARCHAR(32); model_alias VARCHAR(64); model_id VARCHAR(128)

id; unique(id)

Réservations et mesures RESERVED/MEASURED

quota

project_id BIGINT NN; period VARCHAR(7) NN; consumed BIGINT NN; reserved BIGINT NN

(project_id, period), unique

Quota projet

subject_quota

subject NN; project_id NN; period NN; consumed NN; reserved NN

(subject, project_id, period), unique

Quota sujet

provider_quota

provider_id NN; project_id NN; period NN; consumed NN; reserved NN

(provider_id, project_id, period), unique

Quota fournisseur

execution_guard

subject VARCHAR(128) NN; period BIGINT NN; calls INTEGER NN

(subject, period), unique

Garde anti-tempête

conversation

id VARCHAR(36); subject NN; expires_at BIGINT NN; revision BIGINT NN; payload TEXT NN

id; conversation_expiry

Conversations, expiration

watermark

scope VARCHAR(512); version BIGINT NN; hash VARCHAR(64) NN

scope, unique

Anti-replay des ressources signées

migration_state

scope VARCHAR(64); status VARCHAR(32) NN; instance VARCHAR(64); updated_at VARCHAR(40)

scope, unique

État migration H2/SQLite

ods_sqlite_history

installed_rank INT NN; version VARCHAR(50); description VARCHAR(200) NN; type VARCHAR(20) NN; script VARCHAR(1000) NN; checksum INT; installed_by VARCHAR(100) NN; installed_on TEXT def now; execution_time INT NN; success BOOLEAN NN

installed_rank; ods_sqlite_history_s_idx

Historique Flyway

30.2 Diagramme relationnel (relations logiques observées)

erDiagram
    job ||--o{ llm_responses : job_id
    job ||--o{ progress_events : job_id
    job ||--o{ read_registry : job_id
    job {
        varchar id PK
        varchar kind
        varchar status
        varchar request_key
        varchar payload_hash
        bigint lease_until
        bigint claim_generation
    }
    llm_responses {
        varchar id PK
        varchar job_id
        varchar state
        text payload
    }
    read_registry {
        varchar ref PK
        varchar sha256
        varchar status
    }
    audit {
        varchar id PK
        varchar action
        varchar decision
        varchar correlation
    }
    quota {
        bigint project_id PK
        varchar period PK
    }
    watermark {
        varchar scope PK
        bigint version
    }

Les relations job_id sont logiques et indexées ; la présence de clés étrangères effectivement déclarées n'est pas établie par ce diagramme. audit volontairement sans job_id selon rapport, corrélation par correlation. Quotas par projet/période. Données chiffrées observées : llm_responses.payload et job.result. Expiration conversations, maintenance leases. Aucune purge des autres tables observée.

31. Interactions Java/SQLite — cartographie

Store 897 lignes. Le tableau reproduit les rôles/méthodes quand le rapport les nomme ; les libellés génériques ne sont pas des signatures Java.

Opération

Méthode / bloc

Tables

Accès

Transaction / mécanisme

Session/conversation

Store conversation

conversation

E

Oui, révision incrémentale

Création job

création job

job, progress_events

E

Oui atomique ; unicité request_key dans son scope

Changement état

transitions

job

E

Oui, guardedClaim/fencing

Claim

guardedClaim L206–266

job

L/E

Oui, owner_instance + claim_generation

Réponse LLM

insertion

llm_responses

E

Oui, ID unique

Finalisation tour

completeTurn L362–407

llm_responses, progress_events, job

E

Oui atomique, fencing

Résultat outil

insertion + tour suivant

progress_events, job

E

Oui selon tableau ; toolCallId

Lecture

insertion

read_registry

E

Oui, ref unique

Registre

update status

read_registry

E

Oui, SUPERSEDED

Plan

update

job, progress_events

E

Oui, planHash

Décision utilisateur

update

job

E

Oui

Checkpoint/snapshot

moteur fichiers

hors base

—

—

Quotas

reserve L691–804

reservation, quota, subject_quota, provider_quota

E

Oui, RESERVED→MEASURED

Compaction

update

llm_responses, audit

E

Oui selon tableau

Reprise

reconcile L810–850

job, llm_responses

L/E

Oui, JOB_RESUME_RECONCILED

Terminaison

update

job

E

Oui, état terminal

Maintenance

@Scheduled L642–658

job, conversation

E

Expiration leases

Finalisation tour atomique (réponse + événements + état job) selon completeTurn. Création job atomique selon rapport. Audit gouvernance distinct de transaction métier : audits RUN_FAILED/ALLOW peuvent subsister sans résultat métier associé, constat runtime. Claims conditionnels UPDATE, fencing, busy timeout exact non vérifié. Lease expiré → EXPIRED, réconciliation à la reprise.

32. Observation en lecture seule des bases existantes

Méthode : Python sqlite3 URI file:...?mode=ro, compatible WAL, aucune écriture/maintenance/checkpoint. Exécuté 14/12 vers 22:50 heure locale (21:50 UTC).

32.1 Trois bases d'un même workspace

Base (préfixe)

Taille

WAL

Jobs

llm_responses

audit

Plage audit UTC

migration_state

728409e3…

3 489 792 o

0 o

30

86 (81 PROCESSED, 5 RECEIVED)

1696

13/12 08:02 → 14/12 18:34

DONE, instance 58713, 15:53:30

bab444c1…

368 640 o

4 120 032 o

1

6 PROCESSED

245

14/12 18:36 → 21:50

DONE, instance 61406, 18:36:04

232b9953…

565 248 o

4 140 632 o

5

35 (29 PROCESSED, 6 RECEIVED)

526

14/12 18:38 → 21:50

DONE, instance 61736, 18:38:41

Watermarks policy v18 + harness v10 sur les trois bases. Première base réellement migrée depuis H2 à 15:53:30 ; dernière écriture audit vers 18:34:49, plus d'activité selon observations. Deux bases du soir initialisées vierges, Flyway sqlite initial, migration_state DONE posé même sur base nouvelle. Les deux écrivent encore jusqu'à 21:50. La base du milieu est liée à la Gateway orpheline. Le marqueur DONE ne distingue donc pas seul migration avec données et initialisation vierge.

32.2 États des jobs (toutes bases)

État

Nombre affiché

Détail rapporté

SUCCEEDED

22

CHAT, LOCAL_SONAR, SONAR_REMEDIATION, LOCAL_VALIDATE, LOCAL_SBOM, LOCAL_XRAY, XRAY_REMEDIATION ; détails par type non cohérents avec total annoncé

FAILED

3

b27f5921 CODE_GENERATION (MODEL_RESPONSE_TRUNCATED), 9d177884 et 2be53be6 SONAR_REMEDIATION (troncature / DEPENDENCY_UNAVAILABLE)

WAITING_APPROVAL

5

4 CODE_GENERATION de la première base (inaccessibles depuis UI du soir) + 445a10f0 SONAR_REMEDIATION vers 21:38 UTC, quatrième tentative du lot Sonar

EXPIRED

3

CODE_GENERATION et LOCAL_SONAR historiques

Note de reconstitution : 30+1+5 = 36 jobs dans §32.1, tandis que 22+3+5+3 = 33 dans §32.2. Le rapport ne justifie pas les trois jobs manquants dans cette répartition. Ne pas inventer leur état, ni calculer un taux de réussite définitif. Les lignes détaillées du tableau des workflows §33 ne se réconcilient pas non plus automatiquement avec ces nombres.

32.3 Autres relevés

Watermarks identiques policy v18 et harnais v10, réenregistrés à chaque initialisation.

Audits agrégés : SESSION SUSPENDED 1288 ; AGENT_RUN ALLOW 406 ; CODE_GENERATION ALLOW 167 ; SONAR_REMEDIATION ALLOW 142 ; XRAY_REMEDIATION ALLOW 97 ; PROMPT APPLIED 128 ; PROMPT USAGE 127 ; PROMPT CACHE_LOW 35 ; CHAT ALLOW 53 ; MODEL CONTINUATION 6 ; PLAN COMPLETION_GUARD 4 ; CONTEXT COMPACTED 3 ; CONTEXT SUMMARY_TRUNCATED 1 ; MODEL TRUNCATION_RECOVERY 1 ; JOB RESUME_RECONCILED 1 ; HARNESS_SYNC ALLOW 4 ; RUN_FAILED 3 (CODE_GENERATION 1, SONAR_REMEDIATION 2).

progress_events : TOOL_RESULT 204, TOOL_ROUND 127, PLAN_STEP 95.

read_registry : 50 lignes (VALID 39, SUPERSEDED 11), provenance TOOL_RESULT uniquement.

reservation : 128 lignes (MEASURED 127, RESERVED 1).

quota, période 2026-12 : 1 560 995 + 68 762 + 466 985 = 2 096 742 tokens consommés selon somme des trois bases ; 25 336 réservés au dernier relevé.

conversation : 1 ligne active dans troisième base, 0 ailleurs.

Résultats jobs/payloads LLM chiffrés gcm1:, non déchiffrés lors de l'inventaire.

Trois bases conservées, aucune déplacée/fusionnée/supprimée. Les 4 jobs WAITING_APPROVAL de l'ancienne base sont toujours présents mais inaccessibles via l'UI du soir.

La somme des quotas est un agrégat comptable déclaré ; elle ne doit pas être assimilée sans contrôle à la consommation de la seule journée du 14/12, ni à une mesure fournisseur dédupliquée.

PARTIE E — INVENTAIRE DES PARCOURS MÉTIER

33. Cartographie des workflows réellement implémentés

Parcours

Kind

Déclencheur

Outils/analyses

États rapportés

Critère

Chat QUESTION

CHAT

AI question

Lecture seule

SUCCEEDED x2

Réponse complète

Chat MODIFICATION/AGENT

CODE_GENERATION

AI

13 outils natifs selon catalogue, revue

SUCCEEDED x1, WAITING_APPROVAL x4, FAILED x1, EXPIRED x1

Fichiers validés

Starter

CODE_GENERATION + LOCAL_VALIDATE

Starter

Génération + validation

Succès et échecs de validation

Build/tests

Qualité scan

LOCAL_SONAR

Quality

Sonar local

SUCCEEDED x8, EXPIRED x2, FAILED 16 s sans sortie

Issues produites

Qualité remédiation

SONAR_REMEDIATION

Quality

Outils, Git restreint

SUCCEEDED x4, FAILED x2, WAITING_APPROVAL x1

Correction + re-scan

Validation

LOCAL_VALIDATE

Après génération/remédiation

Build/tests

SUCCEEDED x6 et échecs

Build/tests OK

Sécurité Xray

LOCAL_XRAY / XRAY_REMEDIATION

Security

XrayGraph

SUCCEEDED x2 / x3

Analyse/remédiation

Sécurité SBOM

LOCAL_SBOM

Security

CycloneDX bom.cdx.json

SUCCEEDED x2

SBOM produit

Git/MR

Pas de job dédié constaté

Git

GitLabClient, restrictions Git

NON_OBSERVÉ en job

Selon action

Les nombres par ligne sont ceux annoncés dans le tableau photographié ; ils peuvent désigner plusieurs catégories ou observations historiques et ne sont pas une partition fiable des 36 jobs. Orchestrateur AiService pour parcours IA ; plan, revue, reprise, retries 429 et D07 selon parcours.

34. Parcours détaillés par onglet

AI : QUESTION lecture seule ; MODIFICATION proposition/revue/application ; AGENT boucle outillée. Modèle/mode/tâche, autorisations, plan épinglé, streaming, outils/résultats, annulation/reprise.

Starter : formulaire → CODE_GENERATION → LOCAL_VALIDATE ; défauts générés AUD-QUAL-01 : JaCoCo 0.8.12 vs class file v69/Java 25, AbstractMethodError logback, data.sql avant schéma.

Quality : LOCAL_SONAR → issues → SONAR_REMEDIATION branche fix/ods-sonar-* → LOCAL_VALIDATE → re-scan. Boucle finale à qualifier sur parcours du soir, échec avant re-scan.

Security : LOCAL_XRAY/XRAY_REMEDIATION, LOCAL_SBOM, mécanismes de revue/application et validation communs selon rapport.

Git : état/MR, branches dédiées, pas de push direct observé.

Revue : global/individuel, unifié/côte à côte, lot/individuel, historique, diff cumulé, application avec checkpoint/rollback.

35. Observation runtime — journaux et incidents des 13–14/12

Faits repris de refont/audit-phases-1-2.md §11–11.4 et rapprochés des bases §32. Heure UTC sauf indication. Les traces historiques antérieures à la migration peuvent apparaître dans la base migrée ; cela ne signifie pas que SQLite était déjà actif à leur date.

Heure UTC 14/12

Événement

08:06–09:25

Série de jobs SUCCEEDED (CHAT, LOCAL_SONAR, SONAR_REMEDIATION, LOCAL_VALIDATE, LOCAL_SBOM, LOCAL_XRAY, XRAY_REMEDIATION), visibles dans la base migrée

13:47

b27f5921 CODE_GENERATION FAILED, 2 réponses tronquées à 16384, contenu vide, reasoning non vide

15:53:27

MIGRATION_PENDING affiché pendant migration ; DONE 15:53:30

15:56–17:26

4 CODE_GENERATION WAITING_APPROVAL ; signatures de 500/non-OK ; premier 500 confirmé UI 17:09:16, autre cas 17:29:20, deux signatures historiques 15:57/16:08 non confirmées HTTP faute de logs

17:11–17:29

Rotation journal extension (7,0 Mo → 75 Ko)

18:35/18:36/18:38

Rechargements : ancienne Gateway arrêtée, nouvelles 61406 et 61736, deux LISTENING simultanées, bases vierges

18:39–18:47

349de5fb CODE_GENERATION ; POST turns sans réponse journalisée, reprise utilisateur 18:45:39, SUCCEEDED 18:47:21

18:51–18:57

LOCAL_SONAR 3b1f7c16 SUCCEEDED, 13 issues ; SONAR_REMEDIATION 9d177884 FAILED MODEL_RESPONSE_TRUNCATED, 2 troncatures, continuation bornée, aucun effet écrit

20:02–20:06

2be53be6 SONAR_REMEDIATION : 2 troncatures, appel brisé sauté, tour suivant lancé, bridge mort exitCode=1, FAILED DEPENDENCY_UNAVAILABLE

21:38

445a10f0 SONAR_REMEDIATION WAITING_APPROVAL, quatrième tentative du lot, postérieure à l'audit initial

21:50

Dernières écritures constatées dans les deux bases du soir, Gateways encore actives

Erreurs ASYNC Spring Security : 162 + 62 = 224. SESSION SUSPENDED périodiques : 905 + 192 + 191 = 1288. Aucune interruption de job local démontrée par ces seuls cycles. Le rapport recense également une anomalie de journalisation DEBUG hors périmètre du chantier correctif défini par l'utilisateur ; aucune valeur sensible n'est reproduite.

36. Statistiques d'utilisation des outils et appels LLM observés

127 événements TOOL_ROUND agrégés, 127 PROMPT USAGE, 128 PROMPT APPLIED (voir §32.3). Le rapport les rapproche sans établir un nombre d'appels réseau distincts au fournisseur.

Réponses persistées 86 + 6 + 35 = 127 ; PROCESSED 81 + 6 + 29 = 116 ; RECEIVED 5 + 6 = 11.

204 événements TOOL_RESULT persistés ; 50 enregistrements read_registry.

Outils observés : files_read, workspace_list, search_text, project_inspect, changes_propose, plan_update, process_start (notamment qualité/remédiation).

ide_diagnostics, ide_symbols, correction_explain, project_instructions : registre présent, NON_OBSERVÉS dans traces examinées. Deux noms complémentaires non fournis.

MODEL CONTINUATION x6, TRUNCATION_RECOVERY x1, COMPLETION_GUARD x4, CONTEXT COMPACTED x3, SUMMARY_TRUNCATED x1, CACHE_LOW x35.

Latences remarquables : environ 84 s par tour tronqué à 16384 ; environ 4,8 min pour zéro sortie utile pour le job b27f5921 selon rapport ; scan local réel 13 issues, 112 s ; autre LOCAL_SONAR échoue en 16 s sans sortie (machine distante).

Quotas agrégés : 2 096 742 tokens consommés, 25 336 réservés (période 2026-12).

Limite : aucun tableau exhaustif par outil (nombre de demandes, exécutions, refus, erreurs, tailles, durées et percentiles), ni détail par appel LLM, malgré la demande initiale. Ces métriques ne peuvent être reconstituées fidèlement à partir des seuls agrégats. TOOL_ROUND, PROMPT USAGE et llm_responses ne doivent pas être confondus avec un comptage dédupliqué de toutes les requêtes fournisseur/retries.

SYNTHÈSES

37. Comparaison des quatre objets et divergences

Dimension

Code source 67d31b8

VSIX DEBUG installé

Artefacts

Ressources actives

Persistance

SQLite activé

SQLite vérifié runtime

NORMAL 13/12 H2 déduit (STALE), DEBUG 14/12 SQLite

n/a

Cap sortie

Défaut 81920

16384 deployment.json

16384

Politique 81920

Journaux

DEBUG conditionnel

DEBUG actif

NORMAL sans logs DEBUG annoncé, instance réelle non vérifiée

n/a

Bundle/politique

Consommés runtime

v10/v18

idem selon tableau

v10/v18, clé test

Divergences : NORMAL obsolète, cap déployé inférieur au plafond politique, thinking annoncé sans effet constaté, signature test. Le rapport ne détecte pas de divergence entre code et VSIX installé au regard de managed.js ; cela ne constitue pas un contrôle exhaustif de tous les binaires.

38. Registre des preuves

38.1 Inventaire littéral des fichiers sources

Java main 52 fichiers annoncés :

ods-contracts (2) : fr/bdf/ext/contracts/Json.java, OdsException.java.

ods-java-core (13) : config/PromptCatalog.java, config/PromptSource.java, runtime/EngineMain.java, runtime/GitClone.java, runtime/ProcessRunner.java, runtime/WorkspaceTools.java, security/GovernanceMain.java, security/HarnessBundles.java, security/PathGuard.java, security/Secrets.java, security/SignedDocuments.java, starter/StarterOverrides.java, starter/StarterService.java.

ods-gateway : racine ConfigurationValidator.java, GatewayApplication.java, Settings.java ; package ai AiService.java, JobEvents.java, ManagedAgentRegistry.java, ManagedMcpRegistry.java, ManagedProviderRegistry.java, MistralProvider.java, MistralStream.java, ModelBudget.java, ModelProvider.java, ModelSelection.java, NativeToolRegistry.java, RuntimeIntegrity.java, ToolCatalog.java, VibeProvider.java ; api ErrorHandler.java, GatewayController.java ; auth LocalSessionFilter.java, SecurityConfiguration.java ; data ContentCipher.java, FlywayDialectConfiguration.java, H2ToSqliteMigrator.java, MigrationGuardFilter.java, Store.java ; harness HarnessMonitor.java, HarnessProvisioner.java, HarnessStore.java, SessionSecurity.java ; integration GitLabClient.java, LocalAnalysisService.java, LocalScanner.java, RemoteHttp.java, ScanService.java, XrayGraph.java ; policy PolicyService.java.

Java tests : 26 fichiers (décompte src/test, noms non détaillés ici).

Python 36 fichiers annoncés ; fichiers lisibles : scripts/vibe_bridge.py, scripts/local_analysis.py, scripts/vault_secrets.py, scripts/start_gateway.py, tools/build.py, tools/check_harness.py, tools/check_python.py, tools/maven_wrapper.py, tools/organisation_profile.py, tools/provision.py, tools/render_architecture.py, tools/runtime_bundle.py, tools/vibe_contract.py, tools/vscode.py, scripts mecanique build.py, run.py, src/mecanica/policy_repository.py (orthographe/chemin à confirmer), tools/tests/ (12 fichiers annoncés), duplicatas suiteInstall, examples/scan_runner.py. Noms des 36 fichiers non tous lisibles ou explicités individuellement dans les photos.

TypeScript 16 fichiers src annoncés : correction.ts, correctionPdf.ts, debug.ts, diff.ts, engine.ts, extension.ts, gateway.ts, managed.ts, mrReview.ts, policy.ts, presentation.ts, protocol.ts, review.ts, reviewView.ts, vault.ts, view.ts. Tests/outillage .cjs : 13 fichiers annoncés (dont 9 tests), playwright.config.cjs, check-docs.cjs, smoke tests.

38.2 Registre des preuves principales

ID

Fait

Preuve (commit 67d31b8 selon rapport)

Qualification

P-01

Clé stockage hash URI

managed.ts:196–200

CODE

P-02

JDBC relatif + cwd

managed.ts:213–217

CODE

P-03

ODS_READY avant migration

GatewayApplication.java:38 ; MIGRATION_PENDING journal

CODE + RUNTIME

P-04

Filtrage DEBUG incomplet

managed.ts:45–60, occurrences journal

CODE + RUNTIME

P-05

Non-OK sans debugLog

gateway.ts:106–107

CODE

P-06

Polling adaptatif

view.ts:934–960

CODE

P-07

Timeout HTTP 150 s

gateway.ts:72–111

CODE

P-08

Détection/récupération troncatures

AiService.java:872–899, 906–929

CODE

P-09

Completion guard

AiService.java:985–1018

CODE

P-10

Compaction

AiService.java:1430–1508

CODE

P-11

Boucles improductives

AiService.java:796–799, 1321–1360

CODE

P-12

Claim/fencing

Store.java:206–266

CODE

P-13

Finalisation atomique tour

Store.java:362–407

CODE

P-14

Réservations quotas

Store.java:691–804

CODE

P-15

Réconciliation/reprise

Store.java:810–850, JOB_RESUME_RECONCILED

CODE + RUNTIME

P-16

Maintenance leases

Store.java:642–658

CODE

P-17

Mort bridge → DEPENDENCY_UNAVAILABLE

VibeProvider.java:662–668, 773–815, défaut 810–814, DEBUG 788–789

CODE + RUNTIME

P-18

500 sans journalisation

ErrorHandler.java:59–72, aucune occurrence de détail exception en journaux

CODE + RUNTIME

P-19

13 outils natifs

NativeToolRegistry.java:18–32

CODE

P-20

Cap effectif 16384

deployment.json ODS_REQUESTED_OUTPUT_TOKENS, application.yml:62, troncatures

RUNTIME

P-21

Watermarks v10/v18

table watermark trois bases

RUNTIME

P-22

H2/SQLite DONE

migration_state, ods_sqlite_history V1

RUNTIME

P-23

AES-256-GCM

ContentCipher, gcm1: en base

CODE + RUNTIME

P-24

Sorties scanner non capturées

LocalScanner.java:68 DISCARD, local_analysis.py:29,123 DEVNULL

CODE

P-25

Traduction paramètres bridge

vibe_bridge.py:616–624, 1767–1770, 1803, 2082–2110, 1957–1993, 2180–2228

CODE

P-26

Vibe 3.0.3

tools/runtime_bundle.py:15

CODE

P-27

Flag DEBUG build, test_delivery désactivé

tools/build.py:121–144,182,229

CODE

P-28

Politique fail-closed extension

policy.ts:50–86

CODE

P-29

5 onglets

presentation.ts:34–40

CODE

P-30

30 types messages autorisés

protocol.ts

CODE

P-31

Monitor cycle 60 s

HarnessMonitor.java:126–129

CODE

P-32

Trois bases même workspace

PRAGMA read-only §32, hash bab444c1 reproduit

RUNTIME

P-33

SSE 150 s, max 5 flux, tempête

JobEvents.java ; 224 AuthorizationDeniedException en journal

CODE + RUNTIME

P-34

Suites rejouées 383 PASS/0 FAIL

audit référence §10, Maven 179, Node 104, Python 68, Playwright 32

TEST

39. Correspondance D01–D13 / état réel

Section partiellement visible : la première ligne D01 apparaît en bas de 14205.jpg, puis 14209.jpg montre les deux dernières lignes. La partie intermédiaire du tableau n'est pas présente dans les 55 photos. Les lignes lisibles sont :

Décision

État

Preuves

D01 (SHA-256, registre lectures)

Active et observée

read_registry 50 lignes ; P-08 côté moteur selon tableau, §10.5 (référence P-08 à vérifier : registre P-08 concerne les troncatures)

D11.8/D12.x (durcissements, restrictions Git, qualification)

Actifs ; qualification instance réelle BLOQUÉE

D12.11 constaté ; AUD-LIM-01

D13 (livraison, inspection, documentation)

Partiel : NORMAL STALE, signature test

AUD-LIV-01, P-27

Pour faciliter la lecture, les constats associés aux autres décisions sont décrits dans les sections techniques précédentes. Ils ne constituent pas une transcription des lignes manquantes de §39. La numérotation du rapport présente par ailleurs des divergences avec le cadrage original (par exemple Smart Resume étiqueté D05). Se référer aux exigences originales pour arbitrer, sans déduire une conformité par simple correspondance d'identifiants.

40. Registre des anomalies observées

16 anomalies reprises de l'audit de référence, fiches détaillées dans refont/audit-phases-1-2.md, section 12. Gravité d'origine conservée. Les priorités correctives proposées ultérieurement sont distinctes.

ID

Gravité d'origine

Titre / mécanisme

AUD-SEC-01

P0

Exposition de secret en journaux DEBUG, filtre incomplet ; hors périmètre correctif demandé, aucune valeur reproduite

AUD-FONC-01

P0 (externe selon audit)

thinking=off annoncé, raisonnement consomme cap, content vide, completion_tokens=16384 ; étage causal non établi

AUD-LIV-01

P1

NORMAL 13/12 05:53 antérieur à activation D03 14/12 16:53

AUD-PERF-01

P1

ODS_REQUESTED_OUTPUT_TOKENS=16384 contre politique 81920, application.yml:62 écrasé par déploiement

AUD-DIA-01

P1

LOCAL_SONAR échec sans diagnostic, DEVNULL/DISCARD, message générique

AUD-ERR-01

P1

HTTP 500 INTERNAL_ERROR, pas de Logger ErrorHandler, non-OK gateway.ts sans debugLog, correlationId non persisté, divergence UI/job ; trois cas documentés plus deux signatures historiques non confirmées

AUD-DUR-01

P1

Clé stockage dépend de URI, trois bases même workspace, 4 WAITING_APPROVAL inaccessibles depuis UI

AUD-RES-01

P2

224 AuthorizationDeniedException sur dispatch ASYNC SSE, SecurityContext non propagé selon rapport

AUD-RES-02

P2

Suspensions périodiques moniteur intégrité 60 s, attente 3 s déployée

AUD-PROC-01

P2

Deux Gateways LISTENING simultanément, arrêt non déterministe managed.ts:309–325

AUD-UX-01

P2

ODS_READY avant migration, MIGRATION_PENDING trompeur

AUD-QUAL-01

P2

Application générée non validable : JaCoCo 0.8.12/class file v69, AbstractMethodError logback, data.sql avant schéma

AUD-DEP-01

P2

Mort bridge sans ligne finale, VIBE_REQUEST_FAILED mappé génériquement DEPENDENCY_UNAVAILABLE ; cause de mort inconnue, job 2be53be6

AUD-SEC-02

P3

Pas de test symlink réel dédié ; PathGuard.toRealPath présent

AUD-LIM-01

P3

Qualification GUI/NORMAL réelle bloquée

AUD-DOC-01

P3

Commande check-docs.cjs : mauvais cwd dans phase2-validation.md ; script dans vscode-extension/scripts/

Répartition P0 x2, P1 x5, P2 x6, P3 x3. Aucune correction pendant inventaire.

41. Contrôle de complétude de l'inventaire

Objet

Nombre annoncé

Section

Classes/fichiers Java main

52 (2 contracts, 13 core, 37 Gateway)

38.1

Fichiers Java test

26

38.1

Python

36

38.1

TS src

16 + 6 media

38.1

Fichiers test/outillage TS

13 .cjs (~104 tests)

38.1

Endpoints Gateway

27

15

Outils natifs

13

22

MCP actifs

0 observé

23

Tables SQLite

14

30

Migrations

H2 V1–V8, SQLite V1 consolidé

29

UI

5 onglets + revue transversale

14

Anomalies

16

40

Preuves

34

38.2

Suites rejouées audit antérieur

383 PASS / 0 FAIL

35, P-34

L'auteur annonce aucune section non remplie ; éléments inconnus marqués NON_VÉRIFIABLE/ABSENT/BLOQUÉ. Cependant, le nombre exact de méthodes Java, fonctions Python, noms des deux outils supplémentaires, schémas JSON complets et métriques détaillées par appel ne figurent pas dans les captures. La complétude du référentiel original demandé ne peut donc pas être prouvée par ces compteurs seuls.

42. Limites et points non vérifiables

Point

Limite

Qualification

Versions exactes VS Code, Node, npm, TS, Maven

Non relevées directement, builds non rejoués, GUI non pilotable

NON_VÉRIFIABLE

PRAGMA synchronous, busy_timeout, cache_size

Pas de mesure des connexions actives fournie

NON_VÉRIFIABLE

Contenu détaillé bundle v10

Dépôt séparé non fourni

NON_VÉRIFIABLE (structure CODE)

Propagation réelle thinking

Backend/proxy non instrumentables depuis audit

NON_VÉRIFIABLE

Cause mort bridge et 500

Diagnostic absent selon design

NON_VÉRIFIABLE

Payloads chiffrés

Clé non utilisée, aucun déchiffrement

BLOQUÉ volontairement

GUI instance réelle VS Code

Pas de pilotage graphique

BLOQUÉ

Contenu VSIX NORMAL après 13/12

Non réinspecté octet par octet

DÉDUIT (dates)

ide_diagnostics, ide_symbols, correction_explain, project_instructions

Présents registre, non rencontrés dans traces

NON_OBSERVÉ

conversation

Une seule ligne au total, usage étendu non démontré

NON_OBSERVÉ (usage étendu)

43. Annexes — contrats JSON représentatifs

Anonymisés. Exemple de frame bridge, une ligne stdin :

{"id":"<req-uuid>","action":"complete","payload":{"messages":["..."],"tools":["..."],"max_tokens":16384,"stream":true}}

Exemple de frame erreur, une ligne stdout :

{"id":"<req-uuid>","error":{"code":"VIBE_REQUEST_FAILED","message":"..."}}

Les tableaux messages et tools sont ici des marqueurs de structure, pas des exemples valides à envoyer tels quels. Codes constatés : MODEL_RESPONSE_TRUNCATED, DEPENDENCY_UNAVAILABLE, LOCAL_SCAN_FAILED, INTERNAL_ERROR, MIGRATION_PENDING. Mapping ErrorHandler.

44. Annexes — schémas et empreintes

Watermark politique v18, préfixe hash b2478ec6…, scope ai-policy:<url-gitlab-gouvernance>.

Watermark harnais v10, préfixe hash 24345d61…, scope ai-harness:ods-ai-harness.

managed.js VSIX installé : préfixe SHA-256 390cee9f…, identique au dépôt selon rapport.

Commit 67d31b8 ; empreinte complète non reproduite pour éviter erreur de transcription.

45. Glossaire

Gateway : Spring Boot embarqué, orchestration, persistance, gouvernance.

Moteur : processus Java, outils workspace, IPC JSON-RPC.

Bridge : processus Python vibe_bridge.py, transport SDK mistral-vibe.

Tour : requête LLM et traitement des outils demandés, selon définition documentaire.

Job : unité persistée, QUEUED/RUNNING/WAITING_APPROVAL/SUCCEEDED/FAILED/CANCELLED/EXPIRED.

readRef/baseHash : référence de lecture et empreinte de version exigée pour modification ; ne pas supposer qu'il s'agit de champs interchangeables.

Fencing token : claim_generation, génération de claim pour détecter workers obsolètes.

Watermark : version + hash ressource signée, anti-replay.

Completion Guard : contrôle complétion avant terminaison.

Smart Resume : reprise job non terminal depuis réponses persistées.

46. Historique documentaire vs état actuel

Affirmation historique

État au 14/12

SQLite livré avant 14/12

Vrai pour code, faux pour activation (H2 forcé jusqu'au correctif du 14/12)

Qualification graphique validée

Playwright 32 PASS ; hôte VS Code réel BLOQUÉ

Signature de production

Clé test local-test-only, production pendante

test_delivery

Désactivé build.py:182,229, pas de test livraison automatique

Benchmarks

Non rejoués lors inventaire ; chiffres non réaffichés

47. Conclusion

L'inventaire établit selon son auteur l'état du produit sur 67d31b8 : architecture à quatre composants d'exécution (extension, Gateway, moteur Java, bridge Python), SQLite actif depuis le correctif D03 du 14/12, défaut de clé de stockage, harnais v10/politique v18 actifs, 13 outils natifs annoncés. Mécanismes D01–D13 présents et pour l'essentiel observés, mais fragilités concentrées sur le cap de sortie/raisonnement, le diagnostic serveur/bridge/scanner, la durabilité SQLite et la chaîne de livraison. Aucune correction appliquée pendant inventaire. Le rapport décrit et ne modifie pas.

Annexe de reconstitution — couverture des sources photographiques

Cette annexe a été ajoutée pour permettre de contrôler la reconstitution ; elle ne fait pas partie du rapport original. Les 55 fichiers sources sont les photos suivantes, par lots de réception (certaines montrent des passages qui se chevauchent) :

Lot

Fichiers photographiques

Sections couvertes

1

14092, 14095, 14098, 14101, 14104, 14107, 14110, 14113, 14117, 14119

1–7.3, schémas globaux/processus

2

14122, 14125, 14128, 14131, 14134, 14137, 14138, 14139, 14140, 14141

7.4–10.9

3

14142, 14143, 14146, 14149, 14150, 14153, 14156, 14159, 14162, 14165

10.4–18 (début)

4

14168, 14171, 14174, 14177, 14180, 14183, 14186, 14189, 14190, 14191

18–29.3

5

14192, 14193, 14194, 14195, 14196, 14199, 14200, 14203, 14204, 14205

29.3–39 (début)

6

14209, 14210, 14213, 14216, 14220

39 (fin)–47

Chaque numéro correspond au fichier .jpg de l'utilisateur. Les 47 titres sont représentés, mais les lignes intermédiaires de §39, les signatures complètes des méthodes, les schémas natifs et les métriques par appel ne sont pas disponibles dans les captures. Les diagrammes Mermaid sont redessinés en texte à partir des schémas photographiés, sans leur mise en page originale. Les qualifications de preuve sont rapportées et ne constituent pas une vérification indépendante du code. Pour toute correction, exiger validation du code et des traces exactes dans l'environnement d'entreprise.
