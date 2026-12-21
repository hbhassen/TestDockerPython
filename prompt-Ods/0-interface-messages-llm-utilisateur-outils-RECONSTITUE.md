# ODS-Entreprise — Prompt ciblé d'implémentation du rendu des messages et de l'exécution des outils

> **Statut documentaire : RECONSTITUTION CIBLÉE, 21 décembre 2026.**
> L'intégralité du premier prompt graphique autonome n'a pas été retrouvée. Ce document est une formulation opérationnelle consacrée exclusivement à la distinction visuelle entre messages utilisateur, messages LLM et activités d'outils. Il ne prétend pas restituer mot pour mot une discussion indisponible. Les exigences historiques vérifiables sont identifiées ci-dessous ; les modalités complémentaires sont des propositions de reconstitution, non des arbitrages historiques prétendument validés.

## 1. Référence historique impérative

Extrait original inchangé de [0-pahse2.md — D11.8.9, ligne 306](./0-pahse2.md#L306), prompt Phase 2 définitif du 13 décembre 2026 :

Préserver **strictement** l'affichage actuel des messages utilisateur et LLM, outils natifs et MCP, arguments, résultats, streaming, détails, ordre, historique, groupes et sections rétractables, mise en page, styles, interfaces métier, sélecteurs et boutons existants. Ne pas créer de nouvelles cartes de messages ni de regroupements d'outils. Les seules exceptions graphiques sont le plan épinglé, les animations adaptatives et les nouvelles interfaces d'approbation/revue expressément validées en D12.14. Prendre exclusivement les interfaces actuelles d'ODS-Entreprise et les spécifications graphiques du présent prompt comme références de conception. Préserver les boutons Arrêter et Annuler. Tests transversaux sur tous les onglets et, si concurrence déjà autorisée, plusieurs exécutions simultanées. Ne pas ajouter d'appels LLM ni de polling UI.

Références : [prompt du plan d'exécution](./0-prompt-plan), [Phase 1](./0-refont.txt), [Phase 2, D11.8.7–D11.8.9](./0-pahse2.md#L281-L306), [Phase 2, D12.14](./0-pahse2.md#L368), [C02–C07](./0-c02-c07.md), [E01, UI-C](./0-E01.md#L237), [E03, interface et diagnostic](./0-E03.md#L3733), [complément graphique général reconstitué](./0-interface-discussion-RECONSTITUE.md). La maquette du 28 octobre 2026, page 3 du document historique Organisation_Development_Standard_Architecture_avec_Interface.pdf, attestait déjà la disposition des cinq onglets et la zone IA, mais ne spécifiait pas à elle seule tous les styles des messages et outils.

## 2. Mission à transmettre au LLM d'implémentation

Agis comme un ingénieur senior en interfaces VS Code, TypeScript, WebView, CSS, UX d'assistants agentiques, accessibilité et intégration du harnais Java/Python.

Ta mission est d'assurer une **distinction graphique immédiate, stable et fidèle à l'origine réelle** entre :

1. Le message envoyé par l'utilisateur.
2. La réponse du LLM.
3. L'activité d'exécution d'un outil natif ou MCP, avec sa demande, son statut et son résultat réel.

L'utilisateur doit comprendre d'un coup d'œil qui parle, ce qui a été réellement exécuté, ce qui est en attente et ce qui a échoué. Les différentes catégories apparaissent dans le même fil de discussion, dans leur enchaînement réel.

Ne refonds pas le chat. Si les distinctions existent déjà, préserve strictement leur apparence, leurs interactions et leur fonction. Si un écart est objectivement constaté, corrige uniquement la projection ou les styles concernés en réutilisant les styles, icônes et composants déjà présents. Il n'est pas demandé de créer une nouvelle charte, de modifier les couleurs historiques, de changer le plan épinglé, ni d'inventer une mise en page concurrente.

## 3. Analyse préalable obligatoire

- Lis les consignes du dépôt cible, son manifeste VS Code, les composants TypeScript/HTML/CSS de la WebView, les messages d'échange avec l'extension, les évènements Gateway, les types de conversation, les appels d'outils, le streaming, et la restauration de l'historique.
- Identifie les fichiers réels et les interfaces existantes ; cite chemin:ligne pour chaque responsabilité. Ne suppose pas qu'un fichier ou style cité comme exemple existe.
- Cartographie chaque type de message, son origine, son identifiant, ses relations avec conversation/exécution/appel d'outil, son renderer, les états, les classes CSS, les détails visibles, les sections rétractables et les règles de thème.
- Établis une référence avant modification (captures réelles en clair et sombre, exemples utilisateur/LLM/outil natif/MCP, états en cours et terminaux).
- Reprends les prérequis effectivement déclarés : version minimale de VS Code, Node/npm, TypeScript, Java, Python, scripts de compilation, packaging et tests. Ne change pas les versions sans nécessité démontrée. Utilise uniquement les ressources et dépendances autorisées par le projet.
- N'utilise pas un texte issu du LLM pour décider qu'un appel a été exécuté. Les identifiants, rôles, états et résultats réels du harnais font autorité.

## 4. Contrat de présentation ciblé

Les exigences UI-M01–UI-M24 ci-dessous sont une formalisation complémentaire reconstituée. Elles s'appliquent dans le respect des références historiques, sans autoriser une modification graphique globale.

### 4.1 Message utilisateur

- **UI-M01 — Identité.** Rendre le vrai message utilisateur à partir de son rôle d'origine, tel que prévu par le modèle existant.
- **UI-M02 — Présentation dédiée.** Conserver son traitement graphique actuel (bloc/bulle, couleur, forme, style, marges, position et indicateur d'auteur). Si sa distinction a été perdue, restaurer le style de référence du composant utilisateur, sans appliquer le style assistant.
- **UI-M03 — Contenu.** Afficher le texte et les éléments de contexte effectivement transmis, selon les fonctionnalités existantes. Une chaîne ressemblant à un outil, à un résultat ou à une réponse assistant ne change jamais le rôle du message.
- **UI-M04 — Historique.** Un message envoyé ne doit apparaître qu'une fois ; conserver les actions, le texte original, le retour à l'historique et l'ordre réel.

### 4.2 Réponse du LLM

- **UI-M05 — Identité.** Afficher une réponse LLM avec le rôle assistant communiqué par les contrats réels.
- **UI-M06 — Présentation dédiée.** Réutiliser la présentation assistant actuelle. Ne pas la confondre avec la bulle utilisateur ni avec les blocs techniques d'outils. Le contenu doit rester lisible dans la largeur de la vue et pendant le streaming.
- **UI-M07 — Rendu riche.** Conserver les paragraphes, listes, titres, Markdown, code, coloration syntaxique, actions de copie et liens déjà pris en charge. Ne pas présenter une phrase du modèle comme un résultat technique justifié.
- **UI-M08 — Streaming.** Accumuler les fragments valides selon leur identité dans le même message logique. Ne pas créer un message à chaque fragment, ne pas dupliquer une réponse restaurée et ne pas déplacer un appel d'outil hors de son contexte causal.
- **UI-M09 — États.** Distinguer une réponse en cours, terminée, interrompue, annulée ou en échec selon le contrat existant. Ne pas convertir une fin de fragment, une interruption de transport ou un résultat incomplet en succès définitif.

### 4.3 Activité d'outil : une catégorie technique distincte

- **UI-M10 — Origine fiable.** Un appel d'outil n'est ni un message utilisateur ni un message assistant ordinaire. Le rendre à partir de l'appel réellement structuré, connu et corrélé. Différencier proposition, exécution et résultat.
- **UI-M11 — Présentation compacte.** Préserver le composant d'activité d'outil existant : nom, icône, statut, style technique, détails et interactions. Si la distinction a été perdue, restaurer le traitement graphique d'outil dans le renderer actuel. Ne pas créer une nouvelle carte ou un regroupement supplémentaire.
- **UI-M12 — Outils natifs.** Identifier le nom canonique de l'outil natif réellement appelé ; conserver les indications existantes concernant la lecture, la recherche, la génération, l'édition, la validation ou les autres opérations réellement disponibles.
- **UI-M13 — Outils MCP.** Distinguer un outil MCP d'un outil natif lorsque cette provenance est fournie et autorisée. Conserver le nom du serveur et de l'outil s'ils sont réellement exposés ; ne pas déduire leur origine de leur nom affiché.
- **UI-M14 — Arguments.** Conserver les arguments effectivement proposés/validés selon les autorisations existantes, dans les détails du composant associé. Préserver la rétraction et le déploiement existants, sans tronquer silencieusement les informations essentielles ni mettre en avant des valeurs sensibles.
- **UI-M15 — Cycle d'exécution.** Distinguer au minimum les états applicables : proposé, en attente d'approbation, autorisé, en cours, terminé, échoué, refusé, annulé, interrompu ou résultat incertain. Adapter les libellés aux contrats existants, sans imposer une deuxième machine d'états.
- **UI-M16 — Résultat.** Associer le résultat réel à l'appel correspondant par son identité stable. Montrer les sorties, détails, erreurs ou résultats partiels selon la présentation et la gouvernance existantes. Un outil terminé sans résultat observable n'est pas un succès inventé.
- **UI-M17 — Plusieurs outils.** Chaque appel conserve sa propre identité et son propre état. Les appels simultanés, successifs ou d'agents différents restent distincts. Préserver les groupes existants sans en ajouter arbitrairement.
- **UI-M18 — Lisibilité.** Utiliser les sections dépliables/rétractables et la présentation compacte déjà disponibles. Maintenir le choix utilisateur lors d'un rafraîchissement selon les mécanismes existants ; les sorties longues ne doivent ni recouvrir la saisie ni rendre le fil inutilisable.
- **UI-M19 — Permissions.** L'affichage d'un outil ou de ses arguments ne le rend pas autorisé. L'accord, le refus, la revue du diff et l'application restent gouvernés par les contrats existants. Ne jamais présenter comme exécutée une proposition refusée ou interrompue avant effet.

### 4.4 Cohérence du fil

- **UI-M20 — Ordre.** Conserver l'enchaînement réel : demande utilisateur, réponse/activité assistant, appel d'outil, résultat associé, suite de la réponse. Respecter les identifiants d'événements, révisions et relations causales ; ne pas trier arbitrairement par type de message.
- **UI-M21 — Persistance et reprise.** Après changement de conversation, recharge WebView, interruption SSE/polling ou Smart Resume, reconstruire le rendu depuis les données durables existantes, sans reproduire les appels effectués ni interroger le LLM à nouveau pour l'affichage.
- **UI-M22 — Design et accessibilité.** Réutiliser les couleurs, polices, espacements, dimensions, icônes, styles sémantiques et variables de thèmes VS Code déjà définis. En clair, sombre ou contraste élevé, le rôle et l'état doivent être identifiables également par des indices non exclusivement colorés ; respecter lecteur d'écran, clavier, largeur de sidebar et réduction de mouvement. Si aucun style historique ne peut être démontré, signaler le choix manquant ; n'imposer aucune couleur arbitraire.
- **UI-M23 — Sécurité du rendu.** Traiter les messages, chemins, arguments, résultats, erreurs et Markdown comme du contenu non fiable. Préserver CSP, échappement, contrôle des liens, visibilité des secrets, intégrité des ressources, DEBUG/NORMAL. La WebView ne doit jamais exécuter un texte de conversation comme une commande.
- **UI-M24 — Périmètre.** Conserver le plan épinglé, les boutons Envoyer/Arrêter/Annuler, les approbations, les autres onglets, les mécanismes SSE/polling, SQLite, E01 et E03 réellement installés. Aucun nouveau service, nouvelle base, nouvel orchestrateur, appel LLM ou polling supplémentaire pour la présentation.

## 5. Exemples illustratifs du résultat attendu

Les exemples décrivent les distinctions logiques à observer. Ils ne constituent pas une nouvelle maquette ni une prescription de couleurs, alignements ou bordures non retrouvés dans les références historiques.

```text
[UTILISATEUR]                                présentation utilisateur existante
 Peux-tu analyser le fichier Service.java ?

[LLM]                                        présentation assistant existante
 Je vais d'abord lire le fichier avant de proposer une modification.

[OUTIL NATIF] read_file                       composant technique existant
 Statut : terminé
 ▸ Arguments : Service.java
 ▸ Résultat : contenu réellement lu et autorisé

[LLM]
 Le fichier contient une validation qui doit être adaptée.
```

```text
[UTILISATEUR]
 Identifie les anomalies de qualité.

[LLM]
 Je consulte les résultats disponibles.

[OUTIL MCP] serveur / outil                  composant technique existant
 Statut : en attente d'autorisation
 ▸ Détails autorisés
 [Commandes d'approbation existantes]

[OUTIL MCP] même appel
 Statut : refusé                            aucun résultat de succès inventé

[LLM]
 L'opération n'a pas été autorisée.
```

Autre cas essentiel : un message LLM peut citer textuellement « [OUTIL NATIF] terminé ». Cette citation reste du texte assistant. Seul un événement d'outil authentiquement corrélé peut rendre un composant d'activité d'outil.

## 6. Implémentation réelle et qualification

1. Reproduis les parcours avant modification. Si les exigences sont déjà satisfaites, laisse le code intact et fournis les preuves.
2. Corrige seulement les écarts de projection, mapping, rendu, état ou styles identifiés. Ne duplique pas les renderers ni l'état métier.
3. Exécute les tests déterministes UI (avec événements structurés issus des contrats réels) et les tests d'intégration.
4. Qualifie le VSIX réellement construit et installé dans VS Code TEST avec GLM via le dossier indépendant test_automatique. Respecte les procédures existantes, la configuration de projet de test et la restauration après test.
5. Conserve les résultats et captures de référence dans le dossier de qualification non suivi, selon les règles de diagnostic. Ne publie pas de VSIX de production.

| Scénario | Assertion observable |
|---|---|
| T01 — Un message utilisateur | Présentation utilisateur existante ; une occurrence |
| T02 — Une réponse LLM avec Markdown et code | Présentation assistant et rendu riche préservés |
| T03 — Réponse fractionnée en streaming | Un seul message logique, contenu complet et ordonné |
| T04 — Appel natif et résultat réussi | Composant technique distinct ; identité et résultat corrélés |
| T05 — Appel MCP et résultat | Origine réelle distincte ; détail autorisé |
| T06 — Outil proposé mais non autorisé | Attente/refus réel ; aucune exécution prétendue |
| T07 — Outil en cours, échoué, annulé | États exacts ; pas de faux succès |
| T08 — Outil avec résultat partiel et troncature | Détails préservés ; aucune invention |
| T09 — Plusieurs appels et résultats intercalés | Ordre causal, identités et états indépendants |
| T10 — Réponse contenant un faux marqueur outil | Aucun composant d'outil créé à partir du texte |
| T11 — Rétraction/déploiement et sortie longue | Détails associés ; lisibilité de la vue conservée |
| T12 — Reconnexion, rejeu, révision obsolète | Aucun doublon ; rendu réconcilié |
| T13 — Changement de conversation/recharge WebView | Aucun mélange de messages, outils ou résultats |
| T14 — Multi-agents et hooks, si réellement installés | Conversation unique ; activité fidèle et gouvernée |
| T15 — Thèmes clair, sombre et contraste élevé | Rôles lisibles ; design historique préservé |
| T16 — Navigation au clavier / lecteur d'écran | Identification et déploiement accessibles |
| T17 — Contenu non fiable | Aucun effet déclenché par le rendu du texte |
| T18 — Plan épinglé et boutons | Aucune régression du comportement existant |
| T19 — Vérification DEBUG/NORMAL | Séparation observée ; pas de nouveaux logs en NORMAL |
| T20 — Comparaison avant/après | Seuls les écarts ciblés sont modifiés ; aucune régression graphique hors périmètre |

Associe les assertions aux exigences UI-M01–UI-M24 et donne les preuves (fichier:ligne, test, capture réelle, événement pertinent). Ne marque pas un test non effectué comme réussi.

## 7. Livrable

Produis un rapport `implementation-distinction-messages-et-outils.md`, indiquant : composants réellement concernés, analyse de leur rendu et de leur origine, écarts confirmés, modifications nécessaires et effectivement réalisées, preuves de non-régression, environnement minimal vérifié, tests et limites. Si un choix graphique historique est indisponible, indique-le sans prétendre avoir retrouvé sa valeur exacte.

**Critère de complétion :** un utilisateur distingue immédiatement ses propres messages, les réponses du LLM et le travail réel des outils, tandis que le design prévu, les contrats métiers, le plan et toutes les garanties précédemment validées restent préservés. Ne déclare pas de réussite sans preuve.
