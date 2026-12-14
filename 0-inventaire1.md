PROMPT UNIQUE — C01.0 : INVESTIGATION TECHNIQUE APPROFONDIE DES BUDGETS, DU RAISONNEMENT, DES PERFORMANCES ET DE LA RÉCUPÉRATION DES TRONCATURES D'ODS-ENTREPRISE

1. Mission

Agis comme un architecte logiciel senior et expert en harnais IA agentiques, Java, Spring Boot, Python, TypeScript, SQLite, Mistral Vibe, LiteLLM, protocoles LLM, optimisation des tokens, gestion du contexte, streaming et résilience.

Ta mission consiste à réaliser une investigation technique exhaustive, ciblée, factuelle et non tranchante concernant les anomalies de performance et de génération identifiées après l'implémentation des Phases 1 et 2 d'ODS-Entreprise.

Cette investigation constitue l'étape préalable C01.0 du futur chantier de correction C01.

Elle doit permettre à un architecte externe au repository de comprendre précisément :

- La construction des requêtes LLM.
- La sélection des modèles et de leurs capacités.
- Le calcul des budgets de contexte et de sortie.
- La configuration effective du raisonnement.
- La propagation réelle des paramètres jusqu'au backend LLM.
- Le rôle exact du SDK Mistral Vibe.
- La consommation des tokens.
- Les mécanismes de récupération des réponses tronquées.
- Les raisons pour lesquelles certaines tâches consomment des dizaines de milliers de tokens sans produire de résultat exploitable.
- Les interactions avec la compaction, les outils natifs, la persistance SQLite et le Completion Guard.
- Les causes confirmées, probables ou encore inconnues des anomalies observées.

Le livrable principal et unique doit être :

"investigation-c01.md"

Le rapport doit être autonome, suffisamment détaillé pour permettre une analyse et un arbitrage ultérieurs sans accès direct au repository.

Tu ne dois choisir, recommander définitivement ni implémenter aucune solution corrective.

---

2. Contraintes impératives

Cette mission est exclusivement une investigation technique.

Il est strictement interdit de :

- Modifier le code Java, Python, TypeScript ou JavaScript.
- Modifier l'architecture existante.
- Modifier le moteur Java.
- Modifier la Gateway.
- Modifier le bridge Python Vibe.
- Modifier les paramètres LLM.
- Modifier "gateway.env", "gateway.env.example", "deployment.json" ou "application.yml".
- Modifier les ressources "ai-harness-config" et "ai-policies".
- Modifier les prompts, skills, agents, tasks ou contrats d'outils.
- Modifier les quotas ou plafonds de sortie.
- Modifier les signatures ou manifestes.
- Régénérer les bundles signés.
- Modifier la base SQLite.
- Modifier les logs existants ou leur configuration.
- Activer une instrumentation supplémentaire dans le produit.
- Redémarrer ou arrêter les processus actifs de l'utilisateur.
- Effectuer un commit, push, merge, rebase ou nettoyage destructif.
- Contourner les restrictions de l'entreprise.
- Demander des privilèges administrateur.
- Introduire des fonctionnalités relevant d'une nouvelle phase.

La seule écriture permanente autorisée est la production du rapport demandé dans un emplacement documentaire autorisé.

Des scripts temporaires d'analyse non intrusifs peuvent être utilisés dans un emplacement de travail autorisé, à condition de ne modifier ni le repository, ni les artefacts, ni les données utilisateur.

Les observations de la base SQLite doivent être réalisées en lecture seule, sans checkpoint forcé, maintenance, migration, fusion ou modification de données.

Ne lance pas de nouvelles requêtes payantes vers le fournisseur LLM, ni de tests susceptibles d'affecter un traitement actif, sans autorisation explicite.

Si une preuve nécessite une instrumentation indisponible ou un accès au backend non autorisé, indique précisément cette limite dans le rapport.

Le chantier relatif à l'exposition des secrets dans les journaux DEBUG est hors périmètre de C01.0. Toutefois, aucune valeur sensible ne doit être reproduite dans le rapport.

---

3. Documents de référence

Recherche et examine les documents suivants lorsqu'ils sont disponibles :

- "audit-phases-1-2.md".
- "inventaire-technique-ods-phases-1-2.md".
- "audit-file-contracts.md".
- "parcours-qualite-1112-soir.md".
- "optimization-report.md".
- "optimization-benchmark.md".
- Les rapports d'analyse des logs du 14 décembre 2026.
- Les rapports d'implémentation et de validation de la Phase 2.
- Les décisions D01 à D13.
- Les configurations et documentations relatives aux modèles LLM.
- Les ressources effectivement utilisées par "ai-harness-config" et "ai-policies".

Identifie leurs dates, versions et commits.

Ne réexécute pas leurs anciennes instructions d'implémentation.

Les rapports historiques constituent des sources d'investigation, mais le code actuel, les artefacts et les observations runtime doivent rester les références principales.

---

4. Anomalies à investiguer

AUD-PERF-01 — Plafond de sortie effectif

Les rapports précédents indiquent :

- Une valeur "ODS_REQUESTED_OUTPUT_TOKENS=16384" dans la configuration de déploiement.
- Une valeur par défaut de 81 920 dans "application.yml".
- Un plafond "maxOutputTokens=81920" dans la politique signée.
- Des réponses tronquées à 16 384 tokens.

Vérifie si ces informations sont toujours exactes dans les objets actuellement examinés.

Détermine si la valeur 16 384 correspond :

- À une limite fixe de déploiement.
- À une valeur initiale adaptable.
- À un plafond par requête.
- À un plafond global.
- À une valeur propre au modèle.
- À une limite imposée par le fournisseur.
- À une limitation supplémentaire du bridge ou du SDK.

Ne considère pas automatiquement qu'une valeur inférieure au maximum signé constitue une violation de politique. Détermine si la valeur signée représente un plafond de sécurité, une capacité déclarée ou une valeur de fonctionnement attendue.

AUD-FONC-01 — Raisonnement non maîtrisé

Les rapports indiquent que la Gateway journalise "thinking=off", alors que certaines réponses présentent :

- Un "reasoning_content" non vide.
- Un contenu final vide ou inutilisable.
- Une consommation de 16 384 tokens de complétion.
- Un "finish_reason=length".
- Des troncatures répétées après continuation.

L'attribution de cette anomalie au backend LLM n'est pas définitivement démontrée.

Tu dois examiner indépendamment les hypothèses suivantes :

- H1 : paramètre absent ou mal construit côté Gateway.
- H2 : paramètre perdu ou transformé pendant la sérialisation Java/Python.
- H3 : paramètre modifié, supprimé ou non supporté par le bridge ou le SDK Vibe.
- H4 : paramètre filtré ou traduit par LiteLLM.
- H5 : modèle ou déploiement ne supportant pas la désactivation demandée.
- H6 : interprétation incorrecte des métriques ou du contenu de raisonnement.
- H7 : comportement de récupération amplifiant la consommation inutile.
- H8 : autre cause découverte pendant l'investigation.

Pour chaque hypothèse, fournis les preuves favorables, contradictoires et manquantes.

Interaction avec AUD-DEP-01

Le rapport mentionne également un arrêt inattendu du bridge Vibe après plusieurs troncatures.

Examine uniquement les interactions pertinentes avec C01.

Détermine si le lien entre le volume des requêtes, les continuations, les timeouts et la mort du bridge est prouvé, probable ou inconnu.

Ne suppose pas qu'une succession temporelle constitue une preuve de causalité.

---

5. Règles de factualité et de preuve

Pour chaque constat important, indique :

- Fichier.
- Classe ou fonction.
- Signature.
- Numéros de lignes.
- Commit.
- Extrait technique pertinent.
- Appelants et composants appelés.
- Configuration concernée.
- Preuve statique.
- Preuve runtime éventuelle.
- Limites de vérification.

Utilise les qualifications suivantes :

Qualification| Signification
PROUVÉ_CODE| Établi par lecture du code actuel
PROUVÉ_ARTEFACT| Établi dans un artefact compilé
PROUVÉ_RUNTIME| Directement observé en exécution
PROUVÉ_TEST| Démontré par un test identifié
CONFIRMÉ| Cause établie par des preuves suffisantes
PROBABLE| Plusieurs preuves convergentes, causalité non totalement démontrée
HYPOTHÈSE| Explication possible
CONTREDIT| Hypothèse réfutée par les preuves
NON_OBSERVÉ| Comportement absent des traces examinées
NON_VÉRIFIABLE| Accès ou données insuffisants
INCONNU| Information indisponible

Ne confonds jamais :

- Un paramètre déclaré et un paramètre effectivement transmis.
- Un paramètre transmis et un paramètre accepté par le fournisseur.
- Un paramètre accepté et un paramètre réellement appliqué par le modèle.
- Un plafond annoncé et une capacité réellement supportée.
- Un token de raisonnement et un token de sortie visible.
- Une réponse persistée et une réponse effectivement traitée.
- Une continuation déclenchée et une récupération réussie.

N'invente aucun contrat, aucune signature, aucune formule, aucune métrique ni aucun résultat.

---

PARTIE A — IDENTIFICATION DES OBJETS ÉTUDIÉS

6. Environnement et versions

Relève l'environnement réel au moment de l'investigation :

- Branche Git et commit.
- État Git initial.
- Version du VSIX installé.
- Date de construction et d'installation.
- Mode DEBUG ou NORMAL.
- Version Java embarquée.
- Version Python réellement utilisée.
- Version Spring Boot.
- Version SQLite JDBC.
- Version exacte du SDK Mistral Vibe.
- Fournisseur et modèle réellement sélectionnés.
- Configuration de transport active.
- Version de LiteLLM, uniquement si disponible.
- Version du bundle harnais.
- Version de la politique signée.
- Profils de déploiement.

Distingue les objets suivants :

1. Code source actuel.
2. VSIX DEBUG installé.
3. VSIX NORMAL disponible.
4. Ressources signées actives.
5. Configuration effective du processus Gateway.
6. Configuration du bridge.
7. Configuration du proxy ou fournisseur accessible.

Le rapport précédent mentionne le commit "67d31b8", le SDK Vibe 3.0.3, le bundle v10 et la politique v18.

Vérifie ces références au lieu de les considérer comme des constantes toujours valides.

Si les objets ne correspondent pas exactement, identifie les différences et leurs conséquences sur l'investigation.

---

PARTIE B — INVENTAIRE EXHAUSTIF DES MÉTHODES JAVA

7. ModelBudget.java

Localise le fichier exact "ModelBudget.java".

Fournis une fiche complète de la classe :

- Package.
- Module.
- Annotations.
- Constructeurs.
- Champs.
- Constantes.
- Dépendances injectées.
- État mutable.
- Méthodes publiques, protégées, privées et package-private.
- Surcharges.
- Classes internes éventuelles.

Pour chaque méthode déclarée, fournis :

Élément| Information
Nom| Nom exact
Signature| Paramètres et retour
Visibilité| Visibilité Java
Localisation| Fichier et lignes
Entrées| Données et configurations
Calcul| Algorithme ou formule exacte
Sorties| Valeur retournée
Appelants| Classes et méthodes
Appels sortants| Dépendances utilisées
Exceptions| Conditions d'échec
Effets de bord| Persistance, quotas ou autres
Tests| Références
Runtime| Preuve éventuelle

Recopie les extraits de code indispensables à la compréhension des calculs.

Ne te limite pas à décrire la responsabilité générale de la classe.

7.1. Formules exactes

Reconstitue toutes les formules existantes concernant :

- Fenêtre contextuelle maximale.
- Budget maximal d'entrée.
- Plafond de sortie.
- Budget demandé par la tâche.
- Budget restant.
- Marge de sécurité.
- Réservation de tokens.
- Quota utilisateur.
- Quota projet.
- Quota fournisseur.
- Seuil de compaction.
- Adaptation selon le modèle.
- Adaptation selon la tâche.
- Adaptation selon le nombre de tours.
- Ajustement après troncature.

Pour chaque formule, indique :

- Les variables exactes utilisées.
- Leur origine.
- Leur unité.
- Leur valeur par défaut.
- Leur ordre d'application.
- Les opérations "min", "max", clamp ou arrondi.
- Les valeurs de secours.
- Les traitements des valeurs absentes, nulles, négatives ou invalides.

Vérifie notamment si le plafond correspond réellement à :

"min(capDéploiement, capPolitique, capacitéModèle)"

ou si d'autres contraintes interviennent.

Fournis la formule réellement implémentée, et non une formule simplifiée supposée.

7.2. Simulation du calcul actuel

À partir du code lu, reconstitue des exemples numériques pour les cas suivants :

- Déploiement à 16 384 et politique à 81 920.
- Déploiement à 81 920 et capacité modèle inférieure.
- Budget restant inférieur au plafond de sortie.
- Contexte proche de sa limite.
- Modèle sans capacité de sortie renseignée.
- Tâche simple.
- Tâche complexe.
- Continuation après troncature.
- Plusieurs tours déjà consommés.

Ces exemples doivent être calculés à partir des formules existantes, sans modifier la configuration.

Indique clairement qu'il s'agit de simulations du comportement actuel et non de nouvelles exécutions du fournisseur.

7.3. Caractère réellement adaptatif

Détermine si le budget de sortie :

- Est recalculé à chaque tour.
- Est fixe pendant un job.
- Dépend de la tâche.
- Dépend de la taille du contexte.
- Dépend des tokens déjà consommés.
- Dépend de la réponse précédente.
- Peut évoluer après une troncature.
- Est limité systématiquement par une valeur de déploiement fixe.

Distingue un simple calcul de plafond d'une véritable adaptation dynamique.

---

8. ModelSelection.java

Produis un inventaire exhaustif de toutes les méthodes, signatures et responsabilités de "ModelSelection.java", selon le format de la section 7.

Approfondis particulièrement :

- Résolution du modèle sélectionné dans l'interface.
- Résolution des alias.
- Résolution du fournisseur.
- Résolution de l'identifiant réel du modèle.
- Sélection selon la tâche.
- Sélection selon les politiques.
- Sélection selon les agents.
- Sélection du transport.
- Capacités déclarées.
- Fenêtre contextuelle.
- Plafond maximal de sortie.
- Paramètres de raisonnement.
- Paramètres de streaming.
- Valeurs par défaut.
- Fallbacks.
- Restrictions.
- Validation de compatibilité.
- Comportement en cas de configuration incomplète.

Détermine comment un alias de modèle est associé au modèle réellement invoqué.

Vérifie si les capacités sont :

- Déclarées dans un catalogue signé.
- Définies dans le code.
- Fournies par le proxy.
- Déduites du nom du modèle.
- Détectées dynamiquement.
- Utilisées sans vérification runtime.

Recherche toute logique conditionnelle basée sur des préfixes ou motifs de noms de modèles.

Vérifie notamment si les familles GPT, GLM, Mistral, DeepSeek ou autres sont traitées selon leurs capacités réelles ou selon une simple convention de nommage.

Ne suppose pas que ces familles sont toutes disponibles : ne documente comme actives que celles effectivement identifiées.

---

9. AiService.java

Produis l'inventaire de toutes les méthodes déclarées dans "AiService.java".

Pour les méthodes directement liées à C01, fournis en plus les extraits de code nécessaires, leurs signatures exactes et une analyse détaillée des branches conditionnelles.

Les références historiques suivantes constituent uniquement des points de repère :

- Lignes 796–799 : détection de boucle improductive.
- Lignes 872–899 : détection et traitement des troncatures.
- Lignes 906–929 : récupération des appels d'outils.
- Lignes 985–1018 : Completion Guard.
- Lignes 1321–1360 : détection des boucles.
- Lignes 1430–1508 : compaction.

Vérifie les lignes et noms de méthodes actuels.

9.1. Construction des requêtes LLM

Reconstitue le chemin exact depuis la création du job jusqu'à l'appel du fournisseur.

Documente les méthodes qui construisent :

- Les messages.
- Le system prompt.
- Les instructions signées.
- Les instructions spécifiques aux tâches.
- Les skills.
- Les agents.
- Les schémas d'outils.
- L'historique.
- Les résultats d'outils.
- Les preuves de lecture.
- Le plan courant.
- Les obligations restantes.
- Les résumés.
- Les instructions de continuation.
- Les paramètres LLM.

Détermine quelles parties sont reconstruites à chaque tour et quelles parties sont réutilisées.

Identifie l'ordre exact des messages et leur rôle.

9.2. Construction et transmission de la configuration du modèle

Recherche l'origine et l'utilisation de chaque paramètre :

- "thinking".
- "reasoning_effort".
- "reasoning_budget".
- "max_tokens".
- "max_completion_tokens".
- "max_output_tokens".
- "temperature".
- "top_p".
- "stream".
- "tool_choice".
- "parallel_tool_calls".
- "stop".
- Timeouts.
- Paramètres supplémentaires réellement présents.

Pour chacun, distingue :

1. Valeur configurée.
2. Valeur validée.
3. Valeur calculée.
4. Valeur journalisée.
5. Valeur ajoutée à l'objet de requête.
6. Valeur sérialisée.
7. Valeur transmise à "VibeProvider".

Détermine si "MODEL_CONFIG thinking=off" décrit simplement une configuration interne ou une instruction réellement incluse dans la requête.

9.3. Traitement des réponses

Documente le traitement exact de :

- "content".
- "reasoning_content".
- Autres champs de raisonnement présents.
- "tool_calls".
- "finish_reason".
- "usage".
- Réponses vides.
- Réponses partielles.
- Réponses tronquées.
- Réponses invalides.
- Erreurs fournisseur.
- Réponses interrompues pendant le streaming.

Identifie le moment où la réponse devient durable dans SQLite.

Détermine si certaines informations de raisonnement sont conservées, réinjectées, ignorées, filtrées ou utilisées dans la construction du tour suivant.

Ne reproduis pas le contenu privé détaillé du raisonnement du modèle. Utilise uniquement sa présence, sa taille, ses compteurs et les métadonnées nécessaires au diagnostic.

---

10. VibeProvider.java

Produis l'inventaire exhaustif des méthodes de "VibeProvider.java".

Décris précisément :

- Initialisation du provider.
- Création du processus Python.
- Sélection du runtime.
- Pool de processus.
- Réutilisation.
- Sérialisation des requêtes.
- Protocole stdin/stdout.
- Lecture des réponses.
- Agrégation du streaming.
- Corrélation des requêtes.
- Gestion de la concurrence.
- Timeouts.
- Retries.
- Annulation.
- Gestion des erreurs.
- Détection de mort du processus.
- Réinitialisation éventuelle.
- Nettoyage.
- Retour des métriques LLM.

Vérifie notamment les références historiques :

- Lignes 662–668 : absence de réponse finale du bridge.
- Lignes 773–815 : mapping des erreurs.
- Lignes 788–789 : information DEBUG sur le code de sortie.
- Lignes 810–814 : traduction éventuelle de "VIBE_REQUEST_FAILED".

10.1. Contrat exact Java/Python

Identifie le DTO ou la structure utilisée pour construire la requête vers le bridge.

Fournis :

- Schéma complet de la requête.
- Schéma complet de la réponse.
- Champs obligatoires.
- Champs facultatifs.
- Types.
- Identifiants.
- Valeurs par défaut.
- Contraintes.
- Format d'erreur.
- Format des fragments de streaming.
- Format de fin de réponse.

Le rapport précédent fournit seulement un exemple représentatif :

{
  "id": "<request-id>",
  "action": "complete",
  "payload": {
    "messages": [],
    "tools": [],
    "max_tokens": 16384,
    "stream": true
  }
}

Vérifie le véritable contrat.

Ne considère pas cet exemple comme exhaustif.

Détermine si le paramètre "thinking" ou son équivalent apparaît réellement dans ce protocole.

10.2. Providers alternatifs

Examine également, lorsqu'ils existent :

- "ModelProvider.java".
- "MistralProvider.java".
- "MistralStream.java".
- "ManagedProviderRegistry.java".
- Les classes de configuration associées.

Détermine quels chemins sont réellement actifs et lesquels sont simplement disponibles dans le code.

Identifie les éventuelles différences de comportement entre transport direct et transport via Vibe concernant le raisonnement, le streaming, les budgets et les erreurs.

Ne bascule pas le transport pendant cette investigation.

---

PARTIE C — INVESTIGATION DU BRIDGE PYTHON

11. Inventaire de vibe_bridge.py

Produis la liste exhaustive des classes, fonctions et méthodes de "vibe_bridge.py".

Pour chaque fonction :

- Nom exact.
- Signature complète.
- Paramètres.
- Valeurs par défaut.
- Décorateurs.
- Type de retour déclaré.
- Numéros de lignes.
- Responsabilité.
- Appelants.
- Fonctions appelées.
- Effets de bord.
- Gestion des exceptions.
- Conditions d'utilisation.

Approfondis particulièrement les fonctions responsables :

- Du dispatch des actions.
- De la lecture stdin.
- De la sérialisation.
- De la construction du payload.
- De la sélection du provider.
- De la configuration du modèle.
- Du mapping des paramètres.
- Des appels SDK.
- Du streaming.
- De l'agrégation des réponses.
- De la normalisation des erreurs.
- Des retries.
- Des timeouts.
- De l'annulation.
- De l'arrêt du processus.

Les références historiques suivantes doivent être vérifiées :

- "openai_payload", lignes 616–624.
- Construction de "max_tokens", lignes 1767–1770.
- Valeur de "temperature", ligne 1803.
- "dispatch", lignes 1957–1993.
- "error_code", lignes 2082–2110.
- Boucle persistante, lignes 2180–2228.

---

12. Analyse exhaustive de openai_payload

Recopie intégralement la fonction "openai_payload" actuelle et les fonctions dépendantes nécessaires à sa compréhension, dans les limites de confidentialité autorisées.

Pour chaque branche conditionnelle, explique :

- Condition de déclenchement.
- Famille ou type de modèle concerné.
- Paramètres reçus.
- Paramètres conservés.
- Paramètres supprimés.
- Paramètres renommés.
- Paramètres ajoutés.
- Paramètres forcés.
- Valeurs par défaut.
- Justification présente dans le code ou les commentaires.

Vérifie explicitement les comportements historiques suivants :

- Suppression de "temperature".
- Renommage de "max_tokens" en "max_completion_tokens".
- Application de "reasoning_effort="none"" pour certains noms de modèles correspondant à "gpt-6*".
- Traitement de "thinking".
- Traitement des alias de modèles non GPT.

Ne suppose pas que ces transformations s'appliquent à tous les modèles.

Vérifie également la distinction entre :

- Paramètre absent.
- Paramètre "null".
- Paramètre "false".
- Paramètre ""off"".
- Paramètre ""none"".

Identifie les cas où une valeur explicitement désactivée peut être supprimée par un filtrage, une condition de vérité ou une sérialisation.

Détermine si une configuration de raisonnement explicite peut être écrasée par une valeur par défaut.

---

13. Analyse du SDK Mistral Vibe

Identifie la version exacte du SDK utilisée par le processus Python actif.

Inspecte les sources installées du SDK, si leur consultation est autorisée.

Ne te limite pas à sa documentation publique ou à son numéro de version.

Identifie les classes et fonctions du SDK effectivement appelées par le bridge.

Documente :

- Objet de configuration du modèle.
- Objet de requête.
- Provider.
- Client HTTP.
- Transformation des paramètres.
- Construction du JSON HTTP.
- Gestion des paramètres supplémentaires.
- Gestion des paramètres non supportés.
- Streaming.
- Désérialisation.
- Métriques.
- Retries.
- Timeouts.
- Exceptions.

Vérifie si le SDK :

- Transmet les paramètres sans modification.
- Les traduit.
- Les filtre.
- Ignore certains paramètres inconnus.
- Ajoute des valeurs par défaut.
- Reconstruit les requêtes.
- Effectue des retries supplémentaires.
- Transforme les champs de raisonnement.

Détermine précisément où s'arrête l'orchestration ODS et où commence le transport assuré par Vibe.

Identifie le dernier point du code Python où le payload peut encore être modifié avant son envoi HTTP.

Si les sources installées du SDK sont inaccessibles, indique NON_VÉRIFIABLE.

---

PARTIE D — CONFIGURATION ET RESSOURCES SIGNÉES

14. gateway.env et chaîne de packaging

Recherche :

- "gateway.env".
- "gateway.env.example".
- Toutes les variantes autorisées.
- Les fichiers de configuration utilisés pendant le build.
- "tools/build.py".
- "tools/runtime_bundle.py".
- "scripts/start_gateway.py".
- Les scripts associés.

Reconstitue le chemin exact de chaque variable de configuration relative à C01.

Approfondis notamment :

- "ODS_REQUESTED_OUTPUT_TOKENS".
- Variables de sélection du modèle.
- Variables du fournisseur.
- Variables de transport.
- Variables de raisonnement.
- Variables de budget.
- Variables de compaction.
- Variables de streaming.
- Variables de timeout.
- Variables de retry.
- Variables du bridge persistant.

Pour chaque variable découverte, fournis :

Variable exacte| Type| Défaut| Source| Lecteur| Étape build/runtime| Valeur effective non sensible| Impact| Preuve

Vérifie si "gateway.env" existe réellement ou si seul "gateway.env.example" est présent.

Ne prétends pas connaître la configuration utilisée lors d'un build historique si les preuves correspondantes sont absentes.

---

15. deployment.json et configuration runtime

Analyse :

- La génération de "deployment.json".
- Son inclusion dans le VSIX.
- Son chargement par "managed.ts".
- L'injection des variables dans le processus Java.
- Le mapping Spring Boot.
- "Settings.java".
- "ConfigurationValidator.java".
- "application.yml".
- Les éventuels profils Spring.

Identifie l'origine exacte de la valeur effective "16384", si elle est encore présente.

Reconstitue, paramètre par paramètre, la priorité réelle entre :

- Configuration source.
- Configuration de build.
- Configuration embarquée.
- Variables d'environnement.
- Propriétés Spring.
- Valeurs par défaut.
- Catalogue du modèle.
- Politique signée.
- Configuration de tâche.
- Sélection utilisateur.
- Calcul dynamique du harnais.

Ne présente pas toutes ces sources comme une simple chaîne de priorité linéaire si elles constituent en réalité des contraintes indépendantes combinées par un minimum ou une validation.

Produis une matrice de résolution effective.

---

16. Ressources ai-harness-config

Examine les ressources actives ou les copies autorisées accessibles.

Identifie intégralement les ressources relatives à C01 :

- Catalogue de modèles.
- Capacités déclarées.
- Configuration de contexte.
- Configuration des budgets.
- Configuration de raisonnement.
- System prompts.
- Instructions de génération.
- Instructions de lecture.
- Instructions de modification.
- Instructions de continuation.
- Instructions de récupération des troncatures.
- Instructions de compaction.
- Completion Guard.
- Schémas d'outils.
- Tasks et agents concernés.

Pour chaque ressource :

- Chemin exact.
- Version.
- Empreinte autorisée.
- Contenu pertinent.
- Consommateur Java.
- Méthode de chargement.
- Conditions d'activation.
- Valeur réellement utilisée.
- Correspondance avec les traces runtime.

Fournis les extraits exacts des instructions de continuation et de génération de lots plus petits.

Détermine si ces instructions sont réellement injectées après une troncature ou simplement présentes dans un bundle.

Si le repository externalisé est indisponible, exploite uniquement les ressources actives dont la consultation est autorisée et signale les lacunes.

Ne reconstruis pas des prompts ou schémas supposés.

---

17. Ressources ai-policies

Examine les politiques signées concernant :

- Modèles autorisés.
- Capacités.
- Plafonds de sortie.
- Fenêtres de contexte.
- Raisonnement.
- Budgets.
- Quotas.
- Nombre de tours.
- Nombre de continuations.
- Retries.
- Restrictions propres aux tâches.
- Outils autorisés.

Identifie la signification exacte de "maxOutputTokens=81920", si cette valeur est encore présente.

Détermine si cette propriété :

- Autorise jusqu'à 81 920 tokens.
- Impose une valeur fixe.
- Constitue un plafond.
- Déclare une capacité du modèle.
- S'applique à un appel, un job ou une autre unité.

Vérifie la cohérence entre les ressources signées, les paramètres de déploiement et le code consommateur.

Aucune modification de politique n'est autorisée.

---

PARTIE E — TRAÇABILITÉ DES PARAMÈTRES JUSQU'AU BACKEND

18. Matrice complète de propagation

Pour chaque paramètre réellement identifié, produis le tableau suivant :

Paramètre| Politique/catalogue| Déploiement| ModelSelection| ModelBudget| AiService| VibeProvider| JSON Java/Python| Bridge| SDK| HTTP final| LiteLLM| Modèle| Preuve

Utilise explicitement les valeurs suivantes lorsque nécessaire :

- CONSERVÉ.
- RENOMMÉ.
- SUPPRIMÉ.
- AJOUTÉ.
- FORCÉ.
- ABSENT.
- NON_VÉRIFIABLE.

La matrice doit permettre d'identifier exactement le premier étage où un paramètre disparaît ou change de valeur.

18.1. Distinction des frontières de preuve

Distingue impérativement :

1. L'objet Java construit.
2. Le JSON réellement sérialisé vers Python.
3. Le payload construit par le bridge.
4. L'objet transmis au SDK.
5. Le JSON HTTP effectivement envoyé.
6. Le JSON reçu par LiteLLM.
7. Le JSON transformé par LiteLLM.
8. Le comportement réellement observé du modèle.

Ne présente pas les étapes 5 à 8 comme vérifiées lorsque seules les étapes précédentes sont accessibles.

18.2. Payloads représentatifs

Fournis, lorsqu'ils peuvent être obtenus à partir des traces ou du code :

- Une requête initiale.
- Une requête après résultat d'outil.
- Une requête de continuation.
- Une requête après troncature.
- Une requête après compaction.

Conserve les paramètres exacts, les types JSON et les champs importants.

Anonymise les contenus sensibles, les URLs internes et les identifiants.

Distingue clairement :

- Payload réellement capturé.
- Payload reconstruit par lecture du code.
- Payload illustratif.

Aucune nouvelle interception du trafic ou instrumentation du produit ne doit être activée sans autorisation.

---

19. Capacités effectives du backend LLM

Pour chaque modèle concerné par les anomalies, relève :

- Alias utilisé dans ODS.
- Identifiant du modèle résolu.
- Provider.
- Type d'API.
- Fenêtre de contexte déclarée.
- Plafond de sortie déclaré.
- Paramètres de raisonnement supportés.
- Paramètres de raisonnement réellement transmis.
- Paramètres éventuellement ignorés.
- Sémantique de "completion_tokens".
- Présence éventuelle d'un compteur de reasoning tokens.
- Sémantique du cache.

Utilise en priorité les configurations et documentations autorisées du backend réellement déployé.

Ne déduis pas les capacités du backend interne à partir des seules caractéristiques publiques d'un modèle portant un nom similaire.

Si LiteLLM n'est pas accessible, documente exactement les informations qu'un administrateur du service devrait fournir pour compléter cette investigation.

Ne modifie aucune configuration du proxy.

---

PARTIE F — ANALYSE DE LA RÉCUPÉRATION DES TRONCATURES

20. Détection des différentes catégories de troncatures

Reconstitue toutes les conditions existantes de détection.

Distingue au minimum :

- Texte final tronqué.
- Réponse vide avec raisonnement.
- Appel d'outil dont les arguments sont tronqués.
- Plusieurs appels dont certains sont complets.
- Réponse tronquée avec appel "plan_update" complet.
- Réponse partiellement reçue à cause d'une interruption du streaming.
- Réponse interrompue par un timeout.
- Résumé de compaction tronqué.
- Erreur de désérialisation.

Pour chaque catégorie :

- Condition exacte.
- Méthode responsable.
- État du job.
- Audit émis.
- Données persistées.
- Appels d'outils conservés.
- Appels ignorés.
- Continuation éventuelle.
- Nombre de tentatives autorisées.
- Condition d'échec final.

Produis une matrice de comportement issue du code réel.

---

21. Construction exacte des continuations

Identifie comment le harnais construit une nouvelle requête après "finish_reason=length".

Documente :

- Messages ajoutés.
- Messages conservés.
- Réponse tronquée réinjectée ou non.
- Résultats d'outils conservés.
- Appels complets déjà exécutés.
- Obligations restantes.
- Instructions de réduction de la taille des lots.
- Plan courant.
- Budget de sortie suivant.
- Budget restant.
- Configuration de raisonnement suivante.
- Contexte transmis.
- Compaction éventuelle.
- Compteurs de récupération.

Compare structurellement la requête ayant échoué avec la requête suivante.

Détermine si la continuation modifie réellement les conditions d'échec ou se contente de renouveler une requête presque identique.

Produis notamment le tableau :

Élément| Tour tronqué| Tour de récupération| Différence effective
Modèle| | | 
Thinking| | | 
Reasoning effort| | | 
Budget de sortie| | | 
Budget restant| | | 
Taille du contexte| | | 
Instructions| | | 
Historique| | | 
Contrats d'outils| | | 
Résultats persistés| | | 
Taille du lot demandé| | | 

N'invente aucune valeur pour remplir les cellules indisponibles.

---

22. Limites et interaction des compteurs

Identifie toutes les limites susceptibles de terminer un traitement :

- Nombre maximal de tours.
- Nombre maximal de pas côté extension.
- Nombre maximal de continuations.
- Nombre maximal de retries.
- Nombre maximal de récupérations sélectives.
- Budget global.
- Quota projet.
- Quota fournisseur.
- Timeout HTTP.
- Timeout du bridge.
- Expiration des leases.
- Limites de boucle improductive.
- Completion Guard.

Le rapport précédent mentionne notamment une limite de 50 pas côté extension et des continuations bornées côté Gateway.

Vérifie les valeurs et leur emplacement exact.

Détermine comment ces différents compteurs interagissent.

Vérifie s'ils sont :

- Conservés entre les tours.
- Conservés après compaction.
- Conservés après reprise.
- Réinitialisés.
- Persistés.
- Indépendants.
- Comptabilisés plusieurs fois pour un même événement.

Identifie les situations où une limite technique peut interrompre une récupération alors que le budget fonctionnel n'est pas encore épuisé.

---

23. Génération incrémentale et outils natifs

Approfondis l'interaction entre D06, D07 et D08.

Vérifie le contrat actif de :

- "files_read".
- "changes_propose".
- "plan_update".
- Les autres outils intervenant dans les jobs étudiés.

Fournis les schémas JSON complets lorsqu'ils sont accessibles dans les ressources signées autorisées.

Analyse en particulier :

- Les opérations CREATE, EDIT, REPLACE et DELETE.
- La lecture partielle.
- Les limites de taille des arguments.
- Les limites de taille des résultats.
- La taille maximale des propositions.
- Le regroupement des fichiers.
- La génération successive d'un même fichier.
- La consommation de tokens par les propositions de modification.
- Les instructions imposant ou encourageant des lots cohérents.
- Les instructions réellement injectées après troncature.

Détermine si le harnais peut réduire lui-même le périmètre d'une demande de génération ou si cette décision est exclusivement déléguée au LLM.

Identifie les différences entre la capacité théorique de génération incrémentale et son utilisation réellement observée.

Vérifie qu'aucun appel tronqué n'est exécuté et qu'aucun appel complet déjà exécuté n'est rejoué sans contrôle.

---

PARTIE G — CONTEXTE, CACHE ET CONSOMMATION

24. Construction du contexte et PromptCatalog

Analyse les méthodes pertinentes de "PromptCatalog.java", "PromptSource.java", "ToolCatalog.java" et les composants consommateurs.

Vérifie le plafond historique de 65 536 caractères mentionné dans l'inventaire.

Détermine à quoi il s'applique exactement :

- Composition du prompt.
- Résultat d'outil.
- Instruction particulière.
- Ensemble des messages.
- Autre mécanisme.

Ne confonds pas caractères, octets et tokens.

Pour chaque requête étudiée, identifie lorsque possible :

- Taille du system prompt.
- Taille des instructions de gouvernance.
- Taille des prompts spécialisés.
- Taille des schémas d'outils.
- Taille de l'historique.
- Taille des résultats d'outils.
- Taille du plan.
- Taille des résumés.
- Taille des instructions de continuation.
- Taille totale du payload.

Distingue les mesures exactes des estimations.

Ne convertis pas arbitrairement un nombre de caractères en nombre de tokens.

---

25. Compaction et cache

Reconstitue les méthodes responsables de :

- La compaction préventive.
- La compaction déclenchée par le budget.
- La sélection de la fenêtre récente.
- La production du résumé.
- La validation du résumé.
- La conservation du registre de lecture.
- La restauration du contexte.
- La stabilité du préfixe.
- La réutilisation des résultats d'outils.
- La détection "CACHE_LOW".
- La détection "CONTEXT_SUMMARY_TRUNCATED".

Vérifie si la compaction intervient avant, après ou pendant la récupération d'une troncature.

Détermine si une continuation peut réinjecter un contexte devenu inutilement volumineux.

Vérifie également si les réponses de raisonnement non exploitables sont réintroduites dans le contexte.

Analyse les interactions entre :

- Réduction du contexte.
- Stabilité du cache.
- Nombre de lectures.
- Nombre de tours.
- Budget de sortie.
- Qualité de la génération.

Ne conclus pas qu'un taux élevé de cache implique nécessairement une bonne performance globale.

---

26. Persistance SQLite des budgets et réponses

Analyse les méthodes concernées de "Store.java".

Approfondis :

- Réservations de tokens.
- États RESERVED et MEASURED.
- Mesure de consommation.
- Mise à jour des quotas.
- Persistance des réponses LLM.
- Persistance du statut de traitement.
- Conservation des compteurs.
- Persistance des continuations.
- Persistance des événements de troncature.
- Reprise après interruption.
- Gestion des réservations non finalisées.

Identifie les interactions réelles avec les tables :

- "reservation".
- "quota".
- "subject_quota".
- "provider_quota".
- "llm_responses".
- "job".
- "progress_events".
- "read_registry".
- "audit".

Vérifie les noms et schémas actuels.

Pour chaque méthode pertinente, fournis la signature, les requêtes SQL utiles, les transactions et les conditions d'idempotence.

Détermine notamment si les tokens consommés par une réponse tronquée sont correctement comptabilisés et si une continuation utilise le budget réellement restant.

Vérifie qu'un retry, une reprise ou un événement dupliqué n'entraîne pas un double comptage.

Les observations des bases doivent rester en lecture seule.

N'effectue aucune opération de déchiffrement non autorisée des contenus persistés.

---

PARTIE H — INVESTIGATION RUNTIME DES INCIDENTS

27. Analyse des logs du 14 décembre 2026

Analyse prioritairement les journaux disponibles du 14 décembre 2026, puis ceux de la journée d'exécution de cette investigation si elle est différente.

Recherche les sources autorisées :

- "ods-extension.log".
- "vibe-trace.log".
- Journaux Gateway.
- Sorties du bridge.
- Journaux rotatifs.
- Événements SQLite.
- Rapports historiques pertinents.

Indique pour chaque source :

- Période couverte.
- Fuseau horaire.
- Taille.
- Rotation.
- Interruptions.
- Éléments absents.
- Limites de corrélation.

Normalise la chronologie en UTC et indique l'heure locale correspondante.

Ne compte pas plusieurs fois le même événement journalisé par différents composants.

---

28. Reconstitution des jobs historiques

Recherche notamment les jobs suivants mentionnés dans les rapports :

Job "b27f5921"

Parcours CODE_GENERATION.

Le rapport indique deux réponses tronquées à 16 384 tokens, sans contenu final utile.

Job "9d177884"

Parcours SONAR_REMEDIATION.

Le rapport indique plusieurs tours de lecture, suivis de deux réponses tronquées et d'un échec "MODEL_RESPONSE_TRUNCATED".

Job "2be53be6"

Parcours SONAR_REMEDIATION.

Le rapport indique des troncatures, un appel "plan_update" complet, un appel "changes_propose" incomplet ignoré, puis un arrêt du bridge aboutissant à "DEPENDENCY_UNAVAILABLE".

Job "445a10f0"

Parcours de remédiation supplémentaire observé en "WAITING_APPROVAL" dans l'inventaire.

Examine son évolution si les traces sont disponibles.

Vérifie les identifiants exacts et les états finaux.

Recherche également d'autres jobs présentant la même signature d'échec ainsi que des jobs réussis comparables.

Les jobs réussis sont importants pour identifier les différences de configuration, de contexte et de stratégie de génération.

---

29. Chronologie détaillée par appel LLM

Pour chaque job analysé, produis une ligne par appel LLM effectivement identifiable.

Job| Tour| RequestId| Modèle| Thinking| Budget demandé| Budget effectif| Input tokens| Cached input| Completion tokens| Reasoning tokens| Contenu utile| Tool calls| Finish reason| Durée| Action suivante

Ajoute si disponible :

- Temps de préparation du contexte.
- Temps avant le premier fragment.
- Temps jusqu'au premier contenu utile.
- Temps de génération.
- Temps d'agrégation.
- Temps de persistance.
- Temps de traitement de la réponse.
- Temps d'attente avant continuation.
- Temps d'exécution des outils.
- Temps de retry.

Ne confonds pas un événement TOOL_ROUND avec un appel fournisseur distinct.

Ne déduis pas la durée d'une phase si aucun événement ne permet de la délimiter.

---

30. Analyse quantitative des performances

Calcule, lorsque les données disponibles le permettent :

- Consommation totale par job.
- Consommation par tour.
- Taux de cache fournisseur.
- Tokens d'entrée non mis en cache.
- Tokens de complétion.
- Tokens de raisonnement.
- Tokens de sortie visible.
- Nombre de réponses sans résultat utile.
- Nombre de troncatures.
- Nombre de continuations.
- Taux de récupération fonctionnelle.
- Durée consommée par les appels échoués.
- Durée consacrée aux continuations.
- Nombre d'appels d'outils.
- Nombre de lectures répétitives.
- Nombre de propositions exploitables.
- Nombre de propositions effectivement appliquées.

Vérifie la sémantique des compteurs retournés par le fournisseur avant de les additionner.

Les tokens mis en cache peuvent constituer une sous-catégorie des tokens d'entrée.

Les tokens de raisonnement peuvent être inclus dans les tokens de complétion.

Ne réalise aucun double comptage.

Ne qualifie pas toute consommation de raisonnement de gaspillage. Distingue la consommation nécessaire au succès d'une tâche de la consommation associée à un échec sans progression observable.

Indique les formules de chaque indicateur calculé.

---

31. Comparaison entre traitements réussis et échoués

Sélectionne les traitements historiques comparables disponibles.

Construis une matrice :

Critère| Traitements réussis| Traitements tronqués| Traitements bloqués
Modèle| | | 
Configuration de raisonnement| | | 
Plafond de sortie| | | 
Taille du contexte| | | 
Nombre de tours| | | 
Nombre de fichiers| | | 
Taille des résultats d'outils| | | 
Type d'opérations| | | 
Compaction| | | 
Cache| | | 
Continuations| | | 
Résultat fonctionnel| | | 
Durée| | | 

Distingue les différences mesurées des différences supposées.

Ne considère pas deux jobs comme directement comparables s'ils utilisent des modèles, projets, tâches ou configurations substantiellement différents.

Aucun nouveau benchmark avec Mistral Vibe n'est obligatoire.

---

PARTIE I — CONTRATS ET TESTS EXISTANTS

32. Inventaire des tests liés à C01

Recherche tous les tests existants concernant :

- ModelBudget.
- ModelSelection.
- Construction des requêtes.
- Propagation de thinking.
- Mapping du raisonnement.
- Traduction des paramètres dans le bridge.
- "openai_payload".
- Gestion des tokens.
- Troncature de texte.
- Troncature d'appels d'outils.
- Récupération sélective.
- Continuation.
- Compaction.
- Détection des boucles.
- Completion Guard.
- Quotas.
- Persistance.
- Reprise.
- Timeouts.
- Mort du bridge.

Pour chaque test :

- Fichier.
- Classe.
- Méthode.
- Scénario.
- Données d'entrée.
- Assertions.
- Composant réellement testé.
- Dépendances simulées.
- Niveau de test.
- Preuve de réussite historique.
- Limites de couverture.

Identifie notamment si un test vérifie réellement la transmission du paramètre de raisonnement jusqu'au payload HTTP ou s'il vérifie uniquement la configuration interne Java.

Identifie si les tests démontrent qu'une continuation produit un résultat exploitable, ou seulement qu'elle est déclenchée.

N'ajoute et ne modifie aucun test pendant cette mission.

Les tests isolés, non intrusifs et autorisés peuvent être rejoués uniquement si cela ne modifie pas les données ni les processus utilisateur.

Sépare les tests rejoués des tests seulement inspectés.

---

33. Vérifications manquantes

Dresse la liste des vérifications nécessaires mais actuellement impossibles.

Pour chacune, précise :

- Question technique à résoudre.
- Pourquoi la preuve actuelle est insuffisante.
- Composant concerné.
- Donnée nécessaire.
- Accès nécessaire.
- Méthode de vérification envisageable.
- Caractère intrusif ou non.
- Autorisation éventuellement nécessaire.
- Impact sur la possibilité de conclure.

Exemples de preuves potentiellement manquantes :

- Payload HTTP final réellement transmis.
- Configuration effective du déploiement LiteLLM.
- Paramètres réellement reçus par le modèle.
- Capacité maximale de sortie du modèle déployé.
- Sémantique des reasoning tokens.
- Trace exacte d'une continuation.
- Exception interne du bridge.
- Valeur effective d'un budget après troncature.

Ne réalise pas une action interdite pour obtenir une preuve manquante.

---

PARTIE J — CONSOLIDATION DES CAUSES

34. Arbre causal

Produis un arbre causal distinguant :

- Symptômes.
- Causes racines confirmées.
- Causes intermédiaires.
- Facteurs aggravants.
- Conséquences fonctionnelles.
- Conséquences sur les performances.
- Hypothèses encore ouvertes.

Représente notamment les interactions entre :

- Configuration du déploiement.
- Plafond signé.
- Capacité réelle du modèle.
- Calcul de ModelBudget.
- Construction de la requête Java.
- Transformation Python.
- SDK Vibe.
- LiteLLM.
- Raisonnement.
- Consommation des tokens.
- Troncature.
- Continuation.
- Génération incrémentale.
- Épuisement du budget.
- Échec fonctionnel.

Pour chaque lien causal, indique son niveau de preuve.

Ne représente pas une hypothèse sous la forme d'un lien causal confirmé.

---

35. Verdict factuel par hypothèse

Produis une matrice exhaustive :

Hypothèse| Description| Preuves favorables| Preuves contradictoires| Informations manquantes| Qualification finale

Utilise les verdicts :

- CONFIRMÉE.
- PROBABLE.
- NON CONFIRMÉE.
- CONTREDITE.
- NON VÉRIFIABLE.

Vérifie particulièrement les affirmations suivantes :

1. Le plafond de sortie est effectivement limité par "ODS_REQUESTED_OUTPUT_TOKENS".
2. Le plafond de 81 920 est réellement supporté par le modèle déployé.
3. "thinking=off" est réellement transmis jusqu'au backend.
4. Le bridge supprime ou transforme le paramètre.
5. Le SDK modifie le payload.
6. LiteLLM ignore le paramètre.
7. Le modèle ne supporte pas le paramètre.
8. Le raisonnement consomme le budget de complétion.
9. La continuation réutilise les mêmes conditions d'échec.
10. La génération incrémentale est insuffisamment exploitée.
11. Une limite fixe empêche une adaptation réellement dynamique.
12. La compaction contribue au problème.
13. Les résultats d'outils contribuent au problème.
14. Les réservations de tokens réduisent incorrectement le budget restant.
15. Les troncatures contribuent directement à la mort du bridge.

Aucune de ces affirmations ne doit être présumée vraie avant investigation.

---

36. Informations nécessaires à l'arbitrage ultérieur de C01

À la fin de l'investigation, fournis un tableau de synthèse permettant à un architecte d'arbitrer ultérieurement entre plusieurs orientations.

Pour chaque problème identifié :

- Mécanisme actuel.
- Composant responsable.
- Méthodes concernées.
- Paramètres concernés.
- Cause confirmée ou non.
- Impact.
- Contraintes de gouvernance.
- Dépendances techniques.
- Risques d'une modification future.
- Tests existants.
- Preuves encore nécessaires.

Ne sélectionne aucune solution.

Ne propose pas de nouvelle architecture.

Ne recommande pas arbitrairement :

- D'augmenter systématiquement le plafond à 81 920.
- De désactiver systématiquement le raisonnement.
- De remplacer le SDK Vibe.
- De supprimer SQLite.
- De supprimer des instructions signées.
- D'augmenter les retries.
- De supprimer la compaction.
- De contourner les quotas.
- De modifier les politiques.

L'investigation doit fournir les éléments nécessaires à l'arbitrage, pas prendre les décisions à la place de l'architecte.

---

PARTIE K — LIVRABLE FINAL

37. Structure obligatoire de investigation-c01.md

Le rapport doit contenir au minimum les sections suivantes :

1. Résumé exécutif factuel.
2. Périmètre et méthode.
3. Environnement et versions.
4. Identification des artefacts étudiés.
5. Rappel des anomalies AUD-FONC-01 et AUD-PERF-01.
6. Architecture réelle de la chaîne LLM.
7. Inventaire exhaustif de ModelBudget.
8. Formules exactes de calcul des budgets.
9. Inventaire exhaustif de ModelSelection.
10. Résolution des modèles et capacités.
11. Inventaire des méthodes de AiService.
12. Construction exacte des requêtes.
13. Inventaire de VibeProvider.
14. Contrat complet Java/Python.
15. Inventaire des providers alternatifs.
16. Inventaire des fonctions de vibe_bridge.py.
17. Analyse détaillée de openai_payload.
18. Analyse du SDK Vibe.
19. Configuration gateway.env.
20. Configuration deployment.json et résolution Spring.
21. Ressources ai-harness-config pertinentes.
22. Ressources ai-policies pertinentes.
23. Matrice de propagation des paramètres.
24. Payloads réellement observés ou reconstruits.
25. Capacités vérifiables des modèles.
26. Détection des troncatures.
27. Stratégie actuelle de récupération.
28. Comparaison des requêtes avant et après continuation.
29. Génération incrémentale et contrats d'outils.
30. Limites, compteurs et Completion Guard.
31. Construction du contexte.
32. Compaction et cache.
33. Persistance des budgets et réponses dans SQLite.
34. Analyse chronologique des logs.
35. Reconstitution des jobs historiques.
36. Statistiques par appel LLM.
37. Analyse de consommation des tokens et latences.
38. Comparaison traitements réussis/échoués.
39. Interaction avec les erreurs du bridge.
40. Inventaire des tests existants.
41. Registre des preuves.
42. Arbre causal.
43. Verdict par hypothèse.
44. Vérifications manquantes.
45. Informations nécessaires à l'arbitrage C01.
46. Contrôle de complétude.
47. Conclusion factuelle non tranchante.

Le rapport doit contenir des diagrammes Mermaid représentant :

- La chaîne de résolution des budgets.
- La propagation des paramètres.
- La construction d'une requête.
- Le transport Java/Python/Vibe/LiteLLM.
- Le traitement d'une réponse.
- Le cycle de récupération d'une troncature.
- Les interactions entre budgets, persistance et continuation.
- L'arbre causal des anomalies.

---

38. Registre des preuves

Chaque constat important doit posséder un identifiant unique.

Format :

ID preuve| Constat| Fichier:ligne| Commit/version| Type de preuve| Extrait ou référence runtime| Qualification| Limites

Pour les méthodes structurantes, les signatures seules ne suffisent pas : inclus les extraits de code nécessaires à la compréhension des calculs et des décisions.

Les extraits doivent être limités aux informations pertinentes et autorisées par les règles de confidentialité de l'entreprise.

---

39. Contrôle de complétude obligatoire

Avant de terminer, calcule :

- Nombre de classes Java examinées.
- Nombre de méthodes Java déclarées.
- Nombre de méthodes Java inventoriées.
- Nombre de fonctions Python déclarées.
- Nombre de fonctions Python inventoriées.
- Nombre de variables de configuration découvertes.
- Nombre de variables documentées.
- Nombre de paramètres LLM identifiés.
- Nombre de paramètres tracés jusqu'au bridge.
- Nombre de paramètres tracés jusqu'au SDK.
- Nombre de paramètres prouvés dans le payload HTTP final.
- Nombre de ressources signées examinées.
- Nombre de jobs analysés.
- Nombre d'appels LLM analysés.
- Nombre de troncatures analysées.
- Nombre de continuations analysées.
- Nombre de tests examinés.
- Nombre de preuves.
- Nombre d'hypothèses confirmées.
- Nombre d'hypothèses encore ouvertes.

Fournis une matrice :

Catégorie| Découvert| Examiné| Non examiné| Non vérifiable| Couverture

Ne déclare pas un inventaire exhaustif si certaines méthodes ou ressources n'ont pas été examinées.

Ne remplace pas l'inventaire des méthodes par une simple liste des classes.

---

40. Gestion des limites du contexte

Compte tenu de la taille potentielle de "AiService.java", de "vibe_bridge.py" et des journaux, procède progressivement.

Organise l'investigation par composant.

Écris les résultats de manière incrémentale dans "investigation-c01.md".

Maintiens une liste des éléments examinés et des éléments restant à examiner.

Réutilise les lectures déjà effectuées lorsque leur version est inchangée.

Ne recommence pas systématiquement l'investigation après une compaction ou une interruption.

Ne tente pas de générer l'intégralité du rapport dans une seule proposition volumineuse.

En cas d'interruption, conserve les résultats déjà produits et documente précisément le point de reprise.

Ne déclare jamais la mission terminée uniquement parce que la réponse du LLM est terminée.

---

41. Confidentialité

Le rapport devra pouvoir être étudié ultérieurement, conformément aux règles de confidentialité de l'entreprise.

Ne reproduis aucune valeur de :

- Mot de passe.
- Token.
- Clé API.
- Clé privée.
- Credential.
- Secret Vault.
- Identifiant d'authentification.

Anonymise les chemins personnels, URLs internes et données métier lorsque nécessaire.

Utilise des identifiants anonymisés stables permettant de corréler les mêmes jobs, requêtes, modèles et événements.

Ne publie ni ne transmets automatiquement le rapport vers un service externe.

---

42. Conditions finales de terminaison

L'investigation est terminée lorsque :

- Les méthodes de ModelBudget sont exhaustivement documentées.
- Les méthodes de ModelSelection sont exhaustivement documentées.
- Les méthodes pertinentes de AiService sont détaillées avec leurs algorithmes réels.
- Les méthodes de VibeProvider sont documentées.
- Les fonctions de vibe_bridge.py sont inventoriées.
- Les transformations de openai_payload sont expliquées.
- Le rôle réel du SDK Vibe est établi dans la limite des accès.
- Les configurations de build et de runtime sont identifiées.
- Les formules exactes des budgets sont fournies.
- Les paramètres LLM sont tracés jusqu'à la dernière frontière vérifiable.
- La stratégie de récupération des troncatures est reconstituée.
- Les jobs historiques sont analysés lorsque leurs traces sont disponibles.
- Les métriques sont calculées sans double comptage.
- Les causes confirmées sont distinguées des hypothèses.
- Les preuves manquantes sont explicitement recensées.
- Le rapport "investigation-c01.md" est réellement créé.
- L'état Git final confirme l'absence de modifications non autorisées des sources et configurations.

Dans ta réponse finale, indique :

1. Le chemin du rapport produit.
2. Les statistiques de couverture.
3. Les causes confirmées.
4. Les causes non confirmées.
5. Les principales limites de vérification.
6. La confirmation qu'aucune correction n'a été appliquée.

Commence immédiatement l'investigation technique réelle.

Ne te limite pas à restituer ce plan.

Ne choisis aucune solution corrective.

Ne modifie rien.

N'invente rien.

Produis une photographie technique exacte, argumentée et vérifiable des mécanismes de budget, de raisonnement, de transmission des paramètres et de récupération des troncatures actuellement implémentés dans ODS-Entreprise.