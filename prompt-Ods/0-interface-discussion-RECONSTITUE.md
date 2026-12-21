# ODS-Entreprise — Prompt d'implémentation de l'interface de discussion (reconstitution)

> **Provenance.** Le texte intégral du premier prompt graphique autonome n'a pas été retrouvé. Le présent prompt est reconstruit à partir de la demande historique de différencier les messages utilisateur, LLM et outils, des décisions de conservation graphique de D11.8.9, de D11.8.7–8, de D12.14 et du prompt original `0-prompt-plan`. Il ne doit pas être présenté comme la transcription exacte du premier prompt. Les arbitrages historiques retrouvés dans les originaux prévalent sur toute proposition complémentaire ci-après. Ce document est un complément d'implémentation, pas une nouvelle phase.

## 1. Mission

Agis comme un ingénieur senior en TypeScript, extensions VS Code, WebView, CSS, accessibilité et orchestration agentique Java/Python. Implémente ou restaure, uniquement lorsque nécessaire, une interface de conversation cohérente, lisible et réactive qui distingue sans ambiguïté les messages humains, les réponses du LLM, les activités d'outils natifs et MCP et le plan d'exécution. Ne change pas le design déjà validé. Préserve intégralement les phases 1 et 2, C01–C08 et les évolutions compatibles E01 et E03 réellement installées.

## 2. Découverte du projet et références

Avant toute modification, cartographie les vues et composants réels, leurs styles, événements, types TypeScript, contrats REST/SSE, état du harnais, persistance, gestion des approbations et tests. Identifie les distinctions graphiques qui existent déjà et leur association aux rôles effectivement définis par les contrats. Cite fichier:ligne et commit ; n'invente aucune classe, chemin, dépendance ou capacité. Installe les outils requis à partir des mécanismes autorisés du projet ; vérifie les versions VS Code, Node/npm, TypeScript, Java, Python, outils de build, scripts de signature, et les ressources signées. Ne change aucune version arbitrairement.

Références : `0-evoltion.md`, `0-refont.txt`, `0-pahse2.md` (D11.8.1–9, D12.14 et D13.13), `0-prompt-plan`, `0-c01.md`, `0-c02-c07.md`, `0-C08.md`, `0-E01.md`, `0-E03.md`. Si une exigence est déjà implémentée, conserve l'existant et qualifie-la ; ne recrée pas le mécanisme.

## 3. Identité graphique et rôles — exigences de reconstitution

- UI01 : conserver les composants, styles, couleurs, polices, positions, proportions, marges, icônes et comportements validés. Utiliser les variables du thème VS Code et les actifs locaux existants ; aucune refonte globale.
- UI02 : rendre un message utilisateur en utilisant exclusivement le rôle utilisateur authentifié connu du contrat de conversation, sa présentation existante et le contenu fourni par l'utilisateur. Ne pas traiter des extraits de code, citations ou textes similaires comme d'autres auteurs.
- UI03 : rendre une réponse assistant/LLM à partir du rôle assistant fourni par le harnais ; conserver son rendu des paragraphes, des listes, du Markdown et des blocs de code, son streaming et les actions déjà proposées.
- UI04 : un appel d'outil natif doit rester identifiable comme une activité technique distincte du texte LLM. Conserver son nom réel, ses arguments et son résultat ou erreur selon les règles de présentation et de gouvernance existantes. Ne pas prétendre avoir exécuté un outil lorsque seule sa proposition existe.
- UI05 : même règle pour les outils MCP, avec l'identité effective du serveur/outil si elle est déjà disponible et autorisée. Préserver les distinctions natives/MCP et le rendu des détails existants. Ne créer ni cartes nouvelles ni regroupements d'outils nouveaux.
- UI06 : conserver les sections rétractables, l'ordre causal, les identifiants stables, l'association appel/résultat, l'historique et les groupes existants. Ne pas reconstruire l'identité ou le type du message à partir de son texte ni faire appel au LLM pour classifier la présentation.
- UI07 : distinguer proposition, exécution, attente d'autorisation, résultat, échec, refus et annulation selon les états métier existants. Une erreur de transport ou une reconnexion ne constitue pas un résultat final ; respecter les réconciliations prévues par C02 à C05.
- UI08 : rendre les résultats partiels uniquement selon les contrats réels ; respecter le découpage du streaming et n'exécuter aucun effet métier depuis la WebView. Toute demande d'approbation reste liée à la révision réelle et à l'action autorisée.
- UI09 : traiter tout texte utilisateur, LLM ou outil comme du contenu non fiable ; conserver la politique CSP, la sanitation et les restrictions existantes. Respecter les restrictions sur l'accès aux détails, les secrets et la séparation DEBUG/NORMAL.
- UI10 : conserver une conversation unique visible pour l'activité multi-agents E01, avec détails d'activité dépliables lorsqu'ils existent et sont autorisés. Ne pas créer un deuxième fil d'orchestration ou un second historique concurrent.
- UI11 : rendre l'activité des hooks E03 selon les contrats et la politique de visibilité réellement applicables, sans transformer un diagnostic technique en message LLM ni afficher des données non autorisées.

## 4. Plan d'exécution

Le prompt original `0-prompt-plan` demeure la référence détaillée ; appliquer la version consolidée D11.8.1–9. Le plan est épinglé immédiatement au-dessus de la saisie dans la WebView et son design original reste identique. Il est rétractable/déployable, sa progression et ses étapes se mettent à jour dans la même instance logique pendant les tours et appels d'outils. Pas de panneau vide si aucun plan. Le plan ne doit pas recouvrir les messages ou les contrôles d'approbation. Défilement indépendant des messages. Conserver les états PENDING, IN_PROGRESS, COMPLETED, FAILED, BLOCKED, SKIPPED, CANCELLED et les révisions selon les contrats réellement livrés ; la progression est calculée par la logique métier, jamais inventée côté UI. Isoler par conversation et exécution ; restaurer à la reconnexion, au changement de vue ou après reprise ; archiver la dernière version conformément à l'original, sans doublon. La fin doit provenir d'un état durable, pas de l'absence de fragment SSE.

## 5. Boutons et activité en cours

Appliquer le prompt historique `0-pahse2.md` D11.8.7–9 ; au repos, conserver exactement l'avion en papier bleu du bouton d'envoi, sa taille, forme et position. Les états actifs sont projetés depuis le harnais : préparation/réflexion, travail d'outils, streaming, reprise, attente d'autorisation, reconnexion. Employer CSS/SVG locaux et transitions légères ; pas de nouvelles requêtes, de polling, de LLM auxiliaire ni de ressources distantes. Préserver Envoyer, Arrêter, Annuler, leurs fonctions, leur accessibilité et la prévention des doubles soumissions. Revenir au graphisme initial uniquement lors de l'état terminal confirmé de l'exécution pertinente. Conserver la généralisation D11.8.9 aux actions applicables des autres onglets sans changer leurs interfaces de repos.

## 6. Exemples de comportement (illustratifs, pas une spécification de nouveaux visuels)

1. L'utilisateur demande une correction ; son message est rendu comme utilisateur. Le plan existant s'affiche au-dessus de la saisie ; une réponse assistant en streaming reste indépendante du bloc d'appel outil et de son résultat. Un outil échoue : son état d'échec est affiché dans sa présentation existante, tandis que le harnais décide seul de la reprise.
2. L'assistant cite textuellement « utilisateur : ... » ou « tool : ... » ; le rôle reste assistant, sans créer un faux message humain ou un faux appel d'outil.
3. Un appel MCP attend une approbation ; le bouton indique l'attente, le plan reste affiché, aucun succès ni effet n'est présumé. Après décision, suivre le contrat existant.
4. Perte temporaire SSE : pas de duplication ni de bouton au repos prématuré ; après réconciliation, reprendre l'état et les éléments déjà persistés.
5. Le passage à une autre conversation ne doit ni afficher le plan du mauvais job ni arrêter l'activité réelle. Au retour, restaurer messages, plan, approbations et état.

## 7. Qualification obligatoire

Ajouter des tests à l'infrastructure actuelle sans dépendance superflue. Vérifier messages utilisateur/assistant/outil natif/MCP, citations trompeuses, streaming fractionné, ordre et corrélation, erreurs/refus, fins et annulations, reconnexion et restauration, changement de conversation, plan sans doublon, rétraction, défilement, accessibilité clavier/lecteur d'écran, contrastes et thèmes VS Code, largeur réduite, réduction des animations, absence de fuite timer/listener et absence d'appel LLM/polling supplémentaire. Couvrir les approbations existantes, l'activité multi-agents et les hooks lorsque disponibles. Compiler, lint, tester les composants, vérifier la non-régression des autres onglets, construire localement les VSIX DEBUG et NORMAL par la procédure existante, vérifier les ressources signées et tester le VSIX réellement installé dans VS Code TEST avec GLM via `test_automatique`. Projets de test configurables, restauration après chacun et suppression des seules branches de test créées. Conserver les preuves, captures et logs de campagne dans le répertoire non suivi prévu ; aucun fichier de diagnostic en NORMAL.

## 8. Livrables et critère de complétion

Modifier uniquement les fichiers nécessaires et identifiés, avec code réellement compilable ; fournir matrice UI01–UI11 vers fichiers:lignes, tests et résultats, inventaire des écarts corrigés, ainsi que les rapports du plan et du bouton définis dans les originaux. Rapporter les tests bloqués ou non exécutés explicitement. Ne pas affirmer l'exhaustivité historique de ce complément reconstruit ni modifier les décisions graphiques antérieures. Aucun déploiement en production ni publication automatique.
