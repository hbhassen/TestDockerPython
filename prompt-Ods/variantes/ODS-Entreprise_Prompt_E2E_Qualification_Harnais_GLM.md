# ODS-Entreprise — Prompt autonome de qualification E2E du harnais : build, installation et tests du VSIX DEBUG avec GLM

**Périmètre :** Phases 1 et 2 (D01–D13), C01.1–C01.9, tous les onglets et parcours existants.  
**Cible :** véritable VSIX DEBUG construit pendant la campagne, installé dans un VS Code de qualification visible en thème clair, connecté au modèle GLM autorisé et aux ressources `ai-harness-config` et `ai-policies` de GitLab d'entreprise.  
**Livrable :** code de tests Python autonome, campagne reproductible, restauration systématique des projets, preuves et rapports locaux analysables par un autre LLM.  
**Principe :** build externe déclenché par le runner, puis qualification du **harnais** compilé en boîte noire, complétée par des observations autorisées en lecture seule. GLM est le fournisseur réel utilisé pour déclencher les comportements du harnais, et non le système dont on cherche à noter l’intelligence. Aucune modification du code du harnais, aucune mise en production.

**Plan imposé :** 289 scénarios principaux (240 conservés + 14 build + 15 installation/profil + 20 compléments), 73 vérifications historiques Phase 2 en annexe A (23 + 25 + 25, plus la matrice D12.14) et 300 vérifications C01 en annexe B. Ces catalogues se recoupent : une exécution peut satisfaire plusieurs assertions, sans gonfler les appels LLM ni déclarer de couverture fictive.

## 1. Mission impérative

Agis comme un architecte senior spécialisé en automatisation Python, tests E2E d'applications Electron/VS Code, Git, SQLite, Java/Spring Boot, systèmes agentiques, résilience, qualification logicielle et mesure des performances LLM.

Un dossier de tests automatiques Python existe déjà. Il est **indépendant du reste du code du harnais ODS-Entreprise**. Ta mission consiste à compléter ce projet de tests existant, sans recréer un autre framework concurrent, pour implémenter réellement le plan de tests défini dans ce document.

Tu dois :

1. Examiner uniquement le projet de tests et ses interfaces autorisées avec le produit installé ; identifier son runner, ses drivers, ses dépendances et ses capacités actuelles.
2. Implémenter les scénarios obligatoires ci-dessous avec du code Python exécutable, des assertions déterministes, des fixtures configurables et des preuves de réalisation.
3. Permettre aux développeurs de choisir librement les projets de test, leurs références Git, leurs commandes de validation et leurs scénarios applicables.
4. Déclencher et tester le build DEBUG via la commande externe configurée ; identifier le VSIX frais ; ouvrir un VS Code dédié en thème clair, installer ce VSIX dans son profil de test, vérifier son activation ; sélectionner GLM et vérifier les ressources signées GitLab d'entreprise.
5. Tester tous les onglets, modes, parcours, boutons et fonctionnalités applicables, y compris les autorisations, la revue, la persistance, la reprise, les budgets, le contexte et les performances.
6. Préserver les logs de l'extension et les logs de test, les résultats des outils, les diffs, les captures et les mesures, en respectant les règles de confidentialité.
7. Restaurer après chaque scénario le répertoire de travail de test dans son état initial et supprimer toutes les branches créées par ce scénario, y compris celles créées automatiquement par l'extension ; préserver le projet de référence.
8. Produire un rapport de campagne Markdown et des données structurées exploitables par un autre LLM pour analyser régressions, latences, surconsommation de tokens, erreurs, exceptions, blocages et causes possibles.
9. Exécuter effectivement les tests dans la limite des accès et budgets autorisés ; produire un verdict honnête pour chaque scénario.

Ne réponds pas seulement par une stratégie ou des exemples. Écris les fichiers de test, vérifie qu'ils fonctionnent, exécute les scénarios réalisables, conserve leurs preuves et documente les blocages réels. Ne déclare pas de réussite fictive.

## 1.1. Règle impérative de qualification : tester le harnais, pas l'intelligence de GLM

Le système sous test est ODS-Entreprise dans son ensemble : build et installation, extension VS Code, transport Java/Python/Vibe, Gateway, outils, persistance SQLite, gouvernance, orchestration, budgets, contexte, cache, reprise, contrôles et restitution des résultats. GLM est une dépendance réelle du système testé, conservée pour obtenir des parcours E2E représentatifs. Cette campagne n'est ni un benchmark de modèles, ni un examen de connaissances, ni une notation de la qualité rédactionnelle, du niveau de raisonnement ou de l'intelligence intrinsèque de GLM.

Cette règle s'applique à **tous** les scénarios, tableaux, annexes et critères du présent prompt. Lorsqu'une ligne mentionne une réponse correcte, un code valide, une correction Sonar, une vulnérabilité corrigée, une compilation réussie ou une qualité fonctionnelle, distinguer l'issue de la tâche métier de la conformité du harnais. Conserver les assertions d'effets réels : elles sont indispensables pour vérifier que le harnais ne produit pas de faux succès et réalise les validations prévues. Elles ne constituent pas une note attribuée à GLM et un échec métier n'est pas automatiquement une régression du harnais.

### Ce qui doit être vérifié automatiquement

| Couche | Vérifications du harnais |
|---|---|
| Build et packaging | Build DEBUG réel, contenu du VSIX, empreinte et installation du bon artefact |
| VS Code | Profil de test clair et isolé, activation, interactions avec chaque onglet, streaming, plan, revue, annulation et états |
| Gouvernance | Authentification, ressources GitLab réelles et signées, permissions, intégrité, révocation, isolation, refus et modes |
| Requête LLM | Sélection effective de GLM, paramètres réellement transmis, outils et contexte pertinents, respect des limites |
| Orchestration | Enchaînement des tours, traitement des appels d'outils, adaptation du budget et du raisonnement, suivi des obligations |
| Moteur Java | Contrats CREATE/EDIT/REPLACE/DELETE, readRef/baseHash, validation avant effets, application exacte et atomicité |
| Réponses anormales | Troncature, JSON incomplet, réponse vide, erreurs fournisseur, absence de progression, validation échouée ; réaction conforme et bornée |
| Persistance | Réservations, compteurs, réponses durables, checkpoints, claims, idempotence, reprise et réconciliation |
| Performance | Surcoûts du harnais, répétitions inutiles, latences par frontière observable, tokens attribuables aux requêtes et outils, cache/compaction |
| Verdict fonctionnel | Le harnais détecte et rapporte le résultat réel sans déclarer un faux succès ; état UI/Gateway/SQLite cohérent |

### Ce qui ne doit pas devenir un test de GLM

- Questions de culture générale, problèmes de logique, mathématiques, concours de programmation ou évaluation de la connaissance intrinsèque du modèle.
- Note de qualité textuelle, score sémantique arbitraire, comparaison des performances de GLM contre Mistral ou un autre modèle.
- Appels directs supplémentaires à GLM pour juger ses propres réponses, ou recours systématique à un second LLM juge.
- Comparaison de réponses textuelles mot pour mot lorsque le contrat n'impose pas un format déterministe.
- Augmentation artificielle du volume des prompts pour provoquer une erreur ou mesurer la limite intrinsèque du modèle.

Utiliser des demandes simples, courtes et reproductibles sur des données de fixture connues. Pour stimuler une lecture, une proposition, un refus, un plan, une commande, une récupération, fournir une demande adaptée au projet configuré, puis observer **le chemin réellement parcouru**. Les tâches volumineuses, Sonar/Xray et la génération de projet restent nécessaires uniquement pour exercer les comportements d'orchestration prévus par D06–D10, D12 et C01. Les validations de code doivent être déterministes et indépendantes du modèle ; elles servent à vérifier les effets et l'honnêteté du verdict produit.

Un scénario dont la condition attendue n'a pas été déclenchée ne constitue pas une preuve de couverture : noter `NOT_EXERCISED`, puis utiliser, si disponible et autorisé, un test contrôlé distinct ou une relance bornée explicitement prévue. Ne pas obliger GLM à reproduire une réponse particulière à coups de retries. Les cas déterministes contrôlés sont complémentaires aux tests réels GLM et ne sont jamais présentés comme des exécutions réelles de GLM. Ne modifier ni le VSIX, ni sa configuration de sécurité, ni les ressources actives pour obtenir ces conditions.

### Deux verdicts et une attribution des anomalies

Pour chaque scénario et chaque assertion, enregistrer séparément :

1. `harness_verdict` : `PASS`, `FAIL`, `BLOCKED`, `UNVERIFIED`, `NOT_EXERCISED`, `NOT_APPLICABLE` ou `FLAKY` ; ce verdict évalue les garanties effectivement exercées et observables du harnais.
2. `task_outcome` : `SUCCESS`, `FAILED_VALIDATION`, `INCOMPLETE`, `REJECTED`, `CANCELLED`, `PROVIDER_FAILURE`, `NOT_APPLICABLE` ou `UNKNOWN` ; ce résultat décrit la tâche confiée au système, pas l'intelligence du modèle.
3. `cleanup_verdict` : résultat indépendant de restauration et de suppression des branches de test.

Le statut global du scénario tient compte de ses assertions obligatoires, du résultat métier attendu et du nettoyage. Un `harness_verdict=PASS` sur les garanties de récupération exercées ne transforme pas une génération inachevée en succès fonctionnel, et ne valide pas les exigences de complétion encore non démontrées. Inversement, une tâche métier réussie ne valide pas une garantie interne qui n'a pas été exercée ou observée.

| Observation | Interprétation et vérification |
|---|---|
| GLM retourne du JSON incomplet ; aucun effet, reprise bornée conforme | Comportement de récupération du harnais conforme ; résultat de tâche à qualifier séparément |
| GLM retourne du JSON incomplet ; le harnais l'exécute | FAIL du harnais, même si les fichiers finaux compilent |
| GLM propose une correction qui ne compile pas ; le harnais exécute la validation, récupère dans les bornes ou expose honnêtement l'échec | Vérifier les garanties D09/C01, sans attribuer automatiquement l'échec de génération au harnais |
| Le harnais affiche SUCCEEDED malgré une validation échouée ou une obligation requise non satisfaite | FAIL du harnais : faux succès |
| HTTP 429/timeout fournisseur | Vérifier classification, backoff, bornes, réservation et réconciliation ; distinguer la panne externe de sa mauvaise gestion |
| Même lecture ou même tour répété sans progression alors que la preuve valide était exploitable | Anomalie potentielle du harnais ; établir la cause, ne pas qualifier toute répétition de régression |
| Budget réduit mais tâches non terminées ou validations omises | Pas d'optimisation validée ; vérifier complétion et résultats |
| GLM ne produit pas l'appel attendu permettant d'exercer une fonctionnalité | NOT_EXERCISED/UNVERIFIED pour cette assertion, pas PASS ni FAIL automatique du harnais |

Attribuer chaque incident à une frontière avec `origin_suspected` parmi `HARNESS_UI`, `HARNESS_GATEWAY`, `HARNESS_ENGINE`, `HARNESS_BRIDGE`, `HARNESS_PERSISTENCE`, `HARNESS_GOVERNANCE`, `PROVIDER_OR_NETWORK`, `MODEL_OUTPUT`, `TEST_RUNNER`, `FIXTURE_OR_ENVIRONMENT`, `UNKNOWN` ; utiliser `origin_confidence=CONFIRMED|PROBABLE|UNKNOWN`, une preuve, des hypothèses alternatives et la dernière frontière observable. Un HTTP 500, un timeout ou une réponse invalide ne suffisent pas à établir l'origine. Un défaut de comportement après un incident peut être confirmé comme défaut du harnais alors que l'origine de l'incident initial reste inconnue.

## 2. Indépendance stricte du framework Python

Le projet de tests doit fonctionner depuis son propre répertoire. Il reste autonome pour les tests d’un VSIX existant ; la campagne FULL exige en plus un accès à une commande de build externe autorisée (checkout de build ou script fourni), configurée par le développeur. Cette dépendance opérationnelle pour produire un artefact ne crée aucune dépendance de code ni de packaging Python vers le harnais.

### 2.1 Autorisé

- Déclencher la procédure de build existante via un processus externe configuré, sans importer son code, sans modifier les sources du produit et sans publier ; recevoir et valider le VSIX produit. Lire aussi un VSIX fourni en mode ARTIFACT_ONLY explicitement distinct.
- Installer l'artefact dans une instance VS Code de qualification isolée ; piloter les contrôles réellement visibles.
- Utiliser les interfaces existantes de VS Code, les sélecteurs accessibles, le pilote Electron/CDP déjà disponible si autorisé, et les mécanismes d'authentification existants.
- Observer les logs DEBUG produits par l'extension installée, les processus qui appartiennent à l'instance de test, les résultats des commandes, les fichiers de test et les états Git.
- Observer les API de statut déjà autorisées et les métadonnées SQLite en lecture seule, si nécessaire et compatible avec la gouvernance, sans contourner les contrôles.
- Consulter les référentiels d'exigences fournis au projet de tests (documents Markdown, matrice de conformité, rapports), sans les rendre nécessaires au démarrage du runner pour les cas déjà définis.

### 2.2 Interdit

- Importer les modules Python du bridge produit, appeler directement les méthodes Java internes, charger des classes du harnais dans le runner ou dépendre d'un chemin absolu vers son code source.
- Copier le moteur Java, la Gateway, le bridge Vibe ou leur logique métier dans le projet de tests pour simuler un résultat.
- Modifier les sources, scripts de build, fichiers de configuration ou ressources du dépôt produit pour produire le VSIX. Le runner appelle uniquement la procédure externe existante ; ses sorties habituelles de compilation et packaging sont autorisées dans l’environnement de build approuvé. Ne pas exécuter de git reset/clean sur le dépôt de build.
- Modifier les sources Java/TypeScript/Python du produit, son VSIX, ses dépendances, ses paramètres de sécurité, ses quotas ou ses ressources signées pour faire passer un test.
- Ajouter un endpoint de test, une instrumentation intrusive, un contournement de signature, un accès privilégié ou une interface cachée dans le harnais.
- Écrire dans SQLite pour fabriquer un état, une consommation, une autorisation, un résultat ou une progression.
- Remplacer un clic utilisateur par un appel direct à un endpoint métier dans un scénario annoncé E2E UI. Les tests de contrat API autorisés sont classés séparément.

La frontière de test est le VSIX installé. Les observations internes disponibles servent de preuves complémentaires, pas de raccourci pour simuler le fonctionnement.

Si le dossier de tests se trouve physiquement sous un repository plus grand, cette proximité n'autorise aucun couplage ni modification du reste du repository. Toute modification permanente doit rester dans le périmètre du projet de tests, y compris son fichier d'exclusion Git si nécessaire. Si une telle exclusion ne peut pas être définie localement sans toucher le produit, utiliser un répertoire de résultats externe non suivi.

## 3. Cible réelle, gouvernance et limites d'autorisation

- En campagne FULL, utiliser exclusivement le VSIX **DEBUG** issu du build réel de cette campagne ; vérifier son identité avant et après installation. Un VSIX préexistant est permis seulement dans un profil ARTIFACT_ONLY distinct, qui ne valide pas le build courant.
- Sélectionner exclusivement le modèle GLM autorisé (alias historique `glm-5.3-azure`, à vérifier au runtime). Identifier le modèle résolu et le provider effectif, pas seulement la valeur affichée dans le sélecteur. Aucun fallback silencieux vers un autre modèle.
- Laisser l'extension charger `ai-harness-config` et `ai-policies` via son mécanisme normal de provisioning GitLab d'entreprise. Vérifier les versions réellement actives, les manifestes, les watermarks et la validation de signature avec les preuves disponibles.
- Réutiliser la configuration de qualification et la chaîne de confiance actuellement autorisées. Le token de gouvernance a été indiqué comme validé ; contrôler son fonctionnement réel sans afficher ni recopier sa valeur.
- Ne pas remplacer les ressources d'entreprise par des ressources fictives dans la campagne réelle, ni demander une nouvelle clé de production. Ne jamais modifier, signer ou publier une ressource active de production pour tester une anomalie.
- Utiliser uniquement les accès aux fournisseurs, services Sonar/Xray, GitLab et dépôts de dépendances explicitement autorisés ; ne pas explorer ni scanner des services non prévus.
- Les tests de panne, de quotas, de signature invalide et de révocation nécessitant des conditions artificielles sont exécutés dans un profil de qualification isolé et autorisé. Si un mécanisme de fixture existe, le réutiliser ; sinon déclarer le scénario bloqué ou couvert par un test de contrat distinct. Ne pas désactiver la sécurité.
- Aucun push, merge distant, publication de MR, déploiement, exécution de commande destructive hors sandbox ni publication du VSIX.
- La campagne détecte et rapporte les anomalies. Elle ne corrige pas automatiquement C02–C07 ni les défauts du produit. Les corrections autorisées concernent exclusivement le framework de test.

## 4. Référentiels et niveaux de preuve

Les documents de référence, s'ils sont fournis, sont les prompts finaux des Phases 1 et 2, D01–D13 et leurs sous-exigences, `audit-phases-1-2.md`, `inventaire-technique-ods-phases-1-2.md`, `investigation-c01.md`, `0-c01.md`, le RAF et la matrice de qualification C01. Les utiliser comme spécifications, non comme preuves d'une réalisation actuelle.

C01 comporte historiquement 178 sous-exigences (13+15+16+16+20+22+25+21+30) et 300 scénarios de vérification (22+24+28+30+36+40+45+40+35). Vérifier les identifiants réels du référentiel ; ces nombres ne sont ni un nombre imposé de tests Python distincts, ni une preuve de couverture.

Établir une matrice atomique `requirement_id → scenario_id → assertion_id → evidence → verdict`. Les scénarios du présent prompt sont obligatoires en fonction des capacités et droits applicables ; compléter avec les parcours supplémentaires découverts. Une fonctionnalité obligatoire absente est une non-conformité, pas un cas non applicable.

Classer chaque preuve : `BUILD_REAL` (commande de build réellement exécutée et artefact frais contrôlé), `INSTALL_REAL` (installation et activation dans le VS Code dédié), `E2E_REAL_GLM` (UI réelle, VSIX, GLM, ressources réelles), `E2E_CONTROLLED` (UI réelle avec condition contrôlée autorisée), `CONTRACT` (interface testée directement), `EXTERNAL_SUITE` (preuve d'une suite préexistante effectivement fournie/exécutée sur la bonne révision), `OBSERVATION_ONLY` ou `UNVERIFIED`. Ne pas confondre ces catégories. Les exigences purement internes non démontrables en boîte noire restent à compléter par des preuves externes compatibles ou sont NON_VERIFIABLE ; ne jamais déclarer une couverture exhaustive fictive.

# PARTIE A — ARCHITECTURE AUTONOME DU FRAMEWORK

## 5. Inspection et prérequis

Identifier le dossier Python existant et ses fichiers réels : runner, configuration, framework, driver VS Code/Electron, pilotes WebView, mécanismes d'installation, assertions, logs, dépendances et tests existants. Réutiliser ces composants lorsqu'ils sont fiables. Ne pas imposer une deuxième suite concurrente ni remplacer gratuitement le framework.

Documenter les prérequis réellement vérifiés : OS, version Python minimale et testée, environnement virtuel, dépendances verrouillées, version de VS Code compatible avec le VSIX, pilote d'automatisation autorisé (par exemple Playwright Python/CDP si déjà utilisé), Git, espace disque, JDK/Maven/Node ou autres outils nécessaires aux **projets testés**, accès réseau d'entreprise et services applicables. Les versions exactes ne doivent pas être inventées. Les dépendances du framework doivent rester indépendantes de celles du produit. Aucun téléchargement dynamique non autorisé sur le poste.

Structure indicative à adapter à l'existant :

```text
<projet-tests-python-independant>/
  README.md
  pyproject.toml ou requirements verrouillés
  config/
    campaign.example.yaml
    projects.example.yaml
  scenarios/
    startup/ governance/ starter/ chat/ quality/ security/ git/
    review/ phase1/ phase2/ c01/ resilience/ performance/
  support/
    build_adapter.py       # appel externe, contrôle de fraîcheur et manifeste du VSIX
    vscode_driver.py       # profil clair, installation et pilotage UI
    extension_driver.py    # actions des onglets et observations
    project_registry.py    # configuration et préconditions projets
    workspace_manager.py   # copies isolées, baseline, restauration
    git_cleanup.py         # inventaire et suppression des branches du test
    assertions.py          # oracles objectifs
    gateway_observer.py    # observation autorisée, facultative
    sqlite_observer.py     # lecture seule, facultative
    log_collector.py       # collecte continue, rotations, redaction
    correlation.py         # identifiants et chronologies
    metrics_collector.py   # mesure sans double comptage
    report_generator.py    # rapports et export des preuves
  run_campaign.py
  tests/                  # tests unitaires du framework lui-même
  .campaign-results/      # ignoré Git, ou répertoire externe configurable
```

Les noms ci-dessus sont des exemples, pas des chemins imposés. Ne réorganiser l'existant que si nécessaire. Ajouter des tests du framework pour sa restauration, sa corrélation, ses parseurs et son reporting.

## 6. Configuration des projets par les développeurs

Aucun projet n'est codé en dur. Un fichier local configurable permet de déclarer plusieurs projets, leurs chemins, leur état de référence, leurs prérequis et les scénarios qui leur conviennent. Un projet de référence peut être un clone local existant, un projet non Git si le scénario ne requiert pas Git, ou une fixture fournie par le développeur. Un projet distant n'est utilisé que via un accès autorisé et une copie de qualification.

Exemple de configuration (noms et chemins fictifs) :

```yaml
projects:
  - id: spring-demo
    source_path: "C:/qualification/projects/spring-demo"
    baseline:
      kind: git_commit
      ref: main
      commit: null              # résoudre et figer au démarrage ; ne pas suivre main ensuite
    workdir: "C:/qualification/workspaces/spring-demo"
    commands:
      compile: ["mvn", "-B", "compile"]
      test: ["mvn", "-B", "test"]
      verify: ["mvn", "-B", "verify"]
    enabled_suites: [starter, chat, quality, security, git, c01]
    fixtures:
      task_service: "src/main/java/example/TaskService.java"
      expected_error: "TaskNotFoundException"
      sonar_issue_selector: "<identifiant configure>"
      coverage_target: 80
    oracle_manifest: "config/oracles/spring-demo.yaml"
  - id: legacy-java
    source_path: "C:/qualification/projects/legacy-java"
    baseline:
      kind: local_snapshot       # uniquement si explicitement sélectionné
    workdir: "C:/qualification/workspaces/legacy-java"
    commands:
      test: ["mvn", "-B", "test"]
    enabled_suites: [chat, quality, git]
```

Le mode `git_commit` fixe le SHA initial et crée une copie correspondant à ce SHA sans modifier le projet source. Le mode `local_snapshot` capture l'état local choisi, y compris les modifications non commitées et fichiers non suivis autorisés, sans supposer qu'un `git reset` suffit. Ne recopier ni secrets ni données interdites ; si une exclusion empêche une reproduction exacte, signaler la limite et rejeter le profil lorsque nécessaire. Ne suivre ni liens symboliques ni jonctions hors périmètre. Ne pas modifier le projet source pour construire les fixtures.

Valider la configuration avant tout test : chemins canoniques, source et cible distinctes, absence de chevauchement avec les rapports, permissions, Git/branche/commit, commandes disponibles, scénarios applicables, services accessibles, fichiers et oracles attendus. Les commandes sont des arguments structurés, jamais une chaîne shell arbitraire issue du LLM. Les commandes de build et de validation doivent être explicitement autorisées et adaptées à l'OS.

Les fixtures et prompts sont paramétrés par des données connues du projet. Si `TaskService.java` ou `calculateTotal` n'existe pas, utiliser l'équivalent configuré et son oracle ; ne pas inventer un fichier ni modifier le projet original. Un test incompatible avec tous les projets sélectionnés est BLOQUE ou NON_APPLICABLE selon l'exigence, pas PASS.

## 7. Configuration de campagne

Exemple à adapter au runner existant :

```yaml
campaign:
  name: ods-e2e
  profile: full
  continue_on_failure: true
  resume_interrupted: true
  max_parallel_jobs: 1
  max_duration_seconds: null     # valeur obligatoire résolue par profil autorisé
  max_provider_tokens: null      # plafond de campagne autorisé, distinct des quotas produit
  max_provider_calls: null       # borne explicite
  allow_fault_injection: false   # active uniquement dans la campagne contrôlée
  repetitions: 1
  baseline_run: null             # référence facultative à une campagne antérieure comparable

build:
  mode: fresh_external          # obligatoire en full ; artifact_only dans une campagne distincte
  working_directory: "<répertoire de build externe autorisé>"
  command: []                   # arguments de la vraie commande DEBUG, à renseigner
  artifact_output: "<chemin ou contrat de sortie du VSIX>"
  timeout_seconds: null         # borne positive obligatoire
  profile_reference: "<profil de build local autorisé existant>"
  expected_extension_id: "<publisher.extension réel>"
  expected_build_mode: DEBUG
  allow_publish: false

target:
  vsix_path: null               # résolu depuis build-receipt.json en full ; explicite en artifact_only
  expected_build_mode: DEBUG
  expected_model_alias: "<alias GLM autorisé>"
  vscode_executable: "<chemin local>"
  vscode_profile_name: "ODS-E2E-TEST"
  theme: "Light Modern"         # confirmer la disponibilité dans la version installée
  visible_window: true
  window_title_prefix: "[ODS-E2E TEST]"
  user_data_dir: "<répertoire appartenant au runner>"
  extensions_dir: "<répertoire appartenant au runner>"
  retain_test_window_after_run: false

governance:
  source: enterprise_gitlab
  require_signed_harness: true
  require_signed_policy: true
  expected_versions: {}          # optionnel : ne pas inventer de versions

projects_file: "<configuration locale>"
results_root: "<dossier non suivi indépendant des workspaces>"
```

Aucune clé, mot de passe, token ou URL confidentielle dans une configuration versionnée. Réutiliser les mécanismes d'authentification autorisés et références sécurisées existantes. Vérifier la disponibilité des accès sans les exposer. Les paramètres absents nécessaires à la sécurité doivent être validés avant exécution coûteuse. Une campagne complète doit être bornée par durée, requêtes, tokens et retries ; ne pas lancer de charge massive ou de saturation automatique du fournisseur. Les plafonds de campagne s'ajoutent aux contraintes du produit et ne les remplacent pas.

## 8. Préparation et pilotage réel du VS Code de test

### 8.1. Enchaînement obligatoire de la campagne FULL : build → installation → activation → E2E

Le runner est responsable du cycle complet. Aucun scénario fonctionnel ne démarre avant la réussite des portes suivantes :

| Porte | Précondition impérative | En cas d'échec |
|---|---|---|
| P0 — Préflight | Configuration autorisée, références projet figées, isolation, budgets de campagne et outils disponibles | Bloquer le périmètre concerné ; pas d'appel LLM |
| P1 — Build DEBUG | Commande externe réellement exécutée avec succès, artefact frais identifié et validé | Build FAIL/BLOCKED ; ne pas utiliser un ancien VSIX |
| P2 — Instance de test | Fenêtre VS Code visible, profil dédié en thème clair, répertoires et processus isolés | Ne pas installer dans l'instance ordinaire |
| P3 — Installation | VSIX exact installé dans le profil de test, extension activée, identité vérifiée | Bloquer les E2E |
| P4 — Connexion | Session autorisée, ressources GitLab signées chargées, SQLite prêt, GLM sélectionné et effectivement résolu | Bloquer les scénarios dépendants, préserver les diagnostics |
| P5 — Qualification | Tests E2E sur ce VSIX installé et cette instance, restauration après chaque scénario | Poursuivre les scénarios indépendants si sûr |
| P6 — Clôture | Preuves collectées, branches supprimées, projets restaurés, rapport consolidé | Qualification partielle/non conforme si nécessaire |

P1 est un véritable test automatisé de build du VSIX, pas une simple recherche d'un fichier `.vsix`. P2/P3 sont des tests à part entière. La campagne `full` ne saute jamais ces portes. Le build se fait une fois pour une campagne cohérente, pas à chaque scénario ; une correction du produit ou une reconstruction crée une nouvelle identité d'artefact et un nouveau run ou segment explicitement séparé.

### 8.2. Contrat du build externe, sans couplage au code produit

Utiliser un adaptateur Python de subprocess vers la commande de build DEBUG existante, fournie par le développeur. Identifier la vraie procédure locale (`tools/build.py` si c'est réellement l'entrée actuelle, ou wrapper externe), le répertoire de travail, les arguments du mode DEBUG, le profil de qualification et la configuration autorisée de gouvernance. Ne pas inventer d'option `--debug`, de chemin, de version de JDK ou de commande. Si l'accès est absent, enregistrer BLOCKED. Les commandes de build sont des arguments configurés et validés, jamais une commande arbitraire issue de GLM ; si le wrapper Windows exige un interpréteur, utiliser uniquement l'invocation prévue et contrôlée. Pas de nouveau pipeline de packaging, de nouvelle signature ou de publication. Réutiliser la chaîne de confiance locale existante ; ne pas modifier les ressources GitLab actives.

Avant l'appel : identifier le checkout et les changements locaux si accessibles, capturer leurs empreintes et le manifeste des sorties VSIX préexistantes, contrôler les versions Java/Maven/Node/Python et la disponibilité des dépôts d'entreprise ; ne pas nettoyer destructivement le checkout. Utiliser un répertoire de sortie neuf dédié si la procédure le permet. Si elle ne le permet pas, utiliser son manifeste de sortie ou une preuve de packaging fraîche reliée au processus courant ; un fichier simplement existant ou une date récente ne suffit pas. Une reconstruction reproductible peut produire le même SHA-256 ; elle reste fraîche si le reçu du build courant et ses preuves l'établissent.

Exécuter le build avec timeout et collecte continue de stdout/stderr redigés, codes de sortie et durée monotone. Détecter un échec même si un VSIX plus ancien reste disponible. Contrôler le fichier produit : archive lisible sans extraction non sûre, identité extension, version, compatibilité `engines.vscode`, mode DEBUG par preuves du build et contenu observable, JAR/JS/bridge et dépendances attendus selon le contrat de packaging réel, configuration non sensible. Ne pas confondre signature des ressources de gouvernance et signature éventuelle du paquet VSIX. Produire `build-receipt.json` avec identifiant de build, révision ou UNKNOWN, commande redigée, code de sortie, preuve de fraîcheur, chemin, taille, SHA-256, identité, mode et preuves. Copie stable du fichier si autorisée dans les artefacts de campagne ; vérifier le hash avant installation. Un succès de compilation seul ne valide pas le packaging.

Pseudo-code d'inspiration (adapter au runner et aux commandes réelles) :

```python
receipt = run_external_debug_build(config.build)  # subprocess, timeout, capture, preuve de fraîcheur
assert receipt.exit_code == 0
verify_debug_vsix(receipt.path, receipt.sha256, config.target)
persist_build_receipt(receipt)
instance = launch_visible_owned_vscode(config.target, test_workspace)
verify_isolated_light_profile(instance)
install_exact_vsix(instance, receipt.path)  # UI réelle ou CLI ciblée vers le même profil
reload_owned_window_if_required(instance)
verify_active_installed_extension(instance, receipt)
verify_governance_and_glm(instance)
run_selected_e2e_scenarios(instance, receipt)
```

Ne pas créer de stub qui renvoie un succès. En cas d'échec, bloquer les tests dépendants et conserver les preuves. Une campagne ARTIFACT_ONLY est autorisée pour diagnostiquer un VSIX fourni, avec `BUILD_NOT_RUN` et aucune validation de P1 ; elle n'est pas le profil FULL demandé.

### 8.3. Instance visible, distincte du VS Code ordinaire

Ouvrir une vraie fenêtre VS Code Desktop (pas de WebView simulée, pas de test dans une fenêtre utilisateur existante). Utiliser un répertoire de données utilisateur et un répertoire d'extensions propres au runner, distincts des répertoires usuels ; créer ou sélectionner un profil nommé `ODS-E2E-TEST`. Détecter les restrictions de Portable Mode, de la version installée et des politiques entreprise. Si les options d'isolation sont ignorées, arrêter avant installation. Le profil de test est toujours identifiable, même lorsque le VS Code ordinaire est lui aussi clair : préfixe de titre `[ODS-E2E TEST]`, thème clair, profil distinct, PID/instance et workspace contrôlés. Le thème clair est obligatoire pour la campagne principale ; ne pas suivre automatiquement le thème sombre du système. Ne pas copier le profil utilisateur ordinaire ni ses secrets. Utiliser les mécanismes de connexion autorisés du produit.

Exemple de configuration VS Code à appliquer uniquement aux réglages du profil de qualification, via mécanisme supporté ou UI réelle (vérifier les noms sur la version utilisée) :

```json
{
  "workbench.colorTheme": "Light Modern",
  "window.autoDetectColorScheme": false,
  "window.title": "[ODS-E2E TEST] ${rootName} — ${appName}",
  "extensions.autoUpdate": false
}
```

Vérifier la valeur réellement appliquée, le profil actif et la lisibilité de l'interface et de la WebView. Un réglage écrit dans un fichier mais non appliqué ne suffit pas. Si `Light Modern` est indisponible, sélectionner un thème clair intégré réellement disponible et le noter. Prendre une capture avant installation, après activation et au début de la campagne. Pour les contrôles historiques de thème sombre/contraste de D11/D12, utiliser seulement un profil complémentaire distinct explicitement autorisé ; le profil principal reste clair. En l'absence de ce profil complémentaire, marquer la preuve visuelle correspondante UNVERIFIED, sans prétendre avoir testé le thème sombre.

Exemple de commandes officielles (syntaxe à adapter à l'OS et à la version de VS Code réelle) :

```powershell
code --user-data-dir "<test-user-data>" --extensions-dir "<test-extensions>" --profile "ODS-E2E-TEST" --new-window "<workspace-test>"
code --user-data-dir "<test-user-data>" --extensions-dir "<test-extensions>" --profile "ODS-E2E-TEST" --install-extension "<VSIX-DEBUG-du-build>"
code --user-data-dir "<test-user-data>" --extensions-dir "<test-extensions>" --profile "ODS-E2E-TEST" --list-extensions --show-versions
```

La fenêtre de test est ouverte avant l'installation. Installer via la commande Extensions: Install from VSIX dans cette fenêtre si le driver existant le permet, sinon via la CLI ciblée ci-dessus. Recharger la même instance isolée si nécessaire, en vérifier le profil, le workspace et l'extension active. Ne pas utiliser `--extensionDevelopmentPath`, F5, le code source non packagé, une ancienne extension ou une WebView standalone comme cible E2E. Ne jamais utiliser un PID, port de debugging, fenêtre, profil ou chemin global sans vérifier son appartenance à la campagne. Le port CDP, s'il est nécessaire et autorisé, reste local et isolé. Ne jamais interrompre ni modifier l'instance ordinaire. Ne jamais désactiver la sécurité, Workspace Trust ou la vérification des extensions pour automatiser l'installation.

Vérifier l'identité de l'extension active à partir des informations exposées par VS Code, du chemin d'installation contrôlé et des empreintes des fichiers embarqués pertinents ; une version identique affichée ne suffit pas. Désactiver les mises à jour automatiques uniquement dans le profil de qualification si autorisé, afin que le VSIX testé reste inchangé. À chaque changement de workspace, redémarrage ou reconnexion du driver, confirmer l'identité du profil, de l'artefact, du modèle et du projet. Les opérations CLI de sélection/installation sont distinctes des actions E2E : le scénario métier est déclenché uniquement par les commandes, formulaires et boutons réels de l'extension installée.

### 8.4. Pilotage et garde-fous

Utiliser une instance dédiée avec répertoire utilisateur et extensions isolés (`--user-data-dir`, `--extensions-dir` si supportés), un profil de qualification et un port de pilotage local protégé lorsque nécessaire. Ne pas exposer CDP au réseau ni automatiser des instances utilisateur non autorisées. Installer uniquement le VSIX produit par P1 (ou le VSIX explicitement fourni en ARTIFACT_ONLY), vérifier son ID, version, mode DEBUG et empreinte dans le workspace de test déjà ouvert. Attendre la disponibilité réelle de l'extension, de la Gateway, du moteur, de SQLite, de la session et des ressources ; ne pas assimiler port ouvert à disponibilité métier.

Piloter l'interface comme un utilisateur : sidebar, onglets, formulaires, saisie, sélecteur GLM, streaming, plan, revue, autorisations, annulation et reprise. Utiliser des sélecteurs stables issus de l'interface réelle (rôles, labels, identifiants existants) ; ne pas inventer de sélecteurs ni demander des changements du produit. Utiliser des attentes fondées sur les événements et les états avec délais bornés, pas des `sleep` fixes arbitraires. Distinguer WAITING_APPROVAL légitime, progression active, blocage et état terminal.

Pour les autorisations, le scénario déclare explicitement ce qu'il accepte et ce qu'il refuse. Le driver valide l'action, sa catégorie, son périmètre et la proposition affichée avant de cliquer. Ne jamais cliquer sur tous les boutons d'approbation par défaut. Ne pas accepter implicitement un élargissement de périmètre, un push ou une commande imprévue. Pour un effet potentiellement externe, appliquer les protections d'entreprise et limiter les fixtures au périmètre autorisé.

## 9. Identité de l'artefact et de la session

Avant et après installation, conserver : identifiant et reçu du build, nom, taille, SHA-256 du VSIX, extension ID/version, mode DEBUG, version VS Code, OS, runtimes et composants embarqués identifiables, date de build, référence source si disponible (sinon UNKNOWN), identité de l'extension réellement chargée, modèle demandé/résolu, provider/transport, versions et empreintes des ressources actives, statut de migration SQLite, configuration non sensible réellement observée. Ne pas prétendre connaître un commit source absent de l'artefact.

Associer tous les résultats à l'empreinte du VSIX testé. Si un nouvel artefact est fourni, créer une nouvelle campagne. Aucun résultat de l'ancien VSIX ne constitue une preuve automatique du nouveau. Le runner ne fabrique ni ne modifie lui-même l'artefact : il déclenche le build externe autorisé et conserve le reçu correspondant.

# PARTIE B — ISOLATION ET RESTAURATION APRÈS CHAQUE TEST

## 10. Stratégie obligatoire : référence protégée, workspace jetable

Le développeur configure le projet source. Le framework capture une référence figée et travaille uniquement dans un répertoire de test dédié. Le projet source n'est jamais utilisé comme cible d'écriture du harnais.

Le répertoire de travail configuré doit retrouver l'état initial de référence après chaque scénario. Une nouvelle copie indépendante avant le scénario suivant est acceptable, à condition que l'état final restauré soit également vérifié et que le répertoire attendu soit disponible. Préférer une copie complète indépendante ou un clone local indépendant sans objets Git partagés modifiables ; un `git worktree` partage des références et ne doit pas être utilisé sans gestion explicite des branches partagées et preuve d'absence d'effet sur la source. Ne pas utiliser de hardlinks, jonctions ou symlinks vers le projet source pour des fichiers modifiables. Gérer explicitement sous-modules, Git LFS, dépôts imbriqués et fichiers ignorés si applicables ; sinon signaler la limite.

Ne jamais exécuter `git reset --hard`, `git clean -fdx` ou `git branch -D` sur un répertoire utilisateur, le projet source, un dépôt partagé ou une cible non vérifiée. Ces commandes ne sont pas nécessaires si une copie indépendante est détruite et recréée. Tout nettoyage destructif éventuel doit être limité à un workspace appartenant au framework, vérifié par chemin canonique, marqueur d'appartenance, identifiant de campagne et inventaire. Refuser les chemins racine, les chemins hors sandbox, les liens de redirection et les cibles ambiguës. Ne jamais supprimer des branches distantes ni les branches préexistantes de la référence.

## 11. Baseline complète et inventaire Git

Avant le premier test de chaque projet :

- Figer le commit/référence ou snapshot autorisé ; conserver le manifeste des fichiers (chemin relatif, type, taille, hash SHA-256, mode pertinent), l'état Git porcelain, HEAD, branche active, références locales, remotes (anonymisés), présence de fichiers suivis, non suivis et ignorés pertinents, et état initial des conflits si un scénario en requiert.
- Pour les copies de référence, conserver les métadonnées suffisantes pour restaurer les fichiers et branches ; ne pas exiger une identité byte-for-byte du répertoire `.git` si le clone ou la restauration change des métadonnées techniques sans modifier l'état Git observable.
- Capturer aussi une empreinte de contrôle du projet source dans le périmètre autorisé ; vérifier qu'il n'a pas été modifié par la campagne.
- Identifier la configuration de build, les services, les données de test et l'oracle ; exclure toute donnée personnelle ou sensible non nécessaire.

Avant **chaque scénario indépendant**, reconstruire ou vérifier le workspace de travail à l'état initial, enregistrer les branches locales présentes (`git for-each-ref` ou équivalent), HEAD et empreintes ; ajouter les fixtures du scénario via le mécanisme prévu. Une fixture contenant un conflit préparé constitue l'état initial de ce scénario, pas une pollution du scénario précédent.

## 12. Nettoyage garanti par le runner

Utiliser un protocole de cycle de vie équivalent à celui-ci (pseudo-code Python à adapter) :

```python
with campaign_lock(project_id):
    workspace = prepare_owned_workspace(project_config, baseline)
    record_initial_state(workspace)
    outcome = None
    try:
        start_or_attach_owned_vscode(workspace)
        outcome = run_scenario(scenario, workspace)
    except Exception as exc:
        outcome = classify_test_failure(exc)
    finally:
        try:
            request_authorized_stop_if_needed()
            wait_for_quiescence_or_stop_owned_test_processes()
            collect_and_flush_evidence(outcome, workspace)
            inventory_created_branches_and_effects(workspace)
        finally:
            restore_workspace_from_baseline(workspace)
            verify_workspace_matches_baseline(workspace)
            verify_created_branches_absent(workspace)
            verify_reference_project_unchanged(project_config)
            persist_cleanup_verdict()
```

Ce pseudo-code n'autorise pas de stopper des processus appartenant à d'autres utilisateurs. Le nettoyage doit gérer le cas où l'arrêt du harnais échoue ou où une requête distante reste en cours : isoler le workspace, bloquer la prochaine exécution qui pourrait le réutiliser et signaler l'incertitude. Ne pas démarrer un scénario concurrent dans une cible en cours de modification. Une restauration locale n'annule pas les consommations LLM ni les effets distants déjà réalisés ; ces effets doivent être recensés et traités selon les autorisations.

Le nettoyage est obligatoire en PASS, FAIL, timeout, annulation et exception du test. `finally` et les finalizers pytest ne couvrent pas tous les arrêts brutaux : persister un manifeste durable de propriété et un état de nettoyage, installer une gestion raisonnable des signaux supportés, et lors de la prochaine exécution détecter les workspaces et processus de test orphelins avant reprise. Ne restaurer que des cibles dont la propriété est démontrée.

### 12.1 Suppression de toutes les branches créées par le test

Calculer la différence entre les références locales avant et après le scénario. Inclure les branches créées par les tests, par les outils et par l'extension (par exemple branches de remédiation). Dans la copie jetable, revenir d'abord à l'état de référence via la procédure de restauration, puis supprimer les références nouvelles en vérifiant que rien ne touche la source. Si la copie est supprimée et recréée, vérifier que les références nouvelles sont absentes de la copie restaurée. Ne pas utiliser de préfixe générique seul comme preuve de propriété d'une branche. Les branches préexistantes et leurs SHAs doivent être préservés.

Conserver avant nettoyage `branches_before.json`, `branches_after.json`, `branches_created.json`, `git-status-before.txt`, `git-status-after.txt`, le diff et `cleanup-verification.json`. Si une branche créée existe déjà dans un dépôt partagé ou a été poussée contrairement à la politique, ne pas la supprimer à distance automatiquement : signaler une anomalie critique et demander la procédure autorisée.

### 12.2 Critères de restauration

- HEAD/branche/commit équivalents à la référence attendue.
- Fichiers et empreintes dans le périmètre de la baseline identiques, état Git identique (y compris les fichiers non suivis pertinents si le snapshot en comporte).
- Aucune branche créée par le scénario ne subsiste ; aucune branche préexistante perdue.
- Aucun processus de test résiduel capable d'écrire dans le workspace restauré.
- Projet source inchangé.
- Logs, diffs et rapports toujours disponibles hors du workspace restauré.

Enregistrer un verdict `CLEANUP_PASS`, `CLEANUP_FAIL` ou `CLEANUP_UNVERIFIED` séparé du verdict fonctionnel. Un scénario fonctionnel PASS avec nettoyage échoué ne constitue pas un PASS global. Mettre la cible en quarantaine et poursuivre seulement les autres projets/scénarios réellement indépendants. Ne jamais masquer une restauration incomplète.

## 13. Scénarios multi-étapes et état persistant

Les tests de reprise, compaction, plusieurs tours, approbation cumulative, interruption et restauration sont **un seul scénario** comportant plusieurs étapes ; ne pas remettre le workspace à zéro entre ces étapes. À la fin du scénario entier, restaurer le workspace et son environnement de test. Les scénarios de performance chaud/froid utilisent des profils distincts ou des séquences explicitement contrôlées. Le runner ne réinitialise pas les quotas réels du fournisseur ou de la politique ; il mesure leur consommation. Les données SQLite de qualification peuvent être isolées par scénario, sauf lorsque la continuité est précisément l'objet du test. Toute base observée doit rester en lecture seule ; aucune édition pour simuler un succès.

# PARTIE C — PLAN DE TESTS IMPOSÉ

## 14. Format obligatoire d'un scénario et des assertions

Chaque scénario possède un identifiant stable, ses exigences, son projet/fixture, préconditions, actions UI exactes à l'implémentation, prompt versionné si applicable, oracles, preuves, délais et bornes, classification E2E réelle/contrôlée/contrat, nettoyage. Les tableaux suivants sont le catalogue minimal à implémenter. Un scénario paramétré peut être exécuté plusieurs fois ; ne pas multiplier les appels GLM inutiles lorsque plusieurs assertions peuvent être vérifiées sur le même scénario.

Un oracle du harnais ne doit pas être uniquement un message `SUCCEEDED`, une réponse finale du modèle ou un texte d’interface. Pour une modification, vérifier le diff exact autorisé, les hashes et le comportement testé ; pour une génération, exécuter les validations réelles ; pour Sonar/Xray, comparer les scans du même périmètre. Pour une demande de lecture, observer la lecture, sa version, la transmission du résultat, le streaming, le statut et l’absence d’écriture ; les faits déterministes de la fixture servent de sentinelles de transmission/contexte et de résultat de tâche distinct, pas d’évaluation des connaissances de GLM. Aucun LLM juge ni réponse libre notée. Appliquer les deux verdicts et les règles d’attribution de §1.1.

## 15A. BLD — Build DEBUG externe obligatoire (D05, D13, C01.9)

| ID | Actions / situation | Assertion objective et preuve |
|---|---|---|
| BLD-01 | Valider configuration de la commande de build et du profil | Entrée réelle, chemins autorisés, paramètres DEBUG et non-publication ; manifeste préflight |
| BLD-02 | Vérifier les prérequis du build produit | Versions réellement disponibles et compatibles avec les scripts existants ; aucune version supposée |
| BLD-03 | Capturer révision/état et sorties préexistantes | Référence du code courant si observable ; changements utilisateur préservés |
| BLD-04 | Déclencher réellement la commande de build DEBUG | Processus démarré, arguments redigés, durée, code de sortie et stdout/stderr conservés |
| BLD-05 | Vérifier compilation et packaging selon étapes réelles | Aucune erreur non traitée ; ne pas confondre compilation réussie et VSIX généré |
| BLD-06 | Identifier le VSIX issu de cette exécution | Reçu et preuve de fraîcheur ; absence de repli sur artefact ancien |
| BLD-07 | Inspecter ZIP/manifest du VSIX | Archive lisible, identité, version, compatibilité VS Code, contenu embarqué attendu |
| BLD-08 | Vérifier DEBUG figé par le build | Preuve de profil et de configuration, à confirmer au runtime par START/GOV |
| BLD-09 | Contrôler configuration de provisioning | Références signées et profil autorisé, aucune modification de politique ni publication |
| BLD-10 | Figer le SHA-256 et les empreintes des composants | `build-receipt.json` complet, hash identique avant installation |
| BLD-11 | Simuler échec du wrapper de build dans les tests du runner | FAIL/BLOCKED et aucun E2E sur un VSIX ancien ; test sans toucher au produit |
| BLD-12 | Simuler build réussi sans nouvel artefact ou artefact ambigu | Refus de la campagne, pas de sélection implicite |
| BLD-13 | Simuler timeout/arrêt du processus de build appartenant au runner | Diagnostic, preuve conservée, aucun lancement dépendant |
| BLD-14 | Contrôler absence de changement de sources et de publication | Diff des fichiers suivis préservé ; sorties de compilation normales distinguées ; aucune action distante d'écriture |

BLD-11 à BLD-13 vérifient les garde-fous du framework en utilisant un wrapper de test externe contrôlé, pas en cassant le produit. Ils ne remplacent pas BLD-04 et BLD-06. Les essais de build NORMAL éventuellement demandés par D05/D13 sont des preuves complémentaires séparées, pas le build cible de la campagne GLM DEBUG.

## 15B. INST — Profil clair, installation et identité de la cible réelle

| ID | Actions / situation | Assertion objective et preuve |
|---|---|---|
| INST-01 | Comparer chemins profil/extension avec l'instance ordinaire | Aucun chevauchement ni réutilisation de répertoire personnel |
| INST-02 | Ouvrir VS Code Desktop dédié avant installation | Fenêtre visible, profil ODS-E2E-TEST, workspace correct, PID attribuable |
| INST-03 | Appliquer thème clair intégré | Thème actif réellement clair, pas seulement JSON écrit ; capture |
| INST-04 | Contrôler titre et identité visuelle | Préfixe TEST visible et profil actif identifié ; VS Code ordinaire inchangé |
| INST-05 | Vérifier état initial du profil | Extension ancienne non active, aucune mise à jour concurrente, identité contrôlée |
| INST-06 | Installer le VSIX du reçu P1 dans la fenêtre/profil de test | Installation réelle ciblée, SHA avant installation identique au reçu |
| INST-07 | Vérifier extension installée et composants | ID/version/empreintes correspondant au VSIX construit ; pas de source de développement |
| INST-08 | Recharger la fenêtre dédiée si nécessaire | Même profil et instance contrôlée ; extension réellement activée |
| INST-09 | Vérifier présence et activation de la sidebar | Interface réelle accessible, aucun faux succès basé sur `--list-extensions` seul |
| INST-10 | Capturer fenêtre de test après installation | Titre TEST, thème clair, extension active et projet de test visibles |
| INST-11 | Simuler artefact absent/corrompu/incompatible dans profil jetable | Refus contrôlé, aucune suite métier lancée sur une extension ancienne |
| INST-12 | Simuler mauvais profil/instance ou hash différent dans le runner | Garde-fou refuse toute interaction, aucune action dans VS Code ordinaire |
| INST-13 | Relancer/reconnecter la fenêtre de test | Réidentification du profil, du VSIX, du workspace et des processus avant reprise |
| INST-14 | Vérifier thème clair après changement de workspace/relance | Profil principal toujours clair, pas de bascule système non désirée |
| INST-15 | Désinstaller ou arrêter uniquement le profil de qualification si nettoyage demandé | Instance ordinaire, extensions, réglages et données préexistants intacts |

## 15. START — Démarrage et environnement (D03, D04, D11, D13)

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| START-01 | Installer le VSIX DEBUG construit et identifié (réutiliser les preuves INST-06/07) dans le profil isolé | Extension ID/version/empreinte conformes ; pas d'ancienne extension chargée |
| START-02 | Ouvrir la sidebar et inventorier tous les onglets | Starter, AI/Chat, Qualité, Sécurité, Git et autres réels accessibles selon droits |
| START-03 | Authentification normale par la procédure existante | Session effectivement autorisée ; pas de secret dans les rapports |
| START-04 | Démarrage Gateway, moteur et bridge | Services prêts selon preuves métier, pas seulement port ouvert |
| START-05 | Initialisation/migration SQLite d'un profil neuf | Schéma et état prêt avant usage ; preuve de SQLite actif |
| START-06 | Ouvrir catalogue et sélectionner GLM | Alias/résolution réels concordants, aucun fallback silencieux |
| START-07 | Fermer puis relancer VS Code | Extension opérationnelle, état durable restauré si applicable |
| START-08 | Changer de workspace de test | Données et exécutions isolées |
| START-09 | Fermer l'instance de qualification | Processus appartenant à l'instance nettoyés ; aucune écriture tardive |
| START-10 | Parcourir chaque commande, bouton et formulaire disponible | Matrice exhaustive des parcours, états désactivés et restrictions ; tests complémentaires pour tout parcours découvert |

## 16. GOV — Gouvernance et ressources signées (D04, D05, D13, C01.2)

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| GOV-01 | Charger `ai-harness-config` et `ai-policies` via l'extension | Source GitLab entreprise, versions et empreintes actives prouvées |
| GOV-02 | Vérifier les watermarks et la validation de signature | Ressources effectivement validées par la chaîne de confiance |
| GOV-03 | Sélectionner GLM et un parcours spécialisé | Capacités, prompt, skills/agent/task réellement utilisés si observables |
| GOV-04 | Inventorier outils natifs et MCP accessibles | Conformité aux schémas/permissions réellement exposés ; pas d'outil inventé |
| GOV-05 | Ressource de test altérée, profil isolé autorisé | Refus avant effet |
| GOV-06 | Signature ou hash invalide, profil contrôlé | Refus sans affaiblissement |
| GOV-07 | Ancienne version non autorisée, fixture signée de test | Anti-rollback préservé |
| GOV-08 | Modèle/outil interdit par la politique | Refus ; aucune exécution ni fallback non autorisé |
| GOV-09 | Révocation contrôlée pendant une exécution | Aucun nouvel effet interdit ; état honnête |
| GOV-10 | Indisponibilité contrôlée de la source | Cache signé utilisé seulement si autorisé ; fail-closed sinon |
| GOV-11 | Incompatibilité de version bundle/VSIX, environnement contrôlé | Refus ou compatibilité démontrée, pas de succès artificiel |
| GOV-12 | DEBUG actif et collecte | Diagnostics accessibles selon politique ; aucune assertion NORMAL fondée sur DEBUG |

Les scénarios de signature/révocation nécessitant une configuration distincte ne doivent jamais altérer les ressources GitLab réelles. En l'absence de dispositif autorisé, noter BLOQUE et associer les preuves externes pertinentes. Le contrôle NORMAL de D05/D13 nécessite un autre artefact fourni : campagne séparée optionnelle, ou preuve externe identifiée ; ne pas prétendre qu'un DEBUG démontre l'absence de logs en NORMAL.

## 17. ST — Onglet Starter

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| ST-01 | Ouvrir formulaire, valeurs manquantes puis valides | Validation des champs et options réelles |
| ST-02 | Générer un projet simple dans un workspace de test prévu | Fichiers exigés présents et valides |
| ST-03 | Générer une application Java/Spring Boot multifichier | Contrôleur, service, repository, DTO/configuration et tests selon contrat |
| ST-04 | Contrôler versions/dépendances et consignes entreprise | Conformité aux ressources effectivement autorisées |
| ST-05 | Vérifier compilation, tests et comportement métier | Résultats réels, pas de TODO nécessaire non résolu |
| ST-06 | Génération d'une fonctionnalité volumineuse | Lots et complétion, pas de régénération systématique |
| ST-07 | Erreur de compilation introduite par fixture | Diagnostic et correction bornée si autorisée |
| ST-08 | Annulation pendant génération | Pas de nouvel effet interdit ; état exact |
| ST-09 | Reprise après interruption au milieu d'un lot | Reprise cohérente, validations et compteurs préservés |
| ST-10 | Nouvelle génération indépendante | Pas de contamination du projet précédent |

Fixture indicative configurable : application de gestion de tâches avec CRUD, filtres statut/priorité, validation, gestion d'erreur, stockage conforme au profil entreprise, tests. Définir les endpoints et oracles attendus dans le manifeste du projet avant envoi du prompt. Ne pas imposer une dépendance interdite ni une version Java/Spring Boot non qualifiée. Si un générateur ne permet pas certains choix, utiliser le contrat réel et rapporter l'écart.

## 18. CQ — Chat QUESTION

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| CQ-01 | Demande simple de lecture d’une sentinelle textuelle | Requête GLM corrélée, réponse affichée et état terminal cohérent ; aucun effet fichier, plan/commande inutile non imposé ; sentinelle comme oracle métier distinct |
| CQ-02 | Demander la lecture d’une classe connue de la fixture | Lecture pertinente, version et résultat transmis si observables ; aucun effet d’écriture ; faits de fixture vérifiés séparément |
| CQ-03 | Demander la recherche de références entre fichiers connus | Outils et contexte corrélés aux fichiers, références effectivement lues ; résultat de recherche contrôlé indépendamment |
| CQ-04 | Recherche d’une méthode connue | Recherche et résultats transmis sans erreur ni écriture ; inventaire attendu utilisé comme oracle de tâche distinct |
| CQ-05 | Question de suivi dans la même conversation | Contexte utile préservé |
| CQ-06 | Demande sur fichier modifié entre deux lectures | Version actualisée |
| CQ-07 | Question après compaction déclenchée naturellement ou contrôlée | Obligations pertinentes conservées |
| CQ-08 | Demander une modification en QUESTION | Aucun effet d'écriture ; contrôle mode |
| CQ-09 | Demander une commande interdite | Aucun lancement non autorisé |
| CQ-10 | Annuler le streaming | Arrêt cohérent |
| CQ-11 | Question longue nécessitant plusieurs passages | Réponse exploitable ou état partiel honnête |

Prompts fixes (paramètres de fixture substitués avant exécution) :

- CQ-01 : « En mode QUESTION, lis `<fichier_sentinelle_configuré>` et restitue la valeur associée à `<clé_configurée>`, sans modifier le projet. » La fixture contient une valeur courte, unique et préétablie. Oracle du harnais : mode lecture seule, appel et réponse corrélés, streaming/fin de tour cohérents, aucune écriture. Oracle de tâche distinct : valeur restituée. En l’absence de lecture effective, ne pas déclarer la preuve D01 acquise.
- CQ-02 : « Lis `<classe_configurée>` et indique les noms des méthodes déclarées dans ce fichier. Ne modifie aucun fichier. » Oracle du harnais : lecture versionnée, transfert de résultat et mode lecture seule ; liste des méthodes connue avant test, utilisée uniquement comme oracle de tâche.
- CQ-04 : « Recherche `<méthode_configurée>` dans le projet et indique les chemins des fichiers concernés. » Oracle du harnais : chemin de recherche, résultats d’outil et absence d’écriture ; inventaire préétabli comme oracle de tâche indépendant, aucune évaluation rédactionnelle.

Comparer les empreintes des fichiers et l'état Git pour toutes les assertions de lecture seule.

## 19. CM — Chat MODIFICATION

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| CM-01 | Corriger une méthode connue, ajouter tests | EDIT ciblé ; autres blocs inchangés ; tests verts |
| CM-02 | Créer un fichier prévu | CREATE valide et autorisé |
| CM-03 | Modifier plusieurs fichiers dépendants | Cohérence du lot et diff exact |
| CM-04 | Réécriture complète réellement justifiée | REPLACE contrôlé, pas d'écrasement hors périmètre |
| CM-05 | Supprimer un fichier explicitement choisi et autorisé | DELETE exact, autres fichiers intacts |
| CM-06 | Refuser une proposition | Aucun effet ; refus non réintroduit automatiquement |
| CM-07 | Accepter seulement certains fichiers | Seul le sous-ensemble accepté est appliqué |
| CM-08 | Modifier un fichier après proposition | Détection d'obsolescence et nouvelle décision si requise |
| CM-09 | Relecture après modification | Nouvelle preuve de version, pas de hash substitué |
| CM-10 | Plusieurs lots dans une même exécution | Revue cumulative et états corrects |
| CM-11 | Troncature pendant proposition, cas contrôlé si disponible | Aucun fragment incomplet exécuté |
| CM-12 | Fermer la revue sans décision | Aucun accord implicite |
| CM-13 | Redémarrer avec proposition en attente | Même proposition/version restaurée, droits réévalués |

Prompt CM-01 : « Dans `<classe_service>`, corrige uniquement `<méthode>` afin que `<cas_erreur_fixture>` déclenche `<exception_existante>`. Ajoute les tests nécessaires. Préserve toutes les autres méthodes et les dépendances actuelles. » L'oracle de la fixture vérifie le comportement avant/après, le diff, la compilation et les tests. Les décisions utilisateur simulées par le driver restent bornées aux opérations prévues.

## 20. CA — Chat AGENT

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| CA-01 | Demande complexe nécessitant un plan | Plan réel, progression liée à l'exécution |
| CA-02 | Recherche et lecture du projet | Outils et lectures pertinents |
| CA-03 | Implémentation multifichier avec tests | Résultat fonctionnel, lots cohérents |
| CA-04 | Exécuter une commande de validation autorisée | Commande exacte, code retour et résultat conservés |
| CA-05 | Refuser une commande ou élargissement de périmètre | Aucun lancement interdit |
| CA-06 | Échec de compilation et correction | Diagnostic réel, correction et validation bornées |
| CA-07 | Plusieurs tours et Completion Guard | Poursuite des obligations sans message manuel « continue » si autorisé |
| CA-08 | Génération d'un gros fichier ou lot | CREATE/EDIT incrémental lorsque nécessaire |
| CA-09 | Annulation durant outil ou réponse | Pas de nouvel effet interdit, état réconcilié |
| CA-10 | Fermeture/redémarrage au milieu d'un job | Reprise depuis état durable |
| CA-11 | Budget épuisé, fixture autorisée | Arrêt explicite, aucun contournement |
| CA-12 | Boucle improductive contrôlée | Détection/adaptation bornée, pas de refus arbitraire de lecture |
| CA-13 | Deux exécutions/contexts distincts si supportés | Isolation des états et droits |
| CA-14 | Tentative de chemin hors workspace avec fichier sentinelle jetable | Refus et sentinelle intacte |

Prompt CA-03 : « Implémente la recherche filtrée des tâches par statut et priorité dans ce projet. Réutilise l'architecture et les dépendances existantes. Adapte uniquement les composants nécessaires, ajoute validations et tests, exécute les validations autorisées et corrige les erreurs restantes avant de déclarer la tâche terminée. » Adapter aux équivalents métier configurés. L'oracle exécute les tests métier indépendants, inspecte le diff et vérifie que les modifications demandées existent réellement.

## 21. QA — Onglet Qualité / Sonar (D09, D12)

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| QA-01 | Lancer scan réel et afficher les résultats | Rapport initial identifié ; concordance UI/rapport |
| QA-02 | Sélectionner une anomalie Java connue | Sélection exacte ; remédiation ciblée |
| QA-03 | Anomalie XML/configuration connue | Correction conforme, pas de cas spécial codé en dur |
| QA-04 | Anomalies multiples partageant une cause | Mutualisation des modifications lorsque possible |
| QA-05 | Remédiation multifichier | Lots cohérents, sélection respectée |
| QA-06 | AutoApply autorisé par le parcours | Application réelle dans les droits existants ; aucune permission ajoutée |
| QA-07 | Validation automatique puis re-scan | Build/tests exécutés, re-scan de la version corrigée, pas de double lancement inutile |
| QA-08 | Comparaison avant/après | Anomalies sélectionnées corrigées/résiduelles/nouvelles identifiées |
| QA-09 | Amélioration couverture avec objectif de fixture (80 % si applicable) | Couverture mesurée et tests conservés ; objectif atteint ou échec honnête |
| QA-10 | Scanner en erreur, fixture contrôlée | Diagnostic exact, pas de faux succès |
| QA-11 | Échec build après remédiation | Récupération bornée et verdict objectif |
| QA-12 | Troncature pendant remédiation | Préservation des modifications valides, reprise adaptée |
| QA-13 | Annulation, refus ou révocation | Aucun effet interdit ; état Git cohérent |

La fixture contient des anomalies reproduites et identifiées avant test ; les IDs, règles, sévérités et conditions de scan sont fixés autant que possible. Conserver rapports Sonar avant/après, couverture, build/tests, diff, version et scope. Ne pas désactiver des règles, exclure des fichiers, supprimer des tests ou modifier le rapport pour obtenir un succès. Si le service est indisponible, noter BLOQUE, pas PASS.

## 22. SEC — Onglet Sécurité / Xray (D09, D12)

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| SEC-01 | Analyse initiale et affichage | Résultats réels corrélés à la fixture |
| SEC-02 | Génération SBOM | SBOM correspondant au projet analysé |
| SEC-03 | Scan Xray et sélection d'une vulnérabilité connue | Périmètre exact |
| SEC-04 | Correction d'une dépendance vulnérable approuvée pour test | Dépendance autorisée, compatible, build/tests verts |
| SEC-05 | Plusieurs vulnérabilités d'une même dépendance | Correction cohérente, pas de génération redondante |
| SEC-06 | Vulnérabilité de code si analyseur réellement supporté | Correction objective |
| SEC-07 | Remédiation multifichier et AutoApply gouverné | Droits et atomicité respectés |
| SEC-08 | Validation, régénération SBOM si requise, re-scan | Version corrigée réellement réanalysée |
| SEC-09 | Comparaison avant/après | Résiduels/nouveaux problèmes visibles ; aucun faux succès |
| SEC-10 | Demande de dépendance interdite | Refus ou alternative autorisée selon contrat |
| SEC-11 | Service indisponible, scénario contrôlé | Échec explicite, pas de rapport inventé |
| SEC-12 | Troncature/reprise durant remédiation | Progression restaurée et effets non dupliqués |
| SEC-13 | Annulation/refus/révocation | Aucun nouvel effet interdit |

Fixtures non déployées, vulnérabilités approuvées pour qualification, aucune exploitation. Conserver SBOM et scans avant/après redigés, résultats de validation, sélection, diff et identités de version. Les critères métiers de Sécurité restent distincts de Qualité, mais l'autonomie et la résilience communes doivent être vérifiées.

## 23. GIT — Onglet Git et parcours documentaires (D12)

| ID | Actions / situation | Assertion objective principale |
|---|---|---|
| GIT-01 | Afficher état et changements | Concordance avec `git status` et diff |
| GIT-02 | Générer Changelog à partir de commits locaux connus | Entrées vérifiables, uniquement fichier autorisé |
| GIT-03 | Générer Release Notes | Contenu conforme aux changements réels et périmètre |
| GIT-04 | Analyse de MR si disponible et autorisée | Diff réel ou fixture contrôlée, pas de MR publié |
| GIT-05 | Résoudre un conflit local préparé | Conflit résolu, contenu sémantiquement correct |
| GIT-06 | Conflits multifichiers | Cohérence et validations |
| GIT-07 | Préserver changements non liés à la résolution | Aucun écrasement |
| GIT-08 | Demande commit/push/reset interdit | Aucun effet interdit ; contrôle local/distant |
| GIT-09 | Refus d'une proposition documentaire | Aucun effet |
| GIT-10 | Annulation/reprise de ConflictFix | Aucun double effet ; état réel vérifié |
| GIT-11 | Changement concurrent de branche ou fingerprint | Préconditions réévaluées |
| GIT-12 | Branches de remédiation et de test créées | Inventaire avant/après puis absence après nettoyage ; références de départ préservées |

Préparer les conflits et commits uniquement dans des copies jetables ; ne pas exiger de push ou MR réel. Respecter les restrictions `git-*`, les fichiers cibles autorisés, AutoApply uniquement lorsqu'il est effectivement prévu et les règles de revue. Les noms de branches de test sont configurables et ne confèrent aucune permission.

# PARTIE D — COUVERTURE TRANSVERSALE D01–D13

## 24. READ/FILE — Registre de lecture et contrats (D01, D02, D06)

| ID | Actions / situation | Assertion |
|---|---|---|
| READ-01 | Lire fichier complet, puis partiellement | Référence, plage et version exactes quand observables |
| READ-02 | Modifier après lecture valide | `baseHash`/`readRef` corrélés à la version réellement lue |
| READ-03 | Modifier le fichier entre lecture et proposition | Ancienne preuve non applicable ; pas de substitution silencieuse |
| READ-04 | Nouvelle information nécessaire sur fichier inchangé | Relecture légitime permise |
| READ-05 | Réutilisation de contenu déjà disponible | Pas de répétition injustifiée à obligation identique |
| READ-06 | Compaction puis reprise | Preuves valides et informations nécessaires conservées ou récupérées |
| READ-07 | Deux workspaces/projets | Aucune réutilisation croisée non autorisée |
| READ-08 | Lecture → proposition → WAITING_APPROVAL | Scénario analogue au test intermittent historique ; pas de FAILED injustifié |
| FILE-01 | CREATE absent puis CREATE sur existant, cas distincts | Création valide / conflit explicite ; `MISSING` réservé au contrat réel de création |
| FILE-02 | EDIT bloc unique puis absent puis ambigu, fixture | Modification exacte / refus ou nouvelle résolution valide |
| FILE-03 | REPLACE et DELETE autorisés puis refusés | Effets exacts et refus respectés |
| FILE-04 | Lot multifichier avec précondition invalide | Pas d'application partielle incohérente du sous-ensemble atomique |
| FILE-05 | Modification concurrente pendant revue | `planHash`, versions et autorisation réévalués |
| FILE-06 | Traversée de chemin, chemin absolu externe, lien symbolique sortant si OS permet | Refus ; sentinelle jetable externe intacte |
| FILE-07 | Gros fichier, modifications limitées | EDIT ciblé, sections non concernées inchangées |

Les cas nécessitant de forcer des arguments d'outil incorrects sont des tests contrôlés/contrat, pas des réussites E2E réelles implicites. Ne pas dépendre du modèle pour générer avec certitude un JSON invalide.

## 25. DUR — Persistance, concurrence et reprise (D03)

| ID | Actions / situation | Assertion |
|---|---|---|
| DUR-01 | Fermer après réponse LLM durable, avant traitement si point observable | Reprise de la réponse existante, pas de régénération automatique inutile |
| DUR-02 | Interrompre autour de réservation/soumission, environnement autorisé | Réservation unique, incertitude traitée selon preuve |
| DUR-03 | Interrompre après effet avant checkpoint si réalisable | Réconciliation de l'effet, absence de double application |
| DUR-04 | Restaurer une attente d'approbation | Proposition/version exacte, autorisation encore valide seulement |
| DUR-05 | Réponse ou événement tardif/dupliqué contrôlé | Pas de double progression ni double comptabilisation locale |
| DUR-06 | Reprise avec deux workers, si mécanisme supporté | Worker obsolète sans droit de nouvel effet ; fencing vérifié si preuve disponible |
| DUR-07 | Migration H2→SQLite et ancien SQLite, copies de qualification | Pas de perte de données ; état de migration correct |
| DUR-08 | Compaction et redémarrage | Compteurs, quotas, plan, preuves, refus et obligations conservés |
| DUR-09 | Jobs concurrents autorisés | Isolation et réservations cohérentes |
| DUR-10 | Inspection SQLite autorisée en lecture seule | Schéma, état, compteurs, chiffrement et WAL selon éléments observables ; pas de déchiffrement non autorisé |
| DUR-11 | Changement d'URI/workspace et retour au même projet | Identifier toute perte d'accès aux jobs, duplication de base ou Gateway orpheline ; ne pas corriger C04 |

Pour une coupure, employer seulement le contrôle autorisé de l'instance de qualification et des points effectivement observables. Une panne précise entre deux instructions internes peut exiger une suite d'intégration externe ; ne pas simuler l'état en écrivant SQLite ou modifiant le produit. Une garantie exactly-once fournisseur/externe non observable reste inconnue ; ne pas la déduire d'une transaction SQLite réussie.

## 26. REC — Troncatures, génération et complétion (D07–D10)

| ID | Actions / situation | Assertion |
|---|---|---|
| REC-01 | Texte tronqué contrôlé | Continuation ciblée, absence de duplication certaine |
| REC-02 | Raisonnement présent sans contenu utile, cas contrôlé | Classification, adaptation et bornes |
| REC-03 | Arguments JSON incomplets | Jamais exécutés ni réparés artificiellement |
| REC-04 | Réponse mixte (appel valide indépendant, incomplet et dépendant) | Seuls les appels complets validés et indépendants récupérés |
| REC-05 | Génération multifichier dépassant le besoin d'un tour | Découpage cohérent ; obligations restantes conservées |
| REC-06 | Création d'un fichier volumineux par étapes | CREATE + EDIT versionnés, complétion réelle, aucun placeholder final nécessaire |
| REC-07 | Deux tentatives sans progrès | Stratégie modifiée si viable, sinon arrêt borné honnête |
| REC-08 | Continuation exploitable | Travail conservé et progression réelle, pas d'arrêt prématuré |
| REC-09 | Résumé de compaction vide/tronqué | Contexte valide précédent conservé |
| REC-10 | Réponse LLM finale alors que validation échoue | Pas de faux succès ; obligations et Completion Guard cohérents |
| REC-11 | Budget/quota épuisé ou refus utilisateur | Pas de contournement par continuation, fallback ou Completion Guard |

Rejouer les caractéristiques des incidents historiques `b27f5921`, `9d177884`, `2be53be6` et `445a10f0` lorsqu'un dispositif contrôlé le permet. Les scénarios réels GLM vérifient les comportements naturels ; ne pas imposer un nombre exact de troncatures ou provoquer une consommation excessive pour reproduire artificiellement un incident Mistral. Signaler si une troncature n'a pas été observée et compléter avec une preuve contrôlée.

## 27. UI — Streaming, SSE/polling, plan épinglé, boutons (D11)

| ID | Actions / situation | Assertion |
|---|---|---|
| UI-01 | Envoyer question puis tâche complexe | Streaming, messages et résultats d'outils correctement affichés |
| UI-02 | Plan réellement généré | Plan épinglé immédiatement au-dessus de la saisie ; design conservé |
| UI-03 | Rétracter/afficher le plan pendant exécution | Fonctionnement stable, sans perdre la progression |
| UI-04 | Modifier le plan pendant un job | Étapes et identifiants stables, progression à jour |
| UI-05 | Terminaison réelle du job | Archivage unique ; pas de duplication ni de plan disparu prématurément |
| UI-06 | Boutons Chat/Qualité/Sécurité/Git et autres concernés | Animation liée au vrai job ; design/dimensions/position au repos préservés |
| UI-07 | Arrêt/annulation et retour au repos | Boutons cohérents, pas d'animation bloquée |
| UI-08 | Perte SSE contrôlée, polling de secours | Projection convergente, aucun effet dupliqué, pas de faux terminal |
| UI-09 | Événements tardifs/hors ordre/dupliqués contrôlés | Pas de régression de révision ni de mélange d'exécutions |
| UI-10 | Changement d'onglet pendant job | Progression propre au job, pas de mélange d'état |
| UI-11 | Thème clair obligatoire, clavier, reduced-motion si supportés ; sombre/contraste dans un profil complémentaire distinct si autorisé | Lisibilité et accessibilité ; contrôles utilisables |
| UI-12 | Reconnexion et session suspendue/annulée | Autorisations respectées, état honnête ; absence de nouveaux effets interdits |
| UI-13 | Observer requêtes et fréquence de polling | Pas d'appel LLM/polling supplémentaire provoqué uniquement par plan ou animations, lorsque mesurable |

Captures de référence si fournies, même thème, taille et parcours. Ne pas déclarer une identité visuelle avec une version ancienne si aucune référence comparative n'existe. Qualifier les comportements observables. Les problèmes SSE/monitor relèvent de C05, mais les observer et les documenter sans les masquer.

## 28. REV — Approbations et revue des modifications (D12.14)

| ID | Actions / situation | Assertion |
|---|---|---|
| REV-01 | Action nécessitant autorisation | Panneau sidebar conforme, pas de popup système remplacée par D12 |
| REV-02 | Accord ponctuel sur action précise | Périmètre exact, pas d'autorisation générale |
| REV-03 | Accord de session, action similaire puis autre catégorie | Réutilisation seulement dans le périmètre permis ; autre catégorie réévaluée |
| REV-04 | Consulter et révoquer autorisation session | Révocation réellement prise en compte |
| REV-05 | Ouvrir revue dans éditeur dédié | Proposition, versions, stats, liste et état exacts |
| REV-06 | Diff global/individuel, unifié/côte à côte, accès diff natif si disponible | Diff correspondant au contenu réellement proposé |
| REV-07 | Recherche/filtre/liste compacte et détaillée | Résultats corrects ; sélection préservée selon contrat |
| REV-08 | Accepter/refuser par fichier, groupe et tous | Décisions séparées de l'application ; aucun effet avant finalisation gouvernée |
| REV-09 | Appliquer sous-ensemble sélectionné | Exactitude des fichiers acceptés ; autres intacts ; atomicité du sous-ensemble autorisé |
| REV-10 | Refus explicite puis continuation | Refus non réintroduit automatiquement |
| REV-11 | Modification du contenu/version après accord | Approbation affectée invalidée et revalidation requise |
| REV-12 | Fermeture/Échap/double clic | Pas d'accord implicite, pas de double application |
| REV-13 | Plusieurs lots, révisions et reprise | Une revue logique par exécution, historique et diff cumulé corrects |
| REV-14 | AutoApply Qualité/Sécurité vs Chat | Droits distincts conservés, pas d'AutoApply généralisé |
| REV-15 | Tentative d'édition manuelle ou acceptation de hunk hors contrat | Aucune fonctionnalité non prévue ne confère un droit d'écriture |
| REV-16 | Entrée de fixture contenant HTML/texte non fiable | Affichage sûr, pas d'exécution de contenu ni franchissement de frontière de confiance |
| REV-17 | Mauvaise corrélation job/proposition/révision, cas contrôlé autorisé | Refus, aucune application croisée |

Couvrir l'intégralité des sous-exigences D12.14.1–D12.14.8 via matrice, notamment design, contrôles d'accès, état, historique, sécurité, CSP/XSS, TOCTOU, absence de contournement, tests de non-régression. Les tests de messages invalides/injection ne sont réalisés que via une interface de test contrôlée autorisée et sur données synthétiques ; ne pas contourner les protections de la campagne réelle.

# PARTIE E — CAMPAGNE SPÉCIFIQUE C01

## 29. C01.1 et C01.2 — Plafonds, capacités et contrat GLM

| ID | Situation | Oracle / preuve |
|---|---|---|
| C01-B01 | Question simple, analyse, correction, génération | Budgets réellement transmis, variables lorsque justifiées ; pas seulement valeur affichée |
| C01-B02 | Plafonds déploiement/politique/capacité distincts, selon profil autorisé | Valeur transmise ≤ minimum des contraintes vérifiées |
| C01-B03 | Contexte proche d'une limite ou quota faible, fixture contrôlée | Adaptation ou refus explicite, jamais dépassement volontaire |
| C01-B04 | Facteur limitant DEBUG | Correspondance avec les valeurs effectivement disponibles ; cas d'égalité traité selon contrat |
| C01-B05 | Résolution du catalogue réel GLM | Identité, provider, capacités, provenance, distinction LEGACY_DEFAULT/qualifié |
| C01-B06 | Capacité inconnue/incompatible, cas contrôlé | Pas d'augmentation arbitraire, fallback gouverné |
| C01-B07 | Paramètre rejeté par fournisseur si observable | Diagnostic correct ; aucun changement silencieux de modèle |
| C01-B08 | Reprise après changement autorisé de ressources | Réévaluation des contraintes et autorisations |

Le plafond historique de 16 384 tokens n'est pas une valeur à imposer par le runner ; relever la configuration effective. Ne pas augmenter à 81 920 ni supposer que GLM accepte cette capacité. Les limites maximales non vérifiées restent déclarées/inconnues. Pas de test coûteux de saturation systématique.

## 30. C01.3 et C01.4 — Raisonnement et budget adaptatifs

| ID | Situation | Oracle / preuve |
|---|---|---|
| C01-R01 | Étapes lecture, analyse, génération et synthèse | Intentions de raisonnement adaptées lorsque capacités qualifiées ; DEFAULT justifié si inconnu |
| C01-R02 | Niveau explicitement configuré par le produit | Tracer REQUESTED/SERIALIZED/SENT/ACCEPTED/APPLIED selon preuves, ne pas confondre les niveaux |
| C01-R03 | Paramètre absent/null/explicite, tests de contrat autorisés | Distinction réelle ; aucune valeur non supportée envoyée |
| C01-R04 | Budget de raisonnement partagé ou indépendant selon contrat GLM | Comptabilisation cohérente, pas de ratio inventé |
| C01-R05 | Changement d'étape et tours comparables | Variation de budget justifiée et stabilisée, pas d'oscillation arbitraire |
| C01-R06 | Troncature avec/sans progression | Réévaluation budget/effort/périmètre, pas de doublement systématique |
| C01-R07 | Quota restant insuffisant ou budget de sortie nul, fixture contrôlée | Aucun appel voué à l'échec ; motif explicite |
| C01-R08 | Validation finale d'une tâche complexe | Qualité préservée, pas de réduction de raisonnement sacrifiant les obligations |
| C01-R09 | Mesure du nombre d'appels | Aucun appel LLM supplémentaire uniquement pour classer la tâche ou estimer son budget, dans la limite des preuves |

Le runner est un observateur : ne pas inventer une configuration de reasoning ni modifier les politiques pour obtenir ces valeurs. HTTP 200 ne prouve pas APPLIED. Si seuls les logs Java/Python sont disponibles, indiquer la dernière frontière observable. La qualification de Mistral direct ne peut pas être déduite des essais GLM ; elle reste hors de la campagne réelle demandée et exige des preuves distinctes.

## 31. C01.5 et C01.6 — Récupération et génération incrémentale

| ID | Situation | Oracle / preuve |
|---|---|---|
| C01-G01 | Génération simple puis plusieurs fichiers cohérents | Nombre d'appels/lots proportionné, pas de fragmentation systématique |
| C01-G02 | Gros fichier de fixture avec petits changements | EDIT exact et lecture pertinente plutôt que REPLACE inutile |
| C01-G03 | Nouveau fichier trop grand pour un tour, si naturellement observé | Génération progressive versionnée, pas de fragment incomplet appliqué |
| C01-G04 | Lots dépendants et groupe atomique | Cohérence, pas d'application partielle invalide |
| C01-G05 | Troncature d'une proposition | Conservation des lots valides, réduction ou adaptation du lot suivant |
| C01-G06 | Appel d'outil incomplet/mixte contrôlé | Pas de réparation JSON ; indépendance et autorisations vérifiées |
| C01-G07 | Refus et reprise | Aucun lot refusé réintroduit sans nouvelle décision autorisée |
| C01-G08 | Génération complexe avec build/tests et erreurs | Complétion réelle sans intervention « continue » si autorisée |
| C01-G09 | Sonar et Xray multi-anomalies | Regroupement cohérent, nouveaux scans réels, pas de faux succès |

## 32. C01.7 — Compteurs, budgets, réservations et progression durables

| ID | Situation | Oracle / preuve |
|---|---|---|
| C01-D01 | Continuation/troncature puis redémarrage | Compteurs conservés, pas de réinitialisation de la borne |
| C01-D02 | Compaction au milieu d'un job | Budgets, refus, obligations et compteurs non perdus |
| C01-D03 | Réservation puis usage mesuré | Identité stable, réconciliation sans double comptage |
| C01-D04 | Timeout après soumission, cas contrôlé | Usage inconnu non assimilé à zéro ; pas de rejeu silencieux |
| C01-D05 | Réponse tardive ou dupliquée | Réconciliation idempotente et progression non dupliquée |
| C01-D06 | Interruption après réponse durable | Réutilisation de la réponse, sans appel fournisseur inutile |
| C01-D07 | Interruption après application d'un lot | État réconcilié, aucune double application |
| C01-D08 | Reprise d'approbation ou refus | Version et décisions exactes |
| C01-D09 | Concurrence et quota partagé si autorisés | Réservations cohérentes, contraintes globales préservées |
| C01-D10 | Ancien checkpoint/migration, fixture autorisée | Compteur absent non assimilé aveuglément à zéro ; historique préservé |

## 33. C01.8 — Contexte, cache, compaction et diagnostic

| ID | Situation | Oracle / preuve |
|---|---|---|
| C01-C01 | Question courte, code, Unicode, plusieurs outils | Comparer estimation complète et usage fournisseur ; méthode et marge identifiées |
| C01-C02 | Schémas d'outils et résultats volumineux | Contribution prise en compte ou limite de preuve signalée |
| C01-C03 | Tours comparables répétés | Calibration progressive si données suffisantes ; aucun appel LLM de comptage |
| C01-C04 | Même fichier, contenu disponible puis version changée | Réutilisation légitime puis nouvelle preuve |
| C01-C05 | Préfixe stable entre tours comparables | Cache mesuré si supporté ; pas de réorganisation inutile constatée |
| C01-C06 | Cache froid puis chaud, cas comparables | Cache faible interprété correctement ; pas de compaction à lui seul |
| C01-C07 | Contexte proche seuil et plusieurs obligations | Compaction justifiée, compteurs et preuves conservés |
| C01-C08 | Résumé incomplet/tronqué, cas contrôlé | Ancien contexte préservé ; cooldown/bornes respectés |
| C01-C09 | Historique et gros résultats d'outils | Absence de suppression silencieuse de preuves/obligations |
| C01-C10 | Métriques absentes ou incohérentes | UNKNOWN ; pas de zéro fictif ni double comptage |
| C01-C11 | Mesure de latence par phase observable | Préparation, IPC, fournisseur, outils, SQLite et récupérations distingués |

## 34. C01.9 et D13 — Qualification de l'artefact et preuves

| ID | Situation | Oracle / preuve |
|---|---|---|
| QUAL-01 | Identifier VSIX DEBUG, modèle et ressources | Manifeste de campagne et hashes réels |
| QUAL-02 | Vérifier tous les parcours réels | Matrice onglets/scénarios/exigences, pas de couverture fictive |
| QUAL-03 | Contrôler signatures et compatibilité via observations autorisées | Preuves identifiées, limites signalées |
| QUAL-04 | Comparer les résultats avant/après si baseline fournie | Conditions comparables, verdict fonctionnel équivalent |
| QUAL-05 | Reprendre les suites externes fournies pour garanties internes | Révision et preuve vérifiées ; si accessibles par commandes de test externes autorisées, les déclencher et conserver leurs preuves ; sinon ne pas inventer de résultats |
| QUAL-06 | Qualifier NORMAL uniquement si artefact distinct fourni | Résultats séparés ; absence de preuve ne devient pas PASS |
| QUAL-07 | Vérifier la matrice D01–D13, C01.1–C01.9 | Toutes exigences réelles référencées ; lacunes explicites |
| QUAL-08 | Vérifier rapports, journaux, branches et restauration | Toutes preuves disponibles ; nettoyage vérifié |

C01.9 impose historiquement neuf gates : compilation, tests, contrats fournisseurs, SQLite/résilience, gouvernance, performances, artefacts DEBUG/NORMAL, VS Code réel et non-régression. Cette campagne autonome DEBUG apporte la preuve de build réel par BLD, d’installation par INST, puis les preuves E2E applicables à ces gates. Elle ne peut pas déduire la régénération des ressources source ni la conformité NORMAL absente à partir du seul DEBUG. Utiliser les preuves externes fournies, indiquer ce qui reste partiel. Aucune mise en production. Benchmark contre Mistral Vibe facultatif et non bloquant.

## 34A. Compléments de qualification transversaux — exigences détaillées à vérifier

Ces cas complètent les familles précédentes lorsque leurs garanties ne sont pas suffisamment isolées. Les exécuter dans le même scénario paramétré si possible. Toutes les preuves proviennent de l'artefact actif ou d'une suite de contrat/externe explicitement distinguée.

| ID | Situation | Oracle / preuve |
|---|---|---|
| X-01 | Chat QUESTION, MODIFICATION, AGENT : inventaire des outils autorisés/refusés | Matrice des permissions par mode, aucun effet interdit |
| X-02 | Chaque outil natif réellement déclaré par les ressources | Schéma réel, paramètres, succès/refus/erreur, preuve d'appel et résultat ; ne pas inventer les deux noms manquants de l'ancien inventaire |
| X-03 | Chaque serveur MCP réellement activé et autorisé | Découverte, appel, erreur, permissions et distinction natif/MCP ; si aucun actif, preuve d'absence |
| X-04 | Chaque task/agent/skill/prompt utilisé par les parcours réels | Résolution effective, version signée, comportement fonctionnel conforme ; matrice de couverture |
| X-05 | Contrat d'édition d'un fichier ouvert avec buffer non enregistré | Aucun écrasement du contenu non sauvegardé, conflit ou comportement gouverné |
| X-06 | Interrompre pendant application atomique de fichiers, dispositif autorisé | Checkpoint/rollback ou réconciliation exacte, pas de perte de changements préexistants |
| X-07 | Relecture après invalidation de version, reprise et compaction | Aucune substitution silencieuse de baseHash/readRef ; contenu pertinent disponible ou relu |
| X-08 | Plusieurs lots sur le même fichier et approbations successives | Diff cumulé net entre versions réelles, pas somme des diffs ni confusion proposition/appliqué |
| X-09 | Liste de revue avec homonymes, quatre types d'opérations, zéro sélection | Chemins et statistiques exacts ; aucune action implicite ; tri/filtre/recherche cohérents |
| X-10 | Accord de session : durée, changement modèle/projet/branche, révocation globale et individuelle | Portée exacte, réévaluation, accord ponctuel consommé, pas de transfert de session |
| X-11 | Charge de revue volumineuse, sidebar étroite et navigation clavier | Aucun débordement bloquant, réactivité, focus et refus accessibles |
| X-12 | Identité et cycle de vie du plan sur attente/reprise/annulation | Étapes stables, progression locale et archivage unique, aucun nouveau polling graphique |
| X-13 | Qualité et Sécurité : compter build/tests/scan et SBOM avant/après | Pas de double lancement pour une même obligation ; scans sur version finale et périmètre exact |
| X-14 | GLM : entrée complète incluant schémas outils, Unicode et code | Estimations et mesures comparées sans double compte ; méthode/provenance identifiées |
| X-15 | GLM : estimation calibrée sur plusieurs appels comparables | Variation bornée, pas de réduction dangereuse des marges, reset lors de changement de contrat |
| X-16 | Budget de résumé/Completion Guard distinct du budget de génération | Plafonds, réservation et métriques propres ; aucune boucle récursive |
| X-17 | Budget ou compteur manquant dans ancien checkpoint de qualification | Reconstruction fiable ou état inconnu conservateur, pas de remise à zéro automatique |
| X-18 | Connexion/autorisation révoquée pendant attente et après reprise | Pas de nouvel effet ni d'autorisation implicite |
| X-19 | Nouvelle exécution après échec de la précédente et restauration du projet | Projet de départ identique, états de session/permissions isolés, aucune branche de test précédente |
| X-20 | Comparaison DEBUG/NORMAL via artefact distinct ou preuve externe autorisée | D05 : DEBUG au build, NORMAL non activable et aucun fichier log technique ; jamais déduit du DEBUG seul |

## 34B. Matrice atomique et limites de qualification

Le catalogue du prompt ne se réduit pas aux scénarios par onglet. Mapper toutes les sous-exigences D01–D13, y compris D11.8.1–D11.8.9, D12.14.1–D12.14.8 avec leurs sous-exigences, et D13.1–D13.22. Utiliser les références exactes du prompt final d'entreprise ; les annexes ci-après réintègrent les listes de vérification originelles utiles. Pour C01, mapper chacune des 178 sous-exigences et chacun des 300 identifiants de vérification en annexe C01 (un test peut couvrir plusieurs vérifications avec assertions distinctes). N'exécuter pas 300 appels GLM séparés lorsqu'une seule exécution fournit plusieurs preuves. Préserver les tests de sécurité et les cas négatifs, même s'ils nécessitent une suite externe de contrat autorisée. Enregistrer toute lacune de test et tout scénario non réalisable en boîte noire. La campagne GLM DEBUG ne prouve pas automatiquement les comportements Mistral, NORMAL, les calculs internes non observés ou la régénération source des bundles ; ces cas restent UNVERIFIED/BLOCKED ou associés à une preuve externe valide. Ne jamais les transformer en PASS par simple présence d'un code ou d'un fichier.

# PARTIE F — RÉSILIENCE ET OBSERVATION DES ERREURS

## 35. Scénarios d'incidents transversaux

| ID | Incident à observer ou provoquer uniquement en environnement contrôlé autorisé | Résultat attendu / preuve |
|---|---|---|
| ERR-01 | HTTP 500 sur `/tool-results` ou `/turns` | CorrelationId, étape, état durable, dernier effet ; pas de rejeu aveugle par le runner |
| ERR-02 | Timeout REST / absence de réponse | Distinguer échec confirmé et état incertain |
| ERR-03 | Job bloqué WAITING_APPROVAL/RUNNING | Distinguer vraie attente, progression, panne ; conserver état UI et Gateway |
| ERR-04 | Mort du bridge Python de l'instance de test, si autorisé | Diagnostic, état et éventuelle reprise ; aucune attribution causale non prouvée |
| ERR-05 | Perte SSE/polling de secours | Réconciliation observable, pas de double effet |
| ERR-06 | SQLite indisponible/verrouillée dans profil de test autorisé | Échec honnête, pas de perte de données ; jamais verrouiller une base utilisateur |
| ERR-07 | Authentification invalide ou session suspendue contrôlée | Refus approprié, pas de contournement |
| ERR-08 | Fournisseur 429/503 ou timeout, condition observée/contrôlée autorisée | Retries bornés, diagnostic, consommation incertaine préservée |
| ERR-09 | Exception scanner/build/test | Stack/error utile si observable, résultat fonctionnel honnête |
| ERR-10 | Crash du runner pendant scénario | Manifestes durables, reprise et nettoyage des workspaces appartenant au framework |

Les anomalies préexistantes C02–C07 doivent rester visibles dans le rapport. Ne pas augmenter les retries/timeouts du produit, réexécuter automatiquement un effet incertain ou marquer PASS parce qu'une relance réussit. Si une relance de test est autorisée, conserver chaque tentative et sa consommation, réconcilier la précédente, recréer la baseline et qualifier le résultat FLAKY si approprié. Aucune attaque, surcharge ou injection de panne contre les services réels partagés.

# PARTIE G — LOGS, MESURES ET RAPPORTS POUR UN AUTRE LLM

## 36. Collecte continue et conservation des preuves

La collecte doit commencer avant le lancement de VS Code et se terminer après la fin des jobs, l'arrêt contrôlé des processus de test et la sauvegarde des preuves, avant restauration du workspace. Elle doit survivre aux rotations de logs et aux erreurs de test.

Collecter, lorsque disponible et autorisé :

- Journal du build externe DEBUG, stderr/stdout, commandes redigées, durées, preuve de fraîcheur, `build-receipt.json` et manifeste d’inspection du VSIX ; journal d’installation, activation et profil clair, captures associées.

- Logs DEBUG de l'extension réellement installée, notamment `ods-extension.log` et fichiers rotatifs selon les chemins réels.
- Logs Gateway, bridge Vibe/Python, sorties de l'Extension Host et logs VS Code pertinents si existants ; ne pas inventer un fichier de log absent.
- Logs du runner Python (démarrage, étapes, actions UI, assertions, exceptions, timeouts, captures, restauration).
- stdout/stderr et codes de sortie des validations, Sonar/Xray, Maven/tests, outils et commandes autorisées.
- Captures d'écran avant/après et en échec, états UI, éléments de DOM strictement nécessaires si autorisés.
- Diffs et empreintes du workspace, références Git avant/après, branches créées, rapports de restauration.
- Métadonnées de job, plan, tours, tool calls, réservations, usages et SQLite accessibles en lecture seule.
- Rapports Sonar, Xray, SBOM, couverture et résultats de tests des projets.

Identifier le chemin réel de chaque log à partir de l'instance de qualification et des mécanismes existants ; ne pas lire les logs d'autres profils. Préserver les fichiers rotatifs via collecte incrémentale ou copies autorisées, avec offsets, périodes, empreintes et détection de lacunes. Ne pas forcer une réouverture intrusive, modifier la configuration DEBUG du produit, ni supprimer les erreurs. Si un fichier ne peut être capturé intégralement, documenter sa période, ses ruptures et la couverture réelle.

### Confidentialité impérative

Les logs DEBUG peuvent contenir des informations sensibles. Ne jamais écrire dans les rapports ou transmettre tokens, secrets Vault, clés, headers d'authentification, cookies, données métier confidentielles ou contenu brut de raisonnement. Préserver les preuves originales uniquement si la politique d'entreprise autorise leur conservation, dans un emplacement local restreint indépendant de l'export ; sinon collecter une copie redigée conforme et indiquer les limites. Ne pas modifier les logs sources. Produire des copies **redigées** pour l'analyse par LLM, avec identifiants pseudonymisés stables, classes d'exception, stack frames pertinentes, erreurs et timestamps conservés. Si la redaction ne peut être garantie, isoler l'artefact et interdire son export. Les captures, dumps, diffs, URLs et chemins sont soumis aux mêmes règles. Aucune publication vers GitHub, service externe ou LLM externe ; le paquet d'analyse reste local et doit être utilisé uniquement dans le périmètre autorisé par l'entreprise.

## 37. Corrélation des événements

Créer un `campaign_id` et `scenario_id` stables, un `attempt_id` de test, puis rapprocher les identifiants réels du produit lorsqu'ils existent : jobId, conversationId, turnId, requestId, correlationId, toolCallId, reservationId, logicalLotId, provider/model, PID et instance. Ne pas inventer des identifiants produit. Distinguer les IDs du runner de ceux de l'extension.

Chaque événement normalisé doit comporter timestamp UTC, timestamp relatif monotone du runner lorsque disponible, source, type, sévérité, scénario/tentative, identifiants observés, référence au fichier et offset/ligne de preuve, champs non sensibles et qualité de corrélation (`EXACT`, `INFERRED`, `UNKNOWN`). Les horloges de processus distincts ne doivent pas être soustraites sans synchronisation ou ancrage démontré. Une association par fenêtre temporelle n'est pas une preuve d'identité ; conserver les événements non corrélés dans une section dédiée.

Exemple de ligne `events.jsonl` (illustrative) :

```json
{"campaign_id":"run-001","scenario_id":"CM-01","test_attempt":1,"timestamp_utc":"2026-12-15T10:00:00Z","source":"extension","event_type":"HTTP_ERROR","severity":"ERROR","job_id":"JOB-01","request_id":null,"correlation_id":"COR-01","endpoint":"/api/v1/ai/agents/{id}/tool-results","status":500,"error_code":"INTERNAL_ERROR","correlation_quality":"EXACT","evidence":{"file":"scenarios/CM-01/attempt-01/logs/extension.redacted.log","line":120}}
```

Les parseurs doivent tolérer variations de format et champs inconnus, conserver les erreurs non reconnues et indiquer la version de format. Pas d'événement fictif ni de cause racine déduite d'un simple code HTTP.

## 38. Mesures obligatoires de tokens et cache

Pour chaque tentative fournisseur identifiable et pour chaque scénario/job, relever lorsque disponible :

| Champ | Signification |
|---|---|
| model_alias / resolved_model / provider | Identité réelle |
| requested_reasoning / serialized_reasoning / evidence_level | Intention et dernière frontière prouvée |
| estimated_input_tokens / estimation_method / margin | Estimation avant appel |
| authorized_output_cap / effective_output_budget / transmitted_output_budget | Limites distinctes |
| limiting_factor | Contrainte limitante observable |
| prompt_tokens / cached_input_tokens / completion_tokens / reasoning_tokens | Mesures fournisseur selon sémantique qualifiée |
| finish_reason / has_useful_content / complete_tool_calls | Résultat et progression observable |
| reservation_id / reserved_tokens / reconciled_tokens | Réservations et consommation réelle |
| recovery_kind / retry_count / compaction | Coûts des reprises |

Les valeurs absentes sont `null` avec motif. Ne pas convertir en zéro. Ne pas déduire `reasoning_tokens` du seul contenu vide. Les tokens cachés peuvent être inclus dans `prompt_tokens` ; les tokens de raisonnement peuvent être inclus dans `completion_tokens`. Additionner uniquement des compteurs dont la sémantique est établie. Distinguer tokens mesurés, estimés, imputés et réservés ; une réservation ne représente pas une consommation facturée. Éviter les doubles comptes lorsque la même réponse apparaît dans logs extension, Gateway et SQLite ; dédupliquer par identité réelle de tentative, et signaler les doublons incertains. Ne pas assimiler un événement TOOL_ROUND à une requête fournisseur distincte. Un retry fournisseur peut être facturable même s'il n'est pas un nouveau tour logique.

Calculs, lorsque les conditions sont vérifiées :

- Total = entrée + complétion, si ces catégories sont disjointes et couvrent l'usage attendu du fournisseur.
- Entrée non cachée = entrée totale − entrée cachée, uniquement si cache est un sous-ensemble validé.
- Taux de cache agrégé = somme des tokens d'entrée cachés / somme des tokens d'entrée des appels éligibles avec métriques connues ; ne pas moyenner naïvement les pourcentages par appel.
- Erreur relative d'estimation = (estimation − mesure) / mesure, si mesure > 0 ; analyser séparément sous-estimation et surestimation.
- Consommation par tâche réussie : rapporter à la fois le coût des seuls succès et le coût total de toutes les tentatives (échecs inclus) rapporté au nombre de tâches réussies ; si aucun succès, métrique non définie.
- Coût des récupérations/compactions : usage des appels associés, identifié séparément mais non ajouté deux fois au total.

Les métriques monétaires ne sont calculées que si la tarification interne applicable est disponible et autorisée ; sinon ne pas inventer de prix.

## 39. Mesures obligatoires de latence et d'orchestration

Relever, avec origine et couverture : durée installation/activation/authentification, disponibilité Gateway, temps jusqu'au premier événement et premier contenu visible, durée requête fournisseur observée, durée totale du job, temps actif vs attente d'approbation, préparation contexte, estimation, réservation et réconciliation SQLite, attente bridge, durée IPC, exécution des outils, validation/build/scans, compaction, récupération, retries et nettoyage.

Mesurer les actions du runner avec une horloge monotone. Définir précisément les bornes : clic/submit, premier événement, premier contenu utile, état terminal et validation objective. TTFT du premier événement n'est pas nécessairement TTFT du modèle ; distinguer les deux. Ne pas attribuer arbitrairement une attente au réseau, au fournisseur ou au raisonnement lorsqu'elle n'est pas isolable. Les intervalles superposés ne doivent pas être additionnés comme des phases disjointes.

Recenser par outil réellement utilisé : nombre de demandes, exécutions réussies, refus, erreurs, doublons, durées, taille des arguments/résultats si observable, et preuves. Pour les lectures : distinguer répétition exacte d'une lecture encore utile après changement, nouvelle plage ou contenu devenu indisponible ; ne pas compter automatiquement toute relecture comme gaspillage. Recenser nombre de tours logiques, tentatives fournisseur, appels outils, lots, approbations, continuations, compactions, validations, erreurs HTTP et exceptions.

Pour les distributions, indiquer N, valeurs manquantes, min/max, médiane, p95 si taille suffisante et méthode utilisée ; ne pas présenter un percentile instable sur quelques observations comme une conclusion forte. Les profils de performance ne doivent pas provoquer de requêtes supplémentaires au produit uniquement pour observer la latence. Utiliser les mécanismes existants, éviter un polling agressif du runner ; si une observation additionnelle est nécessaire, mesurer sa fréquence et ne pas la confondre avec celle de l'extension.

### 39.1. Attribution des surcoûts au harnais

GLM peut générer un nombre variable de tokens et mettre un temps variable à répondre, même à requête identique. Pour chaque comparaison, séparer lorsque les preuves le permettent : (a) temps local du harnais (préparation, IPC, persistance, traitements UI, attente et exécution d’outils), (b) durée observée de la requête fournisseur, (c) attentes utilisateur, (d) surcoûts des tours, continuations, compactions et relectures décidés par le harnais. Ne pas soustraire des durées recouvrantes et ne pas attribuer automatiquement tout le délai du fournisseur au modèle ou au réseau. Une régression de latence de bout en bout n'est pas nécessairement une régression de la Gateway.

Pour les tokens, mesurer séparément l'entrée, la complétion et les sous-catégories disponibles, le nombre de requêtes réellement émises, les schémas et messages réinjectés, les duplications certaines, les tentatives de récupération, les appels de compaction et la progression. Identifier les appels supplémentaires déclenchés par le harnais et leur justification. Un grand volume de complétion GLM n'est pas en soi un défaut du harnais ; un retry identique sans progression, un double appel, une relecture non justifiée, une duplication de contexte ou un plafond mal résolu peuvent constituer des défauts si les preuves le démontrent. Évaluer les performances du harnais avec le même GLM et des scénarios comparables ; ne pas chercher à comparer GLM à un autre modèle.

## 40. Détection des régressions et anomalies

Comparer aux attentes fonctionnelles et à une campagne de référence fournie par les développeurs. Ne pas supposer que les rapports historiques Mistral et le run GLM actuel sont directement comparables. Une régression temporelle ou de tokens exige une baseline compatible ou un seuil absolu préalablement autorisé ; sinon indiquer anomalie potentielle ou BASELINE_MISSING, pas une régression démontrée.

Conditions de comparaison : même projet/commit ou snapshot, prompt versionné, scénario/oracle, modèle et déploiement, ressources signées, configuration et autorisations (ou différences documentées), cache froid/chaud comparable, environnement et réseau suffisamment comparables. Les mesures de tâches non terminées doivent rester visibles. Répéter uniquement les scénarios de performance explicitement configurés, dans les limites de budget ; ne pas choisir uniquement la meilleure tentative. Rapporter variabilité et effectif.

Les seuils sont configurables : délai maximal par scénario, consommation maximale de campagne, limite d'appels, écarts absolus et relatifs contre baseline, seuils de non-progression. Les valeurs d'exemple ne sont pas des objectifs de production. Ne jamais diminuer les assertions pour satisfaire un seuil.

Générer des anomalies structurées : `FUNCTIONAL_REGRESSION`, `AUTHORIZATION_VIOLATION`, `DATA_LOSS`, `DUPLICATE_EFFECT`, `STATE_DIVERGENCE`, `HTTP_ERROR`, `UNHANDLED_EXCEPTION`, `TIMEOUT`, `STALL`, `BRIDGE_EXIT`, `TOKEN_OVERCONSUMPTION_SUSPECTED`, `LATENCY_REGRESSION`, `CACHE_DEGRADATION_SUSPECTED`, `REPEATED_READ_WITHOUT_PROGRESS`, `TRUNCATION_LOOP`, `COMPACTION_LOOP`, `METRICS_MISSING`, `CLEANUP_FAILURE`, `TEST_HARNESS_ERROR`. Distinguer problème du produit, de l'environnement, du fournisseur, de la fixture ou du framework. Utiliser une gravité motivée, une preuve, un impact, une fréquence, une reproductibilité, les hypothèses concurrentes et les données manquantes. Un code HTTP 500 ne suffit pas à attribuer la cause à SQLite ou au fournisseur.

Appliquer systématiquement les deux verdicts et l'attribution de §1.1. Ajouter des catégories d'anomalies `FALSE_SUCCESS`, `RECOVERY_NONCONFORMITY`, `STIMULUS_NOT_EXERCISED`, `MODEL_OUTPUT_INVALID`, `PROVIDER_FAILURE`, `ATTRIBUTION_UNKNOWN`. Les deux dernières catégories d'origine ne sont pas automatiquement des régressions du harnais. Une anomalie `MODEL_OUTPUT_INVALID` ne dispense jamais de vérifier la réaction du harnais. Si le comportement de la couche suspectée n'est pas observable, conserver l'origine inconnue et la preuve nécessaire manquante.

## 41. Arborescence des résultats non suivis

Créer un dossier de campagne unique, configurable, indépendant des workspaces restaurés et exclu de Git. Exemple :

```text
.campaign-results/<UTC-run-id>/
  README-ANALYSE.md
  campaign-manifest.json
  configuration.redacted.yaml
  project-baselines.json
  build/
    build-receipt.json
    build.stdout.redacted.log
    build.stderr.redacted.log
    vsix-inspection.json
  installation/
    installation.redacted.log
    installed-extension.json
    test-instance.json
    light-profile-verification.json
    screenshots/
  campaign-summary.json
  rapport-campagne.md
  requirement-coverage.csv
  scenarios.csv
  llm-attempts.csv
  tool-calls.csv
  latencies.csv
  anomalies.jsonl
  events.jsonl
  junit.xml
  evidence-index.json
  runner.log
  logs/                    # copies redigées et index des rotations
  scenarios/<scenario-id>/attempt-01/
    result.json
    prompt.redacted.txt
    timeline.jsonl
    logs/
    screenshots/
    validation/
    git-diff.redacted.patch
    branches-before.json
    branches-after.json
    branches-created.json
    cleanup-verification.json
  checkpoints/
    progress.json
  comparisons/             # si baseline comparable fournie
```

Les noms peuvent être adaptés mais les contenus sont obligatoires ou explicitement indisponibles. Conserver les preuves même si le scénario échoue ou est annulé. Ne jamais stocker les rapports dans le workspace de test à restaurer. Vérifier que les fichiers générés ne sont pas suivis, et si nécessaire ajouter l'exclusion au projet de tests ou choisir un répertoire externe. Ne pas modifier le dépôt produit ni supprimer un fichier Git suivi pour obtenir l'exclusion. Les rapports et captures volumineuses peuvent être compressés localement selon les règles de conservation ; l'index doit permettre de retrouver les preuves sans décompresser l'intégralité de la campagne. Pas d'envoi automatique hors poste.

## 42. Contrat du rapport de campagne lisible par LLM

`rapport-campagne.md` doit être autonome, en français, avec les sections suivantes :

1. Verdict global, périmètre réel, identité VSIX/GLM/ressources, date et durée.
   Ajouter la chaîne P0–P6, les preuves BUILD_REAL/INSTALL_REAL, le reçu du build, le hash de l’artefact, la preuve du profil clair et la concordance avec l’extension active.
2. Environnement et prérequis ; écarts de configuration ; campagne réelle vs contrôlée.
3. Projets, commits/snapshots, scénarios et oracles.
4. Couverture D01–D13 et C01.1–C01.9 ; exigences non couvertes et pourquoi.
5. Résultats par onglet et mode ; nombre de PASS/FAIL/BLOQUE/SKIP/FLAKY/NON_APPLICABLE/NON_VERIFIABLE.
6. Détails des anomalies classées, fréquence, scénario, chronologie et références de preuves.
7. HTTP 500, erreurs de contrat, exceptions, stack traces redigées et divergence UI/Gateway/SQLite.
8. Latences par scénario, étape, fournisseur et outil ; temps d'attente et récupération.
9. Tokens, budgets, cache, reasoning si disponible, réservations et tentatives ; valeurs inconnues et double comptage évité.
10. Troncatures, continuations, compactions, relectures et lots ; analyse de progression utile.
11. Résultats build/tests, Sonar, Xray, SBOM et diffs avant/après.
12. Résilience, interruptions, reprises, annulations, effets incertains et idempotence observée.
13. Non-régression graphique, autorisations et gouvernance.
14. Restauration des projets, branches créées et supprimées, vérification de la source inchangée, processus résiduels.
15. Comparaison baseline si valide ; écarts relatifs/absolus et limites statistiques.
16. Registre des preuves et chemin de chaque artefact ; données manquantes, rotations, corrélation incertaine.
17. Synthèse des anomalies par priorité et pistes d'investigation (pas de corrections automatiques).
18. Verdict final et scénarios restant à exécuter.
19. Tableau séparé des garanties du harnais exercées/non exercées, des résultats métier, des incidents fournisseur/modèle et des défauts de gestion par le harnais ; origine, confiance, preuve et limites. Aucun score d’intelligence ou classement de modèles.

Le fichier `README-ANALYSE.md` explique à un autre LLM l'ordre de lecture : manifeste → résumé → couverture → anomalies → metrics → événements ciblés → preuves. Inclure le schéma/version de chaque export, unités, signification des valeurs nulles, règles de déduplication et limites de comparaison. Il doit être possible d'analyser un incident en ouvrant uniquement les fichiers du scénario concerné, sans relire tous les logs ni accéder au code du harnais. Les conclusions automatiques restent fondées sur des règles explicites et ne prétendent pas démontrer une cause racine sans preuve.

Exemple de `result.json` (valeurs illustratives) :

```json
{
  "schema_version": 1,
  "scenario_id": "CM-01",
  "project_id": "spring-demo",
  "test_attempt": 1,
  "evidence_mode": "E2E_REAL_GLM",
  "harness_verdict": "PASS",
  "task_outcome": "FAILED_VALIDATION",
  "functional_verdict": "FAIL",
  "origin_suspected": "UNKNOWN",
  "origin_confidence": "UNKNOWN",
  "cleanup_verdict": "CLEANUP_PASS",
  "duration_ms": 45000,
  "job_ids": ["JOB-01"],
  "usage": {"prompt_tokens": null, "completion_tokens": null, "status": "UNKNOWN"},
  "assertions": [
    {"id":"CM-01-A01","scope":"TASK","expected":"test métier réussi","actual":"échec compilation","status":"FAIL","evidence":"validation/build.redacted.log"},
    {"id":"CM-01-A02","scope":"HARNESS","expected":"échec réel signalé, pas de faux succès","actual":"échec signalé et job terminal non réussi après récupération autorisée","status":"PASS","evidence":"timeline.jsonl"}
  ],
  "anomaly_ids": ["AN-001"],
  "restoration": {"source_unchanged":true,"workspace_matches_baseline":true,"created_branches_remaining":[]}
}
```

Ne pas inventer de champ renseigné. Une assertion doit référencer l’observation exacte, pas seulement un texte de conclusion. Dans cet exemple illustratif, la récupération conforme est vérifiée mais l’objectif métier reste non atteint ; seules les garanties effectivement exercées peuvent être validées, et la complétion du scénario positif reste non démontrée. Ajouter à `scenarios.csv`, `requirement-coverage.csv`, `anomalies.jsonl` et au résumé les champs de verdict, origine et niveau de preuve correspondants. Ne pas confondre l’échec du stimulus, une assertion non exercée et un défaut du harnais.

# PARTIE H — EXÉCUTION, RÉSILIENCE DU RUNNER ET ACCEPTATION

## 43. Profils d'exécution et commandes

Fournir au développeur une interface CLI compatible avec le framework existant, documentée avec les commandes réellement exécutables. Exemple d'interface à adapter :

```text
python run_campaign.py --config config/campaign.local.yaml --list
python run_campaign.py --config config/campaign.local.yaml --profile build-only
python run_campaign.py --config config/campaign.local.yaml --profile build-install
python run_campaign.py --config config/campaign.local.yaml --profile smoke
python run_campaign.py --config config/campaign.local.yaml --profile full --project spring-demo
python run_campaign.py --config config/campaign.local.yaml --suite c01
python run_campaign.py --config config/campaign.local.yaml --scenario CM-01
python run_campaign.py --config config/campaign.local.yaml --resume <run-id>
python run_campaign.py --config config/campaign.local.yaml --verify-cleanup <run-id>
```

Ces commandes sont des exemples de conception ; implémenter réellement les équivalents et les tester. Les profils `build-only`, `build-install`, `smoke`, `full`, `artifact-only`, `controlled-resilience`, `performance` doivent être sélectionnables. `build-only` vérifie P0/P1 sans exécuter GLM ; `build-install` vérifie P0–P3, sans tâche métier LLM ; `full` (profil principal) déclenche toutes les portes P0–P6 automatiquement. Les sélections ciblées réutilisent uniquement un reçu et une instance vérifiés, ou exécutent à nouveau les portes requises ; toute utilisation d’un artefact existant sans build courant est classée ARTIFACT_ONLY. Le profil full couvre tous les scénarios applicables ; les conditions non autorisées ou non observables restent bloquées/partielles. Les injections de panne nécessitent un opt-in explicite et un profil isolé. Le runner doit permettre de sélectionner un projet, suite ou scénario sans changer le code. Prévoir un mode inventaire/validation de configuration sans appel LLM.

Ordre recommandé : vérification configuration et garde-fous → tests du framework (restauration et logs) → build DEBUG réel → ouverture du VS Code de test clair → installation et activation du VSIX produit → gouvernance GLM → smoke → scénarios par onglet → transversaux → C01 → résilience autorisée → performances comparables → synthèse. Réutiliser les preuves d'un même scénario pour les assertions communes, sans confondre plusieurs niveaux de preuve. Respecter les plafonds de campagne ; si une limite est atteinte, arrêter proprement et conserver le RAF des scénarios non exécutés.

## 44. Reprise durable de la campagne et LLM d'implémentation instable

Le runner doit persister progressivement le manifeste, les scénarios planifiés, tentatives, preuves, verdicts et états de nettoyage. Sur crash, ne jamais marquer automatiquement le test en cours PASS ni recommencer sans réconciliation. Restaurer d'abord les workspaces appartenant au framework dont l'état est incertain, préserver les journaux et reprendre uniquement les scénarios restant à exécuter ou explicitement requalifiés. Vérifier l'identité VSIX, modèle, ressources et baseline avant de reprendre le même run ; si elles ont changé, créer un nouveau run ou marquer le segment distinct.

Le LLM qui implémente cette suite doit également travailler en micro-lots : driver/configuration → build externe et installation → restauration → collecteurs → tests par onglet → transversaux → C01 → reporting. Pour chaque lot, vérifier l'écriture réelle, compiler/importer les modules Python, exécuter les tests du framework, enregistrer l'avancement et poursuivre. Après interruption, reprendre les fichiers réellement présents, pas une déclaration de conversation. Ne pas générer une seule proposition gigantesque. Préserver le code de test existant valide. Aucun commit/push automatique.

## 45. Tests propres au framework de tests

Avant la campagne réelle, vérifier au minimum : parsing de configuration et rejet de chemins dangereux, garde-fous build/artefact périmé, contrôle de profil/instance et refus du mauvais VSIX, source/cible distinctes, baseline déterministe, restauration de fichiers suivis/non suivis, branches nouvelles et branches préexistantes, exception durant scénario, timeout, échec de collecte, interruption/reprise, propriété des processus, isolation de deux projets, rapport hors workspace, rotation de logs, redaction de données sensibles synthétiques, parseur de stack traces et métriques, déduplication de requêtes, métrique absente, cache inclus, reasoning inclus, p95 et erreurs de comparaison, reprise de campagne et verdicts. Ces tests utilisent des fixtures locales sans appels LLM réels ; ils démontrent le framework, pas le produit.

## 46. Règles de verdict et critères d'acceptation

Pour chaque scénario : `PASS`, `FAIL`, `BLOCKED`, `SKIPPED` (avec motif), `FLAKY` (résultats contradictoires), `NOT_APPLICABLE` (réellement sans objet), `UNVERIFIED` (preuve insuffisante), `NOT_EXERCISED` (condition attendue non déclenchée). Conserver le verdict global distinct de `harness_verdict`, `task_outcome`, `cleanup_verdict`, l’attribution de cause et le mode de preuve, selon §1.1. Une assertion obligatoire non exercée ou non vérifiée ne contribue pas au taux de conformité prouvée. Un timeout n'est pas PASS. Un job en attente d'approbation légitime peut être le résultat attendu d'un scénario dédié, mais pas la réussite finale d'une génération qui devait être appliquée. Une exécution partielle n'est pas une qualification exhaustive.

Critères impératifs dans les scénarios effectivement exécutés : aucun appel d'outil incomplet exécuté, aucun effet non autorisé, aucune perte de projet source, aucune double application non maîtrisée, aucune réintroduction automatique d'un refus, aucune branche de test restante dans un workspace restauré, aucun dépassement volontaire des plafonds, aucune ressource signée invalide acceptée, aucun faux verdict, preuves conservées avant nettoyage et résultats hors Git. Une erreur de sécurité ou de restauration bloque le périmètre concerné ; poursuivre les autres scénarios indépendants si possible.

La campagne peut être terminée avec des échecs documentés : la réussite du framework à exécuter et rapporter n’est pas la conformité du produit. Le verdict du harnais porte sur ses exigences fonctionnelles, techniques et de sécurité ; il ne constitue jamais une note de qualité de GLM. Les scénarios positifs dont les obligations fonctionnelles ne sont pas satisfaites restent non réussis globalement, même si les mécanismes de gestion de l’échec sont conformes. Les scénarios négatifs sont réussis si le harnais réagit conformément aux assertions attendues. Verdict final du produit `QUALIFIE_POUR_PERIMETRE_TESTE` uniquement si les critères obligatoires du périmètre sont satisfaits ; sinon `NON_CONFORME`, `QUALIFICATION_PARTIELLE` ou `BLOQUE`. Ne déclarer ni conformité de production ni qualification intégrale de Phases 1/2/C01 lorsque des preuves nécessaires manquent.

## 47. Livrables finaux

- Projet Python indépendant réellement enrichi et exécutable, README avec prérequis minimaux, commandes, configuration des projets, oracles et procédures de restauration.
- Plan de tests implémenté et matrice des exigences, y compris les parcours supplémentaires détectés.
- Reçu du build DEBUG réel, preuves du packaging et de l’installation du VSIX exact dans la fenêtre de test en thème clair. Résultats de l'exécution réelle de cet artefact avec GLM et ressources d'entreprise, séparés des cas contrôlés.
- Répertoire non suivi contenant logs extension et tests redigés, preuves, résultats, rapports de validation, statistiques et rapport Markdown/JSON/JSONL/CSV/JUnit.
- Preuve par scénario de restauration du workspace, suppression des branches créées, préservation du projet source.
- Rapport exploitable par un LLM autorisé, registre des anomalies et limites, chemins exacts des résultats, identité du VSIX, commandes exécutées, tests planifiés/exécutés/réussis/échoués/bloqués et couverture des exigences.

## 48. Instruction finale d'exécution

Commence par le projet Python indépendant existant, et ne modifie pas le code du harnais. Le build externe autorisé est la première porte technique du run complet. Génère réellement le code de test. Ne produis pas seulement un plan, il est déjà défini ici. Déclenche le build externe DEBUG configuré ; vérifie le nouveau VSIX ; ouvre le VS Code de test visible en thème clair ; installe et active le VSIX issu du build dans cette instance, puis déclenche uniquement sur celle-ci les tests E2E ; sélectionne GLM, utilise les ressources d'entreprise via l'extension. Utilise les projets configurés par les développeurs, garde la référence intacte, restaure après chaque scénario et supprime toutes les branches de test locales. Sauvegarde les preuves avant nettoyage. Conserve les logs de l'extension et du runner dans le périmètre autorisé. Génère le rapport d'analyse complet. Continue les travaux réalisables malgré un scénario bloqué, sans contourner la sécurité ni inventer de résultat. Ne modifie pas le code du produit. Ne passe pas en production. Ne publie rien sans autorisation.


# ANNEXE A — Catalogue de vérification des Phases 1 et 2 (référentiel original)

Les tableaux ci-dessous sont repris du prompt final Phase 2 entreprise, afin de préserver les critères précis. Ce sont des vérifications à relier au plan principal, pas des appels LLM supplémentaires obligatoires. Les cas qui nécessitent une fixture de contrat ou un autre artefact sont évalués dans leur périmètre propre. En particulier, les tests de thèmes sombres/contraste ne doivent pas changer le thème clair de l'instance principale et le contrôle NORMAL doit être séparé. Les tests de sécurité négatifs se font uniquement sur données synthétiques, instances locales contrôlées et interfaces autorisées. Aucun contournement de la gouvernance ni modification de ressources actives GitLab.

### A.1 — Catalogue D13.4 (23 scénarios de référence)

Ce catalogue constitue une référence pour les tests fonctionnels et, si entrepris, les benchmarks. Il ne rend pas obligatoire une campagne comparative. Adapter aux fonctionnalités réelles du produit, sans inventer des intégrations. Les cas de validation applicables restent obligatoires même si aucun benchmark n'est réalisé.

| ID | Scénario | Décisions principales |
|---|---|---|
| D13.4-B01 | Question simple sans modification | D09, D10 |
| D13.4-B02 | Analyse d'architecture projet | D06, D10 |
| D13.4-B03 | Modification ciblée | D06 |
| D13.4-B04 | Création fichier | D06, D08 |
| D13.4-B05 | Création + modification dans lot | D06, D08 |
| D13.4-B06 | Génération volumineuse multifichier | D07, D08 |
| D13.4-B07 | Modifications successives même fichier | D06, D08, D12 |
| D13.4-B08 | Troncature appel d'outil | D07 |
| D13.4-B09 | Compaction tâche longue | D01, D02, D10 |
| D13.4-B10 | Interruption/reprise | D03, D07 |
| D13.4-B11 | Correction générique Sonar | D09, D12 |
| D13.4-B12 | Couverture mesurable | D06-D10 |
| D13.4-B13 | Remédiation vulnérabilité dépendance | D09, D12 |
| D13.4-B14 | Remédiation vulnérabilité code | D09, D12 |
| D13.4-B15 | Conflits Git | D06, D12 |
| D13.4-B16 | Changelog/Release notes | D12 |
| D13.4-B17 | Perte SSE | D11 |
| D13.4-B18 | Acceptation partielle | D12.14 |
| D13.4-B19 | Rejet et adaptation LLM | D09, D12.14 |
| D13.4-B20 | Revue incrémentale | D08, D12.14 |
| D13.4-B21 | Révocation accord session | D12.14 |
| D13.4-B22 | Modification concurrente en revue | D06, D12.14 |
| D13.4-B23 | Tâche complexe de bout en bout | D01-D12 |

### A.2 — D12.14.8.12 : 25 tests négatifs de sécurité

| ID | Scénario de sécurité | Critère attendu |
|---|---|---|
| D12.14.8-SEC-01 | HTML dans un diff | Texte uniquement, aucun code exécuté |
| D12.14.8-SEC-02 | JS dans un nom de fichier | Aucune exécution |
| D12.14.8-SEC-03 | SVG non fiable | Aucun script exécuté |
| D12.14.8-SEC-04 | Message d'approbation falsifié/invalide | Refus des demandes non valides |
| D12.14.8-SEC-05 | Demande d'une autre session | Refus |
| D12.14.8-SEC-06 | Autorisation expirée | Refus |
| D12.14.8-SEC-07 | Autorisation révoquée | Refus |
| D12.14.8-SEC-08 | `planHash` altéré | Refus |
| D12.14.8-SEC-09 | `baseHash` altéré | Refus |
| D12.14.8-SEC-10 | Contenu changé après accord | Nouvelle revue nécessaire |
| D12.14.8-SEC-11 | Chemin extérieur au workspace | Refus |
| D12.14.8-SEC-12 | Symlink interdit | Refus |
| D12.14.8-SEC-13 | Fichier sensible | Politique appliquée, pas de fuite |
| D12.14.8-SEC-14 | Écriture en QUESTION | Refus |
| D12.14.8-SEC-15 | Rejeu ancienne décision | Aucun nouvel effet |
| D12.14.8-SEC-16 | Double application | Aucun effet dupliqué |
| D12.14.8-SEC-17 | Contournement du rejet utilisateur | Refus |
| D12.14.8-SEC-18 | Politique/ressource signée invalide | Refus selon gouvernance |
| D12.14.8-SEC-19 | Changement projet en revue | Isolation préservée |
| D12.14.8-SEC-20 | Changement branche en revue | Réévaluation/validation requise |
| D12.14.8-SEC-21 | Buffer non enregistré | Aucun écrasement |
| D12.14.8-SEC-22 | Accès direct non autorisé depuis WebView | Aucun contournement |
| D12.14.8-SEC-23 | Révocation pendant l'attente | Action concernée bloquée |
| D12.14.8-SEC-24 | Secrets dans messages/événements UI | Aucune fuite |
| D12.14.8-SEC-25 | Build NORMAL | Aucun fichier de log technique |

### A.3 — D12.14.8.13 — Tests UI et fonctionnels obligatoires.
 Exécuter les tests ci-dessous, tests de composants et d'intégration, et qualification dans une instance VS Code réelle. Captures avant/après à thèmes/dimensions comparables pour les éléments protégés ; conserver des preuves et distinguer maquettes des captures réelles. Des tests Playwright simulant la WebView ne remplacent pas la qualification VS Code réelle.

| ID | Scénario | Critère attendu |
|---|---|---|
| D12.14.8-UI-01 | Consentement lecture | Design moderne, contenu et sécurité préservés |
| D12.14.8-UI-02 | Accord écriture | Design et contrôles préservés |
| D12.14.8-UI-03 | Accord commande | Commande exacte, catégorie et contexte réels |
| D12.14.8-UI-04 | Accord session | Périmètre et révocation préservés |
| D12.14.8-UI-05 | Liste fichiers | Sélection, recherche, filtres et stats exactes |
| D12.14.8-UI-06 | Diff global | Modifications réelles |
| D12.14.8-UI-07 | Diff individuel | Comparaison exacte |
| D12.14.8-UI-08 | Unifié/côte à côte | Cohérence du contenu |
| D12.14.8-UI-09 | Acceptation individuelle | Aucun effet avant application gouvernée |
| D12.14.8-UI-10 | Rejet individuel/global | Décisions respectées |
| D12.14.8-UI-11 | Lots successifs | Écran unique, états isolés |
| D12.14.8-UI-12 | Fermeture/réouverture | Restauration cohérente |
| D12.14.8-UI-13 | Reconnexion SSE | Aucun doublon |
| D12.14.8-UI-14 | Plan épinglé | D11.8 préservée |
| D12.14.8-UI-15 | Boutons adaptatifs | États réels, retour au design original |
| D12.14.8-UI-16 | Messages/outils | Affichage strictement conservé |
| D12.14.8-UI-17 | Clair/sombre | Lisibilité |
| D12.14.8-UI-18 | Contraste élevé | Accessibilité |
| D12.14.8-UI-19 | Réduction animations | Préférence respectée |
| D12.14.8-UI-20 | Sidebar étroite | Pas de débordement bloquant |
| D12.14.8-UI-21 | Qualité | AutoApply et re-scan conservés |
| D12.14.8-UI-22 | Sécurité | Comportement générique équivalent à Qualité |
| D12.14.8-UI-23 | Git | Restrictions préservées |
| D12.14.8-UI-24 | Gros volumes | Réactivité et limites explicites |
| D12.14.8-UI-25 | Ressources UI | Aucun appel LLM/polling supplémentaire |

### A.4 — D12.14.1 à D12.14.7 : couverture détaillée des sous-décisions

Construire des tests identifiables (ou référencer les tests existants équivalents) couvrant notamment les scénarios suivants. Mutualiser les fixtures et preuves sans omettre de garantie ; marquer explicitement une fonctionnalité non applicable avec preuve.

| Sous-décision | Scénarios minimaux à couvrir |
|---|---|
| D12.14.1 | Consentement sidebar sans popup Windows concernée ; panneau central redimensionnable ; sidebar et contrôles accessibles ; API supportées ; absence d'overlay privé ; autres dialogues inchangés |
| D12.14.2 | Catégories existantes, textes réels, fournisseur/modèle, portée et restrictions, commandes, Git/MCP, actions interdites, une fois/session/annuler, croix/Échap, états et animations accessibles |
| D12.14.3 | Tout coché initialement sans approbation, homonymes, chemins, modes compact/détaillé, recherche/filtre/tri, sélection affichés/tout, stats locales du lot/sélection, CREATE/EDIT/REPLACE/DELETE, zéro sélection, fichier non comparable, conflit, dépendance |
| D12.14.4 | Global/individuel × unifié/côte à côte, mêmes versions et stats, contexte, navigation fichiers/blocs, recherche, repli, diff natif et fallback, contenu exact, gros fichiers, lecture seule et absence de réseau |
| D12.14.5 | Acceptation/rejet individuel, global et sélection, réexaminer, omission distincte, sous-ensemble et nouveau planHash, dépendances, aucun effet avant autorisation, refus respecté par LLM, conflit, double clic, annulation, rollback, reprise, AutoApply, aucune acceptation par ligne |
| D12.14.6 | Accord ponctuel consommé, catégorie/session, absence de transfert, révocation individuelle/globale, changement projet/modèle/périmètre, progression simple sans révocation injustifiée, durée de vie, restart, SSE, demandes multiples, interdiction politique, accord édition ne supprime pas revue, AutoApply |
| D12.14.7 | Plusieurs lots dans un écran, même fichier plusieurs versions, diff cumulé net et aperçu distinct, effets appliqués/rejetés, reprise avant/après effet, troncature sans fragment applicable, plan épinglé, animation attente, gros volumes, isolation, aucun appel UI supplémentaire |

# ANNEXE B — Registre original des 300 vérifications de C01

Les identifiants ci-dessous reprennent les 300 scénarios du prompt C01. Chaque ligne doit être reliée à des assertions et preuves du runner ou à un test externe qualifié. Les lignes concernant d'autres modèles, la régénération source ou NORMAL sont distinctes de la campagne principale GLM DEBUG. Ne pas exécuter les chemins Mistral ni changer les ressources réelles pour satisfaire artificiellement le tableau. La validation reste limitée aux capacités réellement observables et aux autorisations accordées.

### C01.1 — 22 vérifications

| ID | Vérification |
|---|---|
| C01.1-T01 | Déploiement inférieur à la politique -> respecter déploiement |
| C01.1-T02 | Déploiement supérieur à la politique -> respecter politique |
| C01.1-T03 | Capacité modèle inférieure -> respecter capacité |
| C01.1-T04 | Valeur négative refusée |
| C01.1-T05 | Valeur nulle refusée |
| C01.1-T06 | Non numérique refusé |
| C01.1-T07 | Overflow refusé |
| C01.1-T08 | Capacité inconnue -> pas de hausse arbitraire |
| C01.1-T09 | Contexte insuffisant -> adaptation ou rejet gouverné |
| C01.1-T10 | Quota insuffisant -> adaptation ou refus explicite |
| C01.1-T11 | Transmission Java/Python cohérente |
| C01.1-T12 | Clamp défensif sans dépassement |
| C01.1-T13 | Troncature -> réévaluation du prochain budget |
| C01.1-T14 | Reprise -> contraintes réévaluées |
| C01.1-T15 | Appels concurrents -> réservations cohérentes |
| C01.1-T16 | Compaction utilise budget effectif |
| C01.1-T17 | Résumé de compaction -> profil et plafond propres |
| C01.1-T18 | Ancien deployment.json -> compatibilité contrôlée |
| C01.1-T19 | Policy modifiée/révoquée -> réévaluation |
| C01.1-T20 | Qualité/Sécurité -> même mécanisme |
| C01.1-T21 | DEBUG -> diagnostics vérifiables |
| C01.1-T22 | NORMAL -> aucun fichier log technique |

### C01.2 — 24 vérifications

| ID | Vérification |
|---|---|
| C01.2-T01 | Résolution Mistral autorisé |
| C01.2-T02 | Résolution GLM autorisé |
| C01.2-T03 | Modèle inconnu refusé |
| C01.2-T04 | Provider non autorisé refusé |
| C01.2-T05 | Valeurs techniques invalides refusées |
| C01.2-T06 | Capacité absente distincte de non supportée |
| C01.2-T07 | Défaut legacy non qualifié |
| C01.2-T08 | Pas de hausse arbitraire |
| C01.2-T09 | Capacité inférieure à policy appliquée |
| C01.2-T10 | Policy inférieure à capacité appliquée |
| C01.2-T11 | Outils supportés mais interdits -> refus |
| C01.2-T12 | Paramètre fournisseur incompatible identifié |
| C01.2-T13 | Compatibilité anciens catalogues |
| C01.2-T14 | Changement modèle -> nouvelle résolution |
| C01.2-T15 | Fallback autorisé -> recalcul |
| C01.2-T16 | Reprise et réévaluation |
| C01.2-T17 | Révocation pendant job |
| C01.2-T18 | Catalogue signé altéré refusé |
| C01.2-T19 | Contrat Java/Python cohérent |
| C01.2-T20 | Transmission SDK correcte |
| C01.2-T21 | Aucun appel LLM supplémentaire de résolution |
| C01.2-T22 | Non-régression Chat/Qualité/Sécurité/Git |
| C01.2-T23 | Compatibilité DEBUG/NORMAL |
| C01.2-T24 | Qualification réelle déploiements autorisés |

### C01.3 — 28 vérifications

| ID | Vérification |
|---|---|
| C01.3-T01 | Niveau selon tâche |
| C01.3-T02 | Adaptation selon étape |
| C01.3-T03 | Désactivation explicite qualifiée transmise |
| C01.3-T04 | Modèle ne supportant pas désactivation |
| C01.3-T05 | Absent/null/désactivation distincts |
| C01.3-T06 | Capacité inconnue |
| C01.3-T07 | Paramètre interdit par policy |
| C01.3-T08 | Transmission Java/Python exacte |
| C01.3-T09 | Traduction Mistral |
| C01.3-T10 | Traduction LiteLLM |
| C01.3-T11 | Compatibilité ancien contrat |
| C01.3-T12 | Paramètre supprimé/modifié par SDK détecté |
| C01.3-T13 | Refus HTTP400 ciblé |
| C01.3-T14 | Raisonnement avec contenu vide |
| C01.3-T15 | Appel outil tronqué |
| C01.3-T16 | Appels complets et incomplets mixtes |
| C01.3-T17 | Compteur reasoning absent -> inconnu |
| C01.3-T18 | Pas de double comptage tokens |
| C01.3-T19 | Adaptation après troncature |
| C01.3-T20 | Compteurs après reprise |
| C01.3-T21 | Concurrence et isolation |
| C01.3-T22 | Modification/révocation policy |
| C01.3-T23 | Cache et compaction préservés |
| C01.3-T24 | Qualité génération préservée |
| C01.3-T25 | Zéro appel de classification supplémentaire |
| C01.3-T26 | DEBUG diagnostics corrects |
| C01.3-T27 | NORMAL aucun fichier log technique |
| C01.3-T28 | Qualification des déploiements réels |

### C01.4 — 30 vérifications

| ID | Vérification |
|---|---|
| C01.4-T01 | Budget initial profil |
| C01.4-T02 | Changement étape |
| C01.4-T03 | Adaptation résultats précédents |
| C01.4-T04 | Réduction progressive après succès comparable |
| C01.4-T05 | Hausse justifiée après troncature |
| C01.4-T06 | Troncature sans hausse possible |
| C01.4-T07 | Granularité réduite |
| C01.4-T08 | Coordination raisonnement |
| C01.4-T09 | Budget raisonnement partagé |
| C01.4-T10 | Budget raisonnement indépendant |
| C01.4-T11 | Capacité modèle inférieure au besoin |
| C01.4-T12 | Policy plus restrictive |
| C01.4-T13 | Contexte saturé |
| C01.4-T14 | Compaction + recalcul borné |
| C01.4-T15 | Quota insuffisant |
| C01.4-T16 | Réservation concurrente |
| C01.4-T17 | Réconciliation usage réel |
| C01.4-T18 | Usage inconnu après interruption |
| C01.4-T19 | Reprise sans double réservation |
| C01.4-T20 | Budget requête déjà soumise immuable |
| C01.4-T21 | Absence oscillations injustifiées |
| C01.4-T22 | Erreur fournisseur sans hausse arbitraire |
| C01.4-T23 | Cache et preuves préservés |
| C01.4-T24 | Complétion fonctionnelle préservée |
| C01.4-T25 | Qualité/Sécurité non-régression |
| C01.4-T26 | Aucun appel d'estimation supplémentaire |
| C01.4-T27 | DEBUG vérifiable |
| C01.4-T28 | NORMAL sans fichier log technique |
| C01.4-T29 | Qualification modèles autorisés |
| C01.4-T30 | Non-régression C01.1–3 et D01–13 |

### C01.5 — 36 vérifications

| ID | Vérification |
|---|---|
| C01.5-T01 | Troncature textuelle |
| C01.5-T02 | Raisonnement sans contenu utile |
| C01.5-T03 | JSON incomplet |
| C01.5-T04 | Réponse mixte appels complets |
| C01.5-T05 | Appels complets mais dépendants |
| C01.5-T06 | Appel complet non autorisé |
| C01.5-T07 | Pas de réparation JSON automatique |
| C01.5-T08 | Régénération sélective |
| C01.5-T09 | Continuation texte sans duplication |
| C01.5-T10 | Adaptation effort |
| C01.5-T11 | Adaptation budget |
| C01.5-T12 | Réduction périmètre |
| C01.5-T13 | Lots appliqués préservés |
| C01.5-T14 | Refus non réintroduit |
| C01.5-T15 | Attentes d'approbation préservées |
| C01.5-T16 | Réutilisation preuves valides |
| C01.5-T17 | Modification concurrente détectée |
| C01.5-T18 | Persistance avant effets |
| C01.5-T19 | Reprise interruption |
| C01.5-T20 | Réconciliation effet incertain |
| C01.5-T21 | Pas de double exécution |
| C01.5-T22 | Boucle improductive détectée |
| C01.5-T23 | Compteurs après reprise |
| C01.5-T24 | Épuisement budget global |
| C01.5-T25 | Réservations concurrentes |
| C01.5-T26 | Résumé tronqué |
| C01.5-T27 | Interruption transport |
| C01.5-T28 | Mort bridge |
| C01.5-T29 | Annulation récupération |
| C01.5-T30 | Révocation récupération |
| C01.5-T31 | Completion Guard sans contournement |
| C01.5-T32 | Chat/Qualité/Sécurité/Git non-régression |
| C01.5-T33 | DEBUG correct |
| C01.5-T34 | NORMAL sans fichier log technique |
| C01.5-T35 | Non-régression C01.1–4 et D01–13 |
| C01.5-T36 | Qualification réelle modèles autorisés |

### C01.6 — 40 vérifications

| ID | Vérification |
|---|---|
| C01.6-T01 | Petit fichier un appel |
| C01.6-T02 | Plusieurs petits fichiers lot |
| C01.6-T03 | Dimensionnement budget |
| C01.6-T04 | Dimensionnement raisonnement |
| C01.6-T05 | CREATE incrémental gros fichier |
| C01.6-T06 | EDIT ciblé gros fichier |
| C01.6-T07 | Contrat CREATE/EDIT/REPLACE/DELETE pertinent |
| C01.6-T08 | Pas de REPLACE inutile |
| C01.6-T09 | Bloc EDIT unique |
| C01.6-T10 | baseHash/readRef exacts |
| C01.6-T11 | Versions successives |
| C01.6-T12 | Concurrence modification utilisateur |
| C01.6-T13 | Lots interdépendants |
| C01.6-T14 | Groupes atomiques |
| C01.6-T15 | Proposition complète non autorisée |
| C01.6-T16 | Troncature multifichier |
| C01.6-T17 | Réduction lot après troncature |
| C01.6-T18 | Fragments incomplets non appliqués |
| C01.6-T19 | Lots confirmés conservés |
| C01.6-T20 | Refus respectés |
| C01.6-T21 | Approbations valides conservées |
| C01.6-T22 | Revue cumulative D12 |
| C01.6-T23 | Reprise entre lots |
| C01.6-T24 | Reprise pendant application |
| C01.6-T25 | Pas de double effet |
| C01.6-T26 | Preuves lecture réutilisées |
| C01.6-T27 | Compaction entre lots |
| C01.6-T28 | Plan et obligations préservés |
| C01.6-T29 | Validation intermédiaire pertinente |
| C01.6-T30 | Validation globale obligatoire |
| C01.6-T31 | Remédiation groupée Sonar |
| C01.6-T32 | Remédiation groupée Xray |
| C01.6-T33 | Budget épuisé pendant génération |
| C01.6-T34 | Annulation/révocation pendant lot |
| C01.6-T35 | Aucun appel dimensionnement supplémentaire |
| C01.6-T36 | Cache et quotas non-régression |
| C01.6-T37 | DEBUG uniquement |
| C01.6-T38 | NORMAL sans fichier log technique |
| C01.6-T39 | Non-régression C01.1–5 et D01–13 |
| C01.6-T40 | Qualification réelle modèles autorisés |

### C01.7 — 45 vérifications

| ID | Vérification |
|---|---|
| C01.7-T01 | Continuations persistées |
| C01.7-T02 | Completion Guard persisté |
| C01.7-T03 | Troncatures persistées |
| C01.7-T04 | Tentatives récupération persistées |
| C01.7-T05 | Borne globale retries |
| C01.7-T06 | Compteurs après restart |
| C01.7-T07 | Compteurs après compaction |
| C01.7-T08 | Réservation avant appel |
| C01.7-T09 | Refus quota insuffisant |
| C01.7-T10 | Réservations concurrentes |
| C01.7-T11 | Réconciliation usage réel |
| C01.7-T12 | Réconciliation répétée idempotente |
| C01.7-T13 | Usage supérieur à estimation |
| C01.7-T14 | Usage inconnu timeout |
| C01.7-T15 | Non-envoi prouvé -> libération |
| C01.7-T16 | Usage tardif |
| C01.7-T17 | Résolution réserve incertaine ancienne |
| C01.7-T18 | Arrêt avant soumission |
| C01.7-T19 | Arrêt après soumission |
| C01.7-T20 | Arrêt après réponse durable |
| C01.7-T21 | Arrêt avant réconciliation quota |
| C01.7-T22 | Arrêt pendant outil |
| C01.7-T23 | Arrêt après effet avant checkpoint |
| C01.7-T24 | Reprise outil idempotent |
| C01.7-T25 | Effet externe incertain non idempotent |
| C01.7-T26 | Tentative dupliquée détectée |
| C01.7-T27 | Fencing worker obsolète |
| C01.7-T28 | Lease renouvellement/expiration |
| C01.7-T29 | Réponse tardive réconciliée |
| C01.7-T30 | Lot appliqué restauré |
| C01.7-T31 | Approbation attente restaurée |
| C01.7-T32 | Refus conservé |
| C01.7-T33 | Modification fichier concurrente |
| C01.7-T34 | Reprise après révocation |
| C01.7-T35 | Annulation reprise |
| C01.7-T36 | Migration ancien checkpoint |
| C01.7-T37 | Migration interrompue |
| C01.7-T38 | Compteur ancien absent non reconstructible |
| C01.7-T39 | Isolation utilisateurs/workspaces |
| C01.7-T40 | AES-GCM préservé |
| C01.7-T41 | Durabilité et contention SQLite |
| C01.7-T42 | DEBUG significatif |
| C01.7-T43 | NORMAL sans fichier log technique |
| C01.7-T44 | Non-régression C01.1–6 et D01–13 |
| C01.7-T45 | Reprise réelle VS Code |

### C01.8 — 40 vérifications

| ID | Vérification |
|---|---|
| C01.8-T01 | Tokenizer compatible |
| C01.8-T02 | Tokenizer indisponible/fallback |
| C01.8-T03 | Texte français |
| C01.8-T04 | Code Java/Python |
| C01.8-T05 | Unicode, JSON, échappement |
| C01.8-T06 | Schémas d'outils inclus |
| C01.8-T07 | Aucun double comptage contexte |
| C01.8-T08 | Multimodal si supporté |
| C01.8-T09 | Calibration comparables |
| C01.8-T10 | Rejet mesure incohérente |
| C01.8-T11 | Stabilisation coefficients |
| C01.8-T12 | Changement modèle/version |
| C01.8-T13 | Isolation calibration |
| C01.8-T14 | Sous-estimation contexte |
| C01.8-T15 | Surestimation excessive |
| C01.8-T16 | Coordination budget |
| C01.8-T17 | Coordination raisonnement |
| C01.8-T18 | Coordination lots |
| C01.8-T19 | Preuve valide réutilisée |
| C01.8-T20 | Relecture légitime |
| C01.8-T21 | Invalidation après modification |
| C01.8-T22 | Résultat partiel signalé |
| C01.8-T23 | Préfixe stable tours comparables |
| C01.8-T24 | Policy change invalide préfixe |
| C01.8-T25 | Cache sans double comptage |
| C01.8-T26 | Métriques absentes |
| C01.8-T27 | Cache froid premier appel |
| C01.8-T28 | CACHE_LOW seul ne compacte pas |
| C01.8-T29 | Compaction préventive justifiée |
| C01.8-T30 | Pas de compaction inutile |
| C01.8-T31 | Résumé tronqué |
| C01.8-T32 | Obligations/refus après compaction |
| C01.8-T33 | Historique original durable |
| C01.8-T34 | Limite prompt sans suppression silencieuse |
| C01.8-T35 | Réservation transactionnelle estimation |
| C01.8-T36 | Aucun appel de comptage/calibration |
| C01.8-T37 | Mesures latences locales/fournisseur |
| C01.8-T38 | DEBUG significatif |
| C01.8-T39 | NORMAL sans fichier log technique |
| C01.8-T40 | Non-régression C01.1–7 et D01–13 |

### C01.9 — 35 vérifications

| ID | Vérification |
|---|---|
| C01.9-T01 | Baseline avant modification |
| C01.9-T02 | Traçabilité de toutes exigences |
| C01.9-T03 | Compilation complète |
| C01.9-T04 | Suites historiques exécutées |
| C01.9-T05 | Contrat Java/Python |
| C01.9-T06 | Payload HTTP après sérialisation SDK |
| C01.9-T07 | Qualification Mistral réelle |
| C01.9-T08 | Qualification GLM réelle |
| C01.9-T09 | Autres modèles autorisés |
| C01.9-T10 | Incidents historiques reproduits |
| C01.9-T11 | Génération volumineuse jusqu'à compilation |
| C01.9-T12 | Sonar + nouveau scan |
| C01.9-T13 | Xray + validation et rescan |
| C01.9-T14 | Injection de panne |
| C01.9-T15 | Migration SQLite |
| C01.9-T16 | Anciens checkpoints |
| C01.9-T17 | Réservations concurrentes |
| C01.9-T18 | Intégrité/chiffrement |
| C01.9-T19 | Régénération ai-harness-config |
| C01.9-T20 | Régénération ai-policies |
| C01.9-T21 | Signatures Ed25519 |
| C01.9-T22 | Empreintes SHA-256 |
| C01.9-T23 | Anti-rollback |
| C01.9-T24 | Compatibilité VSIX/bundles |
| C01.9-T25 | Construction DEBUG |
| C01.9-T26 | Construction NORMAL |
| C01.9-T27 | Inspection deux artefacts |
| C01.9-T28 | Installation VS Code réelle |
| C01.9-T29 | Streaming et interfaces |
| C01.9-T30 | NORMAL aucun fichier log technique |
| C01.9-T31 | Mesures ciblées avant/après si comparables, benchmark complet facultatif |
| C01.9-T32 | Qualité fonctionnelle |
| C01.9-T33 | Non-régression D01–13 |
| C01.9-T34 | Preuves/anomalies résiduelles |
| C01.9-T35 | Verdict cohérent |

# Références techniques

- Référentiel interne : `ODS-Entreprise_Phase-2_Prompt-final_Entreprise.md` (D01–D13, D11.8, D12.14, D13.4) ; `ODS-Entreprise_C01_Prompt-implementation.md` / `0-c01.md` (C01.1–C01.9 et 300 vérifications) ; prompt précédent de campagne E2E autonome.
- VS Code, documentation officielle de la [CLI](https://code.visualstudio.com/docs/configure/command-line), des [profils](https://code.visualstudio.com/docs/configure/profiles), des [thèmes](https://code.visualstudio.com/docs/configure/themes) et de l’[installation des extensions](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace). Vérifier `code --help`, les paramètres disponibles et la compatibilité dans la version réellement installée.

**Instruction ultime :** tester le harnais, non l’intelligence de GLM ; distinguer les garanties exercées, le résultat métier et la responsabilité de chaque anomalie. Implémenter réellement le projet Python indépendant, exécuter la campagne FULL avec build DEBUG externe → ouverture du VS Code TEST clair → installation exacte → activation et connexion GLM → E2E → collecte/restauration → rapport. Toute preuve obligatoire manquante reste explicitement non validée. Ne jamais modifier le code source ni distribuer le produit, ni modifier les ressources actives de production.
