# PROMPT UNIQUE — INVENTAIRE TECHNIQUE EXHAUSTIF ET ANALYSE RUNTIME D'ODS-ENTREPRISE APRÈS LES PHASES 1 ET 2

## 1. Mission et rôle

Agis comme un architecte logiciel senior, expert en Java, Spring Boot, TypeScript, Python, extensions VS Code, SQLite, systèmes distribués, harnais IA agentiques, intégration de LLM, performance, résilience et analyse des incidents runtime.

Ta mission consiste à réaliser un inventaire technique exhaustif, factuel, précis et vérifiable de l'implémentation actuelle d'ODS-Entreprise après les Phases 1 et 2.

Cet inventaire doit permettre à un autre architecte, ne disposant pas d'un accès direct au repository d'entreprise, de comprendre suffisamment précisément le fonctionnement réel de l'application pour analyser les anomalies, identifier leurs causes racines et préparer ultérieurement un cadrage correctif.

Tu dois examiner l'intégralité des composants concernés, leurs classes, leurs méthodes, leurs scripts, leurs contrats, leurs configurations, leurs interfaces graphiques, leurs interactions et leurs comportements réellement observés en runtime.

Le livrable principal et unique doit être :

`inventaire-technique-ods-phases-1-2.md`

Ce rapport doit être autonome, détaillé, structuré et exploitable sans accès direct au code source.

---

## 2. Contraintes impératives : inventaire uniquement

Cette mission est exclusivement une mission d'investigation, de compréhension et de documentation technique.

Tu ne dois effectuer aucune correction.

Il est strictement interdit de :

- Modifier le code source Java, Python, TypeScript, JavaScript, HTML, CSS ou SVG.
- Modifier les configurations de déploiement.
- Modifier les prompts, skills, agents, tasks ou contrats d'outils.
- Modifier `ai-harness-config` ou `ai-policies`.
- Régénérer les ressources signées.
- Modifier les signatures, manifestes ou empreintes.
- Modifier les bases SQLite ou H2 existantes.
- Modifier les configurations du fournisseur LLM.
- Activer des options de diagnostic supplémentaires.
- Modifier la configuration des logs.
- Désactiver ou contourner un contrôle de sécurité.
- Ajouter de nouvelles fonctionnalités.
- Introduire une refactorisation.
- Modifier les paramètres de l'environnement utilisateur.
- Effectuer un commit, push, merge, rebase, reset ou nettoyage destructif.
- Publier ou remplacer le VSIX installé.
- Arrêter ou redémarrer les processus actifs de l'utilisateur sans autorisation.
- Mettre en œuvre les pistes de correction du rapport d'audit précédent.

La seule écriture attendue est la production progressive du rapport d'inventaire dans un emplacement documentaire autorisé. Les éventuels fichiers temporaires nécessaires à l'analyse doivent rester dans un emplacement de travail autorisé, sans modifier les sources ni les données utilisateur.

Les observations runtime doivent privilégier les mécanismes non intrusifs et en lecture seule.

N'exécute pas de commande ou de test susceptible d'avoir des effets sur les services de production, les données persistantes ou les projets utilisateur.

Si un contrôle nécessite une action intrusive, documente précisément le contrôle à effectuer et classe-le comme non exécuté ou bloqué.

Respecte les restrictions du poste d'entreprise et les droits de l'utilisateur connecté. Ne demande aucune élévation de privilèges.

---

## 3. Exigence absolue de factualité et de non-hallucination

Tu dois décrire exclusivement ce qui existe réellement dans le code, les ressources, les configurations et les artefacts examinés.

Ne confonds jamais :

- Une fonctionnalité demandée dans un cahier des charges.
- Une fonctionnalité mentionnée dans un README.
- Une fonctionnalité présente dans le code.
- Une fonctionnalité réellement compilée.
- Une fonctionnalité présente dans le VSIX installé.
- Une fonctionnalité activée par la configuration runtime.
- Une fonctionnalité effectivement utilisée pendant une exécution réelle.
- Une fonctionnalité dont le fonctionnement correct est démontré.

La présence d'une classe ou d'une méthode ne prouve pas qu'elle est effectivement appelée.

La présence d'une propriété dans un fichier de configuration ne prouve pas que cette valeur est utilisée en runtime.

Un rapport historique ne constitue pas une preuve suffisante de l'implémentation actuelle.

Un test avec mocks ne constitue pas automatiquement une preuve de fonctionnement de bout en bout.

Pour chaque information importante, fournis :

1. Le fichier source concerné.
2. La classe, méthode ou fonction concernée.
3. Les numéros de lignes ou une plage de lignes.
4. Le commit ou la version examinée.
5. Le mécanisme de preuve.
6. Le niveau de certitude.
7. Les éventuelles limites de vérification.

Utilise les qualifications suivantes dans l'ensemble du rapport :

| Qualification | Signification |
|---|---|
| PROUVÉ_CODE | Comportement établi par lecture du code actuel |
| PROUVÉ_RUNTIME | Comportement directement observé en exécution |
| PROUVÉ_TEST | Comportement démontré par un test identifié |
| PROUVÉ_ARTEFACT | Présence vérifiée dans un artefact compilé |
| DOCUMENTÉ_SEULEMENT | Présent uniquement dans une documentation |
| DÉDUIT | Déduction technique argumentée mais non démontrée directement |
| HYPOTHÈSE | Explication possible restant à vérifier |
| NON_OBSERVÉ | Comportement non rencontré dans les traces examinées |
| NON_VÉRIFIABLE | Informations ou accès insuffisants |
| ABSENT | Absence établie après recherche suffisante |
| BLOQUÉ | Vérification empêchée par une contrainte identifiée |

Ne transforme jamais une hypothèse en fait.

Si une information est inconnue, écris explicitement « INCONNU » ou « NON VÉRIFIABLE » et explique pourquoi.

N'invente aucun nom de classe, aucune méthode, aucun endpoint, aucune propriété de configuration, aucun contrat JSON, aucune table SQLite, aucun résultat de test et aucune mesure de performance.

Les noms de composants mentionnés dans ce prompt sont des points d'investigation. Vérifie leur existence et leur appellation exacte dans le repository.

---

## 4. Référentiel documentaire à examiner

Recherche et examine, lorsqu'ils sont disponibles :

- Le prompt historique d'implémentation de la Phase 1, D01 à D05.
- Le prompt final d'implémentation de la Phase 2, D06 à D13.
- `audit-architecture-actuelle.md`.
- `audit-file-contracts.md`.
- `audit-phases-1-2.md`.
- `parcours-qualite-1112-soir.md`.
- Les rapports d'optimisation.
- Les rapports de validation.
- Les rapports de sécurité.
- Les rapports de qualification graphique.
- Les rapports de régénération des ressources signées.
- Les rapports de benchmark historiques.
- Les rapports d'analyse des logs.
- Les documentations techniques et spécifications du repository.

Identifie les versions, dates et commits associés à ces documents.

Distingue les faits historiques des faits encore valides sur le commit actuel.

Ces documents doivent uniquement guider l'investigation. Le code actuel et les preuves runtime restent les références pour décrire l'existant.

Ne réexécute pas les instructions d'implémentation contenues dans les anciens prompts.

Aucune nouvelle phase d'évolution fonctionnelle ou architecturale ne fait partie de cette mission.

---

## 5. Identification exacte de l'environnement étudié

Commence par relever l'identité technique complète de l'environnement.

Fournis notamment :

- Repository et modules présents.
- Branche Git active.
- Commit exact.
- État Git initial.
- Modifications locales existantes.
- Version du produit.
- Version du VSIX installé.
- Date de construction et d'installation du VSIX, si disponible.
- Mode de build DEBUG ou NORMAL.
- Version minimale de VS Code supportée.
- Version de VS Code utilisée.
- Système d'exploitation.
- Versions Java, JDK et JRE embarqué.
- Versions Maven, Node.js, npm et TypeScript.
- Version Python installée et version embarquée.
- Version exacte de Mistral Vibe utilisée par le bridge.
- Version Spring Boot et Spring Security.
- Version SQLite JDBC.
- Versions des bibliothèques structurantes.
- Fournisseur LLM et modèle réellement sélectionnés.
- Profils de déploiement actifs.
- Versions des bundles de configuration et des politiques actives.

Distingue systématiquement les quatre objets suivants :

1. Le code source actuel.
2. Le VSIX effectivement installé.
3. Les artefacts de build disponibles.
4. Les ressources signées réellement actives.

Compare ces objets à l'aide des informations de version, des dates, des empreintes et du contenu compilé lorsque cela est possible.

Ne conclus pas qu'un VSIX correspond au code source uniquement parce que son numéro de version est identique.

---

# PARTIE A — INVENTAIRE STATIQUE DE L'ARCHITECTURE

## 6. Architecture globale réellement implémentée

Reconstitue l'architecture complète du produit à partir du code actuel.

Identifie tous les composants applicatifs, notamment, lorsqu'ils existent :

- Extension VS Code.
- Extension Host.
- WebView.
- Moteur Java.
- Gateway Java Spring Boot.
- Module de contrats.
- Bridge Python.
- Runtime Mistral Vibe.
- Fournisseur ou proxy LLM.
- Base SQLite.
- Ancien mécanisme H2.
- Système de gouvernance.
- Ressources signées.
- Outils natifs.
- Outils MCP.
- Intégrations Sonar, Xray, SBOM et Git.
- Mécanismes de build et packaging.
- Autres composants effectivement découverts.

Pour chaque composant, documente :

| Information | Contenu attendu |
|---|---|
| Nom réel | Module et chemin exact |
| Responsabilité | Fonction réellement exercée |
| Technologie | Langage et framework |
| Point d'entrée | Classe, fonction ou script |
| Cycle de vie | Démarrage, fonctionnement et arrêt |
| Interfaces entrantes | API, IPC, événements ou appels |
| Interfaces sortantes | Communications vers les autres composants |
| Données manipulées | Types et structures |
| Persistance | Données enregistrées |
| Sécurité | Contrôles et autorisations |
| Dépendances | Modules et bibliothèques |
| Preuves | Fichiers, lignes et traces |

Produis plusieurs diagrammes Mermaid fondés sur l'implémentation réelle :

- Architecture globale.
- Architecture des processus runtime.
- Communications entre les composants.
- Architecture de persistance.
- Architecture de gouvernance.
- Architecture du harnais IA.
- Architecture des interfaces graphiques.
- Chaîne de build et packaging.

Les diagrammes doivent représenter les composants réellement présents. Ne représente pas un composant souhaité comme un composant existant.

---

## 7. Inventaire exhaustif du code Java

Analyse tous les modules Java du produit.

Identifie les modules Maven, leurs relations, leurs dépendances, leurs packages et leurs responsabilités.

Pour chaque module Java :

1. Liste tous les packages.
2. Liste toutes les classes, interfaces, records, enums et classes internes déclarées dans les sources.
3. Identifie les composants Spring.
4. Identifie les contrôleurs REST.
5. Identifie les services.
6. Identifie les composants de persistance.
7. Identifie les classes de sécurité.
8. Identifie les classes de configuration.
9. Identifie les DTO et contrats.
10. Identifie les classes utilitaires.
11. Identifie les exceptions.
12. Identifie les classes de tests correspondantes.

### 7.1. Fiche obligatoire pour chaque classe

Pour chaque classe, fournis :

- Nom pleinement qualifié.
- Chemin du fichier.
- Package.
- Module.
- Lignes de définition.
- Classe parente.
- Interfaces implémentées.
- Annotations significatives.
- Responsabilité réelle.
- Constructeurs.
- Dépendances injectées.
- Champs importants.
- État mutable.
- Méthodes publiques, protégées, privées et package-private.
- Relations avec les autres classes.
- Accès à SQLite ou H2.
- Appels réseau.
- Appels IPC.
- Effets de bord.
- Contrôles de sécurité.
- Mécanismes de concurrence.
- Tests associés.
- Utilisation runtime observée, si disponible.

### 7.2. Inventaire complet des méthodes Java

Pour chaque méthode déclarée dans chaque classe, y compris les méthodes privées et les surcharges, produis une ligne dans une fiche ou un tableau d'inventaire.

| Élément | Information obligatoire |
|---|---|
| Classe | Nom pleinement qualifié |
| Méthode | Nom exact |
| Signature | Paramètres et type de retour |
| Visibilité | Public, private, protected ou package |
| Localisation | Fichier et lignes |
| Description | Comportement réel |
| Appelants | Méthodes qui l'appellent, lorsque identifiables |
| Appels sortants | Méthodes et composants appelés |
| Entrées | Données reçues |
| Sorties | Données retournées |
| Effets de bord | Écriture, réseau, processus, persistance |
| Transactions | Frontières transactionnelles |
| Concurrence | Synchronisation, verrou, lease ou fencing |
| Exceptions | Exceptions déclarées ou effectivement propagées |
| Erreurs | Traitement et transformation des erreurs |
| Tests | Tests couvrant la méthode |
| Runtime | Preuve d'utilisation réelle |

Distingue les méthodes écrites explicitement des méthodes générées par Lombok, le compilateur ou un framework.

Ne présente pas une méthode comme inutilisée uniquement parce qu'aucun appel direct n'est trouvé : elle peut être invoquée par réflexion, annotation Spring ou mécanisme événementiel.

### 7.3. Composants Java à approfondir

Analyse particulièrement les mécanismes responsables :

- De l'orchestration LLM.
- De la préparation des requêtes.
- Des budgets de contexte.
- De la compaction.
- De la récupération des troncatures.
- Du registre de lecture.
- De la persistance.
- Des transactions.
- Des états de jobs.
- Du Smart Resume.
- Du Completion Guard.
- Du transport vers Vibe.
- Des événements SSE.
- Du polling.
- De la sécurité Spring.
- Du moniteur d'intégrité.
- De la gestion des erreurs.
- Des analyses Sonar et Xray.
- De l'exécution des processus.
- Des contrats de fichiers.
- De l'application des modifications.
- Des checkpoints et rollbacks.

Pour chaque mécanisme, reconstruis sa chaîne réelle d'appels.

Ne te limite pas aux classes historiquement citées dans les rapports précédents.

---

## 8. Inventaire exhaustif du code Python

Recherche tous les fichiers Python présents dans le repository, notamment les scripts applicatifs, scripts de build, scripts de test, scripts de déploiement et scripts du bridge.

Pour chaque fichier Python, documente :

- Chemin exact.
- Responsabilité.
- Point d'entrée.
- Conditions de lancement.
- Arguments CLI.
- Variables d'environnement lues.
- Imports.
- Dépendances internes et externes.
- Classes déclarées.
- Fonctions déclarées.
- Méthodes de chaque classe.
- Fonctions asynchrones.
- Threads, tâches et sous-processus.
- Protocoles utilisés.
- Entrées et sorties.
- Gestion des erreurs.
- Tests associés.
- Utilisation runtime observée.

Pour chaque fonction ou méthode Python, fournis :

| Élément | Description |
|---|---|
| Nom exact | Fonction ou méthode |
| Signature | Paramètres et valeurs par défaut |
| Type de retour | Déclaré ou comportement observé |
| Localisation | Fichier et lignes |
| Responsabilité | Description précise |
| Appelants | Origine de l'appel |
| Dépendances | Fonctions ou bibliothèques utilisées |
| Effets | Réseau, fichiers, processus, mémoire |
| Exceptions | Gestion des erreurs |
| Runtime | Preuves d'utilisation |

### 8.1. Analyse approfondie du bridge Python Vibe

Reconstitue le fonctionnement exact du bridge :

- Processus de démarrage.
- Initialisation du runtime Vibe.
- Mode persistant ou lancement par requête.
- Pool de processus éventuel.
- Gestion des connexions.
- Protocole Java/Python.
- Encodage et taille des messages.
- Gestion de stdin, stdout et stderr.
- Sérialisation et désérialisation JSON.
- Streaming.
- Détection de fin de réponse.
- Gestion des appels d'outils.
- Transformation des paramètres du modèle.
- Gestion des erreurs fournisseur.
- Gestion des retries.
- Timeouts.
- Annulation.
- Réutilisation des processus.
- Arrêt et redémarrage.
- Nettoyage des processus enfants.
- Détection d'une mort inattendue du bridge.
- Traduction des codes d'erreur.

Détermine si Vibe intervient uniquement comme couche de transport ou si certains mécanismes natifs de Vibe participent encore à l'orchestration, aux outils, à la compaction, aux retries ou à la gestion du contexte.

Fournis les preuves exactes.

---

## 9. Inventaire de l'extension VS Code

Analyse l'ensemble du code TypeScript et JavaScript de l'extension.

Identifie tous les fichiers, leurs responsabilités, leurs classes et leurs fonctions.

Pour chaque fichier important, documente :

- Chemin.
- Imports et dépendances.
- Classes et fonctions déclarées.
- Points d'entrée.
- Événements écoutés.
- Messages envoyés.
- Messages reçus.
- Commandes VS Code enregistrées.
- États conservés.
- Appels vers la Gateway.
- Appels vers le moteur Java.
- Mécanismes de persistance locale.
- Gestion des erreurs.
- Tests associés.

Analyse le manifeste `package.json` de l'extension :

- Activation events.
- Commandes.
- Contributions.
- Views.
- Configuration.
- Permissions et capacités déclarées.
- Scripts de build.
- Version minimale de VS Code.
- Dépendances.
- Ressources embarquées.

Reconstitue le cycle de vie de l'extension, depuis son activation jusqu'à sa désactivation.

Identifie précisément les responsables du lancement et de l'arrêt de la Gateway, du moteur Java et des autres processus.

---

## 10. Inventaire complet des interfaces graphiques

Cartographie toutes les interfaces réellement implémentées, sans supposer que leur nombre correspond aux anciens rapports.

Pour chaque onglet, panneau et vue :

- Nom visible.
- Identifiant technique.
- Fichier responsable.
- Template HTML.
- Scripts JavaScript ou TypeScript.
- Fichiers CSS.
- Ressources SVG.
- Composant de présentation.
- Contrôleur.
- État graphique.
- Boutons disponibles.
- Événements.
- Messages WebView/Extension Host.
- Actions métier.
- Endpoints et outils utilisés.
- Conditions d'activation.
- Comportement pendant une exécution.
- Comportement en cas d'erreur.
- Comportement après annulation.
- Comportement après reprise ou rechargement.

Analyse notamment, lorsqu'ils existent :

- Chat IA.
- Starter ou générateur de projets.
- Qualité.
- Sécurité.
- Git.
- Plan d'exécution épinglé.
- Animations adaptatives.
- Streaming.
- Affichage des messages.
- Affichage des appels d'outils.
- Affichage des résultats d'outils.
- Sélection des modèles.
- Sélection des modes.
- Autorisations ponctuelles.
- Autorisations de session.
- Révocation des autorisations.
- Revue des fichiers.
- Diff global.
- Diff individuel.
- Diff unifié.
- Diff côte à côte.
- Acceptation et rejet.
- Revue incrémentale.
- Historique des lots.
- Diff cumulé.
- Progression.
- Annulation.
- Reprise.

Pour chaque bouton ou action significative, reconstruis la chaîne suivante :

Utilisateur → élément graphique → événement → message WebView → contrôleur TypeScript → appel Gateway ou moteur Java → résultat → mise à jour graphique.

Vérifie si les interfaces sont réellement activées et utilisées, ou simplement présentes dans des fichiers sources.

Si l'environnement le permet, observe les interfaces réelles sans modifier les données utilisateur. Distingue les observations dans une véritable instance VS Code des tests Playwright ou des maquettes.

---

# PARTIE B — CONTRATS, CONFIGURATION ET GOUVERNANCE

## 11. Inventaire complet des APIs de la Gateway

Identifie tous les endpoints REST et SSE réellement déclarés.

Pour chaque endpoint, fournis :

| Information | Contenu |
|---|---|
| Méthode HTTP | GET, POST, DELETE, etc. |
| Route | Chemin exact |
| Contrôleur | Classe |
| Méthode Java | Signature et lignes |
| Authentification | Mécanisme applicable |
| Autorisation | Contrôle réellement effectué |
| Headers | Headers requis, sans valeurs secrètes |
| Paramètres | Path, query et body |
| Requête | Contrat JSON complet |
| Réponse | Contrat JSON complet |
| Erreurs | Codes HTTP et erreurs métier |
| Persistance | Tables et opérations concernées |
| Effets | Traitements déclenchés |
| Idempotence | Mécanisme réel |
| Appelants | Extension ou autre composant |
| Tests | Références |
| Runtime | Utilisation observée |

Reconstitue particulièrement les contrats des sessions, conversations, jobs, tours LLM, résultats d'outils, événements, annulations, reprises, analyses et validations.

Analyse tous les chemins de traitement des réponses HTTP non-2xx.

Détermine comment les exceptions Java deviennent des réponses HTTP, puis des messages utilisateur.

Vérifie la propagation des identifiants de corrélation entre les composants.

---

## 12. Inventaire des communications IPC

Identifie tous les protocoles de communication entre :

- Extension et moteur Java.
- Extension et Gateway.
- Gateway et bridge Python.
- Bridge Python et Vibe.
- Vibe et backend LLM.
- WebView et Extension Host.
- Harnais et serveurs MCP.

Pour chaque protocole, documente :

- Transport.
- Format.
- Encodage.
- Schémas.
- Identifiants de requête.
- Corrélation des réponses.
- Taille maximale.
- Timeouts.
- Gestion des flux.
- Concurrence.
- Ordonnancement.
- Streaming.
- Gestion des erreurs.
- Annulation.
- Reprise.
- Déduplication.
- Sécurité.
- Tests associés.

Fournis des exemples JSON anonymisés conformes aux contrats réellement implémentés.

Ne construis pas d'exemple à partir d'un contrat supposé.

---

## 13. Inventaire des fichiers de configuration et de gateway.env

Recherche tous les fichiers de configuration, notamment :

- `gateway.env`.
- Les variantes et templates de `gateway.env`.
- `deployment.json`.
- `application.yml`.
- `application.properties`.
- Profils Spring.
- Configurations de build.
- Configurations Maven.
- Configurations npm.
- Configurations Python.
- Paramètres VS Code.
- Manifestes de déploiement.
- Configurations des fournisseurs LLM.
- Configurations du bridge Vibe.
- Configurations des quotas.
- Configurations de persistance.
- Configurations de sécurité.
- Configurations de journalisation.
- Paramètres DEBUG et NORMAL.
- Toute configuration supplémentaire découverte.

### 13.1. Inventaire de gateway.env

Pour chaque fichier `gateway.env` découvert, identifie :

- Son chemin.
- Son rôle réel.
- Le composant qui le produit.
- Le composant qui le lit.
- Son utilisation au build.
- Son utilisation au packaging.
- Son utilisation à l'installation.
- Son utilisation au runtime.
- Les mécanismes de substitution des variables.
- Les valeurs par défaut.
- Les valeurs obligatoires.
- Les contrôles de validité.
- Les profils concernés.
- Les fichiers générés à partir de son contenu.

Établis la liste exhaustive des variables nécessaires au build et au démarrage réel.

Pour chaque variable :

| Information | Description |
|---|---|
| Nom exact | Nom dans la configuration |
| Type | Chaîne, booléen, entier, URI, etc. |
| Obligatoire | Build, runtime ou conditionnelle |
| Valeur par défaut | Si non sensible |
| Source | Fichier ou mécanisme de définition |
| Lecteur | Classe, méthode ou script |
| Priorité | Place dans la résolution de configuration |
| Valeur effective | Uniquement si non sensible et autorisée |
| Effet | Fonctionnalité influencée |
| Validation | Contrôles et erreurs |
| Preuve | Code et runtime |

Ne divulgue aucune valeur de mot de passe, token, credential, clé privée ou secret.

Pour les variables sensibles, indique uniquement leur nom, leur rôle, leur provenance et leur présence ou absence, avec une valeur masquée.

Ne modifie aucun secret et ne transforme pas cette investigation en chantier de correction de la gestion des secrets.

### 13.2. Résolution effective de la configuration

Reconstitue l'ordre réel de priorité entre :

- Paramètres de build.
- Ressources signées.
- Politiques.
- Variables d'environnement.
- `gateway.env`.
- `deployment.json`.
- Propriétés Spring.
- Valeurs par défaut du code.
- Paramètres du modèle.
- Paramètres de la tâche.
- Paramètres utilisateur.
- Overrides autorisés.

Ne suppose pas un ordre théorique : identifie celui effectivement implémenté.

Produis une matrice des contradictions entre :

1. Valeur documentée.
2. Valeur définie dans le code.
3. Valeur administrée.
4. Valeur présente dans l'artefact.
5. Valeur effective au runtime.
6. Valeur réellement transmise au backend.

Approfondis particulièrement les plafonds de sortie, les paramètres de raisonnement, les budgets de contexte, les timeouts, la compaction et les paramètres de streaming.

---

## 14. Inventaire de ai-harness-config et ai-policies

Examine les ressources réellement disponibles et celles effectivement chargées.

Distingue les ressources sources, les ressources générées, les bundles signés, les caches et les versions actives.

Pour `ai-harness-config`, recense :

- System prompts.
- Instructions globales.
- Instructions spécifiques aux technologies.
- Prompts spécialisés.
- Skills.
- Agents.
- Tasks.
- Contrats d'outils natifs.
- Schémas JSON.
- Catalogues de modèles.
- Budgets.
- Paramètres de contexte.
- Paramètres de compaction.
- Paramètres de récupération.
- Instructions de complétion.
- Manifestes et métadonnées.

Pour `ai-policies`, recense :

- Politiques projet.
- Politiques utilisateur.
- Modes autorisés.
- Actions autorisées.
- Outils autorisés.
- Modèles autorisés.
- Quotas et budgets.
- Restrictions.
- Autorisations.
- Conditions AutoApply.
- Compatibilités.
- Signatures et manifestes.

Pour chaque ressource, indique :

- Nom.
- Chemin.
- Version.
- Empreinte lorsque sa communication est autorisée.
- Description.
- Composant consommateur.
- Méthode de chargement.
- Conditions d'activation.
- Conditions d'invalidation.
- Contrôle d'intégrité.
- Utilisation runtime.
- Éventuelle divergence entre les ressources et le code.

Reconstitue la chaîne réelle de chargement, de vérification cryptographique, de sélection et d'injection dans les requêtes LLM.

Ne régénère aucun bundle et ne modifie aucune politique.

---

# PARTIE C — INVENTAIRE DES OUTILS ET DU HARNAIS IA

## 15. Inventaire exhaustif des outils natifs

Identifie tous les outils natifs réellement exposés au modèle.

Ne te limite pas aux outils historiques suivants, dont l'existence et les noms doivent être vérifiés :

- `workspace_list`
- `files_read`
- `search_text`
- `project_inspect`
- `project_instructions`
- `changes_propose`
- `plan_update`
- `process_start`
- `ide_diagnostics`
- `ide_symbols`
- `correction_explain`

Pour chaque outil découvert, produis une fiche technique complète.

### 15.1. Contrat exposé au LLM

Recopie fidèlement le schéma JSON effectivement présenté au modèle, sous réserve de confidentialité.

Le schéma doit contenir :

- Nom exact.
- Description.
- Propriétés.
- Types.
- Champs obligatoires.
- Champs facultatifs.
- Valeurs autorisées.
- Valeurs par défaut.
- Contraintes de taille.
- Contraintes de format.
- Conditions de validation.
- Paramètres conditionnels.
- Gestion des propriétés supplémentaires.
- Contrats historiques encore acceptés.

Distingue le schéma source, le schéma signé et le schéma réellement transmis au fournisseur.

### 15.2. Contrat d'exécution

Pour chaque outil :

- Modes d'exécution autorisés.
- Tâches autorisées.
- Agents autorisés.
- Permissions nécessaires.
- Approbation nécessaire.
- Composant responsable.
- Méthode Java ou fonction TypeScript/Python appelée.
- Contrat intermédiaire.
- Normalisation des arguments.
- Contrat IPC.
- Contrat de retour.
- Codes d'erreur.
- Timeouts.
- Retries.
- Persistance.
- Idempotence.
- Effets de bord.
- Conditions d'annulation.
- Conditions de reprise.

Reconstitue la chaîne d'exécution complète depuis l'appel LLM jusqu'au résultat retourné au modèle.

### 15.3. Contrats de gestion des fichiers

Approfondis les outils de lecture et de modification.

Documente précisément :

- Lecture complète.
- Lecture partielle.
- Offset et limit.
- Limites de caractères et de lignes.
- Gestion des contenus tronqués.
- SHA-256.
- `readRef`.
- `baseHash`.
- `MISSING`.
- Création.
- Modification ciblée.
- Remplacement.
- Suppression.
- Contrats CREATE, EDIT, REPLACE et DELETE.
- Correspondance des blocs oldText/newText ou mécanisme équivalent.
- Détection des correspondances ambiguës.
- Normalisation vers le moteur Java.
- Gestion des références obsolètes.
- `planHash`.
- Approbation.
- Sélection partielle.
- Application atomique.
- Checkpoint.
- Rollback.
- Gestion des changements concurrents.

Indique exactement où chaque contrôle est effectué.

Vérifie la cohérence entre le contrat exposé au LLM, les prompts, la Gateway, l'extension et le moteur.

Identifie les anciennes représentations qui sont encore acceptées, ainsi que les incompatibilités éventuelles.

---

## 16. Inventaire des outils MCP

Identifie le mécanisme MCP réellement implémenté.

Documente :

- Découverte des serveurs.
- Configuration des serveurs.
- Initialisation.
- Découverte des outils.
- Transport.
- Schémas.
- Permissions.
- Sélection des outils.
- Appels.
- Résultats.
- Timeouts.
- Gestion des erreurs.
- Annulation.
- Sessions.
- Persistance éventuelle.
- Isolation.
- Différences par rapport aux outils natifs.

Distingue les outils MCP effectivement disponibles des outils uniquement déclarés.

Identifie les appels MCP observés dans les logs examinés.

Ne modifie ni les serveurs ni leurs configurations.

---

## 17. Inventaire du cycle de vie complet d'un traitement IA

Reconstitue le déroulement exact d'une demande utilisateur.

Le diagramme doit partir de la saisie utilisateur et aller jusqu'à la terminaison fonctionnelle du traitement.

Identifie, dans l'ordre réel :

1. Réception de la demande.
2. Sélection du modèle.
3. Sélection du mode.
4. Sélection de la tâche.
5. Sélection de l'agent.
6. Vérification des autorisations.
7. Chargement des politiques.
8. Chargement des instructions.
9. Construction du contexte.
10. Construction des contrats d'outils.
11. Calcul du budget.
12. Création de la session ou du job.
13. Persistance.
14. Appel du bridge.
15. Appel du backend LLM.
16. Réception du streaming.
17. Traitement de la réponse.
18. Détection des appels d'outils.
19. Exécution des outils.
20. Persistance des résultats.
21. Construction du tour suivant.
22. Mise à jour du plan.
23. Approbation des modifications.
24. Application.
25. Validation.
26. Continuation.
27. Terminaison.
28. Archivage.
29. Retour du résultat utilisateur.

Corrige cette séquence documentaire si le code réel fonctionne autrement.

Pour chaque étape, fournis les classes, méthodes, fonctions, contrats, états et données impliqués.

---

## 18. Construction réelle des requêtes LLM

Identifie précisément comment une requête LLM est construite.

Documente la composition et l'ordre des messages :

- System prompt.
- Instructions de gouvernance.
- Instructions globales.
- Prompts spécialisés.
- Skills.
- Agents.
- Tasks.
- Demande utilisateur.
- Contexte du projet.
- Historique.
- Résultats d'outils.
- Plan d'exécution.
- Résumé de compaction.
- Instructions de continuation.
- Schémas des outils.
- Données supplémentaires.

Indique quelles informations sont injectées au premier tour, puis aux tours suivants.

Identifie les données systématiquement renvoyées au modèle.

Identifie les éléments réutilisés grâce au cache, à la persistance ou à la compaction.

Reconstitue le traitement exact des paramètres suivants lorsqu'ils existent :

- Model.
- Temperature.
- Top-p.
- Max tokens.
- Max output tokens.
- Max completion tokens.
- Context window.
- Thinking.
- Reasoning effort.
- Reasoning budget.
- Stream.
- Tool choice.
- Parallel tool calls.
- Stop sequences.
- Timeout.
- Retry.

Pour chaque paramètre, trace sa chaîne complète :

Configuration administrée → Gateway → contrat Java/Python → bridge Vibe → backend LLM.

Distingue les paramètres simplement journalisés, les paramètres sérialisés et ceux dont la transmission effective est prouvée.

---

## 19. Raisonnement, budgets, tokens et troncatures

Analyse en profondeur les mécanismes actuels de D07, D08, D09 et D10.

Identifie :

- Calcul du budget global.
- Calcul du budget par tour.
- Calcul du plafond de sortie.
- Marge de contexte.
- Limite effective imposée par le modèle.
- Limite imposée par la politique.
- Limite imposée par le déploiement.
- Adaptation selon la tâche.
- Décompte des tokens d'entrée.
- Décompte des tokens de sortie.
- Décompte des tokens mis en cache.
- Décompte des tokens de raisonnement.
- Détection de `finish_reason=length`.
- Traitement d'une réponse sans contenu utile.
- Traitement d'un appel d'outil tronqué.
- Récupération des appels complets.
- Régénération des appels incomplets.
- Gestion des continuations.
- Limitation du nombre de tentatives.
- Détection des boucles.
- Critères de terminaison.
- Génération incrémentale.
- Application par lots.
- Prévention des doubles effets.

Fournis les formules exactes et les valeurs effectives identifiables.

Vérifie les anomalies historiques liées aux valeurs 16 384 et 81 920 tokens, ainsi qu'au paramètre `thinking=off`, sans supposer qu'elles sont encore présentes.

Détermine si le raisonnement est inclus dans le budget de sortie selon les métriques effectivement renvoyées par le fournisseur.

Ne déduis pas automatiquement qu'un paramètre est ignoré par le backend uniquement parce que la Gateway annonce sa configuration.

La cause peut se situer dans la propagation, la traduction du paramètre, la configuration du proxy ou les capacités du modèle. Distingue ces possibilités selon les preuves.

---

## 20. Gestion du contexte, cache et anti-relecture

Reconstitue précisément :

- La construction initiale du contexte.
- La fenêtre récente.
- Le stockage de l'historique original.
- La réutilisation des lectures.
- Le registre de références.
- Les conditions de relecture.
- La détection des fichiers modifiés.
- La compaction préventive.
- La compaction déclenchée par le budget.
- La production des résumés.
- La validation des résumés.
- La conservation des preuves de lecture.
- Les informations perdues ou conservées.
- Le cache fournisseur.
- Le cache local.
- Le préfixe stable.
- La détection des boucles persistantes.
- La reprise après interruption.

Fournis les formules, seuils, paramètres, méthodes et décisions réellement observées.

Identifie les situations où un fichier est relu inutilement, celles où une relecture est légitime et celles où le contenu précédent est encore disponible.

---

## 21. Orchestration, plan et Completion Guard

Analyse la manière dont le harnais décide de poursuivre ou terminer une tâche.

Identifie :

- États du plan.
- Identifiants des étapes.
- Persistance du plan.
- Mise à jour dynamique.
- Obligations restantes.
- Critères de complétion.
- Détection des tâches incomplètes.
- Continuités automatiques.
- Validation intermédiaire.
- Validation finale.
- Nombre maximal de tours.
- Nombre maximal de continuations.
- Budgets.
- Détection d'absence de progression.
- Gestion des refus utilisateur.
- Gestion des annulations.
- Gestion des erreurs récupérables.
- Gestion des erreurs non récupérables.
- Critères d'échec.
- Critères de succès.

Distingue la fin d'un appel LLM, la fin d'un tour, la fin d'un job IA et la réussite réelle du parcours fonctionnel.

Documente la manière dont ces états sont représentés dans l'interface et dans SQLite.

---

# PARTIE D — INVENTAIRE DE LA PERSISTANCE SQLITE

## 22. Architecture réelle de la persistance

Analyse intégralement le mécanisme de persistance actuel.

Identifie :

- Driver JDBC.
- Version SQLite.
- URL JDBC.
- Mode WAL.
- Paramètre synchronous.
- Busy timeout.
- Mode transactionnel.
- Pool de connexions.
- Paramètres de concurrence.
- Configuration Flyway.
- Migrations disponibles.
- Migration H2 vers SQLite.
- Sauvegardes.
- Checkpoints.
- Snapshots.
- Chiffrement AES-GCM.
- Isolation.
- Emplacement réel des bases.
- Règles de construction des chemins.
- Identité utilisée pour distinguer les workspaces.
- Cycle de vie de la base.

Détermine si SQLite est réellement actif dans le VSIX installé et dans les différents artefacts disponibles.

Ne confonds pas la présence du driver SQLite avec son activation effective.

---

## 23. Inventaire exhaustif des tables SQLite

Inspecte les scripts de migration, les modèles Java, les requêtes SQL et, lorsque cela est autorisé, le schéma de la base active en lecture seule.

Pour chaque table, documente :

- Nom exact.
- Rôle.
- Colonnes.
- Types.
- Valeurs par défaut.
- Clés primaires.
- Clés étrangères.
- Contraintes.
- Index.
- Contraintes d'unicité.
- Relations.
- Données chiffrées.
- Conditions de création.
- Conditions de mise à jour.
- Conditions de suppression.
- Politique de conservation.
- Classes responsables.
- Méthodes de lecture.
- Méthodes d'écriture.
- Transactions associées.
- Évolution dans les migrations.

Produis un diagramme relationnel Mermaid.

Les données réelles potentiellement sensibles ne doivent pas apparaître dans le rapport.

---

## 24. Cartographie complète des interactions Java/SQLite

Pour chaque méthode Java qui accède à la base :

- Identifie la requête SQL ou le mécanisme d'accès utilisé.
- Identifie les tables concernées.
- Précise si l'opération est en lecture ou écriture.
- Précise les paramètres.
- Précise la transaction.
- Identifie les conditions de verrouillage.
- Identifie les conditions de concurrence.
- Identifie les commits et rollbacks.
- Identifie les mécanismes d'idempotence.
- Identifie les leases et fencing tokens.
- Identifie les exceptions.
- Identifie le comportement après interruption.

Reconstitue les transactions suivantes lorsqu'elles existent :

- Création d'une session.
- Création d'un job.
- Changement d'état d'un job.
- Persistance d'une réponse LLM.
- Persistance d'un appel d'outil.
- Persistance d'un résultat d'outil.
- Enregistrement d'une lecture.
- Mise à jour du registre de lecture.
- Enregistrement d'un plan.
- Enregistrement d'une décision utilisateur.
- Checkpoint.
- Snapshot.
- Consommation des budgets.
- Compaction.
- Reprise d'un job.
- Terminaison.
- Migration.

Identifie les opérations effectuées dans une seule transaction et celles effectuées dans des transactions distinctes.

Ne déclare pas une opération atomique sans preuve du mécanisme transactionnel réel.

---

## 25. Observation en lecture seule des bases existantes

Si les autorisations le permettent, examine les bases SQLite déjà présentes en lecture seule.

Utilise un mécanisme d'ouverture read-only adapté à SQLite et compatible avec la consultation d'une base active en WAL.

Ne réalise aucune écriture, checkpoint forcé, opération de maintenance ou fusion de bases.

Relève uniquement les informations autorisées et nécessaires :

- Taille des bases.
- Présence des fichiers WAL et SHM.
- Nombre d'enregistrements par table pertinente.
- États des jobs.
- Sessions actives.
- Sessions suspendues.
- Jobs en attente.
- Jobs terminés.
- Jobs échoués.
- Jobs expirés.
- Enregistrements de réponses LLM.
- Résultats d'outils.
- Événements de progression.
- Watermarks des ressources signées.
- État des migrations.

Recherche l'existence de plusieurs bases associées à un même workspace.

Reconstitue la méthode exacte de calcul de l'identité de stockage à partir des profils, projets, URI, chemins et autres paramètres.

Détermine si différentes représentations du même chemin peuvent produire des bases différentes.

Documente les cas observés, sans déplacer ni fusionner les données.

Ne considère pas une base inaccessible depuis l'interface comme une base détruite.

---

# PARTIE E — INVENTAIRE DES PARCOURS MÉTIER

## 26. Cartographie des workflows réellement implémentés

Identifie tous les parcours existants dans les différents onglets.

Pour chaque parcours, documente :

- Point de déclenchement utilisateur.
- Mode.
- Agent.
- Task.
- Prompt.
- Outils autorisés.
- Autorisations requises.
- Orchestrateur.
- Méthodes responsables.
- Endpoints appelés.
- États du job.
- Gestion du plan.
- Application des modifications.
- Validation.
- Critères de réussite.
- Gestion des erreurs.
- Gestion des retries.
- Reprise.
- Résultat affiché.

Approfondis notamment :

- Chat QUESTION.
- Chat MODIFICATION.
- Chat AGENT.
- Génération d'applications.
- Correction d'anomalies Sonar.
- Amélioration de couverture.
- Analyse et remédiation Sécurité.
- Génération SBOM.
- Analyse Xray.
- Validation locale.
- Opérations Git.
- Résolution de conflits.
- Changelog.
- Release notes.
- Tous les autres parcours réellement présents.

Compare les parcours Qualité et Sécurité.

Identifie les composants réellement mutualisés et les différences métier.

Détermine les parcours AutoApply et les parcours nécessitant une revue utilisateur.

Ne déduis pas qu'une fonctionnalité disponible dans Qualité est automatiquement disponible dans Sécurité.

---

# PARTIE F — ANALYSE RUNTIME ET JOURNAUX DU JOUR

## 27. Périmètre temporel

Analyse prioritairement les journaux du 14 décembre 2026, journée correspondant à la demande initiale, ainsi que les journaux de la journée réelle d'exécution de cet inventaire si elle est différente.

Pour chaque fenêtre d'observation, indique :

- Date.
- Heure de début.
- Heure de fin.
- Fuseau horaire.
- Équivalent UTC.
- Sources examinées.
- Parties manquantes.
- Rotations éventuelles.
- Interruptions de journalisation.
- État du produit pendant l'observation.

Ne mélange pas les événements UTC et les événements en heure locale.

Ne présente pas une fenêtre partielle comme une journée intégralement observée.

---

## 28. Inventaire des sources runtime

Recherche les sources d'observation réellement disponibles, notamment :

- `ods-extension.log`.
- `vibe-trace.log`.
- Journaux Gateway.
- Journaux du moteur Java.
- Sorties du bridge Python.
- Journaux de démarrage.
- Journaux de l'Extension Host.
- Éventuels journaux rotatifs.
- Données SQLite.
- Rapports Sonar.
- Rapports Xray.
- Résultats des compilations.
- Résultats de tests.
- États des processus.
- Ports locaux utilisés.
- Événements SSE.
- Réponses HTTP.
- Événements de progression.

Pour chaque source, indique :

- Emplacement anonymisé.
- Composant producteur.
- Format.
- Niveau de détail.
- Mode de build concerné.
- Conditions d'activation.
- Politique de rotation.
- Période disponible.
- Limites de fiabilité.

Ne reproduis pas les valeurs de secrets, credentials, tokens, données d'authentification ou contenus sensibles présents dans les journaux.

N'active pas DEBUG et ne modifie pas les logs existants.

---

## 29. Inventaire des processus runtime

Identifie les processus réellement lancés par l'extension.

Pour chaque processus, relève si accessible :

- Type de processus.
- Exécutable.
- Composant responsable.
- PID.
- PID parent.
- Heure de démarrage.
- Port d'écoute.
- Durée de vie.
- Mode DEBUG ou NORMAL.
- Répertoire de travail anonymisé.
- Configuration associée.
- Processus enfants.
- Consommation mémoire.
- Consommation CPU.
- État actuel.

Vérifie la présence de plusieurs instances Gateway, de moteurs Java dupliqués, de bridges Python multiples ou de processus potentiellement orphelins.

Distingue un pool de processus intentionnel d'un processus réellement orphelin.

Ne termine aucun processus pendant l'inventaire.

Reconstitue les mécanismes existants de lancement, réutilisation, arrêt, redémarrage et nettoyage.

---

## 30. Analyse chronologique de tous les traitements observés

Reconstitue la chronologie de tous les jobs identifiables dans les logs du jour.

Pour chaque job :

- Identifiant anonymisé mais stable.
- Type de traitement.
- Projet.
- Mode.
- Task.
- Agent.
- Modèle.
- Heure de début.
- Heure de fin.
- Durée totale.
- Nombre de tours.
- Nombre d'appels LLM.
- Nombre d'appels d'outils.
- Nombre d'appels d'outils réussis.
- Nombre d'appels d'outils échoués.
- Nombre de continuations.
- Nombre de troncatures.
- Nombre de compactions.
- Nombre de retries.
- Nombre de reprises.
- États successifs.
- Résultat final.
- Erreur finale éventuelle.
- Validation réellement effectuée.
- Effets réellement produits.
- Intervention utilisateur nécessaire.

Pour chaque job significatif, construis une chronologie détaillée :

| Heure | Composant | Événement | Identifiant corrélé | État précédent | État suivant | Durée | Preuve |
|---|---|---|---|---|---|---|---|

Identifie les jobs réussis, échoués, suspendus, expirés, annulés ou bloqués en attente.

Ne considère pas un job `SUCCEEDED` comme une preuve automatique de réussite métier.

---

## 31. Analyse runtime de l'utilisation des outils natifs

À partir des logs du jour et des données persistantes accessibles, établis une statistique exhaustive des appels d'outils observés.

Pour chaque outil :

| Métrique | Description |
|---|---|
| Nombre d'appels | Nombre de demandes réellement observées |
| Exécutions effectives | Nombre d'exécutions prouvées |
| Succès | Nombre de résultats réussis |
| Échecs | Nombre de résultats échoués |
| Refus | Nombre de refus |
| Durée moyenne | Si calculable |
| Durée médiane | Si calculable |
| Durée maximale | Si calculable |
| Taille des arguments | Si observable |
| Taille des résultats | Si observable |
| Résultats tronqués | Nombre observé |
| Répétitions | Appels identiques ou similaires |
| Retries | Nouvelles tentatives |
| Appels incomplets | Troncatures détectées |
| Persistance | Résultats effectivement enregistrés |
| Retour au LLM | Résultats effectivement réinjectés |

Analyse particulièrement :

- Les lectures répétitives de fichiers.
- Les lectures complètes évitables.
- Les lectures partielles.
- Les recherches redondantes.
- Les appels `changes_propose`.
- Les arguments volumineux.
- Les appels tronqués.
- Les propositions rejetées.
- Les fichiers réellement modifiés.
- Les appels `plan_update`.
- Les appels de validation.
- Les commandes exécutées.
- Les résultats d'outils non persistés.
- Les résultats reçus mais non traités.
- Les appels dont le retour au LLM n'est pas démontré.

Pour les répétitions, distingue les relectures légitimes dues à un changement de fichier des relectures inutiles.

Ne déduis pas une double exécution à partir de deux lignes de logs si elles correspondent à deux couches journalisant le même événement.

---

## 32. Analyse des appels LLM et des performances

Pour chaque appel LLM identifiable, relève :

- Job associé.
- Numéro du tour.
- Identifiant de requête.
- Modèle réel.
- Fournisseur.
- Paramètres effectivement observables.
- Heure d'envoi.
- Heure de première réponse.
- Temps jusqu'au premier token.
- Heure de fin.
- Durée.
- Tokens d'entrée.
- Tokens de sortie.
- Tokens mis en cache.
- Tokens de raisonnement si exposés.
- Plafond effectif.
- Finish reason.
- Présence de contenu utile.
- Nombre d'appels d'outils.
- Troncature.
- Retry.
- Continuation.
- Erreur.

Produis des statistiques consolidées par job, modèle et type de tâche.

Analyse :

- Latence du fournisseur.
- Latence du bridge.
- Temps de préparation du contexte.
- Temps de persistance.
- Temps des appels IPC.
- Temps d'exécution des outils.
- Temps de validation.
- Temps d'attente utilisateur.
- Temps consacré aux continuations.
- Temps perdu lors des erreurs.
- Temps de reconnexion.
- Temps de récupération.

Identifie les appels consommant beaucoup de tokens sans production utile.

Identifie les tours répétitifs et les générations inutilisables.

Ne comptabilise pas deux fois les cached input tokens.

Ne compte pas les tokens de raisonnement en supplément s'ils sont déjà inclus dans les tokens de complétion.

Lorsque la sémantique du fournisseur est inconnue, conserve les compteurs bruts autorisés et indique la limite d'interprétation.

Calcule uniquement les métriques disposant de données suffisantes.

---

## 33. Analyse SSE, polling et synchronisation des états

Reconstitue le fonctionnement réellement implémenté de :

- Connexion SSE.
- Authentification SSE.
- Spring Security.
- Dispatch ASYNC.
- Émission des événements.
- Abonnement.
- Reconnexion.
- Timeout.
- Heartbeats éventuels.
- Gestion des erreurs.
- Polling de secours.
- Polling adaptatif.
- Arrêt du polling.
- Déduplication.
- Ordonnancement.
- Mise à jour des états.
- Gestion des états terminaux.

À partir des logs, identifie :

- Nombre d'erreurs SSE.
- Types d'exceptions.
- Fréquence des erreurs.
- Jobs concernés.
- Conditions d'apparition.
- Réponses déjà committed.
- Polling compensatoire.
- Divergences d'état entre Gateway et extension.
- États affichés incorrectement.
- Reconnexions inutiles.
- Requêtes de polling potentiellement excessives.

Détermine les classes et méthodes responsables de ces comportements.

Analyse les configurations Spring Security réellement utilisées, sans proposer ni appliquer de désactivation des protections.

---

## 34. Analyse du moniteur d'intégrité et du cycle de vie des sessions

Identifie le mécanisme réel de surveillance de l'intégrité.

Documente :

- Ressources surveillées.
- Fréquence.
- Événements déclencheurs.
- Vérification des empreintes.
- Conditions de suspension.
- Conditions de réactivation.
- Délais d'attente.
- Gestion des écritures concurrentes.
- Interactions avec la Gateway.
- Interactions avec SQLite.
- Interactions avec les jobs actifs.

À partir des logs du jour, relève les transitions `SESSION_SUSPENDED` ou leurs équivalents réels.

Détermine, lorsque les preuves le permettent, si les suspensions sont liées à une vérification d'intégrité, à une modification réelle des ressources, à des écritures normales ou à un autre événement.

Distingue les suspensions périodiques prévues des suspensions réellement problématiques.

---

## 35. Analyse des anomalies runtime connues et nouvelles

Recherche et approfondis les anomalies du dernier rapport d'audit, en priorité celles affectant les performances et la complétion des traitements.

### 35.1. Raisonnement et plafond de sortie

- AUD-FONC-01.
- AUD-PERF-01.
- `thinking=off`.
- Plafond de sortie à 16 384 tokens.
- Plafond signé de 81 920 tokens.
- Réponses sans contenu utile.
- Troncatures répétées.
- Continuations inefficaces.

Vérifie leur présence actuelle, les paramètres réellement propagés et les composants concernés.

### 35.2. Erreurs HTTP et blocages

- AUD-ERR-01.
- `INTERNAL_ERROR`.
- HTTP 500.
- POST `/tool-results`.
- POST `/turns`.
- Jobs restant `WAITING_APPROVAL`.
- Résultats d'outils non persistés.
- Réponses HTTP non journalisées.
- Reprises manuelles.

Reconstitue le traitement exact côté serveur et côté extension.

Identifie les exceptions lorsqu'elles sont disponibles.

Ne présume pas que SQLite est la cause de ces erreurs uniquement parce qu'elles sont apparues après son activation.

### 35.3. Bridge Vibe

- AUD-DEP-01.
- `DEPENDENCY_UNAVAILABLE`.
- `VIBE_REQUEST_FAILED`.
- Arrêts inattendus.
- Codes de sortie.
- Réponses manquantes.
- Gestion de stdout et stderr.
- Reprise après interruption.

Distingue une erreur fournisseur, une erreur réseau, une erreur du bridge et une erreur de traduction du code métier.

### 35.4. Persistance et cycle de vie

- AUD-DUR-01.
- AUD-PROC-01.
- AUD-UX-01.
- Fragmentation SQLite.
- Bases multiples pour un même workspace.
- Gateway orpheline.
- Rechargement de l'extension.
- Migration H2/SQLite.
- `MIGRATION_PENDING`.
- Reprise inaccessible.

### 35.5. Communication et résilience

- AUD-RES-01.
- AUD-RES-02.
- Erreurs ASYNC.
- SSE.
- Polling.
- Suspensions de session.
- Divergences entre états runtime.

### 35.6. Qualité de génération et validation

- AUD-DIA-01.
- AUD-QUAL-01.
- Échecs Sonar.
- Échecs de compilation.
- Échecs de tests.
- Dépendances incompatibles.
- Configurations générées invalides.
- Messages d'erreur insuffisamment précis.

### 35.7. Artefacts

- AUD-LIV-01.
- Correspondance entre le code et le VSIX.
- Activation effective de SQLite.
- Différences DEBUG/NORMAL.

### 35.8. Autres anomalies

Recherche également toutes les anomalies non recensées dans le rapport précédent :

- Blocages.
- Fuites de mémoire suspectées.
- Processus non libérés.
- Boucles.
- Délais excessifs.
- Appels redondants.
- Incohérences de configuration.
- États impossibles.
- Réponses perdues.
- Événements dupliqués.
- Effets partiellement appliqués.
- Erreurs de sérialisation.
- Problèmes de concurrence.
- Problèmes de reprise.
- Contrats incohérents.
- Anomalies d'affichage.
- Arrêts prématurés.
- Régressions fonctionnelles.

Pour chaque anomalie, documente uniquement les faits et les mécanismes existants.

Ne mets en œuvre aucune correction.

---

# PARTIE G — BUILD, TESTS ET ARTEFACTS

## 36. Inventaire complet du build et du packaging

Reconstitue la chaîne réelle de compilation et de packaging :

- Scripts de build.
- Maven.
- Compilation Java.
- Compilation TypeScript.
- Tests Python.
- Tests Node.
- Tests Playwright.
- Dépendances.
- Embarquement du JRE.
- Embarquement de Python.
- Embarquement de Vibe.
- Embarquement de SQLite JDBC.
- Ressources signées.
- Génération du VSIX.
- Vérifications d'intégrité.
- Profils DEBUG et NORMAL.
- Paramètres de déploiement.

Pour chaque script ou étape, indique :

- Commande exacte.
- Arguments.
- Variables nécessaires.
- Prérequis.
- Fichiers d'entrée.
- Fichiers de sortie.
- Contrôles exécutés.
- Conditions d'échec.

Identifie les exigences minimales réelles de compilation, d'installation et d'exécution.

Ne reconstruis pas et ne réinstalle pas le produit dans l'environnement utilisateur sans autorisation.

---

## 37. Inventaire des tests existants

Liste les suites de tests :

- Java.
- Python.
- TypeScript.
- JavaScript.
- Tests d'intégration.
- Tests de sécurité.
- Tests de persistance.
- Tests de contrats.
- Tests de résilience.
- Tests graphiques.
- Tests runtime.
- Tests de non-régression.

Pour chaque classe ou fichier de tests, identifie les scénarios couverts et les composants concernés.

Distingue :

- Tests unitaires.
- Tests avec mocks.
- Tests d'intégration.
- Tests de bout en bout.
- Tests utilisant un fournisseur réel.
- Tests utilisant un runtime simulé.
- Tests exécutés sur le commit actuel.
- Tests uniquement documentés dans des rapports historiques.

Identifie les mécanismes importants pour lesquels aucune couverture identifiable n'existe.

Ne présente aucun test comme réussi s'il n'a pas été exécuté ou si une preuve historique pertinente n'est pas disponible.

---

# PARTIE H — CONSOLIDATION DES PREUVES

## 38. Registre central des preuves

Chaque constat important doit être associé à un identifiant unique de preuve.

Exemple de structure documentaire :

| ID | Type | Source | Localisation | Date/commit | Fait établi | Limite |
|---|---|---|---|---|---|---|

Les types de preuves peuvent être :

- SOURCE_JAVA.
- SOURCE_PYTHON.
- SOURCE_TYPESCRIPT.
- CONFIGURATION.
- SCHEMA.
- POLICY.
- BUNDLE.
- SQLITE.
- LOG.
- RUNTIME.
- TEST.
- ARTEFACT.
- DOCUMENTATION.

Les preuves doivent être suffisamment précises pour qu'un autre architecte puisse comprendre le mécanisme sans accéder directement au repository.

Utilise des extraits de code ciblés, des signatures, des contrats et des descriptions détaillées, conformément aux règles de confidentialité de l'entreprise.

Ne reproduis pas inutilement l'intégralité du code propriétaire dans le rapport.

---

## 39. Fiche détaillée par anomalie

Pour chaque anomalie observée, crée une fiche contenant :

- Identifiant.
- Anomalie historique ou nouvelle.
- Titre.
- Description.
- Comportement attendu.
- Comportement observé.
- Date et heure.
- Job concerné.
- Composants concernés.
- Classes et méthodes.
- Configuration effective.
- État SQLite.
- Chronologie.
- Messages d'erreur.
- Preuves.
- Fréquence.
- Reproductibilité observée.
- Impact fonctionnel.
- Impact sur la performance.
- Impact sur la consommation des tokens.
- Impact sur la persistance.
- Impact sur la reprise.
- Effets réellement constatés.
- Cause racine confirmée, si démontrée.
- Causes possibles, si non démontrées.
- Éléments manquants pour conclure.
- Questions techniques restant ouvertes.

Distingue une cause racine d'un symptôme et d'un facteur aggravant.

Ne propose pas de décision architecturale définitive.

Le rapport doit permettre à une autre personne d'arbitrer ultérieurement les solutions.

---

## 40. Matrice de correspondance avec les Phases 1 et 2

Associe les mécanismes recensés aux décisions D01 à D13 lorsque le référentiel documentaire disponible permet cette correspondance.

Pour chaque décision :

- Exigence historique.
- Implémentation trouvée.
- Classes et méthodes.
- Ressources associées.
- Configuration.
- Artefacts concernés.
- Preuves runtime.
- Limites constatées.
- Anomalies associées.
- Éventuelles différences avec l'exigence originale.

Ne modifie pas arbitrairement la numérotation des exigences historiques.

Si la numérotation du rapport d'audit diffère de celle du cahier des charges, documente la correspondance et les écarts.

Ne considère pas les 110 lignes du dernier rapport d'audit comme une couverture nécessairement exhaustive de toutes les sous-exigences.

---

## 41. Contrôle de complétude de l'inventaire

Avant de finaliser le rapport, calcule et vérifie :

- Nombre de modules Java découverts.
- Nombre de packages.
- Nombre de fichiers Java.
- Nombre de classes.
- Nombre d'interfaces.
- Nombre d'enums et records.
- Nombre de méthodes et constructeurs déclarés.
- Nombre de fichiers Python.
- Nombre de classes Python.
- Nombre de fonctions et méthodes Python.
- Nombre de fichiers TypeScript et JavaScript.
- Nombre de classes et fonctions significatives de l'extension.
- Nombre de fichiers graphiques.
- Nombre de configurations.
- Nombre de variables d'environnement.
- Nombre d'endpoints REST.
- Nombre d'endpoints SSE.
- Nombre de contrats IPC.
- Nombre d'outils natifs.
- Nombre d'outils MCP observables.
- Nombre de tables SQLite.
- Nombre de migrations.
- Nombre de parcours métier.
- Nombre de jobs analysés.
- Nombre d'appels LLM analysés.
- Nombre d'appels d'outils analysés.
- Nombre d'anomalies.
- Nombre de preuves.

Pour chaque catégorie, compare :

- Éléments découverts.
- Éléments inventoriés.
- Éléments non examinés.
- Éléments non vérifiables.

Utilise lorsque possible les mécanismes existants d'analyse syntaxique, les outils de recherche du repository et les scripts d'inventaire autorisés afin de vérifier les décomptes.

Ne te limite pas à une lecture superficielle des fichiers principaux.

Pour éviter les omissions liées à la taille du repository, procède par module et par package, puis consolide les résultats.

---

# PARTIE I — LIVRABLE FINAL

## 42. Structure obligatoire du rapport

Produis un fichier Markdown unique nommé :

`inventaire-technique-ods-phases-1-2.md`

Structure minimale obligatoire :

1. Résumé exécutif.
2. Périmètre et méthode.
3. Environnement étudié.
4. Identification des sources, artefacts et ressources actives.
5. Architecture globale.
6. Architecture des processus.
7. Inventaire des modules Java.
8. Inventaire des classes Java.
9. Inventaire détaillé des méthodes Java.
10. Inventaire Python.
11. Inventaire des fonctions et méthodes Python.
12. Architecture du bridge Vibe.
13. Inventaire TypeScript et JavaScript.
14. Architecture des interfaces graphiques.
15. APIs REST et SSE.
16. Communications IPC.
17. Configuration complète et gateway.env.
18. Ressources ai-harness-config.
19. Ressources ai-policies.
20. Contrats complets des outils natifs.
21. Architecture MCP.
22. Cycle de vie des traitements IA.
23. Construction des requêtes LLM.
24. Raisonnement, budgets et troncatures.
25. Contexte, cache et anti-relecture.
26. Plan, orchestration et Completion Guard.
27. Architecture SQLite.
28. Schéma complet de la base.
29. Interactions et transactions SQLite.
30. Migration et durabilité.
31. Parcours métier.
32. Processus runtime.
33. Analyse chronologique des logs du jour.
34. Analyse des jobs.
35. Analyse des appels LLM.
36. Analyse des appels d'outils.
37. Analyse des tokens et performances.
38. Analyse SSE et polling.
39. Analyse du cycle de vie des sessions.
40. Analyse détaillée des anomalies.
41. Build et packaging.
42. Inventaire des tests.
43. Registre des preuves.
44. Correspondance avec D01 à D13.
45. Contrôle de complétude.
46. Informations manquantes et questions ouvertes.
47. Synthèse technique factuelle finale.

Le rapport doit être écrit en français.

Conserve les noms techniques, signatures, contrats JSON, noms de classes, méthodes, fonctions, variables et codes d'erreur dans leur forme originale.

Utilise des tableaux, diagrammes Mermaid, extraits de code et séquences techniques détaillées.

---

## 43. Gestion des limites du contexte et des volumes importants

Compte tenu de la taille potentielle du repository et du rapport, ne cherche pas à produire l'intégralité de l'inventaire dans une seule réponse LLM.

Procède progressivement :

1. Construis l'inventaire initial des fichiers.
2. Organise le travail par module.
3. Analyse chaque composant.
4. Écris progressivement les sections du rapport.
5. Maintiens un registre des sections terminées.
6. Vérifie les éléments restant à examiner.
7. Poursuis jusqu'à la couverture maximale autorisée.
8. Consolide les résultats.
9. Vérifie les doublons.
10. Vérifie les références et décomptes.

Utilise les mécanismes de reprise disponibles.

Ne recommence pas systématiquement l'analyse des fichiers déjà examinés si leurs versions sont identiques et leurs preuves encore disponibles.

Ne réduis pas l'inventaire des classes et méthodes à quelques exemples pour économiser les tokens.

Si une limitation technique empêche de poursuivre, conserve le rapport partiel, indique précisément les sections manquantes et le point de reprise.

Ne déclare jamais un inventaire complet lorsqu'il ne l'est pas.

Le benchmark comparatif avec Mistral Vibe n'est pas demandé dans cette mission. Les résultats historiques disponibles peuvent servir de référence documentaire, mais aucun nouveau benchmark ne constitue une condition d'achèvement.

---

## 44. Confidentialité et export du rapport

Le rapport doit pouvoir être examiné par un autre architecte, sous réserve des règles de confidentialité de l'entreprise.

Anonymise lorsque nécessaire :

- Noms d'utilisateurs.
- Chemins personnels.
- URLs internes.
- Adresses et identifiants sensibles.
- Informations d'authentification.
- Identifiants de projets sensibles.
- Données métier confidentielles.
- Secrets.
- Credentials.
- Tokens d'accès.
- Clés privées.

Conserve une anonymisation cohérente permettant de relier les mêmes projets, jobs, processus, sessions et événements entre les sections.

La suppression des valeurs sensibles ne doit pas empêcher la compréhension des mécanismes techniques.

Ne transmets aucun contenu vers un service externe non autorisé.

---

## 45. Conditions de terminaison de la mission

La mission est terminée lorsque :

- L'architecture réelle est documentée.
- Les composants sont inventoriés.
- Les classes et méthodes Java sont recensées.
- Les scripts, fonctions et méthodes Python sont recensés.
- Les fichiers de l'extension et les interfaces sont cartographiés.
- Les configurations sont inventoriées.
- Les variables de gateway.env sont documentées.
- Les contrats des outils natifs sont reproduits fidèlement.
- Les communications et APIs sont décrites.
- Les ressources signées sont identifiées.
- Les mécanismes SQLite sont documentés.
- Les logs du jour ont été analysés.
- Les traitements runtime ont été reconstitués.
- Les performances et anomalies observables sont documentées.
- Les preuves sont référencées.
- Les limites et éléments non vérifiables sont identifiés.
- Le rapport Markdown a été effectivement produit.
- L'état Git final confirme l'absence de modification non autorisée du code et des configurations.

Dans ta réponse finale, indique uniquement :

1. Le chemin du rapport produit.
2. Les statistiques de couverture de l'inventaire.
3. Le nombre d'anomalies observées.
4. Les principales limites de vérification.
5. La confirmation qu'aucune correction n'a été appliquée.

Commence maintenant l'inventaire technique réel du repository et l'analyse runtime des sources disponibles.

Ne te limite pas à décrire une méthodologie ou à proposer un plan d'investigation.

Exécute effectivement l'investigation autorisée et produis le rapport demandé.

Ne corrige rien, n'invente rien, ne tranche aucune solution et ne modifie ni l'architecture ni la gouvernance.

Le résultat doit constituer une photographie technique précise, détaillée, vérifiable et factuelle de l'implémentation actuelle d'ODS-Entreprise après les Phases 1 et 2.
