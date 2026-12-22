# ODS-Entreprise — Archive des prompts

Les prompts sont classés par sujet dans cet index. Les fichiers sources originaux déjà publiés dans le dépôt sont recopiés sans modification de contenu ; les reconstitutions et compléments explicitement identifiés peuvent être enrichis ; aucun fichier historique à la racine n'est supprimé ou déplacé. Les versions distinctes de prompts retrouvées dans les échanges sont également conservées. Les rapports d'exécution, captures et inventaires de code contenant des observations d'environnement ne sont pas inclus : ils ne constituent pas des prompts d'implémentation.

## 1. Origines, externalisation et interface graphique

| Fichier | Sujet | Provenance |
|---|---|---|
| [profileAI.md](profileAI.md) | Règles historiques de profil, Java et build | Original Git |
| [0-evoltion.md](0-evoltion.md) | Architecture initiale et externalisation des ressources, contrats, politiques et signature | Original Git |
| [REWORK.TXT](REWORK.TXT) | Refactoring historique du harnais, optimisation et résilience | Original Git |
| [0-prompt-plan](0-prompt-plan) | Plan d'exécution dynamique, épinglé, rétractable | Original Git |
| [0-interface-discussion-RECONSTITUE.md](0-interface-discussion-RECONSTITUE.md) | Distinction utilisateur / LLM / outils natifs / MCP, streaming, plan, boutons, approbations | Reconstitution explicitement identifiée ; texte initial autonome non retrouvé |
| [0-interface-messages-llm-utilisateur-outils-RECONSTITUE.md](0-interface-messages-llm-utilisateur-outils-RECONSTITUE.md) | Prompt ciblé : interface historique utilisateur/LLM/outils natifs/MCP, Aperçu/Source/Copier, plan épinglé, restauration et préservation ; 84 exigences, 60 scénarios | Reconstitution enrichie par trois captures : 22 observations, 13 estimations chromatiques non contractuelles ; citation historique D11.8.9 préservée |

Les exigences graphiques originales du bouton d'envoi et du plan, ainsi que l'obligation de préservation du rendu des messages et outils, figurent également dans la Phase 2 aux sections D11.8.1 à D11.8.9, D12.14 et D13.13. La reconstitution complète ces références, sans les remplacer.

## 2. Phases 1 et 2

| Fichier | Sujet | Provenance |
|---|---|---|
| [0-refont.txt](0-refont.txt) | Phase 1 — D01 à D05 | Original Git |
| [0-pahse2.md](0-pahse2.md) | Phase 2 — version finale entreprise, D06 à D13 | Original Git |
| [variantes/ODS-Entreprise_Phase-2_Prompt-final.md](variantes/ODS-Entreprise_Phase-2_Prompt-final.md) | Autre version finale historique de Phase 2, contenu distinct | Original fichier d'échange |

Le fichier d'échange `ODS-Entreprise_Phase-2_Prompt-final_Entreprise.md` est strictement identique au blob de `0-pahse2.md` ; il n'est pas dupliqué. Les orthographes historiques des noms sont conservées.

## 3. Corrections C

| Fichier | Sujet | Provenance |
|---|---|---|
| [0-c01.md](0-c01.md) | C01 — contexte, budgets, modèles, raisonnement, troncatures, génération incrémentale, cache, qualification | Original Git |
| [0-c02-c07.md](0-c02-c07.md) | C02 à C07 — prompt unique consolidé d'implémentation et de qualification | Original Git |
| [0-C08.md](0-C08.md) | C08 — fiabilité Vibe et qualification | Original Git |
| [0-validation.md](0-validation.md) | Validation locale de C01 et clôture de la qualification | Original Git |

Le fichier d'échange `ODS-Entreprise_C01_Prompt-implementation.md` est strictement identique à `0-c01.md` ; il n'est pas dupliqué. C02–C07 restent réunis dans leur prompt final, sans inventer des documents indépendants.

## 4. Évolutions E

| Fichier | Sujet | Provenance |
|---|---|---|
| [0-E01.md](0-E01.md) | E01 — architecture multi-agents, contrats, délégation, permissions, exécution, budgets, persistance, restitution, qualification | Original Git étendu, dernière version publiée avant cette archive |
| [variantes/0-E01-premiere-version.md](variantes/0-E01-premiere-version.md) | Première version consolidée E01 | Original Git historique ; à conserver comme archive, pas comme référence finale |
| [0-E03.md](0-E03.md) | E03 — hooks déterministes, adaptatifs et gouvernés, dix sous-lots, contrats, scénarios, Quality Gates | Prompt final original généré dans les échanges |
| [0-E04.md](0-E04.md) | E04 — Knowledge Engine natif, hybride, adaptatif et gouverné ; E04.1–E04.10, 1 328 exigences individuelles, 1 956 scénarios individualisés, 12 contrats KC01–KC12, 12 Quality Gates KG01–KG12, 12 familles de livrables KDEL01–KDEL12 | Consolidation du cadrage validé le 22 décembre 2026 ; citations des validations disponibles (H), formulations opérationnelles reconstruites (R), scénarios et précisions complémentaires (C) |
| [0-E05.md](0-E05.md) | E05 — Code Intelligence Engine natif, hybride et incrémental : cartographie sémantique du code, graphe, impact, recherche et preuves, 10 sous-lots, 200 exigences, 300 scénarios, 12 contrats CI01–CI12, 12 gates CIG01–CIG12, 12 familles CIDEL01–CIDEL12 | Nouveau cadrage à arbitrage délégué, 22 décembre 2026 ; option C retenue pour compatibilité, gouvernance et performance à qualifier |

**E02 :** aucun prompt final d'implémentation E02 n'a été retrouvé. Le cadrage E02 avait été écarté avant sa finalisation. Aucun texte fictif n'est présenté comme un prompt validé. Ce statut ne crée pas une nouvelle évolution.

Les formulations historiques et reconstructions nécessaires d'E01, d'E03 et d'E04 restent distinguées conformément aux indications présentes dans leurs documents respectifs. E04 s'applique après ses prérequis (Phases 1 et 2, C01–C08, E01 et E03) ; il ne déclenche pas les prompts d'audit, d'inventaire ou la campagne indépendante test_automatique. E05 complète E04 et réutilise ses décisions, sans indexation systématique, service supplémentaire ni dépendance externe obligatoire. E05 est un nouveau cadrage à choix délégué et ses exigences ne sont pas des citations historiques. La présence des scénarios dans les documents ne constitue pas un verdict d'exécution.

## 5. Qualification et automatisation

| Fichier | Sujet | Provenance |
|---|---|---|
| [0-test-auto.md](0-test-auto.md) | Campagne E2E automatisée, qualification du harnais et du VSIX | Original Git |
| [0-auto.md](0-auto.md) | Correction du pilotage automatique de VS Code | Original Git |
| [0-vsix-runtime-autonome.md](0-vsix-runtime-autonome.md) | VSIX autonome : JRE/Python/Vibe et dépendances internes embarqués, build et qualification sans installation externe ; 60 exigences, 36 scénarios | Nouveau prompt d'implémentation, 21 décembre 2026 |
| [variantes/ODS-Entreprise_Prompt_E2E_Qualification_Harnais_GLM.md](variantes/ODS-Entreprise_Prompt_E2E_Qualification_Harnais_GLM.md) | Variante qualification du harnais avec GLM | Original fichier d'échange |
| [variantes/ODS-Entreprise_Prompt_E2E_Complet_Build_Installation_GLM.md](variantes/ODS-Entreprise_Prompt_E2E_Complet_Build_Installation_GLM.md) | Variante build, installation et tests GLM | Original fichier d'échange |
| [variantes/ODS-Entreprise_Prompt_Campagne_E2E_Python_Autonome.md](variantes/ODS-Entreprise_Prompt_Campagne_E2E_Python_Autonome.md) | Variante campagne Python autonome | Original fichier d'échange |

## 6. Prompts complémentaires d'audit, d'inventaire et de benchmark

Ces textes complètent les prompts d'implémentation mais ne constituent pas des instructions à appliquer automatiquement à la version actuelle.

| Fichier | Sujet | Provenance |
|---|---|---|
| [audits-et-benchmarks/prompt.md](audits-et-benchmarks/prompt.md) | Audit architectural historique | Original Git |
| [audits-et-benchmarks/0-architecture.txt](audits-et-benchmarks/0-architecture.txt) | Inventaire technique d'architecture | Original Git |
| [audits-et-benchmarks/0-benchmark.txt](audits-et-benchmarks/0-benchmark.txt) | Benchmark comparatif | Original Git |
| [audits-et-benchmarks/0-filecontract%20txt](audits-et-benchmarks/0-filecontract%20txt) | Audit des contrats de fichiers | Original Git |
| [audits-et-benchmarks/0-prompt-security.txt](audits-et-benchmarks/0-prompt-security.txt) | Audit historique de sécurité de l'extension | Original Git |
| [audits-et-benchmarks/ODS-Entreprise_Audit_Phases_1_2.md](audits-et-benchmarks/ODS-Entreprise_Audit_Phases_1_2.md) | Audit phases 1 et 2 | Original Git |
| [audits-et-benchmarks/0-inventaire.md](audits-et-benchmarks/0-inventaire.md) | Prompt historique d'inventaire technique et runtime après phases 1 et 2 | Original Git retrouvé dans l'historique |
| [audits-et-benchmarks/0-c02.md](audits-et-benchmarks/0-c02.md) | Version historique d'investigation C02 | Original Git |
| [audits-et-benchmarks/ODS-Entreprise_C02.0_Prompt-Investigation.md](audits-et-benchmarks/ODS-Entreprise_C02.0_Prompt-Investigation.md) | Variante longue historique d'investigation C02.0 | Original fichier d'échange |

## 7. Utilisation et traçabilité

1. Lire les consignes réelles du dépôt cible et identifier les fonctionnalités déjà présentes.
2. Prendre les versions finales de Phase 1, Phase 2, C et E comme références, dans l'ordre des décisions validées. Les variantes et audits servent de mémoire historique, sans préséance sur les dernières décisions.
3. Ne pas rejouer en bloc les versions historiques contradictoires. Préserver les fonctionnalités, les gouvernances et les contrats validés, et signaler les divergences au responsable.
4. Employer les procédures de build et qualification locales en vigueur ; ne pas assimiler la présence d'un prompt archivé à une preuve d'implémentation ou d'exécution de tests.
5. Les archives Git et fichiers d'échange originaux ne sont pas réécrits rétroactivement ; les formulations d'époque sont conservées. Les lacunes de récupération sont déclarées dans cet index.

Source des fichiers Git à la racine : commit `7cd134976e44ed9eb2fda59a0aed0590cb1e9f67`. Première version E01 : `dced222509668fede8d2610aa8f4c82a35a8d7e7`. Prompt historique d'inventaire : `5d6b91c679069bc5bae99b34a9126cf590402890`. Les autres originaux sont issus des fichiers d'échange retrouvés et du prompt E03 généré précédemment.
