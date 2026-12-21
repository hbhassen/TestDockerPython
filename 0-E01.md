# E01 — Prompt unique d'implémentation et de qualification multi-agents

## Mission impérative

Agis comme architecte senior et ingénieur logiciel expert Java, Spring Boot, SQLite, Python, Vibe, TypeScript, VS Code, orchestration agentique, sécurité et qualification. Implémente réellement E01 dans ODS-Entreprise, de façon incrémentale et autonome, sans refonte générale. Ce document consolide les arbitrages validés C et UI-C. Il constitue un cadrage normatif, pas une preuve d'implémentation.

Préserve les modifications utilisateur, les versions et dépendances effectives. Vérifie les composants pendant les travaux, sans audit préalable général. Aucun commit, push ou publication distante du produit sans autorisation explicite. Aucun secret, trace brute ou donnée confidentielle dans les rapports. Aucun nouveau service, base, orchestrateur, moteur de permissions, retry, cache ou reprise concurrent. Java reste autorité métier; Python/Vibe transporte et exécute les appels autorisés; TypeScript projette les états. Ne présume pas les capacités de la version embarquée. Aucune migration générale imposée.

## Socle historique impératif

D01 preuves de lecture versionnées et moteur Java; D02 anti-relecture, compaction adaptative et anti-boucles; D03 SQLite WAL, journal, snapshots, transactions, idempotence, leases/fencing, AES-GCM et migration H2; D04 ressources signées séparées, politiques et configuration, gouvernance; D05 DEBUG build uniquement, NORMAL sans fichiers techniques; D06 CREATE/EDIT/REPLACE/DELETE, readRef/baseHash exact, blocs uniques, PathGuard, planHash; D07 récupération sélective des réponses tronquées sans réparation JSON arbitraire; D08 lots cohérents incrémentaux; D09 complétion objective et corrections bornées; D10 paramètres et budgets adaptatifs; D11 SSE et polling réconcilié; D11.8 plan épinglé, compact/déployé, états réels et archivage unique; D12 revue consolidée, sélection distincte de décision et application, autorisations usage unique/session, refus, AutoApply, parcours spécifiques; D13 qualification progressive, deux bundles signés et deux builds.

C01 budgets et contexte, compteurs, réservations, cache; C02 classification, transactions, idempotence, réconciliation, Smart Resume et UI; C03 Warm Bridge, framing, timeouts, streaming, récupération; C04 identité projet, stockage, propriété Gateway, readiness, restauration; C05 SSE, sécurité ASYNC, consommateurs, polling, révisions, intégrité et mesures; C06 processus, build, Sonar, JaCoCo, SBOM/Xray, remédiation et preuves; C07 qualification fédérée et gates historiques; C08 classification Java/Python/Vibe, stdout/stderr, UTF-8, framing, corrélation, EOF, générations, retry, fallback et diagnostics. Conserver les contrats historiques détaillés présents dans les référentiels du projet. Si absents, signaler la lacune sans inventer leur contenu. C08 doit être effectivement qualifié avant les gates dépendants.

## Référentiel E01

| Sous-lot | Exigences validées | Références de scénarios |
|---|---:|---:|
| E01.1 | 72 | 116 |
| E01.2 | 72 | 108 |
| E01.3 | 80 | 120 |
| E01.4 | 80 | 120 |
| E01.5 | 104 | 156 |
| E01.6 | 112 | 168 |
| E01.7 | 112 | 168 |
| E01.8 | 120 | 180 |
| E01.9 | 112 | 168 |
| E01.10 | 144 | 216 |
| Total | 1008 | 1520 |

Les nombres sont ceux du cadrage. Les clauses consolidées ci-dessous ne prétendent pas reproduire mot pour mot les 1008 lignes historiques. Préserver leurs identifiants et compléter la matrice individuelle à partir des référentiels détaillés disponibles; toute exigence historique non récupérable reste explicitement non vérifiée. Les plages de scénarios sont des références à formaliser, pas des tests exécutés.

## E01.1 — Architecture générale

- Autorité Java unique.
- réutiliser AiService et registres existants.
- Vibe embarqué et Warm Bridge uniquement selon capacités natives.
- agent principal responsable de l'objectif.
- distinguer définition, instance, mission, délégation, tentative et résultat.
- modes agent unique, séquentiel, parallèle et hybride.
- aucune délégation systématique.
- graphe durable.
- limites de profondeur, concurrence et budgets.
- annulation descendante.
- reprise sélective.
- externaliser agents, contrats, prompts, skills, tasks, stratégies et conditions dans ai-harness-config.
- ai-policies fixe les droits effectifs.
- aucune définition métier codée en dur.
- activation atomique signée SHA-256 et Ed25519.
- compatibilité moteur/bundle.
- cache signé recevable.
- révocation actuelle prioritaire.
- préserver D09 et D12.
- aucun second orchestrateur.

Référentiel réservé : E01.1.1 à E01.1.72; T-E01.1.001 à T-E01.1.116. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.2 — Catalogue et contrats

- Catalogue déclaratif composé adaptativement.
- rôles PRIMARY et DELEGATED cumulables.
- AgentDefinition, AgentProfile, AgentContract, AgentInstance, AgentResult distincts.
- ManagedAgentRegistry existant.
- sélection par capacités plutôt que noms.
- profils composables, restrictions cumulatives, union des outils demandés puis filtrage des droits.
- skills obligatoires et facultatifs.
- rejeter conflits, cycles et références absentes.
- aucun agent arbitraire inventé par LLM.
- résolution déterministe sans appel supplémentaire.
- douze familles CT01 définition, CT02 profil, CT03 capacités, CT04 délégation, CT05 entrée, CT06 résultat, CT07 preuve, CT08 événement, CT09 erreur, CT10 cycle de vie, CT11 consolidation, CT12 compatibilité.
- Java génère identités durables et vérifie parent et portée.
- version agent, contrat, bundle et moteur distinctes.
- épingler références et empreintes exactes.
- antirollback.
- découverte L1 métadonnées courtes, L2 contrat et conditions, L3 ressources sélectionnées.
- préserver préfixe stable.
- ajout d'agent compatible sans rebuild, nouvelle capacité technique éventuellement avec rebuild.

Référentiel réservé : E01.2.1 à E01.2.72; T-E01.2.001 à T-E01.2.108. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.3 — Décomposition et délégation

- Qualification initiale déterministe Java.
- proposition LLM pendant tour normal si nécessaire.
- aucune planification LLM systématique.
- stratégies SINGLE_AGENT, SEQUENTIAL, PARALLEL, HYBRID externalisées.
- réutiliser plan existant.
- critères complexité, obligations, expertise, indépendance, risque, contexte, ressources, coût et bénéfice.
- DAG sans cycles, prérequis obligatoires, conflits.
- révisions bornées pour corrections D09.
- plan épinglé D11.8 projection unique.
- proposition structurée avec identifiants locaux, objectifs, capacités, dépendances, accès demandés.
- Java valide et crée identités durables avant lancement.
- rejet ciblé.
- filtrage puis classement déterministe des agents.
- révision incrémentale avec baseRevision, historique, résultats confirmés.
- réévaluer approbations.
- détecter doublons, oscillations, récursion et absence de progrès.
- mutualiser missions compatibles en cours si autorisé.
- réconcilier avant relance.
- aucun nombre fixe d'agents.

Référentiel réservé : E01.3.1 à E01.3.80; T-E01.3.001 à T-E01.3.120. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.4 — Contextes indépendants et connaissances

- Historiques indépendants et manifestes contextuels versionnés.
- assemblage sélectif selon mission, droits et budget.
- partager preuves et artefacts autorisés, pas historiques complets.
- readRef/baseHash exacts.
- une preuve de lecture ne donne pas automatiquement accès au contenu.
- mutualiser lectures single-flight seulement si identité, version, portée et droits compatibles.
- distinguer fichier disque, document non enregistré, branche et espace de travail.
- provenance et niveau de confiance.
- résumés non assimilés à preuves.
- invalidation ciblée par dépendances.
- compaction adaptative avec historique durable.
- préserver préfixes stables par modèle et rôle.
- inclure outils, skills, sortie et raisonnement dans budget.
- aucun appel LLM systématique de sélection.
- aucun nouveau moteur de mémoire ou de connaissance.
- réutiliser D01/D02/C01/C02/C04 et Store.
- ne pas exposer raisonnement interne.

Référentiel réservé : E01.4.1 à E01.4.80; T-E01.4.001 à T-E01.4.120. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.5 — Permissions, outils et approbations

- Gouvernance hiérarchique adaptative.
- droits effectifs calculés par Java à chaque invocation, intersection des droits utilisateur, politiques, mission, délégation et capacité.
- aucun élargissement implicite.
- outils natifs et MCP sélectionnés dynamiquement.
- validation arguments, portée et effets.
- approbations consolidées D12, autorisations délégables seulement si valides, usage unique et session, refus conservés, AutoApply selon règles existantes.
- baseHash/readRef/planHash exacts.
- révocation dynamique.
- réconciliation des effets.
- Smart Resume sans nouvelle approbation injustifiée.
- aucun LLM décideur de permissions.
- préserver interface.
- exigences E01.5.97 à .104: corrélation agent/mission/invocation/tentative/génération.
- refuser outil malformé ou non corrélable.
- aucun transfert d'approbation après erreur de corrélation.
- distinguer panne Vibe et refus.
- fallback one-shot sans contournement.
- réévaluer droits après remplacement worker.
- réconcilier effets avant invocation.
- préserver DEBUG/NORMAL C08.

Référentiel réservé : E01.5.1 à E01.5.104; T-E01.5.001 à T-E01.5.156. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.6 — Concurrence adaptative

- Ordonnancement hybride dans AiService.
- graphe et chemin critique.
- admission transactionnelle selon droits, budget, fournisseur, workers, CPU/mémoire, conflits.
- files bornées et équité entre jobs.
- aucun nombre universel d'agents.
- pool Warm Bridge partagé, pas un processus par agent.
- respecter capacité réelle de multiplexage.
- libérer worker pendant attente si détachement compatible.
- backpressure événementiel et échéances bornées.
- 429 réduit admissions, pas multiplication des retries.
- réservations de ressources fichiers, builds, Git, ports, rapports, effets externes.
- propositions parallèles mais application coordonnée.
- jamais remplacer silencieusement baseHash.
- sérialiser si compatibilité inconnue.
- ordre acquisition, prévention deadlocks, transactions SQLite courtes.
- poursuivre missions indépendantes après panne locale.
- bloquer dépendants.
- récupération ciblée C08, génération et corrélation.
- Smart Resume, leases et fencing.
- mutualiser lectures et validations exactes.
- ne pas anticiper E07.
- mesurer bénéfice réel, latence, tokens et contention.

Référentiel réservé : E01.6.1 à E01.6.112; T-E01.6.001 à T-E01.6.168. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.7 — Budgets, tokens, cache et modèles

- Réutiliser ModelBudget, ModelSelection et Store.
- niveaux organisation, utilisateur/projet, session, job, mission, tour, tentative.
- agrégation sans double comptage.
- allocations adaptatives et réserve de complétion selon obligations.
- admission atomique des réservations avant appels.
- redistribuer seulement ressources libérées.
- conserver consommation incertaine.
- distinguer budget cumulé, fenêtre, sortie, TPM/RPM, concurrence, coût financier si connu.
- modèle utilisateur de référence, FIXED/ROLE_PREFERRED/ADAPTIVE/AUTHORIZED_FALLBACK uniquement autorisés.
- fonctionner avec GLM seul.
- changement à frontière cohérente, confidentialité et capacités.
- raisonnement adaptatif selon contrat réel.
- préserver paramètres administrés et limites C01, pas de plafond arbitraire.
- compaction E01.4.
- D07/D08.
- préfixes stables sans outils inutiles.
- distinguer cache local et fournisseur.
- cache hit mesuré seulement.
- compteurs originaux, mesuré/estimé/réservé/inconnu, sous-compteurs cache et raisonnement non ajoutés si inclus.
- retries comptés.
- EOF et fallback sans remise à zéro.
- restaurer budgets et quotas.
- mesurer coût complet délégation.
- préparer E10 sans l'implémenter.

Référentiel réservé : E01.7.1 à E01.7.112; T-E01.7.001 à T-E01.7.168. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.8 — Persistance, annulation et Smart Resume

- Store et SQLite WAL existants, chiffrement AES-GCM.
- graphe, instances, délégations, tentatives, checkpoints, effets et résultats durables.
- journal incrémental et snapshots adaptatifs.
- persister admission, intention, réponse recevable avant effet, confirmation et décision.
- transactions courtes.
- états métier/technique/transport distincts.
- annulation parent et descendants concernés, ciblée si autorisée, consommateurs partagés préservés.
- bloquer nouvelles admissions et effets tardifs.
- distinguer demande, transmission, confirmation et incertitude fournisseur.
- aucune reprise automatique après annulation explicite.
- préserver effets confirmés, pas rollback global.
- récupération technique atomique existante.
- Smart Resume restaure identité, propriété, graphe, checkpoints, effets, budgets, droits, versions et obligations.
- aucun appel LLM de reconstruction.
- réconciliation avant rejeu.
- pas de promesse exactement une fois externe sans support.
- claims, leases, fencing et autorité unique.
- deux fenêtres compatibles suivent même job.
- préserver refus, usage unique, approbations exactes.
- réévaluer révocations et preuves.
- ancienne génération aucun effet courant, preuve historique recevable seulement pour réconciliation.
- migration versionnée, aucune base vide silencieuse.
- restauration plan épinglé, revue et boutons.
- ne pas anticiper E12.

Référentiel réservé : E01.8.1 à E01.8.120; T-E01.8.001 à T-E01.8.180. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.9 — Consolidation et UI-C

- Consolidation hybride incrémentale Java.
- résultats structurés FACT/FINDING/DECISION/PROPOSAL/EFFECT/VALIDATION/OBLIGATION/BLOCKER/UNCERTAINTY/ARTIFACT/SUMMARY.
- provenance, identité, version, portée et preuves.
- déduplication sans fusionner occurrences distinctes.
- contradictions résolues par preuves et politiques, analyse LLM ciblée si nécessaire, aucun vote comme preuve.
- préserver incertitudes.
- consolider propositions D06/D08/D12, diff réel, refus et versions.
- registre obligations D09, verdict objectif, corrections bornées.
- aucun agent de synthèse systématique.
- modes déterministe, sémantique et hybride, réutiliser tour parent.
- contexte ciblé.
- UI-C conversation unique, activité compacte dépliable consultable sans LLM ni polling supplémentaire.
- préserver design, plan épinglé immédiatement au-dessus de saisie, visibilité indépendante, progression métier, boutons et animations.
- flux corrélés sans entrelacement textuel.
- détails autorisés, pas raisonnement brut.
- résultat partiel explicite, rapport absent non assimilé à zéro.
- persister consolidation et réponse finale, publication idempotente.
- C08 rejet des frames corrompues et anciennes générations.
- aucun code graphique distant arbitraire.

Référentiel réservé : E01.9.1 à E01.9.112; T-E01.9.001 à T-E01.9.168. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## E01.10 — Qualification et non-régression

- Qualification hybride fédérée progressive indépendante C07.
- référence initiale ciblée, pas audit général.
- tests unitaires, contrats, intégration réelle SQLite/Java/Python/TS, pannes contrôlées, performance, VS Code réel.
- formaliser chaque scénario, matrice bidirectionnelle exigences/code/tests/preuves.
- mutualiser exécutions mais pas assertions.
- distinguer harnais et intelligence modèle.
- trois verdicts indépendants.
- C08 qualifié avant gates dépendants.
- tests sécurité, saturation, frontières transactionnelles, migrations, UI-C, parcours Starter/Chat QUESTION MODIFICATION AGENT/Qualité/Sécurité/Git/revue.
- GLM autorisé réel sans substitution.
- test_automatique indépendant P0–P6, profil dédié clair, VSIX exact, aucun import interne ou écriture SQLite, copies de projets, nettoyage branches locales et processus, aucun push.
- deux builds DEBUG/NORMAL même candidat, installation réelle, NORMAL sans logs techniques ni activation runtime.
- régénérer ai-harness-config et ai-policies via signature autorisée.
- benchmark B0 avant E01, B1 agent unique E01, B2 multi-agents adaptatif.
- même modèle, projet, prompt, droits, obligations, cache froid/chaud distinct.
- médiane et percentiles si échantillon suffisant.
- aucun gain arbitraire.
- endurance contrôlée.
- blocage explicite si GLM/signature indisponibles.
- aucun faux PASS ni livraison prématurée.

Référentiel réservé : E01.10.1 à E01.10.144; T-E01.10.001 à T-E01.10.216. Préserver les identifiants historiques, formaliser préconditions, stimulus, assertions, preuves, variantes et statut pour chaque référence. Ne pas attribuer arbitrairement un identifiant historique à une nouvelle exigence.

## Contrats et invariants transversaux

Les douze familles CT01–CT12 doivent rester versionnées, signées, compatibles et référencées. Les schémas sont déclaratifs; aucune configuration ne peut désactiver les contrôles Java. Toute demande LLM est une proposition non fiable. Résoudre les identités et permissions côté moteur. Enregistrer durablement les admissions avant effets. Distinguer jobId, agentInstanceId, missionId, delegationId, logicalRequestId, attemptId, toolCallId, operationId, workerGeneration, revision, contextRef, readRef, baseHash, planHash, budgetRef et evidenceRef. Vérifier la portée et la version de chaque référence. Ne pas créer de nouvelles tables systématiquement; migrations uniquement justifiées, testées et réversibles selon les garanties existantes.

### Admission et exécution

1. Identifier obligations, droits, ressources signées et candidat.
2. Choisir agent unique si suffisant; sinon proposer et valider un graphe.
3. Persister graphe et admissions; réserver atomiquement ressources et budget.
4. Construire contexte sélectif; exécuter sur worker compatible.
5. Persister réponse recevable avant effets; contrôler chaque outil et approbation.
6. Confirmer effets et preuves; consolider incrémentalement; libérer ressources réellement libérables.
7. Réévaluer obligations et dépendances; corriger seulement si autorisé et progrès possible.
8. Produire verdict objectif et restitution unique, persistée et dédupliquée.

### Cas transversaux à qualifier

- Question simple: aucun sous-agent ni appel de coordination inutile.
- Migration Java complexe: exploration, dépendances et sécurité indépendantes; architecture après preuves; propositions coordonnées; build/tests sur candidat réel; Sonar et Xray parallèles seulement si compatibles.
- Deux propositions sur même POM: même baseHash, conflit sémantique éventuel; consolidation et nouvelle approbation si proposition change; aucun rehash silencieux.
- Six agents et deux workers: réutilisation, attente bornée, libération compatible pendant approbation.
- Trois réservations concurrentes: admission atomique, aucune double allocation.
- EOF après envoi: consommation inconnue conservée, aucun rejeu aveugle, autres workers indépendants poursuivent.
- Crash après effet avant confirmation: réconciliation du fichier ou système externe, aucun double effet.
- Deux fenêtres demandent reprise: autorité unique, fencing, rattachement autorisé.
- Révocation pendant interruption: bloquer nouveaux effets, conserver historique et refus.
- Rapport Xray absent: inconnu, jamais zéro; tous agents terminés mais tests KO: objectif incomplet.
- Réponse finale persistée avant crash: restitution sans nouvel appel.
- Ressource signée incompatible ou révoquée: refus, aucun cache non admissible.
- UI-C repliée, WebView rechargée, SSE interrompu: aucun changement métier ni duplication.
- NORMAL: aucun fichier technique, y compris temporaire, aucune activation DEBUG runtime.
- T-E01.6.164 : concurrence, panne Vibe, conflit POM, approbation, crash et reprise.
- T-E01.7.164 : réservations concurrentes, redistribution, compteurs cache/raisonnement, EOF et reprise.
- T-E01.8.176 : effets incertains, modification externe, révocation, deux reprises concurrentes.
- T-E01.9.164 : déduplication CVE, contradiction BOM, correction après validation KO, EOF, reprise et restitution.
- T-E01.10.209 à .216 : agent unique, migration, Qualité/Sécurité, saturation, crash Vibe, révocation, UI-C, qualification globale.

## Quality Gates obligatoires

| Gate | Critère |
|---|---|
| QG-E01-01 | Traçabilité bidirectionnelle et preuves recevables |
| QG-E01-02 | Autorité Java unique, architecture préservée |
| QG-E01-03 | Catalogue, contrats et ressources compatibles |
| QG-E01-04 | Décomposition et contextes pertinents |
| QG-E01-05 | Permissions, approbations, confidentialité |
| QG-E01-06 | Concurrence, conflits et ressources maîtrisés |
| QG-E01-07 | Budgets, modèles, tokens et cache |
| QG-E01-08 | Persistance, annulation, C08 et Smart Resume |
| QG-E01-09 | Consolidation, D09 et UI-C |
| QG-E01-10 | Bundles signés et VSIX DEBUG/NORMAL |
| QG-E01-11 | GLM réel, VS Code et performance |
| QG-E01-12 | Non-régression et dossier final |

Les gates historiques C07 et C08 restent obligatoires. PASS seulement sur preuves; FAIL, BLOCKED, UNVERIFIED, NOT_EXERCISED, NOT_APPLICABLE et FLAKY explicites. Distinguer harness_verdict, task_outcome, cleanup_verdict. Une erreur métier attendue peut être un PASS du harnais. Une compilation seule ne prouve pas une exécution réelle. Une simulation ne prouve pas le fournisseur réel.

## Douze livrables

| Fichier | Contenu |
|---|---|
| rapport-implementation-e01.md | Architecture, décisions, code et versions |
| rapport-qualification-e01.md | Résultats, verdicts et preuves |
| e01-requirements-coverage.csv | Exigence, source, code, scénarios, tests, preuves, candidat, statut, limites |
| e01-scenarios.csv | ID, exigences, préconditions, injection, attendu, observé, preuves, trois verdicts |
| e01-evidence-index.json | Identité, type, candidat, artefact, périmètre, horodatage, limites |
| e01-quality-gates.json | Douze gates, preuves, statut, blocages |
| e01-performance-benchmark.md | B0/B1/B2, conditions, mesures et limites |
| e01-non-regression-report.md | Phases 1/2 et C01–C08 |
| e01-security-validation.md | Permissions, signatures, confidentialité |
| e01-build-manifest.json | Empreintes VSIX et bundles, versions et mode |
| e01-residual-anomalies.md | Causes, impacts, corrections, blocages |
| suivi-e01.md | Progression incrémentale, obligations et checkpoints |

## Qualification indépendante

Réutiliser test_automatique et son organisation de campagne. P0 préconditions, P1 build neuf, P2 VS Code dédié thème clair et titre de test, P3 installation exacte, P4 initialisation GLM et ressources signées, P5 scénarios, P6 nettoyage. Aucun endpoint de test livré, aucun import interne pour simuler E2E, aucune écriture directe SQLite. Utiliser copies dédiées, préserver modifications utilisateur, collecter preuves avant restauration, supprimer seulement branches locales et processus appartenant à la campagne; isoler état incertain. Aucun modèle de substitution. Distinguer BUILD_REAL, INSTALL_REAL, E2E_REAL_GLM, E2E_CONTROLLED, CONTRACT, EXTERNAL_SUITE, OBSERVATION_ONLY, UNVERIFIED. Conserver rapports, timelines, captures filtrées, diffs, métriques, preuves et résultats JUnit selon organisation existante.

Mesurer latence premier fragment et totale, coordination, attente, outils, appels logiques et tentatives, tokens entrée/sortie/cache/raisonnement, inconnus, CPU, mémoire, workers, contention, reprise, doubles effets et obligations. Comparer à obligations équivalentes; cache froid/chaud distinct; mesures et estimations distinctes; pas de double comptage. Pas de nouveau collecteur permanent ni de polling systématique. Seuils justifiés par référence initiale et variabilité. Benchmark commercial historique optionnel non bloquant, comparaison B0/B1/B2 obligatoire ou blocage explicite.

## Ordre d'exécution et clôture

Commence par établir la référence initiale ciblée et identifier les contrats existants. Implémente E01.1 à E01.9 par lots cohérents, compile et teste après chaque lot, corrige les causes racines, conserve les preuves recevables et invalide celles affectées. Formalise les scénarios individuels avant qualification, rattache aux tests existants ou ajoute les tests manquants. Exécute la suite finale sur le candidat exact. Régénère les deux bundles selon processus autorisé; signature de qualification distincte de production. Construis et installe réellement les deux VSIX. Aucun résultat fictif. Si une obligation, preuve historique, signature, accès GLM ou gate obligatoire manque, indique le blocage et ne déclare pas le produit prêt pour production. Ne termine pas sur une simple proposition: réalise les travaux admissibles et livre les preuves.

## Références techniques

- https://www.sqlite.org/wal.html
- https://www.sqlite.org/lang_transaction.html
- https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html
- https://docs.python.org/3/library/subprocess.html
- https://json-schema.org/specification
- https://code.visualstudio.com/api/extension-guides/webview
- https://code.visualstudio.com/api/working-with-extensions/testing-extension
- https://docs.mistral.ai/vibe/

Les versions minimales sont celles des fichiers de build effectifs; aucune dépendance nouvelle imposée. Les exemples de contrats, états et profils sont conceptuels et doivent être adaptés aux contrats réels sans perdre leurs invariants.
