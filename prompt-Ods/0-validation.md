ODS-ENTREPRISE — FINALISATION INTÉGRALE ET QUALIFICATION LOCALE DU CHANTIER C01

1. Mission principale

Agis comme un architecte logiciel senior, expert en Java, Spring Boot, SQLite, Python, TypeScript, VS Code, Mistral Vibe, LiteLLM, harnais IA agentiques, résilience, optimisation des performances et qualification logicielle.

Le chantier correctif C01 a déjà fait l'objet d'une implémentation importante dans le repository courant.

Ta mission n'est pas de recommencer C01 depuis le début.

Ta mission consiste à :

1. Vérifier exhaustivement l'implémentation actuelle de C01.
2. Comparer le code réel avec toutes les exigences du prompt initial C01.
3. Vérifier la fiabilité des déclarations figurant dans les rapports d'avancement.
4. Identifier les exigences encore incomplètes.
5. Implémenter réellement les corrections manquantes.
6. Clôturer les actions restantes du fichier RAF.md.
7. Régénérer les ressources signées concernées avec la procédure de signature actuellement utilisée.
8. Construire de nouveaux VSIX DEBUG et NORMAL.
9. Installer et tester réellement ces VSIX dans un environnement local.
10. Vérifier le fonctionnement avec les fournisseurs LLM autorisés.
11. Démontrer l'absence de régression des Phases 1 et 2.
12. Produire les preuves nécessaires à la clôture définitive de C01 dans le périmètre local de qualification.

La mission doit aboutir à une implémentation réelle, complète, compilable, fonctionnelle, résiliente et vérifiée.

Une simple analyse, un plan de correction, une liste de recommandations ou une mise à jour documentaire ne constitue pas un résultat suffisant.

---

2. Décisions administratives actualisées

Les informations suivantes remplacent les anciens blocages administratifs figurant dans RAF.md.

B1 — Token de gouvernance

Le token de gouvernance GitLab est désormais validé.

Ne considère plus automatiquement ce prérequis comme bloquant.

Vérifie son fonctionnement réel à travers les mécanismes d'authentification existants, sans afficher ni recopier sa valeur.

Si un nouvel échec survient, établis sa cause réelle au lieu de reprendre simplement le diagnostic historique HTTP 401.

B2 — Accès à ai-policies

L'utilisateur fournira les accès nécessaires au repository des politiques.

Utilise les mécanismes d'authentification et les accès autorisés existants.

Ne demande pas la création d'une nouvelle infrastructure d'authentification.

B3 — Accès aux fournisseurs LLM

L'utilisateur fournira les accès nécessaires à la qualification réelle des modèles.

Utilise exclusivement les services et déploiements autorisés pour les essais.

Respecte les quotas, les restrictions de consommation et les procédures de qualification existantes.

B4 — Signature des ressources

La qualification demandée est exclusivement locale.

Il n'est pas demandé :

- De générer une nouvelle clé Ed25519 de production.
- De demander une nouvelle procédure de signature officielle de production.
- De remplacer les clés publiques actuellement approuvées.
- De préparer une mise en production.
- De publier de nouvelles politiques de production.

Réutilise exactement la procédure de signature actuellement utilisée pour générer et qualifier les VSIX locaux.

Identifie la clé et le mécanisme de confiance existants, sans exposer de clé privée.

Si la signature actuellement utilisée correspond à la clé de qualification "local-test-only", conserve cette procédure et ce périmètre de confiance.

Ne considère plus l'absence d'une nouvelle signature de production comme un blocage de la qualification locale.

Les signatures doivent néanmoins être réelles, cryptographiquement valides et vérifiées par les mécanismes existants.

Il est strictement interdit de désactiver les vérifications de signature pour faire fonctionner le VSIX local.

---

3. Périmètre strictement local

Cette mission concerne exclusivement la correction et la qualification locale du chantier C01.

Les opérations suivantes sont interdites sans autorisation distincte et explicite :

- Publication d'un VSIX en production.
- Distribution du VSIX DEBUG aux utilisateurs finaux.
- Déploiement d'une nouvelle politique en production.
- Remplacement des ressources signées actuellement actives en production.
- Modification de la configuration du service d'inférence de production.
- Push, merge ou publication distante de ressources sans autorisation.
- Modification des clés de confiance de production.
- Utilisation non autorisée d'une clé de signature officielle.
- Désactivation des protections de gouvernance.

Le téléchargement des ressources existantes et l'utilisation des services LLM autorisés pour la qualification locale restent possibles.

La génération locale d'un VSIX NORMAL ne constitue pas une autorisation de distribution.

Les deux VSIX produits doivent être considérés comme des artefacts locaux de qualification.

---

4. Documents de référence obligatoires

Recherche et lis les documents suivants dans le repository et les emplacements documentaires autorisés :

- "0-c01.md" ou le prompt autonome initial d'implémentation C01.
- "refont/c01/RAF.md".
- "refont/c01/c01-avancement.md".
- La matrice de conformité C01 présente dans "refont/c01/".
- Le rapport de correction et de qualification C01 existant.
- "investigation-c01.md".
- "inventaire-technique-ods-phases-1-2.md".
- "audit-phases-1-2.md".
- Les décisions D01 à D13.
- Les rapports de qualification précédemment produits.
- Les consignes de développement, de build et de gouvernance du repository.

Les noms exacts des fichiers peuvent varier. Retrouve leurs équivalents réels.

Ne crée pas de nouveaux rapports redondants lorsque les fichiers de suivi existent déjà.

Le prompt initial C01 constitue le référentiel des exigences.

RAF.md constitue le référentiel des actions restantes.

La matrice de conformité constitue le référentiel du suivi.

Le code actuel, les tests réellement exécutés, les artefacts compilés et les observations runtime constituent les preuves de réalisation.

En cas de contradiction entre un rapport et le code réel, signale la divergence et corrige l'implémentation ou la documentation selon les exigences initialement validées.

---

5. État de départ historique

Le fichier RAF.md du 15 décembre 2026 indique un état de départ de :

- 178 exigences C01.
- 16 exigences VALIDÉES.
- 152 exigences TESTE_PARTIEL.
- 8 exigences BLOQUÉES.
- 2 exigences À_FAIRE.

Les portes G01, G02, G04, G07 et G09 sont déclarées validées.

Les portes G03, G05, G06 et G08 sont déclarées partiellement testées.

Les modifications C01 étaient présentes dans l'arbre de travail et non commitées lors de ce relevé.

Ces informations sont historiques.

Recalcule l'état réel au début de ta mission.

Ne présume pas que les travaux précédemment réalisés sont toujours présents, complets ou correctement qualifiés.

Ne considère pas non plus qu'une exigence TESTE_PARTIEL nécessite automatiquement une réécriture du code.

Elle peut simplement nécessiter une preuve complémentaire.

---

PARTIE A — AUDIT DE CONFORMITÉ DE L'IMPLÉMENTATION EXISTANTE

6. Établir la photographie technique actuelle

Avant toute modification :

- Identifier la branche et le commit.
- Examiner l'état Git.
- Identifier les modifications locales déjà présentes.
- Préserver les modifications utilisateur.
- Identifier les fichiers modifiés pendant C01.
- Identifier les ressources signées actuellement générées.
- Identifier les versions des VSIX disponibles.
- Identifier la configuration réellement embarquée.
- Identifier le profil de build réellement utilisé.
- Identifier les tests ajoutés ou modifiés.
- Identifier les migrations SQLite introduites.

Utilise notamment "git status", "git diff" et les mécanismes d'inspection disponibles.

Ne réalise aucun reset, checkout destructif, nettoyage ou restauration susceptible de supprimer les modifications existantes.

---

7. Vérification exhaustive des exigences C01

Reprends individuellement toutes les exigences du prompt initial.

Décision| Nombre de sous-exigences
C01.1 — Plafonds administrés| 13
C01.2 — Capacités des modèles| 15
C01.3 — Raisonnement| 16
C01.4 — Budgets adaptatifs| 16
C01.5 — Troncatures| 20
C01.6 — Génération incrémentale| 22
C01.7 — Persistance| 25
C01.8 — Contexte et cache| 21
C01.9 — Qualification globale| 30
Total| 178

Vérifie ces nombres et leurs correspondances avec le prompt initial.

Pour chaque exigence, établis :

- Son identifiant exact.
- Sa description initiale.
- Les fichiers concernés.
- Les méthodes réellement implémentées.
- Les tests existants.
- Les preuves de comportement.
- Les éléments manquants.
- La correction éventuellement nécessaire.
- Son état actuel.

Ne considère pas une exigence satisfaite parce qu'une classe, une méthode ou un champ portant un nom correspondant existe.

Vérifie que le mécanisme est réellement appelé dans le chemin d'exécution actif.

Détecte notamment :

- Les méthodes jamais utilisées.
- Les branches inaccessibles.
- Les fonctionnalités implémentées uniquement dans les tests.
- Les paramètres déclarés mais jamais transmis.
- Les configurations sans consommateur.
- Les comportements simulés.
- Les TODO et implémentations provisoires.
- Les fallbacks systématiques neutralisant l'adaptation.
- Les différences entre le code source et les artefacts embarqués.

---

8. Cartographie des fichiers à vérifier

Examine prioritairement les fichiers suivants.

Gateway Java

- "ModelBudget.java"
- "ModelSelection.java"
- "ManagedProviderRegistry.java"
- "AiService.java"
- "VibeProvider.java"
- "ModelProvider.java"
- "MistralProvider.java"
- "MistralStream.java"
- "Store.java"
- "Settings.java"
- "ConfigurationValidator.java"
- "GatewayController.java"
- "JobEvents.java"
- "PolicyService.java"
- "HarnessStore.java"
- "HarnessProvisioner.java"
- "RuntimeIntegrity.java"
- "ContentCipher.java"
- Les migrations SQLite et leurs tests.

Moteur Java

- "WorkspaceTools.java"
- "EngineMain.java"
- "PromptCatalog.java"
- "PromptSource.java"
- "SignedDocuments.java"
- "HarnessBundles.java"
- Les mécanismes de validation des contrats, des chemins et des versions.

Python

- "scripts/vibe_bridge.py"
- "tools/runtime_bundle.py"
- "tools/build.py"
- "tools/provision.py"
- Les tests du bridge et des contrats fournisseurs.

Extension VS Code

- "gateway.ts"
- "view.ts"
- "managed.ts"
- "engine.ts"
- "protocol.ts"
- "debug.ts"
- "review.ts"
- "reviewView.ts"
- Les fichiers de présentation concernés par la non-régression.

Configuration et ressources

- "gateway.env"
- "gateway.env.example"
- "application.yml"
- "deployment.json" généré.
- Le profil "organisation.json" réellement utilisé.
- "ai-harness-config".
- "ai-policies".
- Les manifestes et signatures associés.

Les chemins et références historiques servent à orienter l'investigation. Retrouve les chemins et signatures exacts dans le code courant.

Ne modifie pas systématiquement tous ces fichiers : modifie uniquement ceux dont la correction est justifiée.

---

PARTIE B — CLÔTURE DES ACTIONS LOCALES DU RAF

9. Action A1 — Vérification du facteur limitant du budget

Le RAF indique que cette action est déjà implémentée.

Vérifie néanmoins son fonctionnement réel dans :

- "ModelBudget.java".
- "AiService.java".
- "ModelBudgetTest.java".
- Les diagnostics DEBUG.

Le harnais doit pouvoir identifier la contrainte ayant réellement limité le budget du tour.

Vérifie les facteurs suivants lorsqu'ils sont applicables :

- DEPLOYMENT.
- POLICY.
- CAPACITY.
- CONTEXT.
- QUOTA_REMAINING.
- NEED.

Teste chaque contrainte indépendamment.

Exemple conceptuel :

deploymentLimit = 16384
policyLimit     = 81920
modelCapacity   = 32768
contextLimit    = 10000
quotaRemaining  = 20000
estimatedNeed   = 12000

effectiveOutput = 10000
limitingFactor  = CONTEXT

Vérifie que le facteur déclaré correspond réellement au calcul.

Vérifie que les diagnostics correspondants sont présents dans le build DEBUG et qu'aucun fichier de log technique supplémentaire n'est créé par le build NORMAL.

Ne réimplémente pas ce mécanisme s'il est déjà correct.

---

10. Action A2 — Adaptation effective du raisonnement à l'étape

Complète réellement C01.3.3 et les exigences associées.

Le RAF prévoit de réutiliser le mécanisme "ReasoningIntent" déjà implémenté.

Examine :

- "AiService.java".
- "ReasoningIntent", si présent.
- "ModelSelection.java".
- "ModelBudget.java".
- "VibeProvider.java".
- "scripts/vibe_bridge.py".
- Les profils de raisonnement signés.
- "AiServiceTest.java".
- Les tests Python de traduction des paramètres.

Le niveau de raisonnement doit pouvoir évoluer selon :

- Lecture et inspection.
- Analyse architecturale.
- Planification.
- Génération ciblée.
- Génération complexe.
- Diagnostic d'erreurs.
- Remédiation.
- Récupération après troncature.
- Synthèse finale.

Exemple conceptuel d'algorithme :

intention = résoudreProfilParDéfaut(tâche, agent)

si étape identifiable de manière fiable :
    intention = adapterÀÉtape(intention, étape)

si échec précédent sans progression :
    intention = réévaluerSelonCause(intention)

intention = contraindreSelonCapacitésQualifiées(intention)
intention = contraindreSelonPolitique(intention)
intention = contraindreSelonBudget(intention)

transmettreIntentionAuProvider(intention)

Réutilise les structures et méthodes réellement existantes.

Ne crée pas un nouveau service de classification.

Aucun nouvel appel LLM ne doit être effectué pour déterminer l'intention de raisonnement.

Ne force jamais DISABLED systématiquement.

Lorsque les capacités du fournisseur sont inconnues, conserve un comportement de compatibilité gouverné.

Cependant, ne neutralise pas toute l'adaptation en utilisant systématiquement DEFAULT alors que les capacités qualifiées permettent une décision plus appropriée.

Les tests doivent démontrer des variations réelles et justifiées entre différentes étapes.

---

11. Action A3 — Investigation et correction du test intermittent

Le RAF identifie le test suivant :

"AiServiceTest.readRefCyclesFromReadToProposeWithoutHashRetransmission"

L'échec historique observé présente :

- État attendu : WAITING_APPROVAL.
- État obtenu : FAILED.
- Un échec sur trois exécutions chargées.
- Réussites lors de relances complètes.
- Réussite en exécution isolée.

Investiguer les causes possibles :

- État mutable partagé entre tests.
- Mock insuffisamment réinitialisé.
- Dépendance à l'ordre d'exécution.
- Concurrence entre workers.
- Horloge réelle utilisée dans un test temporel.
- Lease expiré.
- Heartbeat.
- Timeout.
- Transaction SQLite.
- Nettoyage incomplet des ressources.
- Événement asynchrone non attendu correctement.

Reproduis le test isolément, dans sa classe complète, puis dans la suite complète.

Effectue plusieurs exécutions chargées représentatives, notamment les cinq exécutions envisagées dans le RAF lorsque les ressources le permettent.

Si nécessaire, réduis progressivement le périmètre des tests précédents pour identifier une dépendance d'ordre ou un état partagé.

Ne te contente pas de relancer les tests jusqu'à obtenir une réussite.

Il est interdit :

- De supprimer le test.
- De le désactiver.
- D'assouplir artificiellement ses assertions.
- D'accepter FAILED à la place de WAITING_APPROVAL.
- D'augmenter arbitrairement les délais.
- De masquer l'instabilité par des retries de tests.

Si la cause est identifiée, applique une correction ciblée et démontre son efficacité.

Si une cause reste non reproductible, documente précisément les essais, fréquences et limites. Ne déclare pas artificiellement l'instabilité résolue.

Si l'investigation révèle un défaut relevant de C02, documente-le sans engager une refactorisation générale hors C01.

---

PARTIE C — FINALISATION DES RESSOURCES SIGNÉES EN LOCAL

12. Phase C — Catalogue de capacités des modèles

Le RAF indique qu'un catalogue v11 a été préparé pour les capacités des modèles.

Recherche la version effectivement disponible et les modifications réalisées dans "ai-harness-config".

Vérifie :

- Le catalogue v11 ou sa version successeur.
- Le schéma des capacités.
- Les références aux modèles réels.
- Les profils de raisonnement.
- Les profils de budgets.
- Les capacités contextuelles.
- Les limites de sortie.
- La sémantique du cache et des compteurs.
- La provenance et le niveau de qualification.
- Les manifestes.
- Les empreintes SHA-256.
- Les signatures Ed25519.

Finalise les ressources manquantes.

Utilise la procédure locale existante de génération, de signature et de provisionnement.

Ne présume pas que la fusion distante vers master est nécessaire pour tester localement le catalogue.

Si le mécanisme actuel permet de préparer un bundle local signé et de le charger dans un profil de qualification autorisé, utilise ce mécanisme.

Ne crée pas de chemin de chargement alternatif contournant la gouvernance.

Si une publication distante est techniquement indispensable, indique précisément cette dépendance et utilise uniquement un espace de qualification explicitement autorisé, jamais une branche ou ressource de production.

Vérifie le chargement effectif du catalogue par la Gateway et ses composants de confiance.

Vérifie que le fallback LEGACY_DEFAULT n'est plus utilisé pour les capacités réellement couvertes et qualifiées.

Ne supprime pas le fallback pour les modèles dont les capacités restent inconnues.

---

13. Phase D — Régénération de ai-policies

Avec les accès fournis par l'utilisateur :

1. Examiner la politique actuellement utilisée.
2. Identifier les modifications nécessaires à C01.
3. Vérifier la référence au catalogue de capacités.
4. Adapter uniquement les propriétés pertinentes.
5. Mettre à jour les références de version et empreintes.
6. Régénérer le manifeste.
7. Signer avec la procédure locale actuelle.
8. Vérifier la signature.
9. Vérifier la compatibilité avec la Gateway.
10. Vérifier le chargement réel dans le profil local.

Ne modifie pas les autorisations existantes sans justification.

Ne rends pas un modèle autorisé simplement parce que le catalogue indique qu'il est techniquement compatible.

Ne remplace pas les clés de confiance actuellement utilisées pour la qualification locale.

Vérifie les mécanismes anti-rollback et les watermarks.

Si un nouveau bundle est nécessaire, attribue-lui une version cohérente avec l'état réellement observé.

Ne force pas arbitrairement les versions v11, v12 ou v19 si elles ne correspondent plus à l'état courant.

Les deux ensembles "ai-harness-config" et "ai-policies" doivent être réellement régénérés et vérifiés.

Une modification du seul fichier JSON source ne suffit pas.

---

14. Tests négatifs obligatoires de gouvernance

Dans un environnement local isolé, démontrer que :

- Une signature valide est acceptée.
- Une ressource modifiée après signature est rejetée.
- Une empreinte incorrecte est rejetée.
- Une signature incorrecte est rejetée.
- Une ancienne version incompatible ne contourne pas l'anti-rollback.
- Une politique non autorisée ne devient pas active.
- Un catalogue non compatible ne permet pas une exécution dangereuse.
- Une révocation est correctement prise en compte.

Utilise des copies de qualification pour ces tests.

Ne modifie pas les ressources actives utilisées par d'autres utilisateurs.

Ne désactive aucun contrôle de sécurité pour obtenir un résultat positif.

---

PARTIE D — QUALIFICATION RÉELLE DES FOURNISSEURS LLM

15. Phase E — Qualification des modèles autorisés

Utilise les accès de qualification fournis par l'utilisateur.

Examine notamment les modèles historiquement identifiés :

- Mistral Medium via le déploiement Mistral/Outscale autorisé.
- GLM via le déploiement Azure/LiteLLM autorisé.

Vérifie les alias et identifiants réels actuels.

Ne suppose pas que les capacités publiquement documentées d'un modèle commercial correspondent exactement à son déploiement interne.

Pour chaque modèle, vérifie dans la mesure des preuves disponibles :

- Capacité contextuelle.
- Plafond de sortie.
- Sémantique entrée et sortie.
- Paramètres de raisonnement supportés.
- Contrat des outils.
- Streaming.
- Métriques d'usage.
- Tokens de cache.
- Métriques de raisonnement lorsqu'elles existent.
- Comportement des erreurs.
- Acceptation des paramètres transmis.

Effectue des essais représentatifs et bornés.

Il n'est pas nécessaire de saturer volontairement une fenêtre contextuelle ou de générer 81 920 tokens pour chaque modèle.

Ne transforme pas une génération réussie de quelques milliers de tokens en preuve que la limite maximale du modèle est de 81 920.

Toute capacité non suffisamment démontrée doit rester inconnue, déclarée ou partiellement qualifiée selon les preuves réelles.

Les nouvelles capacités qualifiées doivent être intégrées aux ressources signées locales par la procédure existante.

---

16. Conservation du plafond administré actuel

Le plafond historique de déploiement est :

ODS_REQUESTED_OUTPUT_TOKENS=16384

Conserve cette borne tant qu'aucune valeur supérieure n'a été explicitement qualifiée et autorisée.

Ne remplace pas automatiquement cette valeur par 81 920.

La qualification doit néanmoins démontrer que le budget effectif varie intelligemment en dessous de la borne administrée.

Exemple fictif :

Tour| Besoin estimé| Budget transmis
Question simple| 2 000| 2 000
Inspection| 4 000| 4 000
Modification ciblée| 8 000| 8 000
Génération complexe| 24 000| 16 384

Il ne s'agit pas de valeurs à coder en dur.

Il faut démontrer l'adaptation effective, la justification du budget choisi et le respect de toutes les contraintes applicables.

---

17. Phase F — Dimensionnement conjoint du raisonnement et de la sortie

Complète les exigences identifiées dans le RAF concernant C01.3.8, C01.4.2, C01.4.3 et C01.4.4.

Examine particulièrement :

- "ModelBudget.java".
- "ModelSelection.java".
- "AiService.java".
- "Store.java".
- Les capacités signées.
- "ModelBudgetTest.java".

Distingue les fournisseurs dont :

- Le raisonnement partage le budget de complétion.
- Le raisonnement dispose d'un budget indépendant.
- Les limites contextuelles sont partagées entre entrée et sortie.
- Les limites d'entrée et de sortie sont distinctes.

Exemple conceptuel :

maximumAutorisé =
    min(plafondDéploiement,
        plafondPolitique,
        capacitéModèleQualifiée)

budgetEffectif =
    min(maximumAutorisé,
        capacitéContextuelleDisponible,
        budgetRestant,
        besoinDuTour)

Lorsque le raisonnement est inclus dans la complétion, coordonne l'estimation du raisonnement et les besoins de sortie utile.

Lorsque le fournisseur expose un budget de raisonnement indépendant, utilise sa sémantique qualifiée.

N'invente aucun ratio universel de raisonnement.

N'envoie aucun paramètre dont le support n'est pas établi.

Vérifie que "Store.reserve()" utilise une réservation compatible avec le budget effectivement transmis.

Teste les cas où le besoin dépasse le plafond, où les quotas sont insuffisants et où aucune génération exploitable n'est possible.

---

18. Phase G — Preuve de bout en bout du raisonnement

L'objectif est de clôturer AUD-FONC-01 dans la limite des preuves réellement disponibles.

Vérifie la chaîne complète :

AiService
    → ModelSelection / ModelBudget
    → VibeProvider
    → Contrat JSON Java/Python
    → vibe_bridge.py
    → SDK Vibe
    → Payload HTTP
    → Fournisseur autorisé
    → Réponse et métriques

Examine particulièrement :

- "vibe_bridge.py".
- La fonction "openai_payload".
- La construction de ModelConfig.
- Les transformations du SDK Vibe embarqué.
- Les paramètres "thinking", "reasoning_effort" et les éventuels budgets de raisonnement.

Distingue impérativement :

- REQUESTED : intention décidée par Java.
- SERIALIZED : paramètre réellement sérialisé.
- SENT : paramètre présent dans la requête effectivement envoyée à la frontière observable.
- ACCEPTED : acceptation démontrée.
- APPLIED : effet réellement établi.
- UNVERIFIED : preuve insuffisante.

Pour le chemin Mistral, vérifie notamment ce que devient la valeur "thinking=off" historiquement annoncée par le SDK.

Détermine si elle produit :

- Un paramètre absent.
- Un paramètre null.
- Une instruction explicite de raisonnement.
- Une autre représentation prévue par le contrat qualifié.

Un HTTP 200 ne constitue pas à lui seul une preuve que le fournisseur applique réellement le paramètre de raisonnement.

Utilise les mécanismes de test contrôlés ou les traces backend autorisées pour vérifier le payload final.

Ne mets pas en place d'interception non autorisée.

Ne conserve ni credentials, ni headers d'authentification, ni contenu brut de raisonnement dans le rapport.

Si une preuve de l'application effective côté fournisseur reste indisponible, indique explicitement la dernière frontière vérifiée.

---

PARTIE E — VÉRIFICATION INTÉGRALE DE C01.1 À C01.8

19. Contrôles fonctionnels indispensables

Vérifie que les huit mécanismes correctifs fonctionnent ensemble.

C01.1 — Plafonds

- Configuration administrée conservée.
- Respect de la politique.
- Respect des capacités du modèle.
- Budget variable par tour.
- Aucun dépassement arbitraire.

C01.2 — Capacités

- Catalogue réellement chargé.
- Capacités déclarées distinguées des capacités qualifiées.
- Fallbacks gouvernés.
- Changement de modèle correctement pris en compte.
- Aucun héritage arbitraire de capacités.

C01.3 — Raisonnement

- Sélection déterministe.
- Adaptation selon les étapes.
- Transmission explicite.
- Traduction fournisseur correcte.
- Aucune désactivation systématique.
- Préservation de la qualité.

C01.4 — Budget

- Calcul réellement adaptatif.
- Prise en compte du contexte.
- Prise en compte des quotas.
- Adaptation après troncature.
- Réservation cohérente.
- Absence d'oscillation injustifiée.

C01.5 — Troncatures

- Classification correcte.
- Appels incomplets jamais exécutés.
- Récupération sélective.
- Régénération complète des appels incomplets.
- Adaptation des conditions d'échec.
- Tentatives bornées.
- Préservation des effets déjà réalisés.

C01.6 — Génération incrémentale

- Lots cohérents.
- CREATE, EDIT, REPLACE et DELETE réutilisés.
- Gestion des fichiers volumineux.
- Respect de baseHash et readRef.
- Préservation des approbations.
- Validation progressive.
- Complétion réelle.

C01.7 — Persistance

- Compteurs durables.
- Réservations transactionnelles.
- Consommation réconciliée.
- Reprise après interruption.
- Idempotence.
- Leases et fencing.
- Aucun double effet non maîtrisé.
- Migration compatible.

C01.8 — Contexte

- Schémas d'outils pris en compte.
- Estimation complète.
- Calibration lorsque les mesures le permettent.
- Réutilisation des lectures.
- Préfixe stable.
- Cache correctement comptabilisé.
- Compaction pertinente.
- Préservation des obligations et de l'historique.

Pour chaque mécanisme, démontre son activation dans le chemin runtime réel.

Une méthode correctement implémentée mais jamais appelée ne satisfait pas l'exigence.

---

20. Reproduction des incidents historiques

Reproduis, dans un environnement de test contrôlé, les scénarios représentatifs des jobs historiques :

- "b27f5921".
- "9d177884".
- "2be53be6".
- "445a10f0".

Utilise des réponses LLM simulées et déterministes pour établir les garanties techniques.

Puis réalise des essais réels autorisés pour qualifier le comportement des déploiements.

Vérifie notamment :

- Deux troncatures successives sans contenu utile.
- Raisonnement consommant une part importante de la complétion.
- Appel d'outil JSON incomplet.
- Réponse mixte avec appels complets indépendants.
- Continuation exploitable.
- Interruption après réception.
- Résumé de compaction tronqué.
- Reprise sans régénération des modifications déjà disponibles.

Ne prétends pas avoir reproduit exactement un incident historique si seules ses caractéristiques générales sont simulées.

---

PARTIE F — CONSTRUCTION DES VSIX LOCAUX

21. Vérification de l'environnement de build

Identifie les versions réellement utilisées :

- JDK.
- Maven et Maven Wrapper.
- Node.js.
- TypeScript.
- Python.
- SDK Vibe.
- Spring Boot.
- SQLite JDBC.
- VS Code.
- Dépendances embarquées.

Utilise les versions définies dans les POM, lockfiles, scripts et configurations actuels.

Ne mets pas à jour les dépendances sans nécessité démontrée.

Respecte les repositories d'entreprise et les contraintes réseau existantes.

Réutilise le profil de build actuellement employé, notamment le fichier "organisation.json" concerné par l'intégration Vault et les ressources externalisées.

Retrouve les commandes exactes qui ont permis de générer les précédents VSIX locaux.

N'invente pas de commande de build non compatible avec le repository.

---

22. Construction du VSIX DEBUG local

Construis un nouveau VSIX DEBUG après intégration de toutes les corrections nécessaires.

Vérifie :

- Code Java compilé.
- JavaScript généré.
- Bridge Python embarqué.
- SDK Vibe embarqué.
- Configuration effective.
- Ressources compatibles.
- SQLite actif.
- Migrations disponibles.
- Flag DEBUG fixé au build.
- Diagnostics techniques disponibles.

Calcule et conserve l'empreinte SHA-256 de l'artefact.

Ne réutilise pas un ancien VSIX sans vérifier qu'il contient réellement les dernières corrections.

---

23. Construction du VSIX NORMAL local

Construis également un nouveau VSIX NORMAL à partir du même état cohérent du code.

Vérifie :

- Même comportement fonctionnel que DEBUG.
- Absence de génération de fichiers de logs techniques.
- Impossibilité d'activer DEBUG au runtime par modification d'une variable utilisateur.
- Persistance SQLite fonctionnelle.
- Gouvernance préservée.
- Ressources signées compatibles.
- Mécanismes de reprise présents.

Calcule son empreinte SHA-256.

Le VSIX NORMAL est uniquement un candidat local de qualification.

Aucune distribution ou publication n'est demandée.

---

24. Vérification des artefacts

Inspecte réellement le contenu des deux VSIX.

Compare notamment :

- Les JAR embarqués.
- Les fichiers JavaScript générés.
- Les scripts Python.
- Les dépendances.
- Le "deployment.json".
- Les références de ressources.
- Les paramètres DEBUG/NORMAL.
- Les versions de runtime.

Vérifie que les différences entre DEBUG et NORMAL sont celles prévues par le mécanisme de build.

Ne déclare pas un artefact conforme sur la seule base de son nom ou de sa date de génération.

---

PARTIE G — QUALIFICATION RÉELLE DANS VS CODE

25. Phase H — Installation et exécution locale

Installe réellement les VSIX générés.

Utilise un environnement VS Code de qualification isolé lorsque cela est possible, notamment avec :

- Un répertoire utilisateur dédié.
- Un répertoire d'extensions dédié.
- Un workspace de qualification.
- Une base SQLite isolée.
- Les mécanismes d'authentification existants.
- Le profil de configuration autorisé.
- Les ressources locales réellement signées.

Réutilise le protocole G08 précédemment mis en place, notamment les scripts d'activation et les mécanismes de pilotage local disponibles.

Ne te limite pas aux tests Playwright simulant la WebView.

Vérifie que :

1. L'extension installée correspond au VSIX généré.
2. L'authentification fonctionne.
3. La politique signée est chargée.
4. Le catalogue de capacités est chargé.
5. Les signatures sont acceptées.
6. Les watermarks correspondent aux versions attendues.
7. La Gateway embarquée démarre.
8. Le moteur Java fonctionne.
9. SQLite est réellement actif.
10. Le bridge Python est opérationnel.
11. Le fournisseur LLM est accessible.
12. Les budgets calculés sont transmis.
13. Les résultats sont effectivement affichés.
14. La progression et la persistance fonctionnent.

Si le token retourne une erreur malgré sa validation administrative, investigue la configuration effectivement embarquée et utilisée avant de conclure à un problème de token.

---

26. Scénarios fonctionnels obligatoires

Un seul job CHAT réussi ne suffit pas à qualifier C01.

Effectue les scénarios applicables suivants sur les VSIX installés :

Scénario 1 — Chat QUESTION

- Question technique simple.
- Réponse correcte.
- Budget proportionné.
- Streaming fonctionnel.
- Aucune opération de modification non autorisée.

Scénario 2 — Analyse de repository

- Lecture des fichiers pertinents.
- Réutilisation des preuves valides.
- Absence de relectures répétitives injustifiées.
- Réponse complète.

Scénario 3 — Chat MODIFICATION

- Proposition EDIT ciblée.
- Contrôle baseHash et readRef.
- Affichage de la revue.
- Approbation conforme.
- Application exacte.

Scénario 4 — Chat AGENT

- Plan d'exécution.
- Plusieurs appels d'outils.
- Génération incrémentale.
- Adaptation du budget.
- Adaptation du raisonnement lorsque supportée.
- Validation finale réelle.

Scénario 5 — Génération Spring Boot volumineuse

Génère une application représentative nécessitant plusieurs fichiers et plusieurs étapes.

Vérifie :

- Génération des fondations.
- Configuration des dépendances.
- Services.
- Contrôleurs.
- Tests.
- Compilation réelle.
- Exécution des tests.
- Correction des erreurs éventuelles.
- Complétion sans message manuel « continue », lorsque les autorisations le permettent.

Ne valide pas une application contenant des implémentations fictives, des TODO nécessaires non résolus ou des fonctionnalités obligatoires manquantes.

Scénario 6 — Fichier volumineux

Vérifie :

- Création ou modification incrémentale.
- Préférence pour EDIT lorsque pertinent.
- Version correcte à chaque modification.
- Absence de remplacement complet inutile.
- Validation finale.

Scénario 7 — Qualité Sonar

- Scan.
- Sélection des anomalies.
- Remédiation.
- Application autorisée.
- Validation.
- Nouveau scan.
- Verdict objectif.

Scénario 8 — Sécurité Xray

- Analyse.
- Sélection des vulnérabilités.
- Remédiation.
- Validation.
- Génération SBOM lorsque applicable.
- Nouvelle analyse.
- Verdict objectif.

Scénario 9 — Reprise durable

- Démarrer un traitement.
- Provoquer une interruption contrôlée dans le profil de qualification.
- Relancer l'extension.
- Restaurer le job.
- Restaurer les compteurs.
- Restaurer les propositions et approbations.
- Réconcilier les réservations.
- Poursuivre sans double application.

Scénario 10 — Annulation et refus

Vérifie :

- Annulation pendant une génération.
- Refus d'une proposition.
- Absence de réintroduction automatique du refus.
- Absence de nouveaux effets non autorisés.
- Cohérence de l'état final.

Les tests nécessitant des services spécifiques indisponibles doivent être documentés comme bloqués ou partiels.

Ne remplace pas silencieusement une qualification réelle par un mock.

---

27. Non-régression graphique

Vérifie que les corrections C01 n'ont pas modifié ou dégradé :

- Les onglets existants.
- La zone de discussion.
- L'affichage du streaming.
- Les résultats d'outils.
- Le plan épinglé.
- Les animations des boutons.
- Les boutons Arrêter et Annuler.
- Les approbations.
- La revue des modifications.
- Les diffs individuels et cumulés.
- Les parcours Qualité, Sécurité et Git.

Aucune nouvelle interface graphique n'est demandée.

Toute régression introduite par C01 doit être corrigée.

---

PARTIE H — TESTS, MESURES ET NON-RÉGRESSION

28. Consolidation des 300 scénarios de qualification

Reprends l'ensemble des scénarios définis dans le prompt initial.

Décision| Scénarios historiques
C01.1| 22
C01.2| 24
C01.3| 28
C01.4| 30
C01.5| 36
C01.6| 40
C01.7| 45
C01.8| 40
C01.9| 35
Total| 300

Il n'est pas nécessaire de créer 300 tests automatisés distincts.

Réutilise les tests existants, les tests paramétrés et les scénarios d'intégration communs.

Toutefois, chaque exigence de vérification doit posséder une preuve identifiable.

Ne réduis pas la couverture des tests pour accélérer artificiellement la clôture.

---

29. Exécution de toutes les suites

Exécute réellement :

- Les tests Java/Maven.
- Les tests Python.
- Les tests Node.js.
- Les tests Playwright.
- Les tests d'intégration.
- Les tests SQLite.
- Les tests de contrat.
- Les tests de résilience.
- Les tests de packaging.
- Les tests applicables aux VSIX installés.

Le rapport historique des Phases 1 et 2 mentionnait 383 tests réussis.

Le RAF actuel mentionne une référence différente d'au moins 359 tests.

Ne choisis pas arbitrairement l'un de ces nombres comme seuil suffisant.

Réconcilie les périmètres, identifie les tests ajoutés, supprimés, renommés, déplacés ou paramétrés et explique toute différence.

Aucun test obligatoire ne doit être ignoré simplement pour obtenir zéro échec.

Pour chaque suite, indique :

- Commande exécutée.
- Environnement.
- Nombre de tests.
- Réussites.
- Échecs.
- Tests ignorés.
- Durée.
- Référence du résultat.
- Limites éventuelles.

---

30. Mesure des performances réelles

À partir des diagnostics DEBUG, collecte lorsque disponibles :

- Tokens d'entrée.
- Tokens de complétion.
- Tokens mis en cache.
- Tokens de raisonnement réellement mesurés.
- Budget effectif.
- Facteur limitant.
- Nombre de tours.
- Nombre d'appels LLM.
- Nombre de lectures.
- Nombre de troncatures.
- Nombre de continuations.
- Nombre de compactions.
- Durée jusqu'au premier contenu utile.
- Durée totale du job.
- Temps d'exécution des outils.
- Réservations et consommation réelle.
- Résultat fonctionnel final.

Compare les résultats avec les références historiques comparables.

Si les conditions ne sont pas suffisamment comparables, indique-le.

Ne prétends pas avoir obtenu un gain mesuré à partir de valeurs fictives ou d'une simulation.

Le benchmark contre Mistral Vibe reste facultatif et non bloquant conformément à D13.22.

La vérification réelle des performances d'ODS-Entreprise demeure nécessaire.

---

PARTIE I — MISE À JOUR DU RAF ET CLÔTURE LOCALE

31. Mise à jour des documents existants

Mets à jour progressivement :

- "refont/c01/RAF.md".
- "refont/c01/c01-avancement.md".
- La matrice de conformité C01 existante.
- Le rapport de correction et qualification existant.

Pour chaque action du RAF :

Action| État attendu
A1| Vérifiée sur l'implémentation et le runtime local
A2| Implémentée et testée
A3| Investigée et corrigée si nécessaire
B1| Token validé et fonctionnement vérifié
B2| Accès utilisé dans le périmètre autorisé
B3| Qualification réelle réalisée dans la limite des accès
B4| Procédure de signature locale existante réutilisée
C| Catalogue signé et effectivement chargé localement
D| Politique signée et effectivement chargée localement
E| Fournisseurs qualifiés selon les preuves disponibles
F| Dimensionnement conjoint implémenté et testé
G| Propagation du raisonnement vérifiée de bout en bout
H| VSIX local installé et réellement qualifié
I| Clôture locale avec preuves et artefacts

La phase I doit être adaptée au périmètre local.

Retire de ses critères locaux les obligations exclusivement liées à la production, notamment la création d'une nouvelle clé de production et le déploiement officiel.

Conserve ces actions, si nécessaire, dans une rubrique séparée :

"Hors périmètre — Mise en production ultérieure"

Ne supprime pas les exigences de signature, d'intégrité et de gouvernance applicables à la qualification locale.

---

32. États de conformité

Utilise des états honnêtes et vérifiables.

- VALIDE_LOCAL : toutes les preuves nécessaires à l'exigence dans le périmètre local sont disponibles.
- TESTE_PARTIEL : preuve incomplète.
- A_FAIRE : implémentation ou correction manquante.
- BLOQUE : dépendance réelle empêchant la réalisation.
- NON_CONFORME : résultat incompatible avec l'exigence.
- NON_APPLICABLE : exigence réellement sans objet.
- HORS_PERIMETRE_PROD : action exclusivement liée à une mise en production non demandée.

Adapte ces états aux conventions documentaires existantes.

Si nécessaire, conserve l'état VALIDE existant en lui associant explicitement le périmètre LOCAL.

Ne marque pas une exigence comme non applicable simplement parce qu'elle est difficile à vérifier.

Ne transforme pas automatiquement toutes les exigences TESTE_PARTIEL en VALIDE_LOCAL après quelques tests réussis.

---

33. Portes de validation finales

Réévalue les neuf gates.

G01 — Code et compilation

Tous les mécanismes obligatoires réellement implémentés et compilation réussie.

G02 — Tests automatisés

Couverture démontrée des exigences et suites réellement exécutées.

G03 — Contrats fournisseurs

Capacités, contrats, paramètres et propagation vérifiés selon les preuves disponibles.

G04 — SQLite et résilience

Persistance, reprises, réservations, concurrence et migrations qualifiées.

G05 — Gouvernance

Les deux ensembles de ressources ont été régénérés, signés et effectivement vérifiés avec la procédure locale existante.

La signature de production n'est pas nécessaire pour valider G05 dans le périmètre local.

G06 — Performances

Adaptation réelle des budgets, récupération, contexte, cache et mesures documentées.

G07 — Artefacts

Les nouveaux VSIX DEBUG et NORMAL sont construits, inspectés et identifiés.

G08 — VS Code réel

Les artefacts générés sont réellement installés et les scénarios fonctionnels applicables sont exécutés.

G09 — Non-régression

Préservation des Phases 1 et 2, des décisions D01 à D13, de la sécurité et de l'architecture.

Une porte locale obligatoire ne doit être déclarée validée que lorsque ses critères locaux sont réellement satisfaits.

---

34. Ordre impératif d'exécution

Procède dans l'ordre suivant, avec ajustement justifié si les dépendances réelles l'imposent :

1. Inspection du travail existant et de la matrice.
2. Vérification des 178 exigences.
3. Identification des écarts réels.
4. Clôture A1, A2 et A3.
5. Vérification des accès administratifs disponibles.
6. Finalisation du catalogue.
7. Finalisation des politiques.
8. Signature locale et vérification.
9. Qualification des fournisseurs autorisés.
10. Finalisation du raisonnement et du dimensionnement conjoint.
11. Régénération finale des ressources concernées.
12. Exécution progressive des tests.
13. Construction des deux VSIX.
14. Installation locale.
15. Exécution des scénarios fonctionnels réels.
16. Mesure des performances.
17. Correction des régressions introduites par C01.
18. Reconstruction des artefacts si le code ou les ressources ont changé.
19. Mise à jour finale de la matrice et du RAF.
20. Verdict de qualification locale.

Ne construis pas les artefacts définitifs avant d'avoir terminé les corrections de code et de ressources.

---

PARTIE J — PROTOCOLE DE RÉSILIENCE DU LLM D'IMPLÉMENTATION

35. Exécution progressive et reprise obligatoire

Le LLM utilisé dans l'environnement interne peut être instable ou subir des interruptions.

Tu dois donc organiser ton propre travail de manière résiliente.

Pour chaque micro-lot :

1. Identifier précisément l'exigence concernée.
2. Lire uniquement les fichiers nécessaires.
3. Vérifier l'implémentation existante.
4. Déterminer l'écart réel.
5. Produire une modification ciblée.
6. Vérifier que la modification est effectivement écrite.
7. Compiler.
8. Exécuter les tests ciblés.
9. Corriger les erreurs.
10. Enregistrer durablement les preuves.
11. Mettre à jour le fichier d'avancement.
12. Passer au micro-lot suivant.

Ne génère pas une proposition gigantesque contenant toutes les corrections C01.

Privilégie les modifications courtes et cohérentes.

Réutilise les fichiers déjà lus lorsque leurs versions sont toujours valides.

Après interruption ou compaction :

- Relire le fichier d'avancement.
- Vérifier l'état réel des fichiers.
- Restaurer les obligations restantes.
- Vérifier le dernier résultat de compilation.
- Ne pas réimplémenter les corrections déjà validées.
- Reprendre au dernier micro-lot cohérent.

Une déclaration de progression dans la conversation ne constitue pas une preuve de modification du repository.

---

36. Checkpoint durable d'avancement

Conserve dans "c01-avancement.md" une structure équivalente à :

scope: C01_LOCAL_QUALIFICATION
current_step: phase_f

completed:
  - A1
  - A2

in_progress:
  - A3

remaining:
  - provider_qualification
  - signed_resources
  - vsix_debug
  - vsix_normal
  - vscode_runtime
  - final_matrix

last_verified_files:
  - ModelBudget.java
  - AiService.java

last_test_result:
  suite: "<suite réellement exécutée>"
  passed: null
  failed: null

blockers: []

next_action: "<action précise à réaliser>"

Cet exemple est uniquement une structure d'inspiration.

Utilise les informations réelles.

N'invente pas un état de réussite.

Maintiens les preuves à jour après chaque micro-lot.

Ne crée pas un second mécanisme de suivi si le fichier d'avancement existant permet déjà de remplir ce rôle.

---

37. Interdiction de terminer prématurément

Ne considère jamais la mission terminée simplement parce que :

- Tu as produit une réponse textuelle.
- Les principales classes ont été modifiées.
- La compilation Java réussit.
- Quelques tests unitaires passent.
- Un VSIX a été généré.
- La Gateway démarre.
- Un seul job CHAT réussit.
- Le catalogue a été modifié.
- Le rapport a été mis à jour.

Tu dois continuer tant qu'il reste des actions réalisables, obligatoires et autorisées.

Si une étape est bloquée, poursuis les autres étapes indépendantes.

Ne demande l'intervention de l'utilisateur que lorsqu'une autorisation, un accès ou une décision indispensable ne peut réellement pas être obtenu par les moyens disponibles.

Ne répète pas les demandes concernant les prérequis déjà validés.

---

PARTIE K — CONTRAINTES DE NON-RÉGRESSION

38. Éléments à préserver intégralement

Il est interdit de remettre en cause :

- Le moteur Java.
- La Gateway locale.
- Le bridge Vibe comme couche de transport.
- SQLite et ses garanties transactionnelles.
- Le chiffrement AES-GCM.
- Le registre persistant des lectures.
- Les protections baseHash et readRef.
- L'idempotence.
- Les leases et fencing tokens.
- Les quotas.
- La gouvernance signée.
- Les signatures Ed25519.
- Les empreintes SHA-256.
- L'anti-rollback.
- Les autorisations utilisateur.
- Les refus explicites.
- Le plan d'exécution.
- La revue des modifications.
- Les parcours Qualité et Sécurité.
- La séparation des outils natifs et MCP.
- Le fonctionnement DEBUG/NORMAL.
- Les décisions D01 à D13.

Aucune nouvelle base, aucun nouveau service et aucun nouvel orchestrateur parallèle ne sont demandés.

Cette mission ne constitue pas une Phase 3.

---

39. Frontières avec les autres chantiers

Ne lance pas l'implémentation générale des chantiers C02 à C07.

Si une anomalie HTTP 500, un arrêt du bridge, un problème d'identité de workspace ou une erreur SSE apparaît pendant la qualification :

- Documente précisément l'incident.
- Détermine son impact sur C01.
- Préserve les preuves.
- Identifie le chantier responsable.
- Poursuis les vérifications indépendantes.

Corrige les régressions directement introduites par C01.

Ne masque pas un défaut préexistant en augmentant arbitrairement les retries, les timeouts ou les budgets.

Si une anomalie hors périmètre empêche de démontrer une exigence obligatoire de C01, celle-ci doit rester partiellement qualifiée ou bloquée.

---

PARTIE L — CONDITIONS FINALES DE TERMINAISON

40. Critères obligatoires de clôture locale

C01 peut être déclaré entièrement qualifié localement uniquement lorsque :

- Toutes les exigences initiales applicables sont examinées.
- Toutes les corrections manquantes réalisables sont implémentées.
- Les actions restantes du RAF sont réellement clôturées dans le périmètre local.
- Les accès fournis sont correctement exploités.
- Les capacités des modèles sont qualifiées sans inventer de preuves.
- Le raisonnement est réellement piloté et sa propagation vérifiée.
- Le budget est effectivement adaptatif.
- Les troncatures sont intelligemment récupérées.
- La génération incrémentale fonctionne.
- Les compteurs et réservations sont durables.
- Les mécanismes de reprise sont vérifiés.
- Le contexte, la compaction et le cache sont correctement gérés.
- Les ressources "ai-harness-config" et "ai-policies" sont régénérées.
- Les signatures locales sont valides.
- Les ressources sont effectivement chargées par la Gateway.
- Les deux VSIX sont reconstruits après les dernières corrections.
- Les deux artefacts sont inspectés et identifiés.
- Les tests obligatoires sont exécutés.
- Les scénarios réels VS Code sont qualifiés.
- Les neuf gates locales sont évaluées.
- Aucune régression connue introduite par C01 ne subsiste.
- La matrice de conformité est à jour.
- Le RAF reflète la réalité.
- Les rapports contiennent les preuves nécessaires.

L'absence de mise en production ou d'une nouvelle clé de signature de production ne constitue pas un motif de blocage de la qualification locale.

En revanche, un défaut technique réel ou une preuve obligatoire manquante ne doit jamais être artificiellement déclaré résolu.

---

41. Rapport final obligatoire

Mets à jour le rapport de correction et de qualification C01 existant.

Il doit présenter :

1. État initial réel.
2. État final réel.
3. Écarts identifiés.
4. Corrections apportées.
5. Fichiers et méthodes modifiés.
6. Résultats de l'investigation A3.
7. Ressources régénérées.
8. Procédure de signature locale utilisée.
9. Versions et empreintes des bundles.
10. Capacités des modèles qualifiées.
11. Preuves de propagation du raisonnement.
12. Résultats des budgets adaptatifs.
13. Résultats des récupérations.
14. Qualification SQLite.
15. Tests et non-régression.
16. Résultats des scénarios VS Code.
17. Mesures de performance.
18. Chemins et SHA-256 des VSIX.
19. État des 178 exigences.
20. Couverture des 300 scénarios.
21. Verdict des neuf gates.
22. RAF restant éventuel.
23. Actions de production explicitement exclues.
24. Verdict final.

Ne reproduis aucun secret, token, mot de passe, clé privée ou contenu d'authentification.

---

42. Verdict final

Utilise exclusivement un verdict correspondant aux preuves réelles.

Verdict A

"C01 — IMPLEMENTE ET QUALIFIE INTEGRALEMENT EN LOCAL"

Ce verdict nécessite la satisfaction de toutes les exigences locales obligatoires.

Verdict B

"C01 — IMPLEMENTE, QUALIFICATION LOCALE PARTIELLE"

Ce verdict s'applique lorsque l'implémentation est présente mais que certaines preuves runtime obligatoires restent manquantes.

Verdict C

"C01 — CORRECTIONS RESTANTES IDENTIFIEES"

Ce verdict s'applique lorsque des écarts d'implémentation subsistent.

Ne déclare jamais une qualification intégrale si une porte obligatoire reste bloquée.

Ne déclare jamais que C01 est prêt pour la production.

La production est explicitement hors périmètre de cette mission.

---

43. Réponse finale attendue

À la fin de la mission, présente :

- Verdict local.
- Nombre d'exigences validées.
- Nombre d'exigences partiellement validées.
- Nombre d'exigences restantes.
- Nombre de blocages réels.
- Corrections réalisées.
- Résultats des tests.
- État des neuf gates.
- Ressources signées régénérées.
- Chemin du VSIX DEBUG.
- Chemin du VSIX NORMAL.
- Empreintes SHA-256.
- Résultats des essais réels dans VS Code.
- Chemins des rapports mis à jour.
- État final du RAF.
- Confirmation qu'aucune mise en production n'a été effectuée.

N'effectue aucun commit ou push sans autorisation explicite.

---

INSTRUCTION FINALE D'EXÉCUTION

Commence immédiatement par analyser l'état réel du repository et les documents existants.

Ne produis pas uniquement un nouveau plan.

Vérifie les corrections déjà implémentées.

Corrige réellement les éléments manquants.

Termine les actions du RAF.

Réutilise la procédure de signature actuelle.

Régénère les ressources signées localement.

Construis les nouveaux VSIX DEBUG et NORMAL.

Installe-les réellement dans VS Code.

Exécute les tests et les scénarios fonctionnels autorisés.

Reprends automatiquement depuis le dernier checkpoint cohérent en cas d'interruption.

Ne t'arrête pas prématurément.

Ne recommence pas le travail déjà validé.

Ne contourne aucune protection.

Ne passe pas en production.

L'objectif final est une qualification locale complète, démontrable et vérifiable du chantier C01, avec un RAF clôturé pour toutes les actions locales obligatoires effectivement réalisées.