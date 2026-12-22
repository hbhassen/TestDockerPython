# Architecture technique cible

ODS-Entreprise \| Harnais IA agentique gouverné

Dossier de conception • Version 2.0 • 22 décembre 2026

![Vue synthétique — architecture cible](assets/ods-architecture-v2/figure0_overview.png)

*Vue synthétique — architecture cible, non constat de déploiement.*

Périmètre : phases 1 et 2, C01–C08, E01, E03–E15. Le document décrit les
responsabilités, les interfaces et les garanties de la cible. Les noms
historiques sont des repères ; les nouveaux composants sont logiques et
ne supposent pas une nouvelle classe ou un nouveau processus.

## Sommaire

1\. Architecture globale • 2. Modules physiques • 3. Protocoles • 4.
Exécution et agents • 5. Connaissances et code • 6. Évolutions E06–E15 •
7. Persistance • 8. Sécurité • 9. Parcours métier • 10. Déploiement et
qualification • 11. Références et limites

# 1. Architecture globale

![Figure 1 — Architecture globale](assets/ods-architecture-v2/figure1_architecture_globale.png)

Figure 1 — Bleu : exécution locale ; violet : inférence distante ; ambre
: services d’entreprise ; vert : données locales. \* Liaison logique :
adaptateur ou mode d’intégration exact à confirmer.

Le poste exécute l’orchestration, les contrôles, les outils et la
persistance. Le fournisseur calcule les réponses et propositions
d’appels ; il ne possède aucun accès direct aux fichiers, à SQLite, à
Vault ou aux dépôts. Les ressources distantes sont consultées via les
adaptateurs autorisés. \[S1–S9\]

# 2. Modules physiques et responsabilités

| Module / composant         | Fonctions globales                                                                                                                                                                          |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| vscode-extension / Node.js | Activation, identité du workspace, cycle de vie Gateway et Core, client HTTP/SSE, pont WebView, gestion des événements IDE, revue et approbations.                                          |
| WebView                    | Starter, AI, Quality, Security, Git ; rendu Markdown, streaming, cartes outils, plan épinglé, Aperçu/Source/Copier, saisie et annulation.                                                   |
| ods-contracts              | DTO, sérialisation JSON, erreurs et contrats communs ; pas de décision métier indépendante.                                                                                                 |
| ods-java-core              | EngineMain : dispatch JSON-RPC ; WorkspaceTools : lecture, recherche, modifications ; PathGuard : périmètre ; ProcessRunner et GitClone : opérations locales ; StarterService : génération. |
| ods-gateway                | GatewayController : API ; AiService : boucle agentique ; Store : états durables ; ModelBudget/ModelSelection : admission modèle ; JobEvents : projection SSE.                               |
| Gouvernance Java           | PolicyService, SignedDocuments, HarnessBundles, HarnessProvisioner, HarnessMonitor, SessionSecurity : validation, activation, restrictions et révocations.                                  |
| Bridge Python / Vibe       | vibe_bridge.py : processus persistant, transport et streaming, corrélation des réponses ; runtime_bundle.py : ressources runtime ; auxiliaires secrets/analyse selon contrats.              |
| SQLite / ContentCipher     | Transactions, états, preuves, budgets, références, cache, migration historique H2 et chiffrement authentifié.                                                                               |
| Build / packaging          | Préparation des runtimes, dépendances, bundles signés, artefacts DEBUG et NORMAL.                                                                                                           |

Repères de noms issus de l’inventaire historique \[S1\]. La répartition
cible des moteurs E01–E15 reste logique : étendre les composants
existants plutôt que créer un service par évolution.

# 3. Interfaces et protocoles de communication

| Liaison                     | Protocole / contrat                              | Garanties cibles                                                                             |
|-----------------------------|--------------------------------------------------|----------------------------------------------------------------------------------------------|
| WebView ↔ Extension Host    | VS Code postMessage ; objets JSON                | Liste de messages autorisés, validation, CSP, aucun secret exposé.                           |
| Host / CLI / SDK ↔ Gateway  | HTTP REST local ; JSON                           | Session authentifiée, identité workspace, requestId, erreurs typées.                         |
| Gateway → clients           | SSE text/event-stream ; REST de réconciliation   | Révisions durables, déduplication, reconnexion ; polling adaptatif uniquement si nécessaire. |
| Host ↔ Java Core            | JSON-RPC sur stdin/stdout ; JSON par ligne       | Corrélation, délais bornés, validation schéma, PathGuard.                                    |
| Gateway ↔ Python            | IPC pipes stdin/stdout ; JSON par ligne UTF-8    | Warm Bridge, identifiant/tentative/génération ; stderr séparé ; terminal validé.             |
| Python/Vibe ↔ LiteLLM       | API HTTPS ; streaming fournisseur selon capacité | TLS, modèle autorisé, usage rapporté, annulation best effort.                                |
| Java ↔ SQLite               | JDBC / SQL ; accès local                         | WAL, transactions courtes, contraintes, fencing, AES-GCM pour données concernées.            |
| Java ↔ GitLab/Vault/qualité | HTTPS API ou Git autorisé                        | Authentification existante, TLS, droits par opération, preuve de résultat.                   |
| Java ↔ MCP                  | MCP via transport effectivement déclaré          | Schémas, admission, effets et corrélation ; stdio/HTTP seulement si qualifiés.               |

Les ports, routes, versions de schéma, méthodes d’authentification
exactes et transports MCP déployés ne sont pas établis pour la cible. Ne
pas confondre JSON-RPC Core avec le framing JSON du bridge. Le transport
direct historique MistralProvider reste une capacité alternative
uniquement si autorisée. \[S1–S4, S8\]

# 3 bis. Frontières d’exécution et données échangées

## Poste utilisateur / hôte d’extension

Le VSIX contient TypeScript, Java Gateway/Core, Python/Vibe et SQLite.
E01, E03–E15 sont des capacités locales gouvernées, non des services
réseau distincts. Le modèle propose ; les appels d’outils, écritures,
approbations, budgets et preuves sont contrôlés localement.

## LiteLLM et fournisseur LLM

Le Bridge transmet via HTTPS uniquement le contexte, les schémas
d’outils et paramètres admis. LiteLLM relaie vers le fournisseur
autorisé. Le fournisseur renvoie texte, propositions d’appels, streaming
et usage lorsqu’il le fournit. Aucun accès direct au poste. Les données
de cache fournisseur ne prouvent pas la présence du contexte.

## GitLab : configuration et gouvernance

ai-harness-config décrit les capacités, contrats, profils et prompts ;
ai-policies définit les restrictions. Les adaptateurs récupèrent les
ressources via HTTPS API ou Git autorisé. Java vérifie empreintes,
signatures, compatibilité et révocation avant activation atomique.
GitLab projet/documentation est une source distincte, sans privilège
implicite.

## Vault : gestion des secrets

Les mécanismes autorisés récupèrent les secrets nécessaires au runtime
via API HTTPS ; le composant exact et la méthode d’authentification
dépendent du déploiement. Les secrets ne sont ni injectés dans le
contexte LLM ni exposés dans la WebView. Le stockage des contenus
sensibles reste gouverné par AES-GCM.

## Services qualité, sécurité et MCP

Sonar et Xray fournissent des résultats via API HTTPS ; Java les
qualifie et les rapproche des preuves de build, tests et re-scan. Les
outils MCP utilisent le transport déclaré et qualifié (stdio local ou
HTTP distant selon capacité). Les résultats distants sont des données,
pas des autorisations.

# 4. Orchestration agentique et exécution

![Figure 2 — Orchestration agentique et exécution](assets/ods-architecture-v2/figure2_orchestration.jpeg)

*Figure 2 — Boucle métier. Les flèches représentent des appels logiques,
pas des services réseau.*

E01 choisit agent unique, séquentiel, parallèle ou hybride. Le principal
conserve la responsabilité de l’objectif ; les missions ont des
contextes, budgets et permissions distincts. E03 déclenche des hooks
déclaratifs aux frontières métier, jamais par token. Les obligations
sont cumulées, les restrictions intersectées. Les résultats sont
consolidés par preuves et non par vote. \[S5–S6\]

# 5. Connaissances et intelligence du code

![Figure 3 — Connaissances et intelligence du code](assets/ods-architecture-v2/figure3_connaissances_code.png)

*Figure 3 — Deux moteurs complémentaires, un registre durable partagé
selon droits.*

## E04 — Knowledge Engine

Catalogue fédéré, acquisition sélective, normalisation structurelle,
classification par autorité/fiabilité/fraîcheur, recherche textuelle
FTS5/BM25 si disponible, sémantique facultative gouvernée. Injection
différentielle : sélection ≠ admission ≠ composition ≠ dispatch ≠
présence effective. Mutualiser acquisition et preuves, pas les
contextes. Contrats KC01–KC12 ; révocation et invalidation ciblées.

## E05 — Code Intelligence Engine

Cartographie incrémentale : fichiers, symboles, références, relations et
impact. Exploiter les capacités IDE/LSP ou analyseurs qualifiés lorsque
disponibles ; fallback lexical/structurel explicite. Les preuves sont
liées aux versions et au workspace ; ne pas inventer une résolution
sémantique. Contrats CI01–CI12. E04 fournit les règles ; E05 établit les
faits observables. \[S7–S8\]

# 6. Capacités E06 à E15

| Capacité                             | Responsabilité et dépendances                                                                                                      |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| E06 Skills / Agents / Tasks          | Catalogue signé, matching MATCH/NO_MATCH/UNKNOWN, chargement progressif, graphe de dépendances ; compose E01/E03/E04/E05.          |
| E07 Worktrees                        | Identité dépôt/worktree/HEAD, isolation des missions, diff exact, intégration Git approuvée, conflits et nettoyage non destructif. |
| E08 Mémoire intersessions            | Mémoire épisodique, sémantique, procédurale et projet ; rappel sélectif, provenance, rétention, retrait et invalidation.           |
| E09 Outils dynamiques                | Filtre droits avant pertinence ; sélection des schémas natifs/MCP, validation des arguments et effets, déduplication.              |
| E10 Routage modèles                  | FIXED, ROLE_PREFERRED, ADAPTIVE, AUTHORIZED_FALLBACK ; capacités, destination, budget, stabilité et réconciliation.                |
| E11 Plugins                          | Packs déclaratifs signés, dépendances, activation atomique, révocation ; nouveau code exécutable via build approuvé.               |
| E12 Checkpoints / Undo / Redo / Fork | Versions exactes, diff inverse, approbation, branches conversationnelles ; aucune promesse d’annuler un effet distant.             |
| E13 CLI / SDK / Headless             | Clients minces sur contrats Gateway ; soumission, suivi, annulation, reprise ; approbation requise même sans UI.                   |
| E14 Autocomplétion                   | Contexte curseur/symboles borné, annulation obsolescence, suggestion inline, version document vérifiée avant acceptation.          |
| E15 Automatisation                   | Triggers signés, fuseau IANA, occurrence idempotente, quotas, misfire, pause et révocation ; disponibilité liée au runtime actif.  |

Ces dix capacités constituent un cadrage délégué publié, non une preuve
d’implémentation. Elles réutilisent les mêmes frontières Java, contrats,
budgets, événements et stockage. \[S9\]

# 7. Persistance, concurrence et reprise

![Figure 4 — Persistance, concurrence et reprise](assets/ods-architecture-v2/figure4_persistance.png)

*Figure 4 — Frontières de durabilité et reprise. Aucun rejeu automatique
d’un effet incertain.*

Store est l’autorité durable par stockage. SQLite WAL permet lecteurs et
écrivain coordonné ; les transactions restent courtes, sans réseau ni
LLM. Les claims, leases et fencing empêchent les producteurs obsolètes
de publier. Les réservations hiérarchiques sont réconciliées avec
l’usage fournisseur ; inconnu ne vaut pas zéro.

| Famille logique                | Contenu                                                                       |
|--------------------------------|-------------------------------------------------------------------------------|
| Exécution                      | Jobs, tentatives, réponses LLM, plan, événements, annulations, checkpoints.   |
| Preuves                        | readRef, baseHash, versions, résultats de tests, approbations et dépendances. |
| Budgets                        | Réservations, quotas, usage confirmé, état incertain.                         |
| Connaissances / code / mémoire | Références, fragments autorisés, index, snapshots, dépendances et rétention.  |
| Gouvernance                    | Révisions, watermarks, décisions nécessaires, révocations.                    |

Pas de table imposée par famille. Déduplication physique seulement entre
domaines compatibles ; les index FTS5 et embeddings suivent les
restrictions de conservation. Une suppression SQL ne prouve pas un
effacement physique de toutes les copies. \[S2–S3, S7, S9\]

# 8. Sécurité et gouvernance

![Figure 5 — Sécurité et gouvernance](assets/ods-architecture-v2/figure5_securite_gouvernance.png)

*Figure 5 — Gouvernance des ressources. La signature prouve
l’intégrité/authenticité selon la chaîne de confiance, pas la vérité du
contenu.*

Les droits sont intersectés entre entreprise, utilisateur, projet, mode,
agent, mission, ressource et destination. Une permission de lecture ne
vaut pas permission de stockage, de partage ou de transmission. Une
révocation prévaut sur un snapshot. Le LLM propose ; Java décide. Les
documents et résultats d’outils ne peuvent pas élever les privilèges.

Vault et les mécanismes de secrets existants fournissent les accès
autorisés ; aucun secret dans les prompts, fichiers de déploiement en
clair ou diagnostics. AES-GCM avec nonce unique par clé, données
associées et gestion de clés gouvernée. Les contrôles PathGuard,
baseHash, readRef et planHash protègent les mutations. Les approbations
sont liées au diff exact ; changement concurrent = nouvelle admission.
\[S2–S7, S9\]

# 9. Parcours métier et interface

| Parcours  | Flux cible                                                                                                                |
|-----------|---------------------------------------------------------------------------------------------------------------------------|
| Starter   | Sélection de modèle et standards applicables → génération contrôlée → validation du projet.                               |
| AI / Chat | Question, modification ou agent → qualification → contexte → LLM → outils autorisés → preuves → réponse.                  |
| Quality   | Sonar / analyse locale → sélection des défauts → remédiation → revue ou AutoApply gouverné → compilation/tests → re-scan. |
| Security  | SBOM/Xray → graphe effectif et vulnérabilités → remédiation compatible → validation → re-scan ; pas de faux succès.       |
| Git       | Lecture état/diff, revue, opérations Git autorisées ; intégration worktree selon E07.                                     |

## Contrat de présentation

Préserver les messages utilisateur et LLM distincts, cartes outils
natifs et MCP, arguments/résultats autorisés, Markdown, streaming,
Aperçu/Source/Copier, plan épinglé au-dessus de la saisie avec modes
compact/déployé et progression réelle. Le plan est archivé une seule
fois à la fin effective. Envoyer, Arrêter, Annuler et revue D12 restent
opérationnels.

## Validation et effets

CREATE, EDIT, REPLACE et DELETE exigent preuves exactes et contrôles de
chemin. Les lots cohérents sont validés avant application ; une réponse
tronquée ne permet pas de fabriquer un JSON ou d’exécuter un appel
incomplet. Les résultats techniques, la validation métier et la
complétion restent distincts. Les échecs de compilation, tests ou
re-scan ne sont pas masqués. \[S2–S4, S10\]

# 10. Déploiement, performances et qualification

![Figure 6 — Déploiement, performances et qualification](assets/ods-architecture-v2/figure6_deploiement_qualification.png)

*Figure 6 — Deux artefacts distincts ; autonomie du runtime interne, pas
des services distants.*

Les runtimes sont préparés au build, relocatables, spécifiques aux
plateformes qualifiées et résolus par chemin absolu. Aucun fallback PATH
ni téléchargement implicite au démarrage. VS Code reste l’hôte ; les
services LLM, GitLab, Vault, MCP et les outils propres au projet
nécessitent leurs accès et prérequis effectifs.

Performance : chargement progressif, index incrémentaux, cache
compatible, préfixes stables, compaction et budgets C01. Mesurer latence
locale/distante, CPU, mémoire, stockage, tokens et cache sans double
comptage. DEBUG réservé à la qualification, stack traces filtrées ;
NORMAL conserve uniquement les états métier nécessaires, sans journal
technique ni activation DEBUG runtime.

Qualification progressive : contrats, tests unitaires/intégration,
sécurité, concurrence, reprise, builds et installation réelle, GLM
autorisé, cinq onglets et non-régression. Campagne indépendante
test_automatique séparée. Verdicts
PASS/FAIL/BLOCKED/UNVERIFIED/NOT_EXERCISED/NOT_APPLICABLE/FLAKY ; aucune
preuve inventée. \[S3–S9, S11\]

# 11. Références, décisions et limites

Sources de conception : spécifications architecturales et documents de
cadrage antérieurs. Les références ci-dessous sont des noms de
documents, non des preuves de déploiement. Les détails historiques
proviennent des documents de conversation disponibles.

| Réf. | Document / périmètre                                                                                        |
|------|-------------------------------------------------------------------------------------------------------------|
| S1   | inventaire-technique-ods-phases-1-2-reconstitue.md — §§7–10, repères historiques des modules et protocoles. |
| S2   | 0-refont.txt ; 0-pahse2.md — D01–D13 ; version entreprise Phase 2 disponible en conversation.               |
| S3   | 0-c01.md ; 0-c02-c07.md — budgets, résilience, transport, identité, SSE, validation.                        |
| S4   | 0-C08.md — IPC, erreurs, corrélation et reprise.                                                            |
| S5   | 0-E01.md — orchestration multi-agents.                                                                      |
| S6   | 0-E03.md — hooks déterministes gouvernés.                                                                   |
| S7   | 0-E04.md — Knowledge Engine, KC01–KC12.                                                                     |
| S8   | 0-E05.md — Code Intelligence, CI01–CI12.                                                                    |
| S9   | 0-E06-E15.md — évolutions déléguées.                                                                        |
| S10  | 0-prompt-plan ; 0-interface-messages-llm-utilisateur-outils-RECONSTITUE.md.                                 |
| S11  | 0-vsix-runtime-autonome.md — autonomie et qualification des runtimes.                                       |

## Points à confirmer sur le produit

Versions minimales effectives, routes et ports, schémas exacts
IPC/REST/SSE, transports MCP, capacités modèles, plateforme de packaging
et intégration Core/Gateway. Les diagrammes sont des vues de conception
synthétiques ; aucune nouvelle topologie réseau n’est imposée. Aucun
audit ni test produit exécuté pour ce dossier.
