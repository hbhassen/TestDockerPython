# ODS-Entreprise — Prompt d'implémentation : VSIX autonome avec runtimes Java et Python embarqués

**Statut :** nouveau prompt d'implémentation autonome, demandé le 21 décembre 2026. Il complète les références historiques sans les remplacer. Il ne constitue pas un rapport d'audit ni une preuve que les runtimes sont déjà embarqués.

## 1. Mission impérative et résultat attendu

Agis comme un architecte senior Java, Python, TypeScript, VS Code, packaging hors ligne des dépendances, sécurité des distributions, intégrité des ressources et qualification E2E.

Implémente réellement l'autonomie d'exécution de l'extension ODS-Entreprise. Le VSIX final local, signé par la procédure existante, doit contenir l'intégralité des runtimes, binaires, bibliothèques et dépendances nécessaires au fonctionnement propre de l'extension et de son harnais. Sur un poste utilisateur compatible, avec VS Code installé, l'installation du VSIX doit suffire pour démarrer la Gateway Java, le bridge Python/Vibe, SQLite et exécuter les parcours du produit sans installation préalable de Java, Python, pip, d'un SDK, ni d'autres outils externes indispensables au harnais, sans droits administrateur supplémentaires et sans téléchargement de runtime à la première utilisation.

Le VSIX doit être autonome **pour son runtime logiciel interne** ; il n'est pas exigé qu'un poste non connecté puisse utiliser des fournisseurs LLM, Vault, GitLab, les dépôts, services de qualité/sécurité ou serveurs MCP distants. Conserver la connectivité autorisée nécessaire, les authentifications, les certificats, les politiques et les configurations existants. Ne pas substituer des services locaux fictifs aux services réels. Les outils de projet (compilateur, build, tests d'un langage, dépendances métier du projet) ne sont pas assimilés au runtime propre du harnais : inventorier ces usages, embarquer ceux qui sont nécessaires à toutes les fonctions internes promises sur la cible supportée ; pour les dépendances propres à un projet ou à un service externe, conserver les contrats préexistants, distinguer la portée et signaler les prérequis effectivement inévitables. Ne jamais prétendre qu'un parcours complet est autonome s'il exige encore un outil externe indispensable au harnais.

Réutilise l'architecture TypeScript → Gateway Java → SQLite et Python/Vibe, le Warm Bridge, les composants et contrats actuels, ai-harness-config, ai-policies, gateway.env, deployment.json et la chaîne de ressources signées. Préserve intégralement Phases 1 et 2, C01–C08 et toutes les évolutions E effectivement intégrées (E01/E02/E03 suivant leur état réel), y compris le design historique des messages, outils, plan épinglé, boutons Aperçu/Source/Copier, gouvernance, droits, Smart Resume, AutoApply, approbations et diagnostics. Ne crée ni service, ni base, ni nouvel orchestrateur, ni appel LLM supplémentaire pour gérer les runtimes.

Références à lire avant modification : [externalisation](./0-evoltion.md), [Phase 1](./0-refont.txt), [Phase 2](./0-pahse2.md), [C01](./0-c01.md), [C02–C07](./0-c02-c07.md), [C08](./0-C08.md), [E01](./0-E01.md), [E03](./0-E03.md), [campagne E2E](./0-test-auto.md), [interface historique](./0-interface-messages-llm-utilisateur-outils-RECONSTITUE.md). Ces liens identifient les décisions à préserver ; le code du dépôt cible et les sources de build réellement disponibles font preuve de l'état implémenté. Ne présume pas l'existence des noms de fichiers et classes illustratifs de ce prompt.

## 2. Arbitrage d'architecture imposé

Retenir des distributions **embarquées, relocatables, spécifiques aux plateformes supportées, qualifiées et résolues explicitement par chemin absolu**. Le JRE et Python sont des composants préparés au build et intégrés au VSIX ; l'exécution ne fait jamais dépendre le lancement de la présence du runtime système.

- Java : embarquer un JRE compatible avec les classes effectivement produites, la version de Java/Spring ciblée, les modules requis, les dépendances natives et les contraintes de la distribution. Un runtime complet approuvé ou une image modulaire construite au build sont acceptables ; choisir sur preuves de compatibilité et de taille. Ne pas imposer arbitrairement une version de Java ni supprimer des modules nécessaires à la réflexion, au TLS, au SQLite natif, à l'encodage, au chargement dynamique, aux services ou à toute fonction existante. Si l'extension a réellement besoin d'un compilateur Java pour une fonctionnalité interne, le JRE seul n'y suffit pas : qualifier et embarquer le composant complémentaire nécessaire ou signaler ce blocage avant qualification.
- Python : embarquer une distribution CPython relocatable approuvée pour la cible, sa bibliothèque standard utile, Vibe et toutes ses dépendances directes/transitives réelles, modules natifs et données requises (dont certificats/ca si autorisés et nécessaires). Préparer les paquets au build, pas à l'installation utilisateur ; aucune dépendance au Python, pip, PYTHONPATH ou site-packages du poste. Ne pas simplement copier un venv contenant des chemins absolus, ni omettre les extensions binaires. Démontrer que les mécanismes d'import, métadonnées de distributions et ressources, subprocess, codecs et TLS fonctionnent depuis l'emplacement final.
- Les autres composants impératifs de l'extension (application Gateway, driver SQLite natif/API, bridge et scripts, exécutable ou module fournisseur, dépendances Node empaquetées, ressources signées, éventuellement clients/CLI effectivement indispensables) doivent être présents et résolus localement pour chaque cible. Le runtime de Node de l'Extension Host VS Code peut être utilisé conformément au contrat de VS Code ; aucun Node/npm système nécessaire en runtime si le produit n'en a pas besoin pour une autre opération interne. Une commande d'un projet cible ne doit pas accidentellement utiliser les runtimes privés du harnais : leur usage est explicitement réservé à la fonction interne et aux opérations pour lesquelles le contrat le prévoit.

### Architecture logique indicative (à adapter au dépôt réel, sans nouveaux services)

~~~text
VS Code installé
  Extension Host TypeScript
    Résolution des ressources au chemin absolu de l'extension installée
    Vérification compatibilité / intégrité via mécanisme existant
      runtimes/<plateforme>-<architecture>/java/.../java[.exe]
      runtimes/<plateforme>-<architecture>/python/.../python[.exe]
      application Gateway + dépendances
      scripts Vibe / bridge + dépendances Python et natives
      données et manifestes signés actuels
    Gateway Java lancée avec le JRE embarqué
      SQLite (données durables hors répertoire signé)
      VibeProvider / Warm Bridge
        Python embarqué + vibe_bridge.py + paquets empaquetés
        fournisseur LLM d'entreprise via configuration autorisée
~~~

Les chemins ci-dessus sont un exemple de disposition, pas l'affirmation d'une arborescence existante ni l'obligation de créer un dossier précis. Conserver les emplacements et mécanismes actuels lorsqu'ils assurent l'invariant.

## 3. Inventaire ciblé au sein de l'implémentation — pas d'audit séparé

Avant la première modification, inspecter les fichiers et leurs lignes : package.json (activation, engines.vscode, cible et commandes de packaging), scripts de build, configuration des dépendances Java et Python, gateway.env, deployment.json, ressources signées, mécanismes de vérification, code de lancement Gateway et Python, VibeProvider, vibe_bridge.py, lifecycle Warm Bridge, chemins de SQLite, intégration des outils et procédures existantes. Rechercher les appels à Java, javaw, Python, py, pip, Node/npm, exécutables natifs, scripts shell/PowerShell, résolution PATH, variables d'environnement et téléchargements en runtime. Relever les dépendances implicites à une installation système (bibliothèques, certificats, redistribuables OS, modules natifs et chargement de DLL).

Produire la matrice « composant / rôle / obligatoire pour le harnais ou dépendance de projet / source et version / plateforme et architecture / fichier:ligne / mode de résolution actuel / cible embarquée / preuve de test ». Déduire les versions minimales et compatibilités des fichiers réels et de la documentation officielle correspondant à la version retenue, sans présumer une version de JDK, CPython, VS Code ou Vibe. Détecter la cible locale de l'entreprise et les cibles effectivement supportées et annoncées par le produit. Ne pas annoncer une plateforme non qualifiée.

## 4. Exigences individuelles AR01–AR60

### A. Compatibilité, périmètre et qualification des distributions
- **AR01** — Fixer l'état de référence (commit, versions, plateforme, architecture, manifeste, VSIX, taille et empreintes) avant le changement.
- **AR02** — Déduire la version minimale de Java de la compilation effective, des plugins, dépendances et classes ; documenter toute montée de version nécessaire.
- **AR03** — Choisir un runtime Java approuvé, redistribuable, avec version précisément verrouillée, provenance et empreinte vérifiée, compatibles avec la cible OS/architecture.
- **AR04** — Déduire la version Python réellement requise par Vibe, les SDK et les dépendances verrouillées ; qualifier la compatibilité des extensions natives et de l'ABI.
- **AR05** — Choisir une distribution Python autorisée, relocatable, redistribuable, de version précise et d'intégrité vérifiée ; inclure la bibliothèque standard et les données utiles.
- **AR06** — Inventorier les plateformes (OS, architecture, ABI, version OS minimale) réellement supportées. Émettre un VSIX cible par combinaison nécessaire ; si un paquet multi-cibles est déjà prévu, vérifier la sélection et justifier sa taille. Refuser proprement une cible non supportée.
- **AR07** — Inventorier les bibliothèques natives indispensables et leurs redistribuables autorisés ; démontrer leur disponibilité dans la distribution ou en tant que composants garantis de l'OS minimal. Ne pas supposer qu'un VC++ redistribuable ou une autre bibliothèque optionnelle est installé.
- **AR08** — Distinguer runtime interne, services externes réseau indispensables et outils de projet. Tout exécutable interne obligatoire doit faire partie du VSIX ; signaler chaque exception de projet réelle et son impact de façon explicite.

### B. Build reproductible et assemblage
- **AR09** — Adapter la chaîne de build réelle, et non créer un packaging parallèle non maintenu. Conserver les modes DEBUG et NORMAL et les configurations existantes.
- **AR10** — Obtenir les runtimes et dépendances au moment du build via les sources approuvées (dépôts/artifactory internes réellement disponibles), avec versions et empreintes fixées ; pas de téléchargement dynamique non contrôlé.
- **AR11** — Préparer le JRE dans le staging du VSIX. Si une image JRE modulaire est produite, vérifier l'ensemble des modules dynamiques, TLS, encodages, services, accès JNI et mécanismes requis ; préférer un JRE complet approuvé en cas de preuve insuffisante.
- **AR12** — Préparer Python et les dépendances au build depuis les distributions/wheels compatibles avec la cible, en installant dans une arborescence relocatable réelle ; conserver les ressources, métadonnées et fichiers de licence nécessaires.
- **AR13** — Verrouiller et contrôler toutes les dépendances Python directes et transitives (Vibe, SDK, clients réseau et modules connus réellement utilisés), y compris les extensions natives et ressources de package.
- **AR14** — Construire sans dépendance de runtime à un venv du développeur, pip système, cache global, HOME du build, chemins de staging, installation Maven locale ou dépôt d'origine.
- **AR15** — Vérifier les fichiers effectivement présents dans l'archive VSIX, ses filtres d'empaquetage, répertoires, droits d'exécution, extensions, bibliothèques natives et ressources ; détecter les omissions silencieuses.
- **AR16** — Intégrer la Gateway Java et toutes ses dépendances nécessaires, Python et ses scripts, ressources natives et données autorisées. Vérifier la compatibilité entre versions de runtime et application avant signature.
- **AR17** — Ne pas embarquer les caches de build, venv de développement, archives inutiles, sources de test, identifiants, clés privées, tokens ou données de l'utilisateur. Conserver les mécanismes existants de déploiement des secrets/configurations.
- **AR18** — Établir un inventaire de composition logiciel (SBOM ou format équivalent existant), licences/avis applicables, versions, empreintes et provenance des runtimes/dépendances ; vérifier autorisation de redistribution et règles internes.
- **AR19** — Vérifier la taille de l'artefact, l'espace disque nécessaire à l'installation et le coût mémoire/démarrage. Éviter les duplications inutiles sans sacrifier la complétude ; documenter le delta et les contraintes.
- **AR20** — Le build local doit échouer clairement si une distribution, dépendance, licence requise, empreinte ou fichier obligatoire manque ou est incompatible ; pas de VSIX annoncé autonome à partir d'un staging partiel.

### C. Résolution et démarrage autonome
- **AR21** — Résoudre la racine de l'extension à partir de son API/URI installée réelle, jamais depuis le répertoire courant du workspace ni le chemin absolu de la machine de build.
- **AR22** — Déterminer le runtime et l'architecture correspondant à l'hôte effectif de l'Extension Host, pas seulement à la machine qui affiche VS Code ; qualifier uniquement les modes locaux/distants officiellement supportés par le produit.
- **AR23** — Utiliser un chemin absolu contrôlé de l'exécutable Java embarqué pour lancer la Gateway, et celui de Python embarqué pour le bridge ; aucune résolution de ces exécutables via PATH en runtime normal.
- **AR24** — Transmettre à la Gateway le chemin Python embarqué selon le mécanisme de configuration interne fiable existant, et le propager à VibeProvider/au pool ; identifier précisément les paramètres réels et éviter une nouvelle source contradictoire.
- **AR25** — Construire les arguments de lancement en listes structurées avec échappement correct par API de processus ; ne pas concaténer une ligne shell à partir des chemins utilisateur. Tester espaces, Unicode et longueurs autorisées.
- **AR26** — Définir un environnement du processus enfant cohérent et ciblé : variables nécessaires aux runtimes empaquetés, neutralisation des chemins de modules Java/Python système qui pourraient changer leur comportement, sans modifier globalement l'environnement du poste ni supprimer les variables réseau/certificats explicitement autorisées.
- **AR27** — Contrôler l'isolation des imports Python (chemins explicites, bibliothèques empaquetées, user-site désactivé si compatible). Vérifier que les modules effectivement chargés proviennent des répertoires attendus ; ne pas activer un mécanisme incompatible avec Vibe.
- **AR28** — Traiter la résolution des dépendances natives à l'aide des mécanismes supportés par la distribution et l'OS. Ne pas charger une bibliothèque arbitraire depuis le projet ou un chemin externe contrôlé par l'utilisateur.
- **AR29** — Ne pas lancer pip install, téléchargement de JRE/Python, installateur OS, modification de PATH global, registre, tâche privilégiée ou gestionnaire de paquet au démarrage ou à l'installation du VSIX.
- **AR30** — Préserver les données mutables de SQLite, logs autorisés, paramètres utilisateur et caches métier dans leurs emplacements durables existants, distincts des ressources empaquetées et signées. Si Python nécessite un cache de bytecode, l'empêcher d'altérer les ressources signées ou le rediriger selon une stratégie autorisée.
- **AR31** — Vérifier la version, la plateforme, la présence et la disponibilité réelle des exécutables avant lancement ; utiliser les contrôles d'intégrité existants, sans appeler le LLM pour un test de santé.
- **AR32** — Si un runtime est corrompu, manquant ou incompatible, ne pas basculer silencieusement vers Java/Python système. Émettre une erreur fonctionnelle claire, classifiée, diagnostic détaillé en DEBUG, et indiquer la procédure autorisée de réinstallation. Ne pas démarrer partiellement un harnais non fiable.

### D. Intégrité, configuration et gouvernance
- **AR33** — Conserver gateway.env, deployment.json, ai-harness-config et ai-policies, leurs responsabilités, leurs règles de validation et leur externalisation. Les paramètres de runtime relatifs à la distribution restent internes et vérifiés ; pas de chemins machines figés dans la configuration partagée.
- **AR34** — Inclure les nouveaux fichiers exécutables, bibliothèques, scripts, distributions/manifestes pertinents dans le périmètre de l'inventaire d'intégrité et de signature conforme au mécanisme existant. Ne pas inventer une autre autorité de signature.
- **AR35** — Régénérer les ressources signées après assemblage final, avec la procédure et les clés déjà autorisées dans l'environnement de build local. Vérifier leurs signatures et empreintes depuis le VSIX installé. Aucun changement de clés ou d'accès sans autorisation.
- **AR36** — Préserver le moniteur d'intégrité optimisé C05 ; intégrer la volumétrie des runtimes sans lecture exhaustive à chaque tour, sans affaiblissement du niveau de garantie historique. Mesurer coût et stratégie effective.
- **AR37** — Vérifier la provenance et les avis de sécurité des versions retenues via les sources approuvées et les politiques de livraison ; ne pas introduire une distribution non qualifiée parce qu'elle est petite. Prévoir une mise à jour des runtimes au build/upgrade VSIX gouvernés.
- **AR38** — Conserver TLS, certificats, proxy et accès Vault/GitLab/fournisseurs autorisés selon les mécanismes existants. Ne pas désactiver la validation des certificats pour rendre Python ou Java fonctionnel.
- **AR39** — Les privilèges sont ceux de l'utilisateur entreprise ; aucune installation administrateur ni modification hors du périmètre autorisé. Respecter les restrictions, permissions et approbations existantes.
- **AR40** — Préserver DEBUG/NORMAL : logs structurés uniquement selon le mode et les règles historiques ; ne pas publier de secrets, de credentials ni de données d'environnement sensibles. En NORMAL pas de nouveaux fichiers de log.

### E. Exécution, reprise, mises à jour et non-régression
- **AR41** — Réutiliser la séquence de démarrage et le health check réels Gateway, SQLite, Warm Bridge ; préserver la garantie de readiness avant tout tour.
- **AR42** — Réutiliser le pool de Warm Bridges existant, chaque processus exécuté avec le Python embarqué, pas de nouveau pool/service créé par le packaging. Conserver les contrats stdin/stdout/stderr, UTF-8 et corrélations.
- **AR43** — Préserver les règles de temps limite, retries, annulation, arrêt contrôlé, nettoyage de ressources, restart et Smart Resume ; aucun processus orphelin créé lors d'un échec ou remplacement de runtime.
- **AR44** — Garantir que les usages Python auxiliaires propres au harnais (scripts, modules, fournisseurs, éventuels sous-processus internes) utilisent la distribution empaquetée ; identifier chaque lanceur réel et vérifier aucune fuite vers le système.
- **AR45** — Préserver les outils natifs et MCP, leurs contrats, permissions, validations et approbations ; pour les binaires utilisés par les fonctions internes, inventorier et embarquer lorsque indispensables et redistribuables. Si une dépendance obligatoire non distribuable reste, déclarer la non-conformité plutôt que la masquer.
- **AR46** — Ne pas détourner arbitrairement les commandes des projets vers les runtimes internes. Déterminer le contrat de sélection de leurs outils et conserver les workflows métier existants.
- **AR47** — Une mise à jour VSIX doit sélectionner la nouvelle version du runtime au chemin de la nouvelle extension, sans réutiliser par erreur l'ancien environnement, tout en préservant les données durables et migrations existantes.
- **AR48** — Qualifier coexistence d'installations/profils autorisés, éventuelles installations DEBUG/NORMAL, isolation Gateway/SQLite et fermeture avant mise à jour. Ne pas supprimer un processus ou répertoire appartenant à une autre instance.
- **AR49** — Désinstallation/réinstallation doit respecter la politique existante de conservation et restauration des données, et ne pas supprimer des installations Java/Python système ou globales.
- **AR50** — Maintenir toutes les fonctionnalités antérieures, notamment budgets et tokens C01, fiabilité C02–C08, E01/E02/E03 selon disponibilité, interface historique, plan, approbations, parcours de qualité, sécurité, Git et autres onglets réels. Le packaging n'autorise aucun changement fonctionnel non nécessaire.

### F. Qualification réelle et traçabilité
- **AR51** — Construire localement les VSIX DEBUG et NORMAL sur la chaîne approuvée et sur chaque cible déclarée. Documenter les versions de build minimales JDK, Python, Node/npm, outils VS Code et OS, distinctes des prérequis runtime.
- **AR52** — Vérifier l'archive par liste d'entrées, empreintes et exécution réelle installée. Les tests lancés depuis le dépôt source ou un environnement de développement ne suffisent pas.
- **AR53** — Disposer d'un environnement de qualification représentatif sans Java/Python/pip externes ni dépendances de runtime installées, en compte standard ; le runner de test indépendant peut fonctionner ailleurs ou avec son interpréteur dédié sans fournir de runtime à l'extension. Prouver l'absence de dépendances via inspection des processus et chemins résolus. Retirer des chemins de lancement en environnement de test contrôlé sans modifier le système utilisateur.
- **AR54** — Tester une installation VSIX neuve dans VS Code TEST avec profil distinct clair, user-data-dir/extensions-dir de test et version exacte du VSIX. Le test doit déclencher les fonctions sur ce VSIX installé, jamais une fenêtre VS Code de développement lancée à partir des sources.
- **AR55** — Tester avec Java/Python système conflictuels, JAVA_HOME/PYTHONHOME/PYTHONPATH non attendus et PATH contenant des versions différentes dans l'environnement de test. L'extension doit choisir ses runtimes embarqués sans modifier les installations externes.
- **AR56** — Tester la première activation sans accès aux dépôts d'artefacts/gestionnaires de paquets, mais avec les services métier autorisés accessibles pour le parcours réel. Vérifier qu'aucune installation ou récupération de runtime n'est demandée. Tester aussi le cas où les services réseau métier sont indisponibles : démarrage local distinct et erreurs honnêtes de connectivité.
- **AR57** — Réutiliser test_automatique indépendant du dépôt produit, configuration de projet de test paramétrable, GLM réel via politique autorisée, tous les onglets et parcours disponibles. Tester les aspects du harnais, non la qualité intrinsèque du modèle.
- **AR58** — À chaque test et fin de campagne, restaurer le projet et son état initial (fichiers, refs, index et changements préexistants) et supprimer uniquement les branches créées par les tests. Préférer une copie/worktree dédié, et bloquer la campagne en cas d'incertitude sur la restauration plutôt que détruire du travail.
- **AR59** — Conserver logs DEBUG autorisés de l'extension et logs du runner, traces de lancement/chemins et versions effectives, résultats structurés et captures dans un dossier de campagne non suivi, avec mesures de taille, démarrage, mémoire, latence, tokens, erreurs, retries et exceptions ; distinguer mesures et inconnues.
- **AR60** — Interdire une déclaration d'autonomie avant tous les contrôles bloquants. Donner les preuves, contrats exacts, fichiers modifiés et reste à faire ; une dépendance externe interne, un test non réalisé ou une plateforme non qualifiée doivent rester visibles.

## 5. Exemples de contrats de résolution (illustratifs)

Les noms ci-après sont conceptuels. Réutiliser les interfaces réelles plutôt que créer arbitrairement un type, classe ou message supplémentaire. Pour chaque lancement, fournir au minimum : racine validée de l'extension, cible effective, chemin canonique absolu du binaire, version attendue, empreinte couverte par le manifeste, arguments structurés, environnement de processus validé et répertoire de travail approprié. Le mécanisme de retour doit distinguer ressource absente, incompatible, intégrité refusée, processus non démarré, processus démarré mais indisponible, prêt. Réutiliser les erreurs C02/C03/C08, l'identité de processus et les mécanismes de timeout/annulation existants.

~~~text
activation
  -> resolveInstalledExtensionRoot()
  -> resolveSupportedTarget(extensionHost)
  -> validateExistingSignedManifest(target)
  -> resolveVerifiedBundledJava(target)
  -> resolveVerifiedBundledPython(target)
  -> startExistingGateway(javaPath, applicationArgs, approvedEnvironment)
  -> startExistingWarmBridge(pythonPath, bridgeArgs, approvedEnvironment)
  -> existingHealthCheckWithoutLLM()
  -> ready OR existingClassifiedFailure
~~~

Ce pseudo-code décrit la séparation des responsabilités, pas une séquence de lancement impérativement nouvelle : si Java démarre Python via VibeProvider, conserver cette responsabilité exclusive. Ne pas créer un bridge supplémentaire dans TypeScript. Aucun fallback invisible vers les exécutables du système.

Exemple de contrôle de chemins : pendant le test, l'observation du processus Java et de son runtime effectif (chemin exécutable et home) doit pointer vers la distribution de l'extension installée ; celle du processus Python (chemin exécutable, prefix, chemins d'import et modules Vibe) vers la distribution Python empaquetée, et non vers la machine de build. Inspecter uniquement les informations autorisées via les diagnostics existants et les instruments de test ; ne pas ajouter un endpoint de diagnostic de production.

## 6. Matrice de qualification AT01–AT36

| ID | Test | Attendu impératif |
|---|---|---|
| AT01 | Inventaire code, manifestes, dépendances, versions, OS minimal | Liste complète et preuves fichier:ligne. |
| AT02 | Build local DEBUG | VSIX local construit, runtimes et dépendances embarqués, empreinte enregistrée. |
| AT03 | Build local NORMAL | VSIX construit, même autonomie et gouvernance, séparation de logs. |
| AT04 | Dépendance de staging manquante | Build autonome refusé clairement. |
| AT05 | Empreinte de distribution invalide | Arrêt du build, aucun artefact réputé valide. |
| AT06 | Inspection VSIX et licences/SBOM | Ensemble complet requis pour la plateforme, pas de donnée de build superflue/secrète. |
| AT07 | Installation sur VS Code TEST sans Java ni Python système | Activation et Gateway réelles sans installation externe. |
| AT08 | Première demande GLM réelle | Warm Bridge et fournisseur opérationnels, modèle autorisé et traces corrélées. |
| AT09 | Inspection chemins effectifs Java et versions | JRE empaqueté utilisé, indépendamment de PATH/JAVA_HOME. |
| AT10 | Inspection Python, imports de Vibe/SDK/modules natifs | Python et paquets empaquetés, aucune dépendance au user-site. |
| AT11 | JAVA_HOME/PATH conflictuels | Aucun lancement du Java système, pas de modification globale du poste. |
| AT12 | PYTHONHOME/PYTHONPATH/python/py conflictuels | Aucun lancement/import externe interne au harnais. |
| AT13 | Répertoire d'installation avec espaces et caractères Unicode | Lancement structuré correct, ressources et scripts trouvés. |
| AT14 | Extension installée hors répertoire de build | Absence de chemin absolu de construction résiduel. |
| AT15 | Pas d'accès dépôt de dépendances au runtime | Aucun téléchargement/installation de runtime ; fonctions locales disponibles. |
| AT16 | Service LLM indisponible, réseau de test contrôlé | Erreur fournisseur honnête ; aucun fallback d'installation runtime. |
| AT17 | TLS et proxy autorisés réels | Gateway et Python conservent validation TLS et configuration. |
| AT18 | Bibliothèque native SQLite chargée et écritures durables | Persistance, migrations et reprise réelles, aucun outil SQLite externe requis sauf contrat explicitement autorisé non indispensable. |
| AT19 | Bibliothèque native Python requise | Import et opération réelle réussis sur cible qualifiée. |
| AT20 | Runtime absent/corrompu dans copie de test | Erreur classifiée, intégrité bloque, aucun fallback système. |
| AT21 | Plateforme non supportée (fixture de sélection) | Refus explicite sans lancement du mauvais binaire ; pas de fausse qualification de plateforme. |
| AT22 | Restart Gateway | Reprise instance/SQLite et JRE correct, pas de processus orphelin. |
| AT23 | Restart/recyclage Warm Bridge | Python embarqué utilisé, contexte et génération cohérents. |
| AT24 | Arrêt/annulation pendant un tour ou outil | Pas de double effet et nettoyage selon contrats. |
| AT25 | Reconnexion et Smart Resume | Résultats durables restaurés, compteurs corrects. |
| AT26 | Outils natifs internes réels | Fonctionnent sans outil externe indispensable oublié. |
| AT27 | Outils MCP autorisés disponibles | Contrats intacts ; dépendances réseau réelles distinguées. |
| AT28 | Commande de projet avec runtime de projet différent | Pas de substitution accidentelle par runtime du harnais ; contrat préservé. |
| AT29 | Tous onglets/parcours réels, approbations et AutoApply | Aucun comportement métier ou graphique dégradé. |
| AT30 | Installer deux versions/profils de test autorisés | Isolation, résolution correcte des chemins, aucun mélange de runtimes ou données. |
| AT31 | Upgrade et migration autorisés, puis reprise conversation | Nouveau runtime et données durables préservées, aucune migration destructrice. |
| AT32 | Désinstallation/réinstallation selon procédure existante | Pas de changement d'installations globales, données selon politique. |
| AT33 | Comparaison taille, démarrage froid/chaud, intégrité et mémoire | Mesures comparables, pas de régression non justifiée. |
| AT34 | DEBUG et NORMAL depuis VSIX réellement installés | Diagnostic conforme ; aucun nouveau log NORMAL ; vérification signée intacte. |
| AT35 | Campagne E2E complète et interruption forcée contrôlée | Logs et résultats conservés, projet restauré, seules branches de test supprimées. |
| AT36 | Relecture des preuves et vérification de chaque cible publiée localement | Tous les gates satisfaits ; aucun PASS sans preuve ni publication production. |

## 7. Neuf Quality Gates obligatoires et livrables

| Gate | Bloquant |
|---|---|
| G01 — Inventaire | Matrice complète des dépendances internes et externes, versions et plateformes prouvées. |
| G02 — Chaîne de build | Versions verrouillées, provenance, licences, dépendances et empaquetage déterministes ; aucune ressource obligatoire omise. |
| G03 — Intégrité | Manifeste, signatures et vérifications existants couvrent la distribution, sans affaiblissement. |
| G04 — Installation autonome | VSIX installé réellement en compte standard, pas de Java/Python/pip externes nécessaires ; aucun téléchargement runtime au premier démarrage. |
| G05 — Fonctionnement réel | Gateway, SQLite, Python/Vibe et GLM réel opérationnels ; preuve des chemins runtime et imports. |
| G06 — Résilience | Échecs, cibles invalides, conflits de PATH, upgrades, reprise et nettoyage qualifiés. |
| G07 — Interfaces et fonctions | Parcours, contrats, policies, autorisations, design historique et modes DEBUG/NORMAL conservés. |
| G08 — Performances et campagne | Mesures de démarrage/charge/mémoire/tokens, qualification test_automatique et restauration des projets. |
| G09 — Preuves | Rapport, traces, artefacts locaux identifiés, limites et couverture exacte ; aucune distribution production. |

Produire **implementation-vsix-runtime-autonome.md**, contenant l'architecture réelle, la matrice d'inventaire, les versions minimales et les sources vérifiées, la liste des fichiers effectivement modifiés et chemins de lancement, les choix et alternatives, les commandes de build réelles, le résultat de la signature, les références de VSIX DEBUG/NORMAL locaux (cible, taille, SHA-256), la nomenclature des composants embarqués, la liste des dépendances métier externes résiduelles et leur justification, la couverture AR01–AR60 et AT01–AT36, les neuf gates, mesures et anomalies, ainsi que toutes les preuves de qualification.

Conserver le dossier de rapport et de campagnes non suivi (nom réel configurable de test_automatique), avec résultats machine-readable et synthèse pour analyse par un LLM, sans publier de traces sensibles ou secrets. Si l'environnement de qualification sans runtimes système est indisponible, ou si une dépendance obligatoire n'est pas fournie, ou si les ressources signées ne peuvent pas être régénérées avec la procédure approuvée, conclure BLOCKED/FAIL sur les gates concernés et indiquer la raison exacte ; ne pas déclarer de réussite à partir de tests simulés ou de la simple présence des exécutables dans une archive.

**Définition finale de terminé :** sur chaque environnement cible qualifié, l'utilisateur standard installe le VSIX local, ouvre l'extension dans VS Code, et utilise le harnais réel et ses fonctionnalités sans devoir installer un JRE, Python, pip ou autre runtime/outil externe nécessaire au fonctionnement interne. Les exécutables, dépendances et ressources réellement employés sont ceux du VSIX vérifié ; les seuls prérequis restants sont ceux de la plateforme VS Code/OS garantie, des services distants autorisés inhérents aux fonctionnalités et des outils propres aux projets explicitement documentés. Aucune régression, aucun droit supplémentaire, aucune alternative fictive, aucune publication en production.
