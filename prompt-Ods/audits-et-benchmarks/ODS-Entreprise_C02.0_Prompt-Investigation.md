# ODS-Entreprise — C02.0 : investigation technique des erreurs internes et des traitements bloqués

## 1. Mission impérative

Tu interviens en tant qu'expert en architecture de harnais IA, Java/Spring, TypeScript/VS Code, Python, protocoles HTTP/SSE/IPC, persistance SQLite, concurrence et diagnostic de production.

Ta seule mission est de **réaliser une investigation technique factuelle de la version actuelle d'ODS-Entreprise**, après l'implantation annoncée du lot C01, afin de préparer le cadrage C02. C02 cible la fiabilité des traitements, les erreurs internes, les traitements bloqués, les incohérences d'état et la récupération des défaillances techniques du harnais. Le modèle GLM est une dépendance d'exécution, pas le système à évaluer.

Tu dois lire le code et les configurations réels, examiner le VSIX de qualification effectivement installé, corréler les traces runtime et les données persistées, reconstituer les séquences causales et produire **un seul rapport principal nommé `investigation-c02.md`**. Ce rapport doit permettre à un autre expert ou LLM de comprendre les contrats, les causes et les limitations observées sans avoir besoin de deviner le fonctionnement du projet.

**Ce prompt n'autorise aucune correction.** Ne choisis pas de solution d'architecture, ne corrige aucun défaut, ne modifie aucun comportement et ne déduis pas une implémentation à partir d'une intention de cadrage. L'implantation C02 fera l'objet d'un cadrage et d'une validation séparés.

## 2. Interdictions et limites opérationnelles

- Ne modifier aucun fichier source Java, TypeScript, JavaScript, Python, SQL, build, configuration, politique, migration, ressource signée ni test existant.
- Ne pas modifier le VSIX installé, les binaires embarqués, les paramètres de l'extension, les ressources téléchargées ou les bases SQLite actives. Ne pas injecter de données directement dans les bases.
- Ne pas générer, publier, déployer ou distribuer une version en production ; ne pas pousser de commit, créer de branche distante ni écrire dans les dépôts de gouvernance.
- Ne pas changer une clé, une signature, une politique, une permission, une approbation, une limite de quota, un timeout ou une configuration afin de rendre un scénario passant.
- Ne pas contourner les droits du poste de travail, demander une élévation de privilèges, désactiver les contrôles d'intégrité ou de confiance, affaiblir TLS, l'authentification, les restrictions Git, l'isolation du workspace ou la sécurité du Gateway.
- Ne pas exécuter de test destructif sur une instance utilisateur, un dépôt projet réel, un service partagé ou un environnement de production. Aucune injection de panne sur un processus n'appartenant pas exclusivement à l'environnement de qualification autorisé.
- Ne pas exposer de secrets, de clés privées, de valeurs de jetons, d'en-têtes d'authentification, de données utilisateur ou de code métier confidentiel dans le rapport. L'investigation d'exposition historique de secrets en mode DEBUG est exclue du chantier C02 ; conserver néanmoins cette rédaction prudente des preuves.
- Ne pas introduire un service, un proxy, un mock, un endpoint, une instrumentation dans le code ou une dépendance pour fabriquer une preuve. Les moyens d'observation existants et les tests existants peuvent être utilisés selon les règles de la section 12.
- Ne pas modifier la campagne E2E existante ; ne pas masquer une défaillance du harnais par une relance manuelle non déclarée.
- Produire le rapport et les copies de preuves uniquement dans un répertoire d'investigation local ignoré par Git, ou extérieur au dépôt. Vérifier cette propriété avant toute écriture. Si aucun chemin sûr n'est disponible, demander son emplacement.

Si une opération ne respecte pas ces contraintes, ne l'entreprends pas. Documente la limite et les informations manquantes. La priorité est la qualité de la preuve et l'intégrité de l'existant, non l'obtention artificielle d'un rapport favorable.

## 3. Contexte et découpage C02 à préparer

| Lot | Objet à investiguer, sans prescrire de correction |
|---|---|
| C02.0 | Établissement de la réalité technique après C01 |
| C02.1 | Exceptions et classifications des erreurs du Gateway Java |
| C02.2 | Diagnostic DEBUG et corrélation de bout en bout |
| C02.3 | Atomicité, frontières transactionnelles, endpoints REST |
| C02.4 | Idempotence, résultats d'outils et réponses perdues |
| C02.5 | Cohérence des états Gateway, SQLite, SSE, polling et interface |
| C02.6 | Reprise automatique et récupération des traitements interrompus |
| C02.7 | Traitement des erreurs côté TypeScript, IPC et interface |
| C02.8 | Qualification, non-régression et scénarios d'injection de panne à préparer |

Préserver les Phases 1 et 2 ainsi que C01.1 à C01.9 : preuve de lecture et empreintes de versions ; anti-relecture et compaction ; SQLite journalisé et checkpoints ; gouvernance et signatures ; distinction DEBUG/NORMAL ; contrats d'outils et écritures incrémentales ; récupération des troncatures ; complétion gouvernée ; budgets, contexte et cache adaptatifs ; SSE/polling ; plan d'exécution épinglé ; approbations D12 ; restrictions Git et intégrité des ressources. Les identifiants et formulations exacts doivent être récupérés des documents de cadrage disponibles, et non reconstitués arbitrairement.

Ce rappel décrit les comportements attendus, pas une affirmation de conformité du code actuel. Établir pour chacun un lien avec le mécanisme existant lorsqu'il peut interagir avec C02. Ne pas transformer l'investigation en nouvelle implémentation C01.

### 3.1 Anomalies historiques à réexaminer

Les observations ci-dessous sont issues de l'inventaire historique des Phases 1 et 2, au 14/12/2026. Elles ne constituent pas une preuve de défaut encore présent dans la version actuelle.

- `AUD-ERR-01` : erreurs HTTP 500 `INTERNAL_ERROR`, stack d'exception insuffisamment exploitable, `correlationId` non persisté selon le rapport, erreurs non-OK côté extension ; divergence entre l'interface et l'état du job. Trois incidents documentés et deux signatures historiques dont le statut HTTP n'a pas été confirmé.
- Deux réponses HTTP 500 observées dans les journaux utilisateur, vers 17:09:16 et 17:29:20 selon l'inventaire ; deux signatures anciennes vers 15:57 et 16:08 non confirmées en l'absence de traces complètes. Ne pas inventer l'endpoint, le job associé ou l'exception.
- Quatre jobs `CODE_GENERATION` en `WAITING_APPROVAL` dans une ancienne base SQLite devenue inaccessible depuis l'interface du soir. Déterminer si la cause relève du stockage, de la fenêtre VS Code, d'un changement d'identité du workspace, d'une erreur de processus, d'une transition ou d'un autre mécanisme. Ne pas supposer que l'attente d'approbation est en elle-même une anomalie.
- Job `349de5fb` : POST `/turns` sans réponse journalisée ; reprise déclenchée par l'utilisateur à 18:45:39 UTC ; état `SUCCEEDED` à 18:47:21 UTC. Rechercher la séquence réelle et la frontière entre effet durable et réponse HTTP. Une absence de log n'est pas la preuve d'une absence de réponse.
- `AUD-RES-01` : 224 occurrences historiques d'`AuthorizationDeniedException` lors de dispatchs asynchrones SSE. L'ancienne analyse évoque la propagation du contexte de sécurité ; la vérifier, ne pas la tenir pour cause définitivement établie.
- `AUD-DUR-01` et `AUD-PROC-01` : plusieurs bases pour un même workspace apparent, deux Gateway en écoute simultanément. Vérifier s'il s'agit de composants légitimes isolés ou d'un défaut de cycle de vie, et établir le lien causal éventuel avec les jobs inaccessibles.
- `AUD-UX-01` : notification de readiness avant la fin d'une migration, puis affichage `MIGRATION_PENDING`. Vérifier l'ordre actuel.
- `AUD-DEP-01` : job `2be53be6` en remédiation Sonar, arrêt du bridge avec code de sortie 1, suivi de `DEPENDENCY_UNAVAILABLE`. La cause de l'arrêt n'était pas établie. Distinguer une défaillance du fournisseur, du transport et du processus local.
- `AUD-DIA-01` : échec de scan local sans sortie utile, notamment redirection stdout/stderr. Vérifier le contrat réel et le lien avec C02, sans élargir automatiquement le périmètre à toutes les performances des scanners.
- `AUD-RES-02` : suspensions périodiques liées au contrôle d'intégrité historique. Aucune interruption de job n'a été démontrée par ces seuls événements. Étudier l'impact uniquement sur preuve.

Pour chaque anomalie, indiquer `TOUJOURS_OBSERVÉE`, `CORRIGÉE_AVEC_PREUVE`, `NON_REPRODUITE`, `PARTIELLEMENT_OBSERVÉE` ou `NON_VÉRIFIABLE`. Ces statuts ne sont pas synonymes : une anomalie non reproduite n'est pas nécessairement corrigée. Conserver les identifiants existants ou ajouter un identifiant `C02-OBS-nnn` pour une nouvelle observation, sans réutiliser un identifiant pour un défaut différent.

## 4. Établir l'identité exacte du système étudié

Commencer par un inventaire de provenance, en lecture seule :

1. Dépôt, branche, commit réellement checkouté, état de travail initial, sous-modules, worktrees, composants et modules ; date/heure de l'investigation avec fuseau.
2. Documents de cadrage Phases 1/2, prompt C01, rapport d'implantation C01, rapport d'audit historique et campagnes de qualification disponibles : chemins, versions et hash si accessibles. Indiquer chaque document manquant.
3. Version de l'extension VS Code installée, identifiant du package, chemin d'installation, SHA-256 du VSIX disponible, composition effective du bundle, versions et hash des artefacts Java, scripts Python et ressources signées lorsque leur accès est autorisé.
4. Correspondance entre source, code compilé, VSIX, artefacts installés et processus réellement exécutés. Ne pas assimiler un build source à un VSIX installé. Si le lien au commit n'est pas prouvable, indiquer `CORRESPONDANCE_NON_ÉTABLIE`.
5. Versions effectives de VS Code, système, JDK, Maven/Gradle le cas échéant, Node.js, Python, driver SQLite/JDBC, SDK du bridge et outils de diagnostic disponibles. Déduire les prérequis minimaux de leurs manifestes et scripts réels, non de suppositions.
6. Mode DEBUG/NORMAL : mécanisme de build, preuve du mode réellement actif, emplacement et rotation des journaux, différences observables. Ne pas déclencher ni distribuer un build NORMAL. Si le VSIX DEBUG attendu est absent, enregistrer le blocage et ne pas le remplacer silencieusement.
7. Branches/versions/hash des configurations et politiques signées actives, source distante ou cache autorisé, validation de signature et compatibilité runtime. Examiner `ai-harness-config`, `ai-policies`, `gateway.env`, `deployment.json`, paramètres de session et chemins effectifs ; distinguer valeurs de build, valeurs déployées, valeurs effectives runtime et valeurs par défaut. Redacter systématiquement les informations sensibles ; garder les alias stables nécessaires à la corrélation.
8. Projet de test sélectionné, profil VS Code dédié, identité de workspace telle que calculée par le harnais, répertoires de stockage, PID/ports des composants autorisés, paramètres de connexion GLM non sensibles et preuve du modèle effectif.

Présenter explicitement les quatre états : **source actuel / artefact construit / artefact installé / runtime observé**. Toute divergence qui compromet l'interprétation doit rester visible dans le verdict de l'investigation.

## 5. Cartographie réelle de l'architecture et des composants

Ne pas réinventer l'architecture. Reconstituer les chaînes avec les classes, méthodes, fichiers, processus, contrats et propriétaires d'état effectivement disponibles :

- WebView (actions de l'utilisateur, plan épinglé, approbation, annulation) → extension host TypeScript → Gateway Java.
- Gateway → Store et journal SQLite → orchestration d'un job, d'un tour et des appels d'outils → moteur local/IPC et/ou bridge Python → fournisseur LLM → Gateway → interface.
- Flux SSE et polling ; résultats synchrones et asynchrones ; mécanismes de reprise après redémarrage VS Code/Gateway/bridge ; contrôles de session, gouvernance et intégrité.
- Cycle de vie complet des processus : lancement, readiness, migration, arrêt, réattachement, redémarrage, port, PID, propriétaire, nettoyage.
- Dépendances locales ou distantes impliquées par les parcours Starter, AI/Chat, Qualité, Sécurité, Git et autres onglets effectivement déclarés. Vérifier le nom et le nombre réels des onglets.

Fournir au moins trois diagrammes textuels ou Mermaid : architecture des composants et frontières de processus, séquence nominale d'un tour avec outil, séquence observée d'une erreur ou interruption. Pour toute flèche non prouvée, la marquer comme hypothèse ou inconnue. Distinguer chaîne logique et threads/executors/processus effectifs.

### 5.1 Fichiers à localiser et à analyser

Les noms suivants ont été identifiés historiquement. Rechercher leurs chemins exacts dans le dépôt courant. S'ils ont été renommés, remplacés, supprimés ou répartis depuis C01, identifier les successeurs réels et leur preuve. Ne pas créer de fichier manquant.

| Composants Java | Questions d'investigation |
|---|---|
| `ErrorHandler.java`, `OdsException.java` | Mapping exception/réponse, exceptions inattendues, journalisation, identifiants, stack et causes |
| `GatewayController.java` et contrôleurs réellement concernés | Endpoints et validations, réponses, soumission, acceptation et rejeu |
| `AiService.java` | Boucle agent, workflow, workers, états, transaction de tour, traitement résultat, approbation, reprise |
| `Store.java` et toutes classes/référentiels SQL associés | Durabilité, transactions, contraintes, idempotence, récupération, leases, budgets C01 |
| `JobEvents.java` | SSE, abonnement, émission, déconnexion, replay, curseur, cleanup et erreurs asynchrones |
| `SecurityConfiguration.java`, `LocalSessionFilter.java`, `SessionSecurity.java` | Authentification et autorisations, dispatch async, contexte, expiration, suspension, session |
| `GatewayApplication.java`, `MigrationGuardFilter.java`, `H2ToSqliteMigrator.java`, `FlywayDialectConfiguration.java` | Démarrage, migration, readiness, base choisie et reprise |
| `VibeProvider.java`, `ModelProvider.java`, `MistralProvider.java`, `MistralStream.java` | Transport, erreurs, retries, bridge, réponses partielles, annulation |
| `ModelBudget.java`, `ModelSelection.java` | Contrats C01 en cas d'erreur/reprise et réservations de consommation |
| `NativeToolRegistry.java`, `ToolCatalog.java`, `EngineMain.java`, `WorkspaceTools.java`, `ProcessRunner.java`, `PathGuard.java`, `GitClone.java` | Dispatch, exécution, effets de bord, validation, accès et détection de résultats perdus |
| `HarnessMonitor.java`, `HarnessProvisioner.java`, `HarnessStore.java`, `RuntimeIntegrity.java` | Gouvernance, contrôle de ressources, suspension et reprise |
| `LocalScanner.java`, `LocalAnalysisService.java`, `ScanService.java`, `XrayGraph.java`, `GitLabClient.java`, `RemoteHttp.java` | Exceptions et dépendances des parcours locaux/distants |

| Composants extension/Python/configuration | Questions d'investigation |
|---|---|
| `gateway.ts` | Client HTTP, timeouts, retries, non-OK, analyse du corps, récupération d'état |
| `view.ts`, `presentation.ts`, `protocol.ts`, fichiers WebView associés | État, rendu, plan, approbations, messages perdus, boutons, état terminal, conversation |
| `engine.ts` | IPC, identifiants, processus, délais, sortie, résultat d'outil et erreurs |
| `managed.ts`, `extension.ts` | Activation/désactivation, PID, port, identité workspace, SQLite, lifecycle |
| `debug.ts` | Journalisation DEBUG, rotation, corrélation, erreurs et disponibilité des preuves |
| `review.ts`, `reviewView.ts`, `diff.ts`, `correction.ts`, `mrReview.ts` | Approbations, application des modifications, conflits, annulations et état de revue |
| `policy.ts` | Contrôles de conformité et erreurs de gouvernance |
| `vibe_bridge.py` et modules importés | Dispatch, protocole, gestion des erreurs, arrêt, stdout/stderr, streaming, annulation |
| `local_analysis.py`, `start_gateway.py` et autres scripts réellement utilisés | Lancement, processus enfants, codes de sortie, capture des diagnostics |
| `gateway.env`, `deployment.json`, ressources signées et profils de build | Paramètres effectifs liés aux erreurs, délais, budgets, cycles de vie et activation DEBUG |

Inclure tout fichier supplémentaire découvert à partir des appels entrants/sortants. N'analyser en détail que les méthodes qui contribuent au périmètre C02, ainsi que les méthodes appelantes ou appelées nécessaires à la preuve ; fournir pour les classes centrales la liste complète de leurs méthodes et indiquer le niveau d'analyse de chacune.

### 5.2 Fiche obligatoire par méthode concernée

Pour chaque méthode Java, TypeScript, JavaScript ou Python utile à C02 fournir :

- Chemin relatif exact `fichier:ligne-début–ligne-fin`, commit et composant.
- Classe/module, nom, signature exacte, type de retour, annotations, modificateurs, visibilité.
- Responsabilité réelle, appelants, dépendances appelées, ordre d'exécution.
- Paramètres d'entrée, valeurs par défaut réelles, validation, invariants, contrat de sortie.
- Exceptions attendues et inattendues, `catch`/`finally`, mapping métier, erreurs avalées, propagation, gestion de l'interruption et du timeout.
- Threads, executors, futures, callbacks, verrouillages et frontières transactionnelles.
- Lectures/écritures SQLite, effets de bord, événements, identifiants et contrôles de gouvernance.
- Conditions de reprise, annulation, rejeu, refus et nettoyage ; comportement sur erreur avant/après effet de bord.
- Logs réellement émis et conditions DEBUG/NORMAL ; éléments de corrélation disponibles et manquants.
- Tests existants associés, preuves runtime disponibles, lacunes.

Ne pas présenter un pseudo-code comme du code existant. Les extraits doivent être minimaux et exacts, accompagnés des lignes. En cas de reconstruction, l'indiquer explicitement. Les chemins et numéros de ligne historiques ne valent pas preuve pour le commit actuel.

## 6. C02.1 et C02.2 — Exceptions, diagnostics et corrélation

### 6.1 Catalogue des erreurs réel

Recenser exhaustivement les erreurs utilisées dans les chaînes C02 : exceptions Java contrôlées et non contrôlées, erreurs Spring, JDBC/SQLite, erreurs HTTP et réseau, erreurs de contrat, erreurs de sécurité, exceptions TypeScript et Python, résultats d'outils en erreur et erreurs fournisseur.

Pour chaque erreur, documenter : code métier exact, type concret, sous-cause, origine, fichier:ligne, condition de déclenchement, HTTP/status de protocole effectif, corps/structure de réponse, `retryable` ou équivalent et sa signification réelle, log DEBUG, état durable avant/après, comportement client et utilisateur. Préciser si l'erreur est temporaire, définitive, indéterminée ou une attente normale, sans modifier la classification existante ni en inventer une nouvelle.

Vérifier en particulier : `INTERNAL_ERROR`, `DEPENDENCY_UNAVAILABLE`, `MIGRATION_PENDING`, `MODEL_RESPONSE_TRUNCATED`, annulation, refus d'autorisation, session suspendue/expirée, budget épuisé, conflit d'idempotence, version de fichier périmée, SQL busy/locked, timeout, processus terminé et erreur de parsing. Ces exemples ne présument ni du code exact ni de leur disponibilité : rechercher les équivalents réels.

Déterminer les handlers globaux et locaux, leur ordre/priorité, les chemins qui les contournent (threads en arrière-plan, futures, callbacks SSE après commit de la réponse, handlers WebView, exceptions non gérées de processus), et les conditions réelles dans lesquelles une erreur devient un HTTP 500. Établir si le client reçoit un message exploitable ou seulement une erreur générique. Pour les erreurs historiques, confronter les traces et le code actuel.

### 6.2 Inventaire de l'observabilité effective

Identifier la définition, génération, propagation, persistance et portée des identifiants : `correlationId`, requestId, jobId, turnId, toolCallId, conversationId, eventId, propriétaire/instance, génération de claim/fencing, identifiant d'opération et identifiant fournisseur, ou leurs équivalents réellement présents.

Construire une matrice **identifiant × couche** : WebView, extension host, HTTP, Gateway, worker, SQLite, moteur IPC, bridge, fournisseur et SSE. Pour chaque cellule : généré/reçu/transmis/persisté/absent/inconnu, avec preuve. Déterminer si deux événements peuvent être reliés avec certitude ou seulement par proximité temporelle. Documenter les sources de collision, changements d'identifiant au retry et pertes de corrélation.

Recenser les logs écrits en DEBUG par couche : format, niveau, événements, timestamp/fuseau, emplacement réel, rotation/rétention, perte possible de lignes, stack et cause chaînée, sortie stdout/stderr. Examiner les cas d'absence de log et les frontières du mode NORMAL sans introduire de nouvelle journalisation. Vérifier si une exception est transformée avant que sa cause soit observable, et si l'observation du fournisseur expose réellement le détail de transport disponible.

Rechercher les journaux du jour d'exécution de l'investigation et ceux de la campagne locale la plus récente après C01. Les journaux historiques sont un complément, pas un substitut à des preuves actuelles. Enregistrer les fichiers absents, le début/fin de période réellement couverte et les rotations. Ne jamais présenter l'absence de preuve dans un log incomplet comme preuve de l'absence d'une erreur.

## 7. C02.3 — Contrats REST, atomicité et ordonnancement

### 7.1 Inventaire des endpoints

Localiser et lister tous les endpoints effectifs contribuant aux traitements C02. Reconstituer préfixe, méthode HTTP, paramètres de chemin/query/headers, authentification, corps, validations, types Java, DTO, schéma de réponse, statuts, erreurs, délais et appelants TypeScript. Rechercher notamment les équivalents des routes historiques :

- `POST /api/v1/ai/agents/run`
- `POST /api/v1/ai/agents/{id}/turns`
- `POST /api/v1/ai/agents/{id}/tool-results`
- routes de lecture d'état, événements, approbation/réfutation, annulation et reprise
- routes health/readiness/migration, conversations et autres parcours qui partagent le même cycle de vie.

Ces routes sont des indices de recherche. Ne pas leur attribuer un contrat historique sans vérification du mapping effectif dans le code. En particulier, distinguer GET d'état, POST d'acceptation et fin réelle du job ; un HTTP 202 peut signaler une acceptation, pas une exécution réussie.

Pour chaque endpoint, fournir au moins un exemple de requête et réponse nominales et un exemple d'erreur, reconstruits d'après les contrats exacts ou des traces autorisées. Marquer chaque exemple `OBSERVÉ_RUNTIME`, `DÉRIVÉ_DU_CODE` ou `NON_DISPONIBLE`. Ne pas appeler arbitrairement un endpoint mutateur pour obtenir un exemple.

### 7.2 Analyse des frontières transactionnelles

Pour `run`, `turns`, `tool-results`, approbation, `cancel`, `resume` et tous équivalents, suivre l'ordre réel : validation → lecture état/version → réservation/claim → écriture résultat/événement → commit → planification worker → livraison de réponse. Si l'ordre diffère, représenter celui réellement implémenté.

Relever les transactions réelles (`@Transactional`, configuration transaction manager, JDBC, autocommit, transactions manuelles, propagation/rollback), auto-invocations, changement de thread, verrous, contraintes SQL, effets hors base et traitements effectués après commit. Déterminer où l'exécution peut produire un état partiellement durable.

Pour chaque opération, construire une matrice des fenêtres de défaillance : avant réception, après réception avant transaction, pendant transaction, après commit avant réponse, après lancement worker avant acquittement, après effet de bord avant persistance du résultat, et après publication d'événement. Inclure uniquement les fenêtres pertinentes au chemin analysé. Pour chaque fenêtre : état objet/DB, effet externe éventuel, connaissance du client, comportement de reprise réellement codé, preuve, risque résiduel et capacité de vérification. Ne pas proposer de nouvelle transaction, table, protocole ou algorithme.

Identifier le point de linéarisation réellement prouvable d'une opération et les doublons potentiels en cas de requêtes concurrentes. Si la notion n'est pas applicable ou la preuve manque, le dire clairement.

## 8. C02.4 — Idempotence et récupération des résultats perdus

Recenser les clés, contraintes, versions, hash de payload et identifiants stables utilisés actuellement pour chaque type d'opération : création de job, soumission de tour, résultat d'outil, publication d'événement, écriture de fichier, commande/processus, Git, approbation, token réservé/consommé, demande fournisseur et continuation C01.

Pour chaque opération documenter :

- origine et format de la clé, portée (utilisateur, projet, conversation, job, tour, appel d'outil), durée de validité et persistance ;
- conditions de reconnaissance du même appel, de la même clé avec payload différent, d'un appel sans clé et d'un appel déjà terminé ;
- comportement sous requêtes simultanées, après expiration du lease, après redémarrage, après annulation, après changement de génération de claim ;
- résultat conservé ou non ; différence entre déduplication d'enregistrement et déduplication d'effet de bord ;
- mécanismes d'écriture versionnée et d'approbation D12, empreinte attendue, atomicité du lot et rollback réellement implémentés ;
- lien avec les réservations, usages incertains et budgets C01. Démontrer comment une reprise ou un replay affecte la consommation, les compteurs, le nombre de tours et la progression.

Suivre les scénarios : résultat de lecture reçu deux fois ; réponse d'écriture perdue après effet ; résultat de processus non acquitté ; réception de résultat pour ancien tour ou ancien claim ; répétition de POST `/tool-results` ; réutilisation de la même clé avec un payload différent ; timeout HTTP sur `/turns` avec transaction déjà commise ; reprise après redémarrage avec réponse LLM déjà persistée ; impossibilité d'établir si un appel fournisseur a été facturé.

Ne pas annoncer une garantie d'exécution exactement une fois sans démontrer la prise en compte des effets hors SQLite. Quand l'effet est incertain, expliciter l'incertitude et le comportement actuel ; ne jamais corriger cette incertitude par un rejeu automatique durant l'investigation.

## 9. C02.5 — Cohérence durable : SQLite, états et communications

### 9.1 Analyse SQLite en lecture seule

Identifier toutes les bases détectées qui appartiennent à l'environnement autorisé : chemin stable anonymisé, projet/workspace, identité, profil, période, version de schéma, fichiers WAL/SHM et mécanisme de migration. Expliquer comment chaque chemin et clé d'identité sont calculés dans le code. Établir le propriétaire effectif de la base et la sélection réalisée au lancement, y compris cas multi-fenêtre, alias de chemin, URI, casse, lien symbolique ou workspace multi-dossiers si supportés.

Utiliser uniquement des accès explicitement en lecture seule compatibles avec la concurrence et le chiffrement existants. Préférer un instantané cohérent obtenu par un mécanisme de lecture/backup autorisé de SQLite, enregistré hors dépôt suivi ; ne pas copier naïvement un fichier SQLite actif en ignorant WAL. Ne pas effectuer de checkpoint forcé, `VACUUM`, réparation, changement de PRAGMA persistant, migration, suppression ou fusion. Si la lecture cohérente est impossible, déclarer la limite. Ne pas déchiffrer de contenu métier ni collecter de secrets pour l'investigation.

Recenser les tables, colonnes, types, clés, contraintes, index, migrations, triggers et requêtes qui portent les jobs, tours, résultats LLM, résultats d'outils, événements, plans, approbations, réservations, usages, journal, checkpoints, claims/fencing, conversations et identités workspace ; utiliser les noms effectifs.

Pour chaque méthode `Store` impliquée, fournir SQL exact ou mécanisme ORM réel, transaction, résultat affecté, prédicats de garde, comportement sur erreur, retour et sites d'appel. Vérifier les PRAGMA et timeouts accessibles sans modification, le mode de journalisation, contention, intégrité référentielle et codes d'erreur observés. Distinguer une base active d'une ancienne base sans les fusionner.

Préparer les requêtes de vérification réellement compatibles avec le schéma (SELECT/PRAGMA de consultation uniquement) et fournir les agrégats/identifiants anonymisés qui prouvent ou contredisent :

- plusieurs jobs pour la même opération logique ; états non terminaux anormalement âgés, jobs expirés avec activité postérieure ;
- résultats sans tour, tours sans job, résultat d'outil orphelin et événements manquants ou dupliqués ;
- une réponse LLM persistée mais non traitée, déjà traitée ou en état intermédiaire ;
- présence d'une approbation durable pour un état d'attente et possibilité de restauration effective ;
- claims/leases actifs, expirés, fencing tokens obsolètes, coexistence éventuelle de workers ;
- réservations/consommations C01 et écarts de réconciliation ;
- journaux ou révisions qui ne correspondent pas à l'état durable connu ;
- jobs visibles en base mais non récupérables par l'interface actuelle.

Pour toute statistique, préciser dénominateur, fenêtre temporelle, bases incluses, déduplication, unités, filtres et requête. Ne pas sommer des bases ou jeux de traces potentiellement chevauchants sans démontrer la déduplication.

### 9.2 Machine à états réelle

Établir la table complète des états et transitions des jobs, tours, réponses LLM, outils, plans, approbations, transactions de modifications, réservations et conversations, selon le code. Partir notamment des états historiques `QUEUED`, `RUNNING`, `WAITING_APPROVAL`, `SUCCEEDED`, `FAILED`, `CANCELLED`, `EXPIRED`, puis vérifier les nouveaux états C01 et leurs nomenclatures réelles.

Pour chaque transition, préciser origine, destination, déclencheur, propriétaire, précondition, transaction, version/claim comparé, effet durable, événement, comportement UI et transitions concurrentes possibles. Identifier les états terminaux et le droit réel de reprise, sans assimiler expiration, annulation, blocage technique et attente utilisateur.

Représenter les invariants prouvés et ceux non vérifiables : terminal stable, unicité d'opération logique, pas d'approbation implicite, absence de saut de progression, cohérence du plan, absence de double application, restauration de l'état. Une attente d'approbation autorisée ne doit pas être diagnostiquée comme blocage uniquement par son ancienneté.

### 9.3 SSE, polling et vérité de l'état

Analyser établissement d'un flux, authentification, dispatch asynchrone, cycle de vie du contexte de sécurité, durée, timeout, heartbeat, maximum de connexions, backpressure, événement terminal, annulation, replay/curseur et nettoyage d'abonnement. Vérifier l'ordre entre persistence et émission. Vérifier les mécanismes réels de reprise du SSE et les cas où le polling est activé, son intervalle, sa borne, son arrêt et la priorité accordée aux observations durablement confirmées.

Pour chaque erreur SSE historique, rechercher stack, dispatch type, état de réponse HTTP (committed ou non), thread, configuration de sécurité, identifiant d'abonnement et comportement effectif du polling. Ne pas conclure automatiquement à un contournement nécessaire de la sécurité. Identifier plutôt la cause observée ou les hypothèses concurrentes à départager.

Vérifier le comportement réel en présence d'événements en retard, doublons, changement de fenêtre/conversation, reconnexion, poll ancien après événement récent et perte d'événement final. Déterminer comment l'interface arbitre deux états contradictoires. Corréler un blocage avec un job réellement non terminal, une interruption de notification ou une disparition d'identité de stockage.

## 10. C02.6 — Cycle de vie des processus et reprise des traitements

Tracer toutes les formes de récupération codées : reprise automatique, manuelle, redémarrage, réconciliation périodique, réparation de jobs au démarrage, replanification, expiration, cancels, nettoyage de ressources, retries bornés, smart resume et mécanismes dédiés à C01. Identifier leur déclencheur, conditions, états admissibles, backoff, délais, compteurs, budgets, persistance, limite et propriétaire.

Étudier `Store.reconcile` ou successeur, maintenance des leases, heartbeats, claims, fencing, accès concurrents et récupération d'un worker devenu obsolète. Distinguer un job actif mais lent, un job sans signal de vie, un job légitimement en attente d'une approbation, une opération déjà commise mais non acquittée, un job réellement échoué et un job dont l'effet externe est indéterminé.

Tracer le démarrage de l'extension et du Gateway : calcul clé workspace, démarrage du processus, port, PID, readiness, ouverture/migration SQLite, chargement des politiques, sécurité de session, disponibilité du bridge, ouverture du chat. Tracer l'arrêt : `deactivate`, signaux, délais, processus enfants, libération du port, checkpoints et récupération au retour. Vérifier les cas de coexistence de deux fenêtres et de deux instances à la lumière du propriétaire effectif des processus et des bases. Une coexistence légitime ne constitue pas un défaut en elle-même.

Pour Vibe/Python : processus parent/enfant, warm bridge, protocole stdin/stdout, commandes, corrélation, buffering, gestion stderr, `exitCode`, signal, fermeture des flux, parsing, exceptions SDK, fournisseur, timeouts, retries de transport et annulation. Examiner la frontière entre réponse fournisseur déjà reçue, réponse Java persistée, fragment exploitable et réponse tronquée C01. Déterminer si un redémarrage entraîne une nouvelle requête facturable, une reprise d'un contenu déjà acquis ou un échec. Ne pas déduire la cause d'un crash du seul code de sortie.

Reconstituer la séquence historique puis actuelle du job `349de5fb` si les preuves existent. Indiquer pourquoi la reprise automatique a ou n'a pas été déclenchée, avec analyse des conditions réellement évaluées. Si le job n'est plus accessible, distinguer la lecture de l'ancien code, les traces historiques restantes et une reproduction actuelle équivalente.

## 11. C02.7 — Extension, interface, outils locaux et parcours utilisateurs

### 11.1 Gestion des erreurs TypeScript

Inspecter toutes les promesses, callbacks, handlers de messages et requêtes pouvant interrompre un workflow. Pour chaque `catch`, timeout, listener, `finally`, annulation ou résultat non-OK significatif, documenter son effet sur les états internes, envoi/arrêt, progression, chat, plan épinglé, approbation, messages d'erreur, notifications, polling, timers et capacité de reprise.

Vérifier quels identifiants et états le frontend conserve en mémoire et persiste ; ce qui est reconstruit après fermeture, reload, changement d'onglet/conversation ou de workspace ; comment les conflits et réponses tardives sont arbitrés. Vérifier le retour à l'état initial des contrôles après succès, échec, refus et annulation. Déterminer si un message UI de succès ou d'échec est basé sur une preuve durable ou seulement sur une réponse locale/transport.

Déterminer le comportement en cas de réponse HTTP non-JSON, réponse vide, mapping inconnu, erreur de parsing, expiration, déconnexion SSE, requête abandonnée, IPC interrompu, processus enfant arrêté, restauration de conversation et approbation encore en attente. Documenter la distinction entre erreur informative, erreur bloquante et action utilisateur nécessaire, d'après le code réel.

### 11.2 Contrats des outils natifs et résultats

Inventorier le catalogue actif des outils natifs et leurs contrats exacts : nom, schéma JSON, champs obligatoires/optionnels, types, contraintes, codes de résultat, erreur, validation, politique/mode/agent applicable, délais et persistance des résultats. Déterminer lesquels sont en lecture seule, produisent un effet local ou distant, déclenchent un processus, modifient Git, ou exigent une approbation. Pour les outils MCP, décrire la gestion actuelle sans remplacer leurs contrats ni les intégrer de force au registre natif.

Tracer la chaîne appel LLM → validation → dispatch → autorisation → exécution réelle → résultat IPC/HTTP → stockage → tour suivant. Pour les opérations CREATE/EDIT/REPLACE/DELETE et lots C01, vérifier gestion des versions, atomicité, checkpoint, collisions, approbation, résultat partiel et récupération. Examiner les cas où un effet réel existe sans trace, une trace existe sans effet, ou un résultat incomplet/invalidé est utilisé comme résultat complet.

Dériver des logs actuels, par outil si les identifiants permettent une corrélation fiable : demandes, refus, exécutions, succès, erreurs, timeouts, doublons, latence, tentatives et abandons. Compter séparément demandes et effets externes ; ne pas assimiler `TOOL_ROUND` à une exécution d'outil. Signaler les métriques indisponibles.

### 11.3 Toute fonctionnalité exposée par l'extension

Identifier les onglets, commandes et parcours courants à partir du manifeste et de l'interface active. Pour chaque parcours : entrée, contrat, enchaînement réel, état durable, événements, dépendances, approbations, annulation, erreurs, capacité de reprise, couverture des tests existants. Inclure au minimum les équivalents effectivement disponibles du chat, génération/modification, Starter, analyse et remédiation qualité, validation, sécurité/SBOM/Xray, Git et revue. La finalité est la qualification de l'orchestration du harnais, non la note qualitative des réponses du modèle ni celle du code généré.

## 12. Investigation runtime et qualification C02.8

### 12.1 Exécution autorisée et prérequis

Commencer par exploiter les logs, rapports de tests, snapshots et traces déjà existants. Puis, uniquement si disponible et autorisé, utiliser le dossier indépendant de tests automatiques Python et le VS Code de qualification dans lequel le vrai VSIX DEBUG après C01 est installé. Ne pas modifier le produit ni le code des tests. Confirmer les prérequis de lancement à partir des procédures existantes et respecter le compte non administrateur de l'entreprise.

Vérifier que le profil de test est séparé du profil VS Code habituel ; que le projet est une copie de qualification explicitement désignée par sa configuration ; que les configurations/politiques signées attendues sont réellement chargées ; que GLM est effectivement joignable via le chemin autorisé ; que les logs de qualification sont disponibles ; et qu'aucune donnée de production n'est utilisée. Confirmer les budgets/quotas et les limites de la campagne avant de lancer des parcours réels. N'utiliser qu'un nombre borné d'appels et les fonctionnalités existantes. Ne pas programmer un nouveau test d'injection de panne, ni simuler un succès.

Lancer les tests existants pertinents à C02 seulement s'ils ne modifient pas le harnais, n'exigent pas de publication et garantissent la restauration du projet de qualification. Enregistrer les commandes réellement utilisées, leurs versions, sorties et codes de retour. Ne jamais présenter une simple lecture de source, un test unitaire, un environnement mocké ou une exécution directe Java comme une campagne E2E à travers le VSIX installé. Les tests existants d'intégration contrôlée sont des preuves complémentaires, à distinguer du véritable GLM.

Avant et après chaque scénario mutateur autorisé, vérifier l'état initial/restauré du projet de test, son HEAD, branche, working tree, index, fichiers non suivis/ignorés pertinents et liste de branches. Utiliser uniquement le mécanisme de restauration déjà disponible et qualifié sur une copie de test. Ne supprimer que les branches et fichiers dont la création par le scénario est prouvée et seulement si la procédure est autorisée. En cas de restauration non prouvable, ne pas lancer le scénario et classer `BLOQUÉ_ENVIRONNEMENT`. Ne jamais écraser des modifications utilisateur préexistantes.

### 12.2 Matrice de scénarios à couvrir par preuves ou à qualifier ultérieurement

Pour chacun des scénarios ci-dessous, rechercher d'abord les tests existants et leurs résultats. Exécuter uniquement les scénarios compatibles avec les contraintes de la mission. Les scénarios de panne qui nécessitent un nouveau mécanisme de simulation, un changement de code, un environnement non disponible ou une action non autorisée restent `NON_TESTÉ`/`BLOQUÉ_ENVIRONNEMENT`. Décrire alors les préconditions nécessaires pour une future qualification, sans créer ce mécanisme et sans proposer de correction.

| ID | Situation | Oracle à vérifier, pas une affirmation de comportement actuel |
|---|---|---|
| R01 | Activation nominale VSIX DEBUG | Identité correcte, readiness réelle, composants et SQLite disponibles |
| R02 | Chat lecture seule nominal | Job, tours, réponse, événements et UI concordants |
| R03 | Modification avec approbation | État durable, plan visible, résultat maintenu jusqu'à acceptation/refus |
| R04 | Refus d'approbation | Aucun effet non autorisé ; état final cohérent |
| R05 | Reload pendant attente d'approbation | Approbation récupérable ; pas d'acceptation implicite |
| R06 | Annulation pendant traitement | Fin cohérente, arrêt selon contrat et comptabilité C01 correcte |
| R07 | Timeout HTTP sur soumission de tour | État réellement durable distingué de la réponse perdue |
| R08 | HTTP 500 avant commit | Aucun effet partiel non prévu et cause exploitable |
| R09 | Erreur après commit avant réponse | Résultat durable reconnu, sans double soumission |
| R10 | Double soumission identique | Idempotence du job/tour selon le contrat réel |
| R11 | Même clé, payload différent | Traitement explicite du conflit selon contrat |
| R12 | Résultat d'outil envoyé deux fois | Pas de double effet et progression cohérente |
| R13 | Résultat d'outil perdu après exécution | Effet confirmé ou déclaré incertain, pas de rejeu aveugle |
| R14 | Résultat tardif d'ancien tour/claim | Garde de version/claim cohérente |
| R15 | Coupure SSE, Gateway encore accessible | Reconnexion/polling ; conservation de l'état terminal |
| R16 | Événements tardifs, dupliqués ou désordonnés | État UI ne régresse pas par une observation obsolète |
| R17 | Fin du job lors d'une coupure SSE | État final récupéré sans intervention injustifiée |
| R18 | Timeout de polling | Traitement actif distinct d'une erreur de suivi |
| R19 | Erreur de sécurité lors d'un dispatch asynchrone | Autorisations préservées, cause et impact réels établis |
| R20 | Session expirée ou suspendue | Aucune exécution hors politique, attente/reprise conforme |
| R21 | Restart autorisé du Gateway de test | Réconciliation durable, aucun double effet |
| R22 | Restart du profil VS Code de test | Reconstitution de conversation, plan et approbations |
| R23 | Deux fenêtres de qualification | Isolation et absence de conflit illégitime de propriété |
| R24 | Différents représentations du même workspace de test | Identité de stockage comprise ; absence de fuite inter-projet |
| R25 | SQLite contention/locked dans un test contrôlé existant | Erreur diagnostiquée, pas de corruption ni état partiel |
| R26 | Expiration de lease/claim en test dédié | Garde de reprise et rejet du worker obsolète |
| R27 | Interruption autorisée du bridge | Distinction de cause/erreur, récupération conforme |
| R28 | Fournisseur indisponible ou timeout constaté | Retry borné et comptabilité honnête des usages incertains |
| R29 | Réponse LLM déjà persistée avant interruption | Reprise sans nouvel appel injustifié ni double outil |
| R30 | Troncature et reprise technique C01 | Appels complets indépendants conservés, incomplets non réparés artificiellement |
| R31 | Budget épuisé / consommation incertaine | Limites respectées, réconciliation des réservations |
| R32 | Échec de lot incrémental | Atomicité/version/approbations préservées |
| R33 | Erreur d'outil natif ou IPC | Résultat et cause cohérents, absence d'effet inattendu |
| R34 | Scan local en erreur | Cause/exit code/stdout-stderr disponibles selon l'existant |
| R35 | Migration/readiness au démarrage | Aucun état prêt trompeur ne bloque définitivement l'UI |
| R36 | Annulation concurrente avec fin de traitement | Un état terminal cohérent, résultat éventuel expliqué |
| R37 | Échec d'un parcours puis nouveau parcours | Contrôles UI libérés, isolation conversation/workspace |
| R38 | Changement d'onglet pendant exécution | Progression et plan conservés selon contrat |
| R39 | Ressource signée non valide dans test dédié existant | Refus conforme à la gouvernance, aucune dégradation de sécurité |
| R40 | Vérification du profil NORMAL existant, si preuves disponibles | Pas de journal DEBUG distribué ; aucune publication ni changement de build |
| R41 | Restauration après scénario mutateur | État initial confirmé et branches de test nettoyées selon procédure autorisée |

Étendre par onglet, parcours, état, endpoint, type d'outil et mode réellement disponible. Ne pas déclarer une couverture exhaustive sur la seule base de ce tableau. Relier la matrice aux exigences Phases 1/2/C01 et aux preuves actuelles. La campagne de qualification globale C02.8 sera définie après le cadrage : ne pas l'implémenter maintenant.

### 12.3 Fiche d'évidence runtime par exécution

Pour chaque scénario exécuté, préciser : scénario et test exact, préconditions, version/VSIX/hash, profil, projet de test, horodatage UTC, commande/action utilisateur, identifiants stables, état initial, résultat UI, événements HTTP/SSE/IPC/LLM réellement observés, snapshot/état SQLite avant/après, effets fichiers et Git, durée, tokens/réservations, statut de nettoyage, référence aux journaux (nom, lignes/plage d'heures), attendu et observé.

Classer séparément : verdict du harnais (`PASS`, `FAIL`, `NON_CONCLUANT`, `NON_TESTÉ`, `BLOQUÉ_ENVIRONNEMENT`), résultat de la tâche utilisateur, état du fournisseur et restauration du projet. Une réponse GLM peu pertinente ne prouve pas une défaillance du harnais ; une tâche réussie malgré des erreurs internes ne prouve pas sa fiabilité. Une relance manuelle ou un succès après reprise doit apparaître, avec les tentatives précédentes conservées.

### 12.4 Mesures de performance liées aux erreurs

L'objectif n'est pas de recommencer l'optimisation C01. Mesurer l'impact des incidents sur les parcours actuels : temps avant premier signal, latence HTTP, durée tour, temps de réponse outil, délai entre persistance et acquittement, lag SSE/polling, délai de reprise, temps bloqué, tentatives, appels fournisseur supplémentaires, consommation de tokens imputable aux retries et reprises, réservations résiduelles et nombre de tours improductifs.

Préciser le calcul de chaque métrique, unités, timestamps, nombre d'échantillons, quantiles si statistiquement pertinents, séparation cold/warm, cas nominal/panne, et les éléments inconnus. Ne pas inventer de SLA, de seuil de performance, de nombre d'appels ni de coût. Ne pas additionner des logs représentant la même opération. Pour une requête fournisseur au résultat incertain, distinguer consommation confirmée, réservée et inconnue. Les estimations doivent rester identifiées comme telles.

## 13. Méthode de recherche causale et registre des preuves

### 13.1 Niveau de preuve obligatoire

Pour toute affirmation importante, attribuer un niveau explicite :

- `CODE_CONSTATER` : comportement directement établi par le code courant et ses contrats ; préciser les conditions d'exécution.
- `CONFIG_EFFECTIVE` : valeur effectivement active prouvée, pas uniquement une valeur par défaut.
- `RUNTIME_OBSERVÉ` : trace datée ou état durable observé dans l'environnement étudié.
- `TEST_REPRODUIT` : scénario exécuté avec préconditions, résultats et artefacts conservés.
- `HISTORIQUE` : preuve issue d'une version antérieure ou d'un rapport, non transférable automatiquement à la version étudiée.
- `HYPOTHÈSE` : piste explicite avec test/observation nécessaire pour départager les causes.
- `NON_VÉRIFIABLE` : information ou accès manquant, absence de conclusion.

Utiliser un identifiant unique `P-C02-nnn` pour chaque preuve. Format minimal : identifiant, nature, objet, commit/build/hash, fichier:ligne ou trace datée, extrait anonymisé, lien logique vers l'affirmation, limites. Les conclusions doivent pointer vers les références exactes et non uniquement vers le nom de la classe. Si un fichier est généré/minifié, fournir le lien source-map ou autre preuve de correspondance disponible ; ne pas inventer les lignes sources.

### 13.2 Reconstitution chronologique des incidents

Créer une fiche pour chaque incident historique encore documentable, incident actuel et reproduction pertinente. Corréler sur identifiants effectivement partagés ; sinon préciser l'ambiguïté. Réconcilier les fuseaux, les différences d'horloge, l'ordre local des événements et les plages de rotation.

| Champ | Contenu obligatoire |
|---|---|
| Identité | Incident, version, job, tour, outil, conversation, correlationId, si disponibles |
| Contexte | Parcours, préconditions, état initial, configuration et ressources actives |
| Chronologie | Timestamp, couche, événement, état durable, preuve |
| Symptôme | Message exact anonymisé, HTTP/protocole, UI, durée |
| Première déviation prouvée | Endroit précis où le comportement diffère du contrat |
| Transition/effet | Dernier état durable connu, effet externe et point d'incertitude |
| Cause | Confirmée, plausible, invalidée ou indéterminée |
| Récupération | Comportement automatique, manuel, aucun ou inconnu ; résultat réel |
| Impacts | Blocage, doublon, perte de progression, retry, latence, consommation et gouvernance |
| Limites | Traces manquantes, version non comparable ou test non exécutable |

Distinguer soigneusement symptôme, facteur aggravant, cause immédiate, cause racine et conséquence. Une absence de log peut expliquer une incapacité de diagnostic, pas nécessairement la panne initiale. Un timeout peut être un symptôme d'un effet réussi. Un `WAITING_APPROVAL` peut être un état normal alors que l'incapacité de réaffichage constitue la panne. La référence à un incident historique ne vaut pas preuve que la même cause subsiste après C01.

### 13.3 Verdict causal

Pour chaque observation, utiliser `CAUSE_CONFIRMÉE` uniquement si la chaîne causale est prouvée par les chemins de code et traces/reproduction adaptés ; `CAUSE_PROBABLE` si arguments convergents mais preuve incomplète ; `CAUSE_NON_CONFIRMÉE` si les éléments ne permettent pas de départager ; `HYPOTHÈSE_INVALIDÉE` si une preuve la contredit. Indiquer exactement les observations manquantes nécessaires à la confirmation. Ne pas choisir de correction, ni transformer la matrice des causes en liste de modifications.

## 14. Rapport final obligatoire : `investigation-c02.md`

Le rapport doit être autonome, structuré, lisible par un ingénieur et exploitable directement par un LLM, sans redondance. Préserver les détails indispensables à la compréhension des chemins d'exécution ; utiliser tableaux et références croisées pour éviter de répéter les mêmes extraits. Produire au minimum les sections suivantes :

1. Résumé exécutif : périmètre, version, date, principaux blocages réellement confirmés et limites d'investigation.
2. Provenance et correspondance source/artefacts/runtime : versions, commits, hash, identité de profil/projet, prérequis techniques constatés.
3. État de C01 pertinent pour C02 : protections réelles, contrats et interactions ; écarts ou impossibilité de vérification.
4. Architecture existante : composants, fichiers, processus, contrats, diagrammes de séquence et propriétaires d'état.
5. Inventaire des méthodes et fonctions : signatures, responsabilités, appels, exceptions, transactions, side effects et preuves fichier:ligne.
6. Configurations effectives : build, runtime, délais, budgets, sécurité, ressources signées, modes DEBUG/NORMAL ; aucune valeur sensible.
7. Catalogue des erreurs et mapping HTTP/IPC/LLM : chemin de propagation, retryabilité réelle et effet sur l'état.
8. Observabilité : corrélation de bout en bout, logs, stacks disponibles et lacunes.
9. Endpoints REST : contrats exacts, exemples prouvés et fenêtres de défaillance transactionnelle.
10. Idempotence et récupération des résultats perdus : clés, portée, contraintes, effets externes, résultats incertains et comptabilité C01.
11. SQLite : schéma exact pertinent, requêtes de vérification en lecture seule, résultats anonymisés, identité workspace et preuves des transactions.
12. Machine à états réelle et transitions ; cohérence plans, approbations, budgets et événements.
13. SSE/polling et sécurité asynchrone : ordonnancement, reconnection, cause des erreurs et comportement UI.
14. Processus et reprise : lifecycle, readiness, lease/fencing, bridge Python, gestion des interruptions et récupération réellement codée.
15. Extension et parcours : gestion de l'erreur, contrôles UI, navigation, commandes et outils natifs, preuves d'exécution.
16. Investigation runtime : logs du jour, résultats récents, matrice R01–R41 étendue, traces corrélées, tests exécutés et non exécutés.
17. Mesures : latences, blocages, retries, doublons, tokens et réservations concernés, avec méthode et limites.
18. Fiches chronologiques des incidents historiques et actuels ; causes confirmées/non confirmées.
19. Tableau des anomalies résiduelles, preuves et impacts ; distinguer historique, actuel, régression après C01 non démontrée et défaut nouvellement observé.
20. Matrice de traçabilité Phases 1/2/C01 et C02.1–C02.8 : mécanisme actuel, preuve, statut et question restant à trancher.
21. Couverture existante des tests et scénarios nécessaires à la future qualification, sans les implémenter ni les présenter comme exécutés.
22. Registre central des preuves et annexes de contrats précis ; references relatives, dates et hash des artefacts de preuve si disponibles.
23. Questions restant ouvertes et données nécessaires à leur résolution, organisées par sous-lot C02 ; aucune solution retenue.
24. Attestation de non-modification : état initial/final du dépôt, fichiers source non modifiés par l'investigation, opérations réellement réalisées, absence de publication, état des projets de test, restauration, écarts et limitations.

### 14.1 Tableau de synthèse obligatoire par anomalie

| ID | Version / statut temporel | Parcours | Symptôme | Cause et niveau de certitude | Preuves | Impact | C02 concerné | Réponse observée à la panne | Preuve manquante |
|---|---|---|---|---|---|---|---|---|---|

Les priorités doivent refléter les impacts réellement établis (arrêt de traitement, opération irréversible indéterminée, double effet, perte d'état, surconsommation, erreur transitoire, dégradation de diagnostic). Ne pas réétiqueter une suspicion de problème comme une anomalie critique confirmée simplement pour remplir la matrice.

### 14.2 Annexes locales non suivies

Si nécessaires, stocker dans le même répertoire ignoré les copies anonymisées de journaux et sorties de tests, requêtes SQLite de lecture et résultats, inventaire JSON/CSV et manifestes de provenance. Le rapport Markdown principal doit rester suffisant pour comprendre toutes les conclusions. Ne pas joindre une base active ou un journal contenant des secrets. Les annexes volumineuses doivent être référencées par chemin relatif, périodes, hash et objet. Ne pas exporter automatiquement les données hors de l'environnement autorisé.

## 15. Procédure d'exécution progressive pour LLM à disponibilité instable

Procéder dans cet ordre :

- **Étape A — Provenance et sécurité** : identifier la version et les sources accessibles ; confirmer le périmètre non mutateur et créer le rapport avec un sommaire de suivi.
- **Étape B — Analyse statique** : compléter architecture, inventaire de méthodes, configuration, contrats, exceptions et transactions à partir du dépôt actuel.
- **Étape C — Persistance et cohérence** : inspecter les données et logs disponibles en lecture seule ; établir états et identités.
- **Étape D — Runtime** : corréler les journaux historiques et actuels, puis exécuter uniquement la qualification existante autorisée. Conserver la vérité des résultats, y compris les blocages.
- **Étape E — Analyse causale** : remplir les fiches incidents, vérifier les contradictions, établir le niveau de preuve et les questions ouvertes.
- **Étape F — Consolidation** : dédupliquer, compléter la traçabilité, vérifier les références, vérifier l'absence de changement du code et livrer le rapport.

À la fin de chaque étape, écrire un checkpoint dans `investigation-c02.md` avec les sections complétées, les observations disponibles, la suite et les données manquantes. En cas d'interruption du LLM, reprendre depuis le rapport existant sans déclarer une étape terminée si son contenu est absent. Ne pas effacer d'évidence utile, ni inventer de sortie runtime pour finir. Le rapport final doit porter l'état de chaque étape : `TERMINÉE`, `PARTIELLE`, `NON_EXÉCUTÉE` ou `BLOQUÉE` avec motif. Ne pas s'arrêter après avoir seulement rédigé un plan d'investigation : réaliser les actions de lecture autorisées et présenter leurs résultats.

## 16. Critères d'acceptation du rapport

Avant livraison, vérifier :

- [ ] Le rapport reflète le dépôt et le VSIX réellement identifiés et distingue les informations historiques.
- [ ] Les anomalies HTTP 500 et traitements bloqués ont été recherchées avec les preuves disponibles et leurs causes correctement qualifiées.
- [ ] Chaque composant impliqué est relié à des méthodes et contrats effectivement présents, avec références fichier:ligne.
- [ ] Toutes les requêtes mutatrices significatives sont analysées avec leurs frontières transactionnelles et leur idempotence.
- [ ] Les états durables, plans, approbations, leases, budgets C01 et états UI sont rapprochés sans masquer les divergences.
- [ ] Les erreurs SSE, IPC et bridge ont des traces et causes établies ou des limites explicitement formulées.
- [ ] Les résultats runtime distinguent tests réels du VSIX, tests isolés, mocks éventuels existants, preuve statique et absence de test.
- [ ] Les métriques comportent des sources, unités, périodes, méthode de comptage et incertitudes.
- [ ] Toute conclusion importante est reliée au registre des preuves ; aucune référence inventée.
- [ ] Le code, les tests, les politiques et ressources signées n'ont pas été modifiés ; aucune publication ou écriture en production n'a été effectuée.
- [ ] Aucune correction, nouvelle architecture, nouvelle valeur de configuration, nouveau service ni nouvelle base n'a été choisi ou implanté.
- [ ] Aucun secret ni contenu confidentiel non nécessaire n'est reproduit.
- [ ] Le rapport existe au chemin annoncé, est lisible en UTF-8 et ne contient pas de section déclarée achevée avec des placeholders inexpliqués.

Si certaines vérifications sont impossibles, les inscrire dans le rapport et ne pas les cocher artificiellement. Le succès de la mission signifie une investigation fidèle, pas la conformité automatique de l'application.

## 17. Réponse attendue à la fin de la mission

Retourne le chemin exact de `investigation-c02.md`, la version/commit étudié et la correspondance avec le VSIX installé, les sources et périodes réellement examinées, les nombres d'incidents confirmés/non confirmés avec leur périmètre, l'état de chaque étape A–F, les tests exécutés/non exécutés, les blocages d'accès et la vérification de non-modification du code. Indique les annexes disponibles.

Ne me demande pas de choisir une correction pendant cette investigation. Ne génère pas de patch. Ne tranche pas entre les futures options A/B/C. Le rapport sera utilisé pour analyser les causes ensemble, puis cadrer C02.1 à C02.8 de manière progressive, en préservant les décisions précédentes.
