MISSION — Externalisation sécurisée du harnais IA ODS avec contrôle permanent d'intégrité et préservation du comportement existant

1. Rôle et responsabilités

Tu agis simultanément comme :

- Architecte logiciel senior.
- Expert en architecture de harnais IA et systèmes agentiques.
- Expert en refactoring de logiciels d'entreprise.
- Expert en cybersécurité et cryptographie appliquée.
- Expert en intégration GitLab et CI/CD.
- Expert en extensions VS Code.
- Expert en tests de non-régression et assurance qualité.

Ta mission consiste à analyser, modifier, sécuriser et tester l'implémentation existante du projet ODS présent dans le repository Git local.

Il s'agit d'une mission d'implémentation effective, et non uniquement d'une analyse ou d'une proposition d'architecture.

Tu dois produire du code fonctionnel, les configurations externalisées, les mécanismes de sécurité, les tests automatisés et la documentation associée.

---

2. Source de vérité et contraintes fondamentales

Le repository Git actuellement ouvert dans le workspace constitue l'unique source de vérité.

Ne suppose pas que son architecture correspond à une autre version d'ODS, à un repository GitHub personnel, à une ancienne implémentation ou à une documentation externe.

Avant toute modification :

- Analyse intégralement la structure du projet.
- Identifie les technologies et leurs versions réellement utilisées.
- Analyse les modules, les dépendances et leurs responsabilités.
- Identifie les mécanismes d'authentification existants.
- Identifie le fonctionnement actuel de la gouvernance.
- Identifie les mécanismes de récupération et de vérification des AI Policies.
- Identifie le compte de service et le mécanisme d'accès GitLab déjà utilisés, sans divulguer leurs credentials.
- Identifie le fonctionnement réel des agents, skills, prompts et tools.
- Identifie le rôle exact de Mistral Vibe ou de tout autre moteur IA présent.
- Identifie les mécanismes de packaging et de distribution du VSIX.
- Analyse les exigences fonctionnelles et techniques existantes.
- Analyse les tests automatisés et les fonctionnalités couvertes.

Adapte toutes tes décisions à l'implémentation réellement présente.

Ne remplace pas une architecture existante fonctionnelle par une nouvelle architecture sans justification technique démontrée.

Privilégie systématiquement la réutilisation, l'extension et le refactoring progressif des composants existants.

---

3. Objectif principal

Transformer ODS en un harnais IA dont les ressources métier sont entièrement externalisées dans un repository GitLab privé, distinct du repository contenant le code source du plug-in.

Les ressources suivantes doivent être externalisées lorsqu'elles existent :

- Prompts système.
- Prompts métiers.
- Prompts par langage et technologie.
- Instructions destinées aux modèles IA.
- Templates de prompts.
- Skills.
- Définitions des agents.
- Descriptions et métadonnées des agents.
- Associations entre agents, skills et prompts.
- Définitions des outils natifs.
- Descriptions des outils natifs.
- Schémas des paramètres des outils natifs.
- Associations entre agents et outils natifs.
- Workflows agentiques déclaratifs.
- Paramètres métier et stratégies d'exécution des agents.
- Configurations relatives au comportement IA.

Aucun contenu métier IA destiné à être externalisé ne doit rester codé en dur dans le code source de production, dans les ressources embarquées, dans les templates de build ou dans le VSIX final.

Les ressources de tests synthétiques sont autorisées à condition de ne jamais être embarquées dans les artefacts de production.

La logique technique générique, les mécanismes d'exécution, les contrats techniques, les identifiants nécessaires au dispatch sécurisé et les garanties de sécurité doivent rester dans le moteur.

Ne transforme pas arbitrairement l'ensemble des constantes techniques ou des messages d'interface en configurations externes.

---

4. EXIGENCE CRITIQUE — Préservation intégrale du mécanisme MCP existant

L'externalisation des tools concerne exclusivement les outils natifs implémentés par ODS.

Les outils fournis par des serveurs MCP sont explicitement exclus du périmètre de refactoring fonctionnel.

Pour les outils MCP :

- Conserve le mécanisme actuel de découverte.
- Conserve le client MCP existant.
- Conserve les protocoles et transports existants.
- Conserve les mécanismes d'authentification existants.
- Conserve la configuration actuelle des serveurs MCP.
- Conserve le cycle de vie des connexions.
- Conserve les mécanismes de gestion des sessions.
- Conserve les mécanismes de récupération des schémas.
- Conserve le routage et l'exécution des appels MCP.
- Conserve les permissions et approbations existantes.
- Conserve les contrats de communication entre ODS et le client MCP.
- Conserve l'intégration existante avec Mistral Vibe, si elle existe.

Ne recrée pas un client MCP.

Ne remplace pas le client MCP existant.

Ne transforme pas les tools MCP en définitions statiques externalisées.

Ne modifie pas les versions des bibliothèques MCP ou Vibe sans nécessité démontrée.

Si les outils natifs et MCP utilisent actuellement un catalogue commun, introduis uniquement l'adaptation minimale nécessaire pour séparer leurs sources, tout en préservant leur comportement observable.

Les tools MCP doivent néanmoins rester soumis au verrouillage global de sécurité de la session ODS. En cas de violation d'intégrité d'une ressource externalisée, les nouveaux appels MCP doivent être bloqués, sans modifier le fonctionnement interne du client MCP.

---

5. Phase obligatoire d'audit initial

Avant toute modification du code, réalise un audit exhaustif.

Recherche les ressources IA présentes dans :

- Le code Java.
- Le code TypeScript et JavaScript.
- Le code Python.
- Les fichiers Markdown.
- Les fichiers JSON, YAML, TOML et XML.
- Les fichiers de configuration.
- Les scripts de build.
- Les ressources embarquées.
- Les templates.
- Les fichiers de packaging.
- Les ressources de l'interface utilisateur.
- Les appels aux fournisseurs LLM.
- Les mécanismes de construction des messages.
- Les mécanismes de fallback.
- Les mécanismes de découverte des agents et des tools.

Pour chaque élément identifié, documente :

Information| Description
Identifiant| Identifiant unique de l'élément
Type| Prompt, skill, agent, native tool ou autre
Emplacement| Fichier et lignes
Utilisation actuelle| Composants consommateurs
Comportement| Fonctionnalité actuelle
Dépendances| Composants associés
Destination| Ressource externalisée cible
Risque| Risque de régression
Tests| Tests permettant de vérifier son comportement

Identifie également les ressources qui doivent rester dans le moteur pour des raisons de sécurité, de compatibilité ou d'exécution technique.

Produis le rapport :

"docs/ai-harness-externalization/AUDIT.md"

Ne commence pas une refonte massive sans avoir établi cet inventaire.

---

6. Établissement d'une baseline de non-régression

Avant le refactoring, établis une référence du comportement actuel.

Exécute les commandes de compilation, de validation et de test réellement prévues par le repository.

Enregistre :

- Les versions des runtimes.
- Les versions des dépendances.
- Le commit Git initial.
- Le résultat de la compilation.
- Le résultat des tests unitaires.
- Le résultat des tests d'intégration.
- Le résultat des tests d'interface.
- Le résultat des tests de packaging.
- Le nombre de tests exécutés, réussis, échoués ou ignorés.
- Les erreurs préexistantes.
- Les éventuels services indisponibles.

Établis des tests de caractérisation lorsque la couverture existante est insuffisante.

Capture notamment le comportement actuel concernant :

- La construction des messages envoyés au LLM.
- Les prompts effectivement utilisés.
- Les agents disponibles.
- Les skills utilisés.
- Les outils natifs disponibles.
- Les outils MCP disponibles.
- Les schémas des outils.
- Les permissions.
- Les approbations utilisateur.
- Les appels d'outils.
- Les résultats d'outils.
- Les workflows existants.
- Les mécanismes de retry et de timeout.
- Les mécanismes de gestion des erreurs.
- Les mécanismes de reprise des conversations.

Utilise des fournisseurs LLM simulés et des réponses déterministes lorsque nécessaire pour comparer les contrats avant et après refactoring.

N'utilise pas les variations naturelles des réponses d'un LLM comme seule mesure de non-régression.

Produis :

"docs/ai-harness-externalization/BASELINE.md"

Ne présente jamais un test non exécuté comme réussi.

---

7. Architecture GitLab cible

L'architecture cible doit conserver trois responsabilités distinctes.

Repository 1 — Code source ODS

Contient uniquement :

- Le moteur d'exécution.
- Les composants techniques.
- Les chargeurs de ressources.
- Les mécanismes de gouvernance.
- Les mécanismes de sécurité.
- Les intégrations existantes.
- Les implémentations des outils natifs.
- Les mécanismes MCP existants.
- Les tests.
- Les scripts de build.
- Les scripts de packaging.

Repository 2 — AI Policies

Conserve le mécanisme de gouvernance existant.

Étends-le de manière minimale pour permettre de désigner une version approuvée des ressources externalisées.

Ne remplace pas le mécanisme actuel de signature, d'authentification ou de récupération des policies.

Repository 3 — AI Harness Configuration

Repository GitLab privé, distinct du repository source.

Contient toutes les ressources IA externalisées et leurs signatures.

Le nom proposé est "ai-harness-config", mais il doit rester configurable.

Aucune URL, aucun identifiant de projet GitLab et aucun chemin spécifique à un environnement d'entreprise ne doivent être codés en dur.

---

8. Structure du repository externalisé

Propose une structure adaptée aux ressources réellement découvertes dans le projet.

Structure indicative :

ai-harness-config/
├── manifest.json
├── manifest.sig
├── prompts/
│   ├── system/
│   ├── stacks/
│   ├── tasks/
│   └── templates/
├── skills/
│   └── <skill-id>/
│       ├── SKILL.md
│       └── SKILL.md.sig
├── agents/
│   ├── <agent-id>.json
│   └── <agent-id>.json.sig
├── tools/
│   └── native/
│       ├── <tool-id>.json
│       └── <tool-id>.json.sig
├── workflows/
└── config/

Cette structure constitue une proposition et non une obligation de reproduire des composants absents de l'implémentation actuelle.

Chaque fichier de ressource doit posséder une signature individuelle détachée.

Le manifeste global doit également être signé.

Les références entre ressources doivent être validées automatiquement.

N'ajoute pas les définitions ou configurations des tools MCP à ce nouveau repository.

Ne crée pas de nouveaux agents ou skills métier uniquement pour remplir cette arborescence.

Externalise prioritairement les capacités déjà présentes.

---

9. Réutilisation du compte de service existant

La récupération des ressources externalisées doit utiliser le même compte de service que celui utilisé actuellement pour accéder aux AI Policies.

Réutilise autant que possible :

- Le client GitLab existant.
- Le mécanisme de récupération du credential.
- Le mécanisme d'authentification.
- Le mécanisme de gestion des certificats.
- La configuration réseau.
- La gestion du proxy.
- La gestion des erreurs HTTP.
- Les mécanismes de retry existants.
- Les frontières techniques de confiance existantes.

Ne crée pas un nouveau mécanisme de credentials si celui existant est suffisant.

Le compte de service doit uniquement disposer des permissions nécessaires en lecture sur le repository de configuration.

N'expose jamais son token :

- Dans la WebView.
- Dans les prompts.
- Dans les paramètres transmis aux LLM.
- Dans les logs.
- Dans les arguments des processus.
- Dans les fichiers externalisés.
- Dans les rapports générés.
- Dans les résultats de tests.

N'effectue aucune élévation automatique des privilèges du compte de service.

Si les permissions GitLab nécessaires ne sont pas disponibles, documente les actions administratives requises.

---

10. Intégration avec les AI Policies existantes

La gouvernance signée doit permettre de déterminer précisément quelles ressources IA sont autorisées.

Étends le contrat existant, en préservant sa compatibilité autant que possible.

Informations à prévoir selon l'architecture actuelle :

- Identité du repository de configuration.
- Référence Git autorisée.
- Commit Git immuable approuvé.
- Identité du bundle.
- Version du bundle.
- Empreinte SHA-256 du manifeste.
- Identité de la clé de signature autorisée.
- Période de validité.
- Éventuelles contraintes de compatibilité.
- Agents et actions autorisés.

La confiance dans le bundle ne doit pas reposer uniquement sur le nom d'une branche Git.

Les fichiers doivent être récupérés depuis un commit Git immuable correspondant à la gouvernance approuvée.

Préserve les mécanismes existants de rotation des clés, de révocation, d'expiration et de protection contre le rollback.

Lorsque cela est nécessaire, introduis une nouvelle version compatible du schéma de gouvernance et documente précisément la procédure de migration.

Ne permets jamais à une ancienne policy dépourvue de référence au harnais de contourner le nouveau contrôle d'intégrité.

---

11. Signature cryptographique individuelle

Réutilise en priorité le mécanisme cryptographique déjà utilisé pour les AI Policies.

Si le projet utilise Ed25519, conserve Ed25519.

Utilise SHA-256 pour identifier et contrôler les ressources, sauf exigence organisationnelle existante imposant un mécanisme cryptographique différent et approuvé.

Chaque fichier doit être signé individuellement.

Exemples :

global.md
global.md.sig

developer.json
developer.json.sig

SKILL.md
SKILL.md.sig

La signature doit porter sur les octets exacts de la ressource, conformément au mécanisme de signature existant.

Le manifeste signé doit associer chaque ressource à :

- Son chemin relatif normalisé.
- Son identifiant.
- Son type.
- Sa taille.
- Son empreinte.
- Sa signature détachée.
- Son identité de bundle.

Adapte le mécanisme de signature existant pour prendre en charge les ressources non JSON, notamment Markdown, sans imposer leur conversion préalable en JSON.

Ne réimplémente pas manuellement les primitives cryptographiques.

Utilise les bibliothèques cryptographiques approuvées présentes dans le projet ou dans le runtime existant.

Garantis que les transformations Git, notamment LF/CRLF et les conversions d'encodage, ne modifient pas les octets après signature.

---

12. Gestion des clés et chaîne de confiance

La clé privée de signature doit rester exclusivement dans l'environnement de signature administré par l'organisation.

Elle ne doit jamais être embarquée :

- Dans le VSIX.
- Dans le repository source.
- Dans le repository de configuration.
- Dans le runtime local.
- Dans les variables accessibles au développeur.
- Dans les scripts distribués avec le plug-in.

Le runtime doit uniquement disposer des clés publiques de confiance nécessaires à la vérification.

Réutilise le mécanisme de gestion des clés publiques existant.

Une clé publique fournie par le repository téléchargé ne doit jamais être considérée comme fiable sans validation par une racine de confiance déjà approuvée.

Ne permets pas à l'utilisateur de remplacer la clé publique via les paramètres ordinaires du workspace.

La configuration externalisée ne doit jamais pouvoir désactiver son propre mécanisme de vérification.

---

13. Manifeste global signé

Implémente un manifeste global permettant de contrôler la cohérence du bundle.

Le format exact doit être adapté aux conventions existantes du projet.

Exemple indicatif :

{
  "schemaVersion": 1,
  "bundleId": "ods-ai-harness",
  "bundleVersion": 1,
  "issuedAt": "<ISO-8601>",
  "expiresAt": "<ISO-8601>",
  "keyId": "<trusted-key-id>",
  "files": [
    {
      "id": "global-system-prompt",
      "type": "PROMPT",
      "path": "prompts/system/global.md",
      "size": 0,
      "sha256": "<sha256>",
      "signature": "prompts/system/global.md.sig"
    }
  ]
}

Les valeurs présentées sont illustratives.

Le manifeste doit permettre de détecter :

- Une modification.
- Une suppression.
- Une substitution.
- Une signature manquante.
- Un fichier non déclaré.
- Un mélange de fichiers provenant de plusieurs versions.
- Une réutilisation d'une ancienne version.
- Une référence vers une ressource inexistante.
- Un identifiant dupliqué.
- Une incompatibilité de schéma.
- Une expiration.
- Une incohérence avec la policy active.

Le manifeste ne doit pas contenir une référence autoréférentielle impossible à calculer, comme le hash du commit Git qui contient ce même manifeste.

L'association entre commit Git et empreinte du manifeste doit être portée par la gouvernance signée ou un mécanisme de confiance équivalent.

---

14. Indépendance complète du build VSIX

EXIGENCE NON NÉGOCIABLE.

Le build du VSIX doit être totalement indépendant des repositories GitLab de configuration et de gouvernance.

Au moment de la compilation et du packaging :

- Ne clone pas le repository AI Harness Configuration.
- Ne récupère pas les AI Policies de production.
- Ne contacte pas les endpoints GitLab de ces repositories.
- Ne demande pas les credentials du compte de service.
- Ne télécharge pas les ressources IA de production.
- N'embarque pas les prompts externalisés.
- N'embarque pas les skills externalisés.
- N'embarque pas les définitions d'agents externalisées.
- N'embarque pas les catalogues métier des tools natifs.
- N'embarque pas de bundle de secours.
- N'embarque pas de fallback métier.

Le VSIX doit contenir uniquement le moteur générique, les mécanismes techniques nécessaires et les éléments de confiance approuvés.

Le build doit pouvoir utiliser les dépendances techniques nécessaires selon les conventions existantes, sans dépendre des repositories privés de ressources IA.

---

15. Vérification obligatoire au moment du build

Implémente un contrôle automatique de conformité du build.

Ce contrôle doit comporter plusieurs niveaux.

15.1. Contrôle du code source

Détecte les ressources métier IA qui resteraient codées en dur.

Inspecte notamment :

- Les chaînes multilignes.
- Les templates.
- Les constantes.
- Les constructeurs de messages LLM.
- Les descriptions d'outils.
- Les définitions de skills.
- Les associations fixes entre agents et ressources.
- Les catalogues d'outils natifs.
- Les configurations de fallback.
- Les ressources copiées au packaging.

Utilise une analyse structurelle du code lorsque possible, complétée par des règles de détection ciblées.

Ne considère pas les implémentations techniques des outils natifs comme des contenus interdits.

Ne considère pas les configurations MCP existantes comme des contenus à externaliser.

Toute exception doit être explicite, documentée, limitée et testée.

N'introduis pas d'exclusions générales permettant de contourner les contrôles.

15.2. Contrôle des artefacts intermédiaires

Inspecte les artefacts réellement générés :

- JAR.
- Archives.
- Ressources compilées.
- JavaScript transpilé.
- Bundles JavaScript.
- Source maps.
- Packages Python.
- Répertoires de staging.

Détecte toute présence non autorisée de ressources externalisées.

15.3. Contrôle du VSIX final

Décompresse et inspecte le VSIX généré.

Inspecte également les archives imbriquées produites par ODS lorsque nécessaire.

Vérifie l'absence des ressources externalisées de production.

Vérifie l'absence de credentials et de clés privées.

Vérifie l'absence de mécanisme de fallback métier embarqué.

Vérifie que les mécanismes MCP existants n'ont pas été supprimés par erreur.

Toute violation doit faire échouer le build avec un code de retour non nul.

Un simple warning n'est pas acceptable.

15.4. Contrôle des ressources avant publication

Prévois un pipeline indépendant destiné au repository de configuration.

Ce pipeline doit pouvoir :

- Valider les fichiers.
- Valider les schémas.
- Valider les références.
- Calculer les empreintes.
- Signer individuellement les ressources.
- Générer le manifeste.
- Signer le manifeste.
- Vérifier l'intégralité du bundle avant publication.

Ce pipeline ne doit pas être une dépendance du build VSIX.

Ne prétends pas vérifier les signatures de ressources distantes de production pendant un build qui ne possède pas ces ressources.

Pour les tests du moteur de vérification, utilise des fixtures synthétiques signées avec des clés exclusivement réservées aux tests.

---

16. Provisioning des ressources au runtime

La récupération des ressources IA doit intervenir après l'authentification réussie de l'utilisateur et avant l'activation des fonctionnalités concernées.

Respecte le cycle d'authentification réel de l'application.

Séquence cible :

1. Authentification de l'utilisateur.
2. Récupération des AI Policies existantes.
3. Vérification des AI Policies.
4. Résolution de la version autorisée du harnais.
5. Authentification GitLab avec le compte de service existant.
6. Récupération des ressources depuis le commit approuvé.
7. Vérification du manifeste signé.
8. Vérification individuelle de toutes les ressources.
9. Validation des schémas et références.
10. Activation atomique du snapshot local.
11. Démarrage de la surveillance d'intégrité.
12. Activation des fonctionnalités IA.

Privilégie le mécanisme GitLab existant.

Si le projet utilise déjà l'API GitLab pour récupérer les policies, évalue sa réutilisation pour récupérer les fichiers du harnais à partir d'un commit précis.

Un clone Git classique n'est pas obligatoire si une récupération sécurisée et cohérente des fichiers est déjà disponible.

Ne rends jamais les fonctionnalités IA opérationnelles avant la réussite complète des vérifications.

---

17. Stockage local sécurisé

Stocke les ressources téléchargées dans un espace dédié du runtime ODS.

Respecte la structure réelle du runtime et les conventions de stockage du projet.

Exemple :

runtime/
└── secure/
    └── ai-harness/
        └── snapshots/
            └── <version>-<manifest-hash>/
                ├── manifest.json
                ├── manifest.sig
                ├── prompts/
                ├── skills/
                ├── agents/
                ├── tools/
                ├── workflows/
                └── config/

Si le dossier d'installation du VSIX est non inscriptible ou inadapté, utilise l'espace de stockage runtime administré déjà prévu par l'application.

Le stockage doit être indépendant du workspace utilisateur.

Prévois :

- Des permissions système restrictives.
- Une isolation adaptée aux sessions et instances.
- Une protection contre les accès concurrents.
- Une activation atomique.
- Un répertoire temporaire de téléchargement.
- Une protection contre les liens symboliques.
- Une protection contre les jonctions et reparse points lorsque la plateforme le nécessite.
- Une protection contre les traversées de répertoires.
- Une limitation des tailles de fichiers.
- Une limitation de la taille totale du bundle.
- Une gestion sécurisée des fichiers temporaires.

Conserve les signatures originales téléchargées.

Ne génère pas une nouvelle signature de gouvernance sur le poste développeur.

Le hash local doit être comparé à la valeur de confiance contenue dans le manifeste signé, et non à une simple empreinte stockée dans un fichier local modifiable.

---

18. Point d'accès unique aux ressources sécurisées

Implémente ou étends un composant générique de gestion des ressources sécurisées.

Le nom proposé est "SecureResourceStore", mais réutilise les conventions et composants existants lorsque cela est possible.

Toutes les ressources externalisées doivent être chargées par ce composant ou par une frontière de confiance équivalente.

Interdis aux consommateurs de lire directement les fichiers sans vérification.

Le composant doit :

1. Vérifier l'état de la session.
2. Identifier le snapshot actif et autorisé.
3. Vérifier que la ressource appartient au manifeste approuvé.
4. Résoudre son chemin sécurisé.
5. Lire les octets.
6. Calculer leur empreinte.
7. Vérifier la signature.
8. Vérifier la cohérence avec la version approuvée.
9. Retourner exclusivement les octets vérifiés.
10. Déclencher une violation de sécurité en cas d'échec.

Ne vérifie pas un fichier avant de le relire séparément pour l'utiliser.

Les octets utilisés doivent être exactement les octets vérifiés.

Protège le mécanisme contre les vulnérabilités de type TOCTOU.

La validation doit également couvrir les ressources déjà parsées, mises en cache ou transformées en objets exécutables.

---

19. Vérification avant chaque utilisation

EXIGENCE NON NÉGOCIABLE.

L'intégrité d'une ressource ne doit jamais être considérée comme définitivement acquise parce qu'elle a été vérifiée au téléchargement ou au démarrage.

Vérifie les ressources pertinentes avant :

- La construction d'un prompt.
- Le chargement d'un skill.
- L'activation d'un agent.
- La reprise d'un agent.
- Chaque nouveau tour agentique.
- La sélection des outils natifs.
- La construction des schémas transmis au LLM.
- L'exécution d'un outil natif.
- L'utilisation d'un workflow.
- L'exécution d'une étape de workflow.
- L'utilisation d'une configuration IA externalisée.
- La reprise d'une conversation.
- Les transitions sensibles du moteur.

Les caches ne doivent jamais contourner la vérification cryptographique.

Une ressource modifiée après son premier chargement doit être détectée avant toute nouvelle utilisation.

Les consommateurs doivent utiliser une version cohérente des ressources associées à la session.

---

20. Surveillance permanente de l'intégrité

Implémente un mécanisme de surveillance continue des fichiers du snapshot actif.

Réutilise un mécanisme natif compatible avec les technologies et systèmes d'exploitation déjà pris en charge.

Si Java est utilisé, évalue notamment WatchService.

Le mécanisme doit détecter :

- La modification d'une ressource.
- La suppression d'une ressource.
- Le renommage.
- Le remplacement.
- L'ajout d'une ressource non autorisée.
- La modification d'une signature.
- La suppression d'une signature.
- La modification du manifeste.
- Le remplacement d'un répertoire.
- La modification de la structure du snapshot.
- Les tentatives de substitution par des liens.
- Les incohérences de version.

Complète la surveillance événementielle par une vérification périodique exhaustive.

L'intervalle de vérification doit être configurable dans des limites sécurisées.

La surveillance ne doit pas dépendre exclusivement des notifications du système de fichiers.

En cas de perte d'événements, d'overflow ou de défaillance du mécanisme de surveillance :

- Suspends les opérations sensibles.
- Effectue une vérification exhaustive.
- Révoque la session si l'intégrité ne peut pas être démontrée.

Surveille également les fichiers qui ne sont pas actuellement utilisés par l'agent.

Toute modification non autorisée détectée dans le périmètre protégé doit constituer une violation de sécurité.

Ne limite pas la détection aux ressources actuellement ouvertes.

---

21. Déconnexion forcée et Fail Closed

EXIGENCE CRITIQUE.

Toute violation d'intégrité détectée doit provoquer une invalidation immédiate et irréversible de la session ODS courante.

Ne te limite pas à afficher une notification.

Le verrouillage doit être appliqué dans la couche d'exécution faisant autorité.

En cas de violation :

1. Marque atomiquement la session comme compromise.
2. Interdis les nouvelles opérations IA.
3. Révoque les autorisations temporaires.
4. Annule les agents en cours.
5. Interromps les appels LLM lorsque cela est techniquement possible.
6. Bloque les nouveaux appels d'outils natifs.
7. Bloque les nouveaux appels MCP via les frontières existantes.
8. Annule les opérations contrôlées par ODS lorsque possible.
9. Arrête les processus enfants concernés.
10. Invalide les caches et ressources associés.
11. Déconnecte l'utilisateur du plug-in ODS.
12. Notifie l'interface utilisateur.
13. Enregistre un événement d'audit.
14. Mets en quarantaine le snapshot compromis.
15. Exige une nouvelle authentification et une nouvelle synchronisation complète.

L'opération doit être idempotente et sûre en présence d'appels concurrents.

Aucun résultat tardif d'un agent ou d'un outil ne doit pouvoir réactiver une session compromise.

La restauration manuelle du fichier original ne doit pas réactiver la session.

Une opération externe déjà exécutée ne doit pas être présentée comme annulée si son effet ne peut pas être effectivement inversé.

Préserve les mécanismes de déconnexion existants et étends-les lorsque nécessaire.

Ne déconnecte pas arbitrairement l'utilisateur de services externes non liés à ODS.

---

22. Machine à états de sécurité

Identifie le cycle de vie existant de la session et étends-le pour représenter les états de sécurité nécessaires.

États indicatifs :

UNAUTHENTICATED
AUTHENTICATING
SYNCHRONIZING
VERIFYING
ACTIVE
SUSPENDED
COMPROMISED
REVOKED

Ne crée pas une deuxième machine à états concurrente si une implémentation équivalente existe déjà.

Contraintes :

- Seul un état valide et actif autorise les opérations IA.
- Une session compromise ne peut pas revenir directement à l'état actif.
- Les contrôles doivent être exécutés côté moteur, et pas uniquement côté interface.
- Les transitions sensibles doivent être atomiques.
- Les appels en cours doivent respecter la révocation.
- Une nouvelle session doit obtenir un snapshot intégralement vérifié.

---

23. Mise à jour sécurisée des ressources

Les ressources externalisées doivent pouvoir évoluer sans recompilation du VSIX lorsqu'elles restent compatibles avec les contrats techniques du moteur.

Respecte les mécanismes existants de rafraîchissement de la gouvernance.

Lorsqu'une nouvelle version est autorisée :

1. Télécharge les nouvelles ressources dans un emplacement temporaire.
2. Vérifie le manifeste.
3. Vérifie toutes les signatures.
4. Vérifie toutes les empreintes.
5. Vérifie la compatibilité.
6. Vérifie les références.
7. Active atomiquement le nouveau snapshot.

N'écrase jamais directement les fichiers du snapshot actif.

Ne confonds pas une mise à jour administrative légitime avec une modification locale non autorisée.

La procédure de mise à jour ne doit jamais désactiver globalement la surveillance de sécurité.

Évite le mélange de ressources provenant de versions différentes.

Une session existante ne doit pas continuer à utiliser une version révoquée ou expirée.

En cas d'indisponibilité du repository ou d'impossibilité de démontrer la validité requise par la gouvernance, applique le comportement Fail Closed.

Ne fournis aucun fallback métier embarqué.

---

24. Refactoring des prompts

Déplace les prompts existants sans modifier leur sémantique.

Préserve :

- Le texte original.
- La langue.
- L'ordre de composition.
- Les instructions obligatoires.
- Les séparateurs significatifs.
- Les substitutions.
- Les variables dynamiques.
- Les messages système.
- Les rôles des messages.
- Les règles de construction du contexte.

Ne réécris pas les prompts pour les améliorer dans le cadre de ce refactoring.

Une amélioration fonctionnelle des prompts constituerait une modification distincte susceptible de provoquer des régressions.

Les variables dynamiques doivent rester générées par le moteur.

Le contenu externe ne doit pas permettre l'exécution arbitraire de code lors du rendu d'un template.

---

25. Refactoring des skills

Externalise les skills réellement utilisés.

Préserve :

- Leurs identifiants.
- Leurs descriptions.
- Leurs instructions.
- Leurs règles d'activation.
- Leurs dépendances.
- Leurs ressources complémentaires.
- Leurs mécanismes de découverte.
- Leur ordre de chargement.
- Leur comportement actuel.

Introduis un registre dynamique uniquement si le mécanisme existant ne le permet pas.

Aucun skill non déclaré, non signé ou non autorisé ne doit pouvoir être chargé.

Un skill externalisé ne doit jamais pouvoir accorder de nouvelles permissions.

Si le projet utilise des scripts associés aux skills, analyse leurs responsabilités et conserve les garanties d'exécution existantes.

Ne transforme pas le repository de configuration en mécanisme d'exécution de code arbitraire.

---

26. Refactoring des agents

Externalise les définitions déclaratives des agents existants.

Préserve :

- Les identifiants.
- Les rôles.
- Les missions.
- Les descriptions.
- Les prompts associés.
- Les skills associés.
- Les outils natifs associés.
- Les stratégies d'exécution.
- Les paramètres de retry.
- Les paramètres de timeout.
- Les limites d'itération.
- Les mécanismes de reprise.
- Les permissions.
- Les approbations.
- Les résultats attendus.
- Les workflows actuels.

Ne transforme pas automatiquement le moteur agentique existant en un autre moteur.

Ne duplique pas l'orchestration fournie par une bibliothèque existante.

Les agents doivent être chargés dynamiquement à partir des ressources signées.

Les permissions effectives doivent rester limitées par la gouvernance et les garanties techniques du moteur.

Un agent signé ne peut pas, par sa seule définition, s'attribuer des droits non autorisés par les AI Policies.

---

27. Refactoring des outils natifs

Externalise uniquement leurs définitions déclaratives.

Cela comprend :

- Identifiant.
- Description destinée au LLM.
- Schéma des paramètres.
- Métadonnées.
- Modes de disponibilité.
- Association aux agents.
- Paramètres métier configurables.
- Référence vers l'implémentation technique autorisée.

Les implémentations exécutables natives doivent rester dans le moteur.

Préserve :

- Les signatures fonctionnelles.
- Les paramètres.
- Les valeurs par défaut.
- Les résultats.
- Les codes d'erreur.
- Les permissions.
- Les validations.
- Les approbations.
- Les protections du workspace.
- Les limites d'exécution.
- Les mécanismes d'audit.

Introduis un registre ou un dispatcher générique permettant d'associer une définition externalisée à une implémentation native déjà autorisée.

Interdis :

- Le chargement arbitraire de classes.
- L'import dynamique non contrôlé de modules.
- L'exécution arbitraire de commandes déclarées par une ressource.
- Le contournement des approbations.
- La modification des garanties de sécurité via une définition d'outil.

Valide la compatibilité entre le schéma externalisé et le contrat réel de l'implémentation native.

Ne modifie pas les mécanismes MCP.

---

28. Préservation des responsabilités architecturales

Identifie précisément les responsabilités existantes entre :

- L'extension VS Code.
- Le moteur ODS.
- La Gateway, si présente.
- Les bibliothèques IA.
- Mistral Vibe, si présent.
- Les fournisseurs LLM.
- Le client MCP.
- Les services de gouvernance.

Ne déplace pas inutilement une responsabilité existante.

Ne recrée pas un moteur agentique, un client MCP, un gestionnaire de sessions ou un mécanisme de sécurité déjà disponible.

Réutilise les composants techniques existants autant que possible.

Introduis uniquement les nouveaux composants nécessaires à l'externalisation, au provisioning et à l'intégrité.

---

29. Sécurité supplémentaire obligatoire

Analyse et traite les risques suivants :

- Path traversal.
- TOCTOU.
- Substitution de fichiers.
- Liens symboliques.
- Jonctions de répertoires.
- Modification concurrente.
- Cache empoisonné.
- Signature invalide.
- Remplacement de clé publique.
- Rollback de bundle.
- Replay de bundle.
- Mélange de versions.
- Identifiants dupliqués.
- Déni de service par fichiers volumineux.
- Ressources malformées.
- Configuration malveillante.
- Contournement des permissions.
- Fuite de credentials.
- Injection de code via templates.
- Contournement de la surveillance.
- Réutilisation d'une session révoquée.

Les règles de sécurité fondamentales ne doivent pas être désactivables par les ressources externalisées.

Une signature valide prouve l'origine approuvée et l'intégrité du fichier, mais ne dispense pas de valider son contenu et ses permissions.

Documente les limites d'une architecture exécutée localement.

Ne prétends pas qu'une vérification locale empêche absolument un utilisateur contrôlant entièrement le système d'exploitation de modifier le moteur, ses clés de confiance ou ses credentials.

Ne présente pas les signatures comme un mécanisme de chiffrement ou de confidentialité.

---

30. Tests de non-régression fonctionnelle

Tous les tests existants doivent continuer à fonctionner.

Ne supprime pas de tests.

Ne désactive pas de tests.

Ne réduis pas les exigences de couverture.

Ne transforme pas une assertion stricte en assertion permissive pour faire passer les tests.

Ne modifie pas arbitrairement les délais d'exécution pour masquer un problème de concurrence.

Ajoute des tests comparant le comportement avant et après externalisation.

Couvre au minimum, lorsque les fonctionnalités existent :

- Authentification.
- Déconnexion.
- Gouvernance.
- Sélection des projets.
- Sélection des modèles.
- Construction des prompts.
- Découverte des skills.
- Sélection des agents.
- Découverte des outils natifs.
- Schémas des outils natifs.
- Exécution des outils natifs.
- Gestion des approbations.
- Conversations.
- Reprise des conversations.
- Workflows.
- Gestion des erreurs.
- Quotas.
- Annulation.
- Streaming.
- Gestion des processus.
- Packaging du VSIX.

Ajoute des tests de caractérisation spécifiques au mécanisme MCP existant :

- Découverte des outils.
- Établissement des connexions.
- Authentification.
- Appels d'outils.
- Schémas.
- Résultats.
- Gestion des erreurs.
- Déconnexion.
- Cycle de vie des sessions.

Les contrats et comportements MCP doivent rester équivalents avant et après refactoring, hors nouveau blocage global en cas de violation d'intégrité.

---

31. Tests de sécurité obligatoires

Implémente des tests automatisés couvrant au minimum les scénarios suivants :

Scénario| Résultat attendu
Bundle intégralement valide| Activation
Prompt modifié| Déconnexion forcée
Skill modifié| Déconnexion forcée
Agent modifié| Déconnexion forcée
Définition d'outil natif modifiée| Déconnexion forcée
Ressource inutilisée modifiée| Déconnexion forcée
Configuration IA modifiée| Déconnexion forcée
Signature supprimée| Refus ou déconnexion
Signature remplacée| Refus ou déconnexion
Signature invalide| Refus ou déconnexion
Manifeste modifié| Refus ou déconnexion
Hash local falsifié| Refus ou déconnexion
Ressource supprimée| Déconnexion forcée
Ressource non déclarée ajoutée| Déconnexion forcée
Ancien bundle valide mais non autorisé| Refus
Mélange de deux bundles signés| Refus
Clé révoquée| Refus
Bundle expiré| Refus
Commit non autorisé| Refus
Lien symbolique malveillant| Refus
Traversée de répertoire| Refus
Modification pendant une exécution| Révocation de la session
Modification après mise en cache| Détection avant réutilisation
Restauration après détection| Session toujours révoquée
Appel concurrent pendant la révocation| Blocage
Résultat tardif après révocation| Rejet
Défaillance de la surveillance| Suspension puis contrôle complet
Repository inaccessible à la connexion| Activation refusée
Mise à jour administrative valide| Activation atomique
Mise à jour administrative invalide| Refus sécurisé
Appel MCP après violation| Blocage
Tentative d'accès direct aux ressources| Refus
Build sans accès au repository de configuration| Succès
Build contenant un prompt métier interdit| Échec
VSIX contenant une ressource externalisée| Échec
Ajout d'une configuration compatible signée| Chargement sans recompilation

Distingue les tests unitaires, tests d'intégration et tests end-to-end.

Teste effectivement les modifications de fichiers sur disque.

Ne limite pas la qualification du mécanisme d'intégrité à des mocks.

Utilise des clés de test indépendantes des clés de production.

---

32. Contraintes de performance

Évite toute dégradation significative des performances.

Mesure avant et après :

- Temps de démarrage.
- Temps d'authentification.
- Temps de synchronisation.
- Temps de vérification du bundle.
- Temps de chargement d'un prompt.
- Temps de chargement d'un agent.
- Latence d'exécution des outils.
- Consommation mémoire.
- Consommation CPU.
- Activité disque.

Optimise les mécanismes cryptographiques sans supprimer les vérifications obligatoires.

Évite les téléchargements répétés inutiles.

Évite les scans exhaustifs trop fréquents lorsque des mécanismes complémentaires fiables existent.

Ne sacrifie jamais la sécurité pour améliorer les performances.

Documente les mesures réellement effectuées et les éventuelles limitations.

---

33. Stratégie d'implémentation progressive

Exécute les modifications par étapes cohérentes et vérifiables.

Phase 1 : audit et baseline.

Phase 2 : inventaire et extraction des ressources existantes.

Phase 3 : création des contrats et validation des ressources.

Phase 4 : généralisation du mécanisme de signature.

Phase 5 : intégration avec les AI Policies.

Phase 6 : implémentation du provisioning GitLab.

Phase 7 : implémentation du stockage sécurisé.

Phase 8 : implémentation de la vérification avant utilisation.

Phase 9 : implémentation de la surveillance continue.

Phase 10 : intégration de la révocation et de la déconnexion forcée.

Phase 11 : refactoring des consommateurs de prompts.

Phase 12 : refactoring des skills et agents.

Phase 13 : refactoring des définitions d'outils natifs.

Phase 14 : intégration des contrôles de build.

Phase 15 : tests de non-régression et de sécurité.

Phase 16 : validation finale et documentation.

Après chaque phase :

- Compile les modules concernés.
- Exécute les tests pertinents.
- Analyse les régressions.
- Corrige les défauts introduits.
- Vérifie la cohérence des changements.

Ne poursuis pas en accumulant des erreurs de compilation ou des tests défaillants introduits par le refactoring.

---

34. Préparation du repository GitLab externalisé

Prépare l'intégralité des ressources à transférer vers le nouveau repository privé.

Si ce repository n'existe pas ou si son accès n'est pas disponible, génère un export local complet dans un emplacement explicitement exclu du build et du packaging.

Cet export doit contenir :

- Les ressources métier extraites.
- Le manifeste ou son générateur.
- Les schémas nécessaires.
- Les scripts de signature.
- Les scripts de vérification.
- Le pipeline CI/CD proposé pour le repository de configuration.
- La documentation de publication.
- La procédure de rotation des clés.

Ne signe pas les ressources de production avec une clé fictive.

Si la clé privée officielle n'est pas disponible, prépare les ressources pour leur signature administrative et distingue clairement les bundles de test des bundles de production.

Ne crée pas de faux accès GitLab.

Ne publie pas les ressources dans un repository public.

Ne réalise pas de push, de publication ou de modification d'un repository distant sans autorisation explicite.

---

35. Documentation obligatoire

Produis ou actualise la documentation existante.

Crée notamment les documents suivants dans "docs/ai-harness-externalization/", sauf si une structure équivalente existe déjà :

- "AUDIT.md" : inventaire initial.
- "BASELINE.md" : référence avant refactoring.
- "ARCHITECTURE.md" : architecture cible réellement implémentée.
- "SECURITY.md" : chaîne de confiance et mécanismes de sécurité.
- "THREAT_MODEL.md" : modèle de menaces et limites.
- "CONFIGURATION.md" : paramètres et prérequis.
- "BUILD_VALIDATION.md" : contrôles de build et packaging.
- "RUNTIME_VALIDATION.md" : synchronisation et vérification permanente.
- "MIGRATION.md" : procédure de migration.
- "TEST_REPORT.md" : résultats réels des tests.
- "TRACEABILITY.md" : correspondance entre exigences, implémentations et tests.
- "IMPLEMENTATION_REPORT.md" : rapport final.

Actualise les spécifications existantes selon leurs conventions de numérotation et de traçabilité.

Ne crée pas de collisions avec les identifiants d'exigences déjà présents.

Documente les versions minimales et les prérequis réels de compilation, de packaging et d'exécution.

---

36. Critères d'acceptation obligatoires

La mission ne doit être déclarée terminée que si les critères suivants sont démontrés :

- Les prompts métier sont externalisés.
- Les skills sont externalisés.
- Les agents sont externalisés.
- Les définitions des outils natifs sont externalisées.
- Les implémentations natives restent sécurisées.
- Les mécanismes MCP existants sont préservés.
- Le compte de service existant est réutilisé.
- Les ressources sont récupérées après authentification.
- Chaque ressource possède une signature individuelle en production.
- Le manifeste est signé.
- Le runtime vérifie les signatures.
- Le runtime vérifie les empreintes.
- Le runtime vérifie les ressources avant chaque utilisation.
- La surveillance permanente est opérationnelle.
- Une violation déclenche une révocation effective.
- Une session compromise ne peut pas être réactivée.
- Le build ne dépend pas des repositories privés de configuration.
- Le VSIX ne contient aucune ressource métier externalisée.
- Le build échoue lorsqu'une ressource interdite est détectée.
- Les tests existants réussissent ou leurs échecs préexistants sont documentés et non aggravés.
- Les nouveaux tests de sécurité réussissent.
- Les fonctionnalités MCP ne présentent aucune régression détectée.
- Aucun credential n'est divulgué.
- Aucune clé privée de production n'est embarquée.
- Les ressources compatibles peuvent évoluer sans recompilation.
- La documentation et la traçabilité sont complètes.

Pour chaque critère, indique :

"PASS", "FAIL", "BLOCKED" ou "NOT_TESTED".

Chaque statut doit être accompagné d'une preuve vérifiable.

---

37. Rapport final attendu

À la fin de la mission, présente :

1. L'architecture initiale réellement observée.
2. Les problèmes identifiés.
3. L'architecture cible réellement implémentée.
4. Les ressources externalisées.
5. Les fichiers créés.
6. Les fichiers modifiés.
7. Les fichiers supprimés et leur justification.
8. Les composants réutilisés.
9. Les nouveaux mécanismes de sécurité.
10. Les garanties de préservation du mécanisme MCP.
11. Les résultats des tests avant refactoring.
12. Les résultats des tests après refactoring.
13. Les résultats des tests de sécurité.
14. Les résultats de compilation.
15. Les résultats du contrôle du VSIX.
16. Les différences de performances.
17. Les éventuels risques résiduels.
18. Les limitations techniques.
19. Les actions administratives restant nécessaires.
20. La procédure exacte de déploiement.

Inclus un diagramme d'architecture et un diagramme de séquence décrivant le provisioning et la vérification des ressources au runtime.

Présente également un tableau comparatif du comportement avant et après refactoring.

---

38. Règles finales d'exécution

Ne te limite pas à expliquer les modifications nécessaires.

Effectue les modifications directement dans le clone local du repository.

Respecte les conventions de code, d'architecture, de sécurité et de documentation existantes.

Préserve les modifications utilisateur déjà présentes dans le workspace.

Ne réalise aucune opération Git destructive.

Ne réalise pas de refactoring sans rapport avec la mission.

Ne mets pas à jour les dépendances sans justification.

Ne supprime pas une fonctionnalité existante pour simplifier l'implémentation.

Ne contourne pas les tests.

Ne contourne pas la gouvernance.

Ne contourne pas les approbations.

Ne crée pas de fallback non sécurisé.

Ne modifie pas le comportement métier des prompts, skills ou agents sous prétexte d'amélioration.

Ne modifie pas le mécanisme MCP existant au-delà de l'intégration minimale nécessaire au verrouillage global de sécurité.

Ne déclare jamais une absence totale de régression sans preuves suffisantes.

Si un prérequis externe empêche une validation complète, réalise toutes les validations locales possibles et documente précisément le blocage.

La priorité de cette mission est :

1. Préservation du comportement existant.
2. Sécurité.
3. Intégrité.
4. Externalisation complète des ressources métier IA.
5. Indépendance du build.
6. Maintenabilité.
7. Extensibilité.
8. Performance.

Commence maintenant par analyser intégralement le repository local, établir la baseline, puis réalise progressivement l'implémentation et sa qualification.