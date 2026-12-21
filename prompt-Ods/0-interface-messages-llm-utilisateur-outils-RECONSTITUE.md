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

## 8. Référentiel graphique historique enrichi — trois captures du 21 décembre 2026

**Statut :** les constats O ci-dessous sont des observations de photographies fournies par le responsable du produit, les valeurs A sont des approximations photographiques, et les exigences UI-V ainsi que les tests TV sont des formulations complémentaires de restauration. Les exigences UI-M01–UI-M24, les scénarios T01–T20 et les décisions historiques de la section 1 demeurent intégraux. Ce supplément n'est pas la transcription d'un prompt original disparu.

### 8.1 Preuves et limites

| Référence | Capture fournie par le responsable | Ce qu'elle établit |
|---|---|---|
| S1 | 14921.jpg | Réponse LLM, avatar bleu et symbole blanc, identité du fournisseur/modèle, heure, trois commandes, bulle grise, détail technique monospacé, deux outils repliés à bordure jaune, badge vert, plan bleu déployé. |
| S2 | 14920.jpg | Même séquence et mêmes éléments que S1, photographiés avec un reflet lumineux et des artefacts prononcés. Confirme les formes et les libellés lisibles ; ne pas utiliser la zone de reflet pour choisir une couleur. |
| S3 | image-1797884555288.jpg | Sélecteur de modèle, technologies détectées, ligne de séparation, message utilisateur à droite avec avatar et heure, trois outils successifs, réponse LLM à gauche avec les trois commandes, panneau de plan bleu au bas de la vue, compteur 0/6 · 0% et chevron. |

Les photos montrent un écran sombre à angle oblique, avec éclairage, reflets, moiré et recadrage. Elles ne donnent pas la résolution CSS, le zoom de VS Code, la densité de pixels, les valeurs de thèmes, l'identité des classes ou des composants, les paramètres réseau, ni le comportement des contrôles lorsqu'on clique dessus. S1 et S2 ne constituent pas deux parcours indépendants. S3 ne montre pas la zone de saisie complète ; la position épinglée au contact de celle-ci est imposée par D11.8.1, et non déduite exclusivement de la photo. Aucune capture ne montre explicitement un libellé MCP ou les états d'échec, de refus ou d'attente. La distinction de provenance et leurs comportements sont donc définis par les contrats et les décisions existantes, pas par des couleurs inventées. Les photographies ne sont pas redistribuées dans l'archive ; les observations sont reproduites ici sous forme textuelle autonome. Les noms de modèles, heures, fichiers et contenus visibles sont des exemples historiques et non des valeurs à coder.

### 8.2 Inventaire des observations confirmées

| ID | Élément | Observation confirmée | Preuve |
|---|---|---|---|
| O01 | Fond et organisation | Vue sombre et étroite de type sidebar ; fil vertical, marges latérales, texte clair, défilement vertical visible. | S1–S3 |
| O02 | Configuration au-dessus du fil | Libellé « Modèle autorisé », sélecteur rectangulaire à coins arrondis avec chevron droit, fournisseur/modèle affiché, texte « Un seul modèle actif. Changer de modèle démarre une nouvelle conversation. » | S3 |
| O03 | Contexte détecté | Libellé « Technologies détectées localement », pastille de technologie (exemple PYTHON), texte d'information sur les fichiers sélectionnés et la détection locale, indication d'autorisation de lecture et plafond de réponse, séparateur horizontal avant les messages. | S3 |
| O04 | Alignement utilisateur | Message aligné à droite ; groupe auteur à droite constitué d'un cercle cyan avec pictogramme de personne blanc, du libellé « VOUS » en capitales gras et de l'heure. | S3 |
| O05 | Bulle utilisateur | Placée sous l'en-tête vers la droite, bleu cyan avec liseré bleu clair, coins arrondis, texte blanc ; la bulle courte est ajustée au contenu plutôt qu'étendue à toute la largeur. | S3 |
| O06 | En-tête LLM | Avatar rond bleu avec pictogramme blanc d'étincelles/étoiles à gauche ; identité fournisseur/modèle en caractères clairs et gras, présentation en capitales dans les exemples ; heure plus petite à côté. | S1–S3 |
| O07 | Responsivité en-tête | Un nom de modèle long peut occuper deux lignes ; les contrôles de rendu restent dans l'en-tête au-dessus de la réponse. | S1, S2 |
| O08 | Aperçu | Bouton « Aperçu » visible, état actif bleu/cyan, texte clair, arrondis à l'extrémité du groupe. | S1–S3 |
| O09 | Source | Bouton « Source » accolé à Aperçu dans un groupe segmenté, fond gris sombre non sélectionné, bordure fine, texte clair. | S1–S3 |
| O10 | Copier | Commande « Copier » séparée, à droite du groupe, icône blanche de copie (deux pages superposées), traitement sobre sans accent jaune. | S1–S3 |
| O11 | Corps LLM | Bulle/bloc gris sombre au-dessous de l'en-tête, aligné avec la zone de contenu assistant et décalé à droite de l'avatar, coins arrondis, liseré discret, texte clair, paragraphes alignés à gauche ; largeur supérieure à celle du court message utilisateur. | S1–S3 |
| O12 | Formatage | Le texte LLM se replie sur plusieurs lignes ; les fragments de code inline sont sur un fond distinct et en police monospacée, visible en S3. | S3 |
| O13 | Ordre | L'activité des outils apparaît directement entre les messages correspondant à l'avancement réel : plusieurs outils après la demande utilisateur et avant une réponse, et d'autres après une réponse intermédiaire. | S1–S3 |
| O14 | Carte d'outil | Rectangle compact horizontal, coins arrondis, fine bordure jaune/or, accent gauche jaune fortement visible et plus épais, fond sombre teinté jaune/olive ; presque toute la largeur du fil avec marge latérale. | S1–S3 |
| O15 | Icône et nom d'outil | Petit pictogramme jaune de clé/outil à gauche, nom fonctionnel clair et gras immédiatement à droite (exemples : « Liste des fichiers », « Inspection du projet », « Instructions du projet », « Exécution de commande »). | S1–S3 |
| O16 | Statut | Pastille arrondie verte/vert d'eau à droite du nom, coche claire et texte « Succès ». Cette couleur caractérise le succès observé, non tous les états possibles. | S1–S3 |
| O17 | Heure et expansion | Heure claire, plus discrète, à droite du statut ; chevron à l'extrémité droite, orienté vers le bas dans les cartes repliées visibles. | S1–S3 |
| O18 | Détail technique | En haut de S1/S2, un bloc déployé à accent jaune contient une sortie de type données structurées, en police monospacée claire dans un rectangle interne gris ; l'intégralité de la structure interne n'est pas visible. | S1, S2 |
| O19 | Empilement | Cartes d'outils distinctes et espacées régulièrement par de petits espaces verticaux ; pas de fusion visuelle des trois appels de S3 en une seule carte. | S3 |
| O20 | Plan déployé | Panneau à fond bleu/gris, contour bleu clair, coins arrondis, titre « PLAN D’EXÉCUTION » clair et gras en capitales ; étapes numérotées avec icônes circulaires d'état avant le texte, première icône bleue et autre icône claire. | S1, S2 |
| O21 | Plan visible en bas | Barre supérieure bleue « PLAN D’EXÉCUTION », compteur de progression cyan « 0/6 · 0% », chevron à droite orienté vers le haut ; seules les parties visibles sont attestées. | S3 |
| O22 | Hiérarchie sémantique | Le bleu identifie l'identité et la progression, le gris le contenu assistant, le jaune l'activité technique, le vert la réussite, avec des formes et libellés également distincts. | S1–S3 |

### 8.3 Palette et géométrie — approximations, jamais valeurs CSS certifiées

Les couleurs suivantes sont les médianes de petites zones des photographies réduites à des aperçus (S1 : 1000 × 748 px ; S3 : 750 × 1000 px). Les coordonnées sont des rectangles (x1,y1,x2,y2), origine en haut à gauche, dans ces aperçus et non dans la WebView. Il s'agit de mesures sur des pixels photographiés, **pas** de couleurs calculées par le moteur CSS. Elles aident uniquement à reconnaître l'intention chromatique si aucun style historique n'est accessible. Ne pas substituer ces teintes approximatives aux variables existantes. S2 est écartée des mesures du fait du reflet.

| ID | Zone | Réf. / rectangle | Médiane indicative |
|---|---|---|---|
| A01 | Fond du fil | S3 (110,292,138,311) | #414A54 |
| A02 | Fond de la bulle utilisateur | S3 (478,317,514,326) | #5BADD7 |
| A03 | Avatar utilisateur | S3 (431,309,442,314) | #4EB8EB |
| A04 | Avatar assistant | S1 (279,182,285,188) | #76B1E3 |
| A05 | Fond du corps assistant | S1 (670,231,736,240) | #5F5F5B |
| A06 | Aperçu actif | S1 (572,188,581,194) | #63A6CA |
| A07 | Fond d'outil | S1 (459,352,500,377) | #7F7657 |
| A08 | Accent gauche outil | S1 (278,357,280,377) | #FECE27 |
| A09 | Contour supérieur outil | S1 (477,344,515,346) | #C5A342 |
| A10 | Fond du badge de succès | S1 (626,359,631,371) | #749D85 |
| A11 | Fond du plan déployé | S1 (624,476,688,493) | #556F87 |
| A12 | Bord supérieur du plan | S1 (470,464,510,466) | #67A0B8 |
| A13 | Fond de l'en-tête du plan | S3 (300,666,374,678) | #486F8E |

Géométrie relative : dans S3 la largeur photographiée des cartes d'outils est d'environ 430–436 pixels pour une colonne de fil d'environ 440 pixels ; les avatars font environ 24–28 pixels photographiés ; les cartes repliées environ 35–38 pixels de haut ; la bulle utilisateur courte environ 74 × 40 pixels ; le bloc assistant photographié environ 392 × 100 pixels. S1 montre des cartes de hauteur approximative 44–46 pixels dans une colonne d'environ 500 pixels. Ces valeurs ne sont ni des tailles de CSS ni des dimensions fixes. La perspective, le zoom et la largeur du contenu expliquent des variations. Reproduire les proportions, l'alignement, l'espacement, l'épaisseur relative de l'accent gauche et les arrondis du style original ; éviter de fixer la hauteur d'un texte multiligne ou d'un résultat long.

**Méthode de restauration des valeurs exactes :** retrouver les composants, styles, variables, SVG/icônes et polices historiques dans le code, les tags/commits et les VSIX historiques autorisés. Pour chaque sélecteur pertinent, extraire le style calculé (font-family, font-size, font-weight, line-height, color, background-color, border, border-radius, padding, margin, gap, min/max-width, flex/grid, align-items, overflow, états focus/hover/selected) sur le véritable WebView à thème, zoom et viewport documentés. Comparer les sources avant/après. Si le style exact est introuvable, consigner le choix restant et le faire valider, plutôt que présenter une mesure photographique comme la valeur originale. Toute approximation éventuellement nécessaire doit être centralisée, réversible, compatible thèmes et documentée distinctement. Aucun nouveau jeu de couleurs imposé ; la couleur de succès ne remplace jamais le statut réel.

## 9. Spécification opérationnelle de restauration et de préservation

Les exigences UI-V01 à UI-V60 enrichissent sans remplacer UI-M01 à UI-M24. Appliquer le changement minimal ; ne pas changer les comportements existants qui satisfont le contrat.

### 9.1 Analyse et fond de l'interface
- **UI-V01** — Fixer un état de référence (commit, VSIX, plateforme, thème, zoom, dimensions WebView, DPI) pour la comparaison ; conserver des captures numériques locales avant modification.
- **UI-V02** — Identifier les responsabilités réelles des renderers, styles, composants d'icônes, pont WebView, projections d'événements et stockage d'état. Produire leur carte chemin:ligne sans inventer des chemins.
- **UI-V03** — Réutiliser la hiérarchie du fil, les marges, séparateurs, largeur, couleurs de fond, typographie et scroll existants. Ne pas introduire une charte ou un système de cartes concurrent.
- **UI-V04** — Préserver le sélecteur « Modèle autorisé », son affichage du fournisseur/modèle et son comportement réel de changement de conversation. La valeur de modèle et le plafond de sortie restent dynamiques, gouvernés par C01 et les configurations existantes.
- **UI-V05** — Préserver les étiquettes de technologies, informations de fichiers, d'autorisation et de limites selon le contexte réel ; aucun texte de capture ne doit devenir une configuration figée.
- **UI-V06** — Préserver la zone de saisie, ses commandes et leur mise en page, les autres onglets et parcours, la revue et les autorisations. Appliquer uniquement les exceptions graphiques historiques D11.8 et D12.14.

### 9.2 Message utilisateur
- **UI-V07** — Rendre l'en-tête du vrai utilisateur à droite, avec avatar rond cyan/bleu et pictogramme de personne clair, libellé historique « VOUS » et heure réelle, dans l'ordre et le style de référence.
- **UI-V08** — Rendre sa bulle bleu cyan à liseré clair et coins arrondis, sous l'en-tête et ancrée à droite. Ajuster sa largeur au contenu court et borner celle du contenu long à la largeur disponible.
- **UI-V09** — Préserver le texte clair, la typographie, les sauts de ligne et l'échappement ; les longs mots, chemins et blocs doivent rester accessibles sans débordement horizontal du fil.
- **UI-V10** — Réutiliser les fonctionnalités et métadonnées réellement disponibles (pièces jointes ou contexte, heure et identifiant), sans fabriquer d'heure ou d'auteur manquant.
- **UI-V11** — Ne pas rendre les commandes Aperçu/Source/Copier spécifiques à l'assistant dans la bulle utilisateur si elles ne font pas partie de ses contrôles historiques.
- **UI-V12** — Ne pas confondre texte utilisateur et données d'un outil ; conserver au rechargement identité, rôle, ordre et contenu, y compris resoumission empêchée ou message court.

### 9.3 Message LLM et trois commandes obligatoires
- **UI-V13** — Rendre l'en-tête assistant à gauche : cercle bleu avec symbole d'étincelles clair, identité fournisseur/modèle telle que fournie, texte gras selon les conventions historiques et heure réelle. Aucun identifiant de modèle fixe dans les styles ou renderers.
- **UI-V14** — Conserver le corps assistant gris sombre, fond et contour discrets, arrondis, texte clair, indentation par rapport à l'avatar, marges et largeur historique. Ne pas lui appliquer le style bleu utilisateur ni le jaune outil.
- **UI-V15** — Préserver les retours à la ligne, Markdown, titres, paragraphes, listes, code inline, blocs de code, tableaux, liens et actions déjà supportées. Conserver le contenu original séparé de son rendu.
- **UI-V16** — Dans chaque en-tête de message LLM conforme au modèle historique, rendre exactement les trois contrôles « Aperçu », « Source » et « Copier », dans cet ordre, avant le contenu. Aucun de ces trois contrôles n'est facultatif au motif que le texte est simple. Réutiliser leurs composants et leur placement, sans action supplémentaire.
- **UI-V17** — « Aperçu » et « Source » forment le groupe segmenté historique. L'état sélectionné a l'accent bleu/cyan et un indicateur sémantique accessible ; l'autre contrôle conserve le fond neutre discret et la bordure du groupe. Les libellés restent lisibles.
- **UI-V18** — Aperçu affiche le rendu Markdown/formaté de la réponse réellement reçue en préservant les capacités existantes. Rétablir l'état initial Aperçu si c'est le comportement historique ; les trois photos le montrent sélectionné.
- **UI-V19** — Source affiche le texte source réel de ce même message, y compris les délimiteurs Markdown et sauts de ligne, sans recomposer une source à partir du HTML rendu, sans nouveaux appels fournisseur ni affichage de données techniques non autorisées. Le formatage source est lisible et permet le défilement si nécessaire.
- **UI-V20** — Le basculement Aperçu/Source est une opération de présentation locale, ne change ni l'identité du message ni son contenu durable ni les autres messages ; fonctionne pendant le streaming et à la suite d'une reconnexion. Si le code historique limite une action durant le streaming, préserver cette politique explicite sans masquer le contrôle.
- **UI-V21** — Copier reste à droite du groupe avec le pictogramme de copie et le texte « Copier », même quand Source est actif. Réutiliser le moyen de presse-papiers autorisé par l'extension. Copier seulement le contenu légitime de ce message, jamais les prompts internes, jetons d'authentification, états privés, résultats d'autres messages ou données masquées.
- **UI-V22** — Déterminer le contrat exact de copie historique (source brute ou présentation active) par inspection et test ; conserver ce contrat. Si la sémantique a disparu, proposer la source textuelle utilisateur-visible, expliciter ce choix et le qualifier au lieu de déclarer ce comportement observé dans les photographies. La copie ne déclenche ni requête LLM ni exécution d'outil.
- **UI-V23** — Conserver les retours de succès/erreur de copie existants. Ne signaler un succès qu'après résultat certain ; erreur du presse-papiers traitée sans casser le fil. Une copie ne doit pas faire défiler, resélectionner ou réexécuter la réponse.
- **UI-V24** — Isoler la sélection Aperçu/Source et les retours de copie par message logique ; préserver la politique de restauration existante dans l'historique. Des fragments reçus entre deux clics actualisent le même contenu sous les deux vues.
- **UI-V25** — Sur une sidebar étroite, autoriser le retour à la ligne de l'identité et, si indispensable, un reflow contrôlé des trois commandes dans le même en-tête. Aucun recouvrement, troncature définitive des libellés, disparition d'une commande ou barre de défilement horizontale globale.
- **UI-V26** — Préserver l'origine LLM dans l'accessibilité des commandes : nom, rôle, état sélectionné, navigation clavier et focus visible. Les trois contrôles sont utilisables sur le message voulu indépendamment du modèle ou de son contenu.

### 9.4 Outils natifs et MCP
- **UI-V27** — Restaurer, pour chaque activité structurée authentique, le composant historique de carte d'outil : contour jaune/or fin, accent vertical gauche plus épais, fond sombre teinté jaune/olive, arrondis, marges et hauteur compacte.
- **UI-V28** — Conserver dans l'ordre l'icône d'outil jaune, le nom fonctionnel clair et gras, le statut, l'heure et le chevron à droite. La ligne reste alignée même si le nom doit prendre plusieurs lignes.
- **UI-V29** — Pour un succès confirmé, badge arrondi vert/vert d'eau comportant la coche et le libellé historique « Succès ». Ne pas colorer toutes les cartes en vert ou transformer l'accent jaune en badge de succès.
- **UI-V30** — Mapper chacun des autres états sur la sémantique réelle des contrats, et réutiliser leurs couleurs/icônes/libellés existants. Les photos ne justifient pas de nouvelles couleurs pour échec, refus, attente, annulation et incertitude.
- **UI-V31** — Afficher le nom localisé d'un outil connu à partir du catalogue/contrat externe et de ses métadonnées autorisées. « Liste des fichiers », « Inspection du projet », « Instructions du projet » et « Exécution de commande » illustrent la présentation ; ils ne sont pas une liste exhaustive ou une table de correspondance canonique.
- **UI-V32** — L'origine native/MCP est déterminée par les métadonnées fiables d'exécution. Conserver les indications historiques de provenance et de serveur MCP lorsque disponibles et autorisées ; ne pas ajouter de style spécifique non justifié par les sources. Si l'origine n'est pas rendue identifiable, compléter uniquement l'indication sémantique existante (nom accessible/détail autorisé) conformément à UI-M13, sans créer de nouvelle famille de cartes.
- **UI-V33** — Conserver le chevron et les états de rétraction autorisés, ainsi que l'indication accessible expanded/collapsed. La vue compacte ne perd pas le résultat durable ; l'ouverture n'exécute pas à nouveau l'outil.
- **UI-V34** — Dans le détail déployé, préserver la structure originale des arguments, résultats, erreurs, sorties et sections ; les contenus techniques utilisent les styles monospacés, fonds internes neutres et mécanismes de formatage historiques. L'interface ne reconstitue pas artificiellement un résultat tronqué.
- **UI-V35** — Préserver les détails en attente d'approbation et les commandes de décision réellement disponibles ; le statut et les résultats affichés ne contournent pas D12, E01, E03 ou les politiques.
- **UI-V36** — Ne pas afficher un appel incomplet comme exécuté, ni un texte ressemblant à une sortie comme résultat structuré. Interdire toute inférence de succès par la couleur, le langage naturel ou l'absence d'erreur visible.
- **UI-V37** — Les appels répétés, parallèles ou de sous-agents conservent leurs identités, états et données associés, avec l'empilement régulier historique. Respecter les groupes historiques existants mais ne pas fusionner plusieurs vrais appels en un seul élément visuel si le contrat ne le prévoit pas.
- **UI-V38** — Les sorties longues et JSON, Unicode, chemins et traces restent consultables dans les détails bornés et défilables existants. Aucun overlay ne doit recouvrir les actions de revue, la saisie ou le plan.
- **UI-V39** — Conserver l'état d'ouverture d'un appel face à un rafraîchissement, un événement obsolète, une reconnexion ou une révision, selon la politique existante ; ne pas créer un doublon de carte ou recopier le résultat dans un message LLM.
- **UI-V40** — Préserver l'intégration avec les contrats natifs et MCP existants, leurs autorisations, les ressources externalisées et signées. Aucun nouveau protocole, appel LLM ou exécuteur pour restaurer le rendu.

### 9.5 Plan d'exécution historique épinglé
- **UI-V41** — Restaurer le design confirmé du panneau « PLAN D’EXÉCUTION » : fond bleu/gris, fine bordure bleu clair, coins arrondis, titre en capitales gras clair.
- **UI-V42** — En mode déployé, préserver la numérotation, la typographie, l'alignement de chaque icône circulaire et texte, les couleurs des états existants et la lisibilité de l'étape active ; ne jamais déduire le statut de la couleur d'une icône photographiée.
- **UI-V43** — Préserver la position imposée par D11.8.1 : immédiatement au-dessus et au contact de la saisie, visible indépendamment du défilement des messages, sans recouvrement ni flottement au-dessus des contrôles. Réserver la hauteur dans le layout. En l'absence de plan, aucun panneau vide ou plan forcé.
- **UI-V44** — Permettre le déploiement et la réduction via le contrôle historique à chevron. Afficher en mode compact le titre, le compteur, le pourcentage/barre et l'étape active/indication pertinente, conformément à D11.8.3. Les mises à jour ne changent pas la préférence d'expansion.
- **UI-V45** — Rendre le compteur terminé/total et la progression réelle, avec l'accent cyan du compteur ; la chaîne observée « 0/6 · 0% » illustre la forme, pas une constante. Calculer terminé = nombre de COMPLETED ; total = étapes présentes ; pourcentage = 100 × terminé / total si total > 0, sinon traiter le plan vide selon D11.8.5 sans division. Conserver la règle historique d'arrondi.
- **UI-V46** — PENDING, IN_PROGRESS, COMPLETED, FAILED, BLOCKED, SKIPPED, CANCELLED sont projetés depuis le modèle durable et sa correspondance explicite. Une étape échouée, annulée ou sautée ne contribue pas au numérateur ; 100 % du plan ne prouve pas une terminaison métier.
- **UI-V47** — Une modification du plan (ajout, retrait, renommage, réordre, changement d'état) met à jour le même panneau grâce aux identifiants stables et révisions. La progression peut légitimement diminuer. Préserver les étapes et statuts non concernés.
- **UI-V48** — Borner sa hauteur en mode déployé et utiliser le scroll interne prévu. Garder titre, réduction et progression lisibles, et saisir/arrêter/annuler reste possible à tout moment où le parcours l'autorise.
- **UI-V49** — Maintenir le plan pendant les appels d'outils, le streaming, les validations, les approbations, les reprises et les suspensions. À la terminaison métier réellement confirmée, archiver une seule fois la version finale et désépingler selon D11.8.6. Réconcilier la reprise sans créer un autre plan logique.
- **UI-V50** — Isoler plans et préférences entre conversations, projets et exécutions selon leur identité ; préserver E01 multi-agents (un plan utilisateur cohérent, activité distincte) et E03 hooks. Aucun deuxième moteur de plan.

### 9.6 Intégration, accessibilité et validations
- **UI-V51** — Java/SQLite et les événements gouvernés portent l'état métier ; TypeScript projette et réconcilie cet état ; la WebView gère uniquement la représentation et les choix locaux de présentation. Pas de machine à états métier parallèle ni de déduction depuis les textes.
- **UI-V52** — Préserver la restauration C02/C03/C04/C05/C06/C07/C08, Smart Resume, les budgets C01, les interactions E01/E02/E03 uniquement selon leurs contrats réellement intégrés, et l'intégralité des Phases 1 et 2. Ne pas implémenter une évolution ailleurs au prétexte de ce prompt.
- **UI-V53** — Ne pas déplacer arbitrairement un message ou un résultat ; conserver les identifiants, révisions et ordre causal réconcilié SSE/polling, et la conversation unique. Aucune requête, polling, appel LLM ou lecture SQLite supplémentaire uniquement pour le rendu.
- **UI-V54** — Préserver les styles historiques calculés pour le thème sombre et ceux existants en clair et haut contraste. Ne pas extrapoler une palette claire à partir de photos sombres. Rendre information et états non exclusivement par couleur, et conserver les focus/hover visibles.
- **UI-V55** — Garantir navigation clavier, textes accessibles, focus stable, contraste et reduced-motion par les mécanismes existants ; les animations validées D11.8.7/8 ne changent pas l'apparence du bouton d'envoi au repos.
- **UI-V56** — Préserver CSP, échappement, assainissement Markdown, sécurité du presse-papiers et des liens, aucune ressource distante ou nouvelle dépendance de rendu nécessaire. Aucune information de diagnostic brute ajoutée à l'UI en mode NORMAL.
- **UI-V57** — Mesurer avant/après sur mêmes données et même environnement : latence de rendu, premier fragment, réconciliation, scroll, coût du DOM, mémoire et croissance des listeners. Grouper les mises à jour compatibles sans perte de contenu, sans re-render global et sans régression de C01 à C08.
- **UI-V58** — Examiner les ressources graphiques effectivement empaquetées et signées ; conserver la chaîne existante de génération, signature et vérification. Pas de désactivation, contournement ou modification des politiques.
- **UI-V59** — Qualifier sur le VSIX réellement construit, installé et lancé dans VS Code TEST distinct, profil clair dédié et vérification complémentaire sombre/contraste, avec configuration GitLab et politiques réellement autorisées. Aucun déploiement en production ni droit administrateur supplémentaire.
- **UI-V60** — Clôturer seulement après les gates de la section 11 ; aucun résultat de test simulé présenté comme réel. Lorsque la restauration exacte reste indémontrable faute de styles historiques ou de parcours disponible, reporter l'écart précis et le bloquer pour validation.

### 9.7 Schéma textuel d'orientation (non contractuel pour les tailles)

Le schéma représente l'ordre, les alignements et les rôles confirmés, pas une nouvelle conception graphique. Les véritables couleurs, icônes, espacements et styles sont ceux à retrouver dans le produit.

~~~text
Modèle autorisé             [ fournisseur · modèle   v ]
Technologies détectées localement   [ technologie ]
Informations dynamiques
-----------------------------------------------------
                      (avatar personne) VOUS   hh:mm
                                      [ message bleu ]
[clé] Liste des fichiers         [✓ Succès] hh:mm  v
[clé] Inspection du projet       [✓ Succès] hh:mm  v
[clé] Instructions du projet     [✓ Succès] hh:mm  v

(avatar IA) Fournisseur · modèle  hh:mm
                             [Aperçu|Source]  Copier
          [ corps LLM gris : réponse Markdown      ]
          [ et contenu formaté                      ]

[clé] Exécution de commande      [✓ Succès] hh:mm  v
  | détail autorisé, arguments/résultats, monospace |

  PLAN D'EXÉCUTION                  terminé/total · %  ^
  1. (état) Étape réelle
  2. (état) Étape réelle
  ...
  Zone de saisie et commandes originales
~~~

L'en-tête LLM présente normalement ses trois commandes sur la même ligne que l'identité et l'heure si l'espace est suffisant ; leur placement sur une deuxième ligne dans ce schéma illustre seulement une éventuelle adaptation à une colonne étroite.

## 10. Qualification complémentaire TV01–TV40

Ces tests s'ajoutent aux T01–T20. Les assertions sont déterministes, sur événements/fixtures issus des contrats réels lorsque c'est pertinent, puis rejouées sur le VSIX et les parcours réels disponibles. Les tests de formatage et de logique ne dépendent pas du contenu aléatoire du LLM. Conserver captures, styles calculés et traces corrélées.

| ID | Scénario préparé / action | Assertion vérifiable |
|---|---|---|
| TV01 | Comparer les sources au commit/VSIX historique | Inventaire composants, classes et ressources avec référence exacte ; aucune palette inventée. |
| TV02 | Ouvrir interface sombre au viewport comparable | Organisation, fond, marges, sélecteur et contexte local conformes O01–O03. |
| TV03 | Changer modèle autorisé | Identité et conversation correctes, pas de modèle/plafond codé depuis la photo. |
| TV04 | Envoyer message court | Avatar cyan, VOUS, heure, bulle droite bleue et ajustée. |
| TV05 | Envoyer texte long/multiligne/Unicode | Pas de débordement ni de confusion de rôle. |
| TV06 | Recharger historique utilisateur | Même identité, position, contenu, heure si présente ; aucun doublon. |
| TV07 | Recevoir texte assistant simple | Avatar, identité modèle, heure, bloc gris à gauche, trois contrôles visibles. |
| TV08 | Recevoir nom de modèle long en sidebar étroite | Wrap sans chevauchement ni suppression d'Aperçu/Source/Copier. |
| TV09 | Recevoir Markdown avec titre, code inline et bloc | Aperçu actif conforme, texte et formatage préservés. |
| TV10 | Cliquer Source | Source exacte autorisée du même message, état visuel sélectionné inversé, aucun appel supplémentaire. |
| TV11 | Revenir à Aperçu | Rendu identique et texte complet ; aucun nouveau tour. |
| TV12 | Copier depuis Aperçu | Presse-papiers conforme au contrat de copie historique, un seul message. |
| TV13 | Copier depuis Source | Presse-papiers conforme au contrat, source non corrompue. |
| TV14 | Échec simulé du presse-papiers par mécanisme de test autorisé | Pas de faux succès ; fil encore utilisable. |
| TV15 | Basculements pendant fragments et interruption SSE | Aucune perte/duplication, sélection par message stable. |
| TV16 | Deux réponses avec sélections différentes | Chaque contrôle agit seulement sur son message. |
| TV17 | Texte assistant contenant un faux appel d'outil | Aucun composant technique inventé. |
| TV18 | Outil natif de liste réellement terminé | Carte contour or, accent gauche, icône et nom, badge coche Succès, heure, chevron. |
| TV19 | Outil MCP autorisé et réellement terminé | Même famille graphique, origine/serveur selon métadonnées authentiques. |
| TV20 | Outils natif/MCP de nom similaire | Pas de confusion de provenance, identités séparées. |
| TV21 | Trois outils consécutifs puis continuation assistant | Ordre causal et séparation visuelle O13/O19. |
| TV22 | Déplier/replier un outil | Détails associés exacts, chevron et état accessibles, aucune réexécution. |
| TV23 | Arguments/résultat JSON, chemins, Unicode et sortie longue | Style monospacé disponible, scroll borné, aucune perte ni recouvrement. |
| TV24 | Proposition en attente puis refus | Aucune pastille Succès, aucune exécution prétendue. |
| TV25 | Échec, annulation et résultat incertain | États sémantiques exacts, couleurs historiques si disponibles, aucune erreur masquée. |
| TV26 | Deux résultats parallèles livrés hors ordre | Corrélation par identifiant, pas de mélange entre cartes, ordre restauré. |
| TV27 | Réception du même événement deux fois | Une occurrence par événement logique, expansion stable. |
| TV28 | Plan réellement présent et déployé | Titre, fond/contour bleu, étapes numérotées et états exacts. |
| TV29 | Six étapes dont zéro COMPLETED | Compteur 0/6 · 0% sans valeur figée dans le code. |
| TV30 | Six étapes dont trois COMPLETED, une FAILED, une SKIPPED, une PENDING | 3/6 · 50%, aucun faux succès. |
| TV31 | Ajout d'une étape après 3/6 | 3/7, progression potentiellement dégressive, pas de réinitialisation injustifiée. |
| TV32 | Réduire/déployer pendant streaming et tools | Préférence stable, état compact lisible, aucun appel supplémentaire. |
| TV33 | Faire défiler un long historique | Plan fixe au contact de la saisie, aucun recouvrement. |
| TV34 | Plan vide, tâche simple puis reprise avec plan réel | Pas de panneau vide ; restauration seulement quand plan réel. |
| TV35 | 100 % puis autorisation/validation encore en attente | Plan reste épinglé, terminaison non inventée. |
| TV36 | Fin réelle, arrêt, échec et reconnexion | Archivage unique et statuts finaux exacts ; aucune fausse clôture. |
| TV37 | Alterner deux conversations et deux exécutions autorisées | Plans, choix locaux, messages et outils isolés. |
| TV38 | Clair, sombre, contraste élevé, clavier, lecteur d'écran, sidebar étroite | Rôles lisibles, commandes et focus préservés, pas de chevauchement. |
| TV39 | Comparer avant/après charge longue et multi-agents/hooks réels | Pas de fuite, pas de polling/appel additionnel, budgets et latences préservés, ordre causal. |
| TV40 | Rebuild, packaging, ressources signées, installation VSIX local et exécution GLM réelle | Provenance de l'artefact, intégrité, logs DEBUG et absence de nouveaux logs NORMAL, tous les onglets réellement disponibles non régressés. |

## 11. Procédure de qualification et critères de clôture

1. **G1 — Référence récupérée.** Vérifier les observations O01–O22, les styles exacts disponibles, le delta entre le code courant et le design historique. Répertorier explicitement les inconnues, valeurs approximatives et fonctionnalités non observées.
2. **G2 — Contrats et rendu.** Tous les UI-M et UI-V applicables sont reliés à des chemins/lignes réels, des tests et un état de couverture. Pas de régression de rôle, identité ou ordre.
3. **G3 — Trois commandes.** Aperçu, Source et Copier testées séparément et conjointement sur toutes les formes de réponses réellement supportées, y compris streaming, annulation, historique et sidebar étroite.
4. **G4 — Outils et permissions.** Qualification native/MCP, arguments, résultats, erreurs et approbations sur les contrats réellement disponibles ; vérification d'absence de double effet et de faux statut.
5. **G5 — Plan et continuité.** D11.8.1–9 intégralement respectées, persistance/reprise et archivage unique, compteur objectif ; pas de régression des boutons Envoyer, Arrêter, Annuler.
6. **G6 — Visuel et accessibilité.** Comparaisons avant/après en environnement maîtrisé et revue humaine du rapprochement avec S1–S3 ; thèmes, zoom, viewport et focus. Ne pas comparer brutalement la photographie et une capture numérique pixel par pixel. Les seuils de diff sont établis sur une baseline numérique stable et documentés, pas inventés.
7. **G7 — Intégrité et non-régression.** Compilation TypeScript, build Java et tests Java/Python/TS pertinents, tests WebView, signature des ressources au moyen de la procédure locale existante, VSIX DEBUG et NORMAL qualifiés, pas de publication de production, pas de relâchement des politiques ni droit supplémentaire.
8. **G8 — Campagne réelle automatisée.** Réutiliser test_automatique indépendant du code produit, sélectionner le projet et les parcours via sa configuration, lancer VS Code TEST au profil clair distinct, installer le VSIX exact identifié par SHA-256, utiliser GLM réel avec configurations/politiques autorisées et tests de qualification sombre complémentaires. Toute donnée de test et tout état initial doivent être restaurés : copie de travail dédiée ou worktree de test, vérification des fichiers et refs, suppression uniquement des branches créées par la campagne ; aucune suppression de travaux développeur préexistants.
9. **G9 — Dossier de preuve.** Conserver dans un dossier non suivi les captures numériques, résultats O/A/UI-M/UI-V/T/TV, logs de la campagne et logs DEBUG autorisés collectés dans la fenêtre exacte de test, corrélations, latences, erreurs, exceptions, consommation tokens, comparaison avant/après, limites et version du VSIX. Pas de logs secrets publiés ; aucune nouvelle journalisation en NORMAL. Distinguer PASS, FAIL, BLOCKED, NOT_RUN et N/A justifié.

Le rapport prévu en section 7 doit intégrer : la provenance exacte de chaque style retrouvé, les écarts nécessaires à sa restauration, le contrat vérifié d'Aperçu/Source/Copier, le mapping d'origine native/MCP, le cycle du plan, le tableau des 84 exigences (24 initiales + 60 complémentaires) et des 60 scénarios (20 initiaux + 40 nouveaux), les neuf gates, toutes les preuves et les limites restant ouvertes. Si les contrats/publications locaux sont indisponibles, ne pas annoncer un succès. La présence d'un prompt ou d'une maquette ne prouve ni l'implémentation ni la qualification.
