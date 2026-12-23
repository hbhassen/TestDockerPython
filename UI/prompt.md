# ODS Company · Portage fidèle de l’interface VS Code

## Instruction principale à exécuter

Implémente dans l’extension ouverte tous les sous-prompts UI-01 à UI-14, puis vérifie le résultat. Tu disposes ici du gabarit, des SVG, de la feuille de style complète, des fonctions de rendu et d’un simulateur local. Utilise-les directement pour obtenir le même rendu dans les mêmes conditions. Aucune recherche externe. Ne livre pas uniquement une analyse ou des maquettes. Les données, identités, versions et autorisations affichées proviennent d’ODS Company.

**Contexte limité.** Si tu reçois seulement le début de ce document, lis le fichier local par sections. Ne demande pas au modèle de réécrire les milliers de lignes des annexes. Extrais-les mécaniquement une fois. Lis le sous-prompt courant, les fonctions correspondantes et le code cible utile. Après chaque étape, relève les fichiers modifiés, le test exécuté, le résultat et la prochaine étape. Continue sans attendre une validation intermédiaire. En cas de reprise, relis ce suivi local et les invariants. Ne commite aucun extrait de test dans le produit.

1. Lis les consignes du projet, son manifeste, ses versions verrouillées et ses scripts. Repère le fournisseur de WebView, les ressources réellement incluses dans le VSIX, les cinq vues, les événements hôte et les tests. Préserve les travaux locaux. Établis une table « composant / sélecteur cible / événement disponible / adaptation / test ». Capture l’état initial avec des données synthétiques.
2. Priorité absolue aux règles et contrats d’ODS Company. Pour les choix visuels, les blocs techniques en fin de fichier priment sur les descriptions, les recommandations de taille et les anciens styles. « Conserver » désigne le rendu fourni ici et les fonctions métier existantes. Les identifiants de traçabilité en commentaires et les exemples du simulateur ne sont pas des exigences métier.
3. Reprends les classes, la hiérarchie, les attributs, les SVG et la cascade CSS dans l’ordre exact. Conserve les règles tardives qui remplacent les premières. Remplace les anciens styles incompatibles dans le périmètre concerné. N’empile pas deux thèmes. Garde les variables VS Code et leurs valeurs de secours. Ne fige ni police système, ni taille du zoom, ni thème de démonstration.
4. Adapte les liaisons de données à la frontière de présentation. Garde une seule acquisition de l’API VS Code, un seul gestionnaire par commande et les messages natifs d’entreprise. Les noms d’événements des annexes servent à identifier la sémantique. Ne branche jamais deux contrôleurs en parallèle. Ne copie aucun fournisseur, alias de modèle, endpoint, niveau de permission ou identifiant de produit dans une configuration. Préserve les fonctionnalités propres à l’entreprise. En cas de donnée absente, utilise un état neutre et consigne l’écart.
5. Pour chaque lot, compile, teste, corrige et vérifie le diff avant de poursuivre. N’introduis aucune dépendance distante. Conserve les versions compatibles du projet. Le gabarit vise VS Code ^1.95.0 et utilise TypeScript, JS et CSS locaux. Pour le Markdown, la référence utilise le lexer marked 18.1.2 en UMD avec licence locale dans le VSIX. Utilise la dépendance approuvée et verrouillée ou son équivalent compatible, sans CDN. Ordre des scripts sous nonce valide — lexer, markdown.js, workspace.js, view.js. Résous les URI avec le mécanisme de ressources du projet. N’assouplis pas la CSP.

### Extraction hors du produit

Enregistre le présent document en UTF-8. Copie uniquement le script suivant dans un fichier temporaire extraire.cjs. Lance `node extraire.cjs chemin/vers/prompt.md`. Il crée un nouveau dossier temporaire et n’exécute aucun fichier extrait. Vérifie les extraits avant utilisation. Le simulateur facultatif nécessite Node.js 24 et un navigateur moderne, indépendamment du build du produit.

```js
const fs=require('node:fs'),path=require('node:path'),os=require('node:os');
const src=fs.readFileSync(process.argv[2],'utf8').replace(/\r\n/g,'\n');
const dir=fs.mkdtempSync(path.join(os.tmpdir(),'ods-ui-'));
for(const name of ['presentation.ts','style.css','workspace.js','markdown.js','view.js','demo.mjs']){
  const tag='<!-- ASSET '+name+' -->';
  const pieces=src.split(tag);
  if(pieces.length!==2)throw Error('Bloc absent ou dupliqué '+name);
  const lines=pieces[1].trimStart().split('\n'), fence=String.fromCharCode(96).repeat(3);
  const end=lines.indexOf(fence);
  if(!lines[0].startsWith(fence)||end<2)throw Error(name);
  fs.writeFileSync(path.join(dir,name),lines.slice(1,end).join('\n')+'\n',{flag:'wx'});
}
console.log(dir);
```

### Guide de lecture par lot

| Lot | Extraits à consulter | Contrôle immédiat |
|---|---|---|
| 01–03 | renderView, icon, createWorkspace, selectTab, renderModels, styles de la grille | Navigation, état connecté, hors ligne, politique et repli |
| 04 | historyViewport, appendConversation, restoreTimeline | Le lecteur garde sa position après 200 ajouts |
| 05–07 | entry, markdown.js, .bubble, .entry | Rôles, thèmes, code et copie exacte |
| 08–09 | HarnessMessage, internalEntry, toolActivity | Aucun mélange entre outil, système et auteur |
| 10 | planStarted, createPlanPanel, patchPlan, planPanel | Une instance, révisions et archivage |
| 11 | consentKinds, showConsent, placeConsent, answerConsent, closeConsent, #consent | Six variantes, une seule réponse |
| 12 | sendActivityIcon, sendPhase, composerState, resizeDraft, #send | Géométrie stable et mouvements détaillés ci-dessous |
| 13–14 | report, gitResult, correctionReport, règles @media et focus | Actions, petits panneaux, clavier et contraste |

## Périmètre et invariants

Travaille sur la présentation et les interactions locales. Préserve les contrats de messages, la séparation WebView/hôte, le Harness, l’orchestration, les règles de sélection du modèle, l’authentification, les politiques, les permissions, la confidentialité, la persistance métier, les parcours existants et le suivi des tâches et les animations décrites ici. Ne change ni les budgets ni la logique de calcul de progression. N’ajoute aucun appel LLM, réseau, polling, minuterie de surveillance ou journal de production pour l’affichage. Maintiens les restrictions CSP, les nonces, les ressources locales autorisées et les règles de build.

Réutilise les données effectivement exposées à l’interface. Si une information manque, recherche sa source autorisée. Toute extension de contrat indispensable doit être minimale, rétrocompatible, testée et limitée à la présentation. N’infère jamais une autorisation, une provenance ou un succès depuis du texte libre. Ne transmets pas de nouvelle donnée privée pour enrichir une fiche. Documente les limites restantes.

## Sous-prompt UI-01 D — Architecture et connexion

1. Crée une structure stable qui remplit la hauteur réelle du panneau. En mode normal, affiche l’en-tête, les cinq onglets, le contexte compact et la zone active. En mode étendu, réduis l’en-tête, donne accès aux onglets par le menu ☰ et conserve les indicateurs, l’accès aux réglages et le retour au mode normal. Mémorise le mode choisi, y compris au changement de conversation. Aucun rechargement, perte de brouillon, de focus, de lecture, de plan ou de streaming.
2. Dans IA, utilise une grille stable ou un flex équivalent. De haut en bas, prévois l’historique flexible, la demande d’autorisation éventuelle, le plan actif éventuel, la saisie et ses commandes. Les éléments absents ne réservent aucune ligne vide. Garde la saisie et Arrêter accessibles. Les options secondaires, les autorisations de session, les quotas, le statut et la version restent consultables.
3. Corrige les causes du double ascenseur. Examine notamment la limite de 48vh sur #conversation, le passage de #chat-session de display:contents à grid selon le plan ou le consentement, les hauteurs calculées, les marges et les éléments hors grille. Utilise des dimensions contraintes, min-height:0, min-width:0 et minmax(0,1fr) quand utiles. Une seule zone principale défilable par onglet. Aucun défilement du document, aucun contenu coupé pour masquer un débordement. Autorise le défilement local nécessaire des contenus spécialisés. Évite la propagation involontaire en limite de zone.
4. Affiche séparément l’état de connexion et la disponibilité IA. Le point du projet reflète la connexion, vert si connecté, orange pendant la vérification, rouge sur échec. Conserve un état neutre hors connexion volontaire ou avant vérification. Un projet connecté peut avoir l’IA indisponible. Ajoute des indications textuelles accessibles.
5. Le bouton ⚙ ouvre la fiche superposée « Connexion et projet » dans les deux modes et les cinq onglets. Conserve Actualiser, Choisir le projet et Déconnexion. Affiche la raison fournie ou la politique appliquée, sa version et le modèle associé selon les données réelles. En cas d’échec, affiche une notification automatique sans déplacement de la page, un indicateur persistant cliquable et le motif utilisateur dans la fiche. Retire l’erreur après rétablissement confirmé. Aucune reconnexion automatique ajoutée.

## Sous-prompt UI-02 D — Contexte du projet

En mode normal, une ligne compacte affiche point, nom, principales technologies détectées localement, nombre de pièces jointes et chevron. Regroupe les technologies excédentaires dans un badge +N calculé. En mode étendu, conserve l’accès à la fiche depuis l’en-tête compact. La fiche superposée présente le nom, le chemin autorisé disponible, les technologies, les fichiers sélectionnés et leur retrait individuel, l’état du fichier actif, les possibilités réelles de lecture, la limite de réponse si connue et les informations de confidentialité et d’aperçu avant envoi. Distingue la demande d’inclusion du fichier actif de sa présence vérifiée. Aucune pièce jointe ajoutée implicitement. Garde les commandes de connexion dans ⚙. Fermeture par croix, clic extérieur ou Échap, retour du focus au déclencheur et conservation de la position de lecture.

## Sous-prompt UI-03 D — Navigation adaptative

Conserve les cinq SVG, leur ordre Starter, IA, Quality, Security, GitFlow, l’indication de sélection et les raccourcis clavier. En mode normal, pars des repères 450 px et plus pour tous les libellés, 320 à 449 px pour le seul libellé actif et moins de 320 px pour les icônes seules. Ajuste selon l’espace effectivement mesuré, le zoom et la longueur des libellés. Fournis un nom accessible et une infobulle au survol et au focus. Préserve la sélection et la navigation par flèches. Le menu du mode étendu donne accès aux cinq parcours.

## Sous-prompt UI-04 D — Défilement intelligent

- Centralise la gestion par conversation. Mesure la proximité du bas avant mutation, en prenant comme point de départ la tolérance existante de 16 px. Si l’utilisateur suit la fin, accompagne les ajouts, le streaming et les changements de hauteur dans le seul historique. Regroupe les écritures de défilement par trame. Aucune animation relancée à chaque fragment.
- Dès qu’il remonte volontairement, suspends le suivi. Ancre le message lu par identifiant stable et décalage visible. Préserve cet ancrage lors du rendu Markdown, de l’arrivée d’un outil, de l’ouverture du plan, des consentements, du redimensionnement et du retour à l’onglet. Distingue interaction volontaire et défilement programmatique. Ne force aucun retour à la fin de génération.
- Audite notamment appendConversation, les mises à jour de la réponse, revealPlan, placeConsent et les gestionnaires de resize. Élimine les appels à scrollIntoView qui entraînent le document ou un autre ancêtre. Évite les doubles corrections entre ancrage natif et JavaScript, les boucles d’observation et les écouteurs dupliqués.
- Place un bouton flottant au bas de l’historique, sans modifier sa hauteur ni couvrir une commande. Aucun bouton si le suivi est actif. En lecture, flèche ↓ seule avant nouveauté, « Nouveaux messages » à réception, « Réponse en cours » pendant le flux non consulté, « Réponse terminée » à sa fin. En largeur réduite, flèche et indicateur avec libellé accessible. Clic ou retour volontaire en bas réactive le suivi et efface les nouveautés. Le bouton ne pilote jamais l’exécution.

## Sous-prompt UI-05 B — Couleurs

En thème sombre, applique #102C50 uniquement au corps de l’aperçu LLM et conserve #075B94 pour la bulle utilisateur. Crée une variable locale dédiée au lieu de changer --soft globalement. Distingue Aperçu et Source lors du rendu. Garde le fond stable pendant et après le flux. Préserve en-tête, modèle, heure, commandes, marges et arrondis, ainsi que les fonds spécifiques du code. Isole les règles des outils, du plan et du Harness. Voir UI-14 pour les autres thèmes.

## Sous-prompt UI-06 D — Markdown adaptatif du LLM

- Conserve Aperçu, Source et Copier. Source et copie globale restituent le texte original. Structure les titres H1 à H6, paragraphes, emphase, listes ordonnées, imbriquées et à cases visuelles, citations, tableaux, liens et code inline. Tableaux avec en-tête distinct, lignes alternées et défilement horizontal local si nécessaire.
- Blocs de code avec langage lorsqu’il est connu, coloration syntaxique locale, copie individuelle exacte et réduction possible des grands blocs. Réponses courtes directement lisibles. Sections des réponses longues repliables avec commandes accessibles et état stable par message. Rends progressivement les réponses volumineuses. Traite explicitement l’ancien basculement en texte brut au-delà de 2 000 lignes ou 131 072 unités UTF-16. Préserve l’accès intégral au contenu et la réactivité sans supprimer les protections de ressources.
- Pendant le streaming, limite les mises à jour aux parties affectées, gère les blocs incomplets et préserve le focus, les sélections et les sections déjà réduites. Évite une reconstruction intégrale à chaque fragment.
- Considère tout texte comme non fiable. Utilise le DOM sûr, désactive le HTML brut exécutable et toute ressource distante automatique. Aucun script, commande, URI dangereuse ou lecture de fichier déclenché par le rendu. Valide les liens et chemins auprès de l’hôte avant ouverture volontaire dans VS Code, dans le périmètre autorisé. En cas de doute, laisse le texte inerte. Toute dépendance doit être autorisée, verrouillée et réellement incluse dans le VSIX. Aucun CDN.

## Sous-prompt UI-07 D — Messages utilisateur

Garde la bulle à droite, l’avatar existant avant VOUS, l’heure et les retours à la ligne. Rends le Markdown structuré et le code coloré de façon sûre, avec copie. Au-delà de 12 lignes affichées, propose « Afficher la suite » et « Réduire ». Réévalue après changement de largeur sans annuler un déploiement volontaire. Affiche les pièces jointes associées au message si connues. « Copier » restitue tout l’original, même réduit. « Réutiliser » place le texte original dans la saisie sans envoi et sans perte d’un brouillon existant. Si la saisie est occupée, propose une insertion au curseur ou une annulation. Aucun rattachement automatique de fichier ni réutilisation de permission. Ne tronque pas silencieusement le contenu.

## Sous-prompt UI-08 D — Notifications du Harness

Réserve HarnessMessage à source HARNESS avec rôle compatible avec le contrat système. Conserve le rendu historique si la provenance manque. Aucun classement par texte. Garde le bloc gris centré, largeur maximale 92 %, rayon 10 px, marges 8 px, padding 8 × 12 px, police existante et SVG des catégories INFORMATION, SUCCESS, WARNING, ERROR, RECOVERY, PROCESSING. Préserve l’animation et le retour à la ligne des chemins. Conserve les messages courts tels quels. Laisse les motifs d’erreur et les avertissements principaux visibles. Rends les détails volumineux repliables et les références de checkpoint autorisées copiables. Utilise les champs fiables disponibles pour séparer les détails. À défaut, conserve le texte intégral. Préserve la déduplication par identifiant, l’affichage dans l’onglet actif et la restauration chronologique. Ne révèle aucun log interne, secret ou détail privé.

## Sous-prompt UI-09 A — Cartes d’outils

Réutilise strictement le composant existant, ses icônes, bordures, couleurs, chevrons, statuts, heures, animations, arguments, résultats et protections à la restauration. Le résultat met à jour la carte corrélée par identifiant sans duplication ni ouverture automatique. Maintiens l’état de déploiement pendant les mises à jour et le défilement interne existant des détails volumineux, limité à 24vh. Corrige seulement l’intégration à l’espace disponible. Aucune conversion en message LLM ou Harness.

## Sous-prompt UI-10 A — Plan d’exécution

Préserve exactement le composant existant et ses SVG, styles, contrôles et libellés. Une instance active par exécution, isolée par conversation, épinglée directement au-dessus de la saisie. Sans plan, aucun espace réservé. Conserve le calcul de progression existant, les révisions, la mise à jour des lignes et l’ancrage interne. Mode déployé avec étapes numérotées. Mode compact avec progression et étape active ou nombre d’étapes simultanées. Conserve Déployer et Réduire et le choix manuel lors des mises à jour et changements de mode.

Préserve les sept statuts COMPLETED, IN_PROGRESS, PENDING, FAILED, BLOCKED, SKIPPED et CANCELLED et leurs symboles actuels. Respecte l’état fourni par l’hôte en fin normale, arrêt, échec, suspension, interruption et reprise. Lorsque l’archivage est confirmé, désépingle et archive une seule fois dans l’historique, en mode compact consultable. Ne transforme jamais une suspension en réussite. Ne modifie pas les règles métier pour résoudre un problème de place.

## Sous-prompt UI-11 D — Autorisations

Conserve le thème exact de #consent, ses SVG, l’orbite, les animations, dégradés, ombres, boutons et styles au focus. Couleurs de référence : lecture #638de8, modification #a477ee, création #13b6a4, suppression #ee626f, commande #d7952c, Git #7877ea. Place la carte au-dessus du plan ou, sans plan, au-dessus de la saisie. Conserve son accès dans l’onglet actif. Boutons côte à côte si leurs libellés tiennent, empilés sinon. Contenu long consultable localement, commandes accessibles, Arrêter disponible.

Conserve les choix « Autoriser cette action », « Autoriser pour cette session » uniquement si l’hôte le permet et « Annuler ». Croix et Échap annulent selon le contrat existant. Une seule décision par demande, désactivation après clic, traitement des confirmations et expirations corrélées, restauration du focus sans saut. Aucune autorisation par défaut, aucune extension de portée. Si plusieurs surfaces sont ouvertes, évite qu’un seul geste déclenche deux décisions.

## Sous-prompt UI-12 D — Saisie et cinq améliorations

En largeur suffisante, aligne trombone, mode, modèle, Arrêter pendant l’exécution et Envoyer. Garde « Joindre le fichier actif » et « Nouvelle conversation » sous la saisie. En largeur réduite, place mode et modèle côte à côte sur une rangée dédiée, puis trombone, menu •••, Arrêter et Envoyer. Transfère les deux options secondaires dans le menu. Dans les deux dispositions, rends accessibles les instructions de session, choix du prompt, consultation, reprise, restauration de checkpoint, effacement et révocation des autorisations, en conservant les contrôles existants. Préserve Entrée pour envoyer, Maj+Entrée pour une nouvelle ligne et la composition clavier.

1. Hauteur dynamique du brouillon, minimum cible de 65 px si possible, plafond ajusté à l’espace disponible à partir des 220 px existants, puis défilement interne. Réduis après acceptation de l’envoi par l’hôte.
2. Sélecteurs Question, Modification, Agent et modèle autorisé toujours voisins. Nom court fermé, fournisseur et modèle complets dans la liste et au focus. Conserve l’identité du modèle de chaque ancienne réponse, les restrictions de capacités et les effets actuels du changement de modèle, y compris le démarrage d’une nouvelle conversation lorsqu’il s’applique.
3. Conserve les animations réelles du bouton Envoyer au repos, en réflexion, en exécution et pendant le streaming. Retour à l’état initial en fin, erreur ou arrêt. Aucune simulation de phase.
4. Isole le brouillon par conversation dans l’état autorisé. Préserve-le au changement d’onglet, de dimensions et de mode. Protège contre les doubles envois. Un refus ne doit pas effacer le texte.
5. Respecte la limite entreprise en vigueur (référence visuelle maxlength=4000), sans changer la politique. Affiche le compteur dès 80 % du plafond (3 200 unités pour 4 000), en utilisant la même mesure que le champ. Teste 3 199, 3 200, 4 000, le collage au-delà et les caractères multioctets. Signale la limite sans perte silencieuse lors de la réutilisation. Aucune hausse du plafond dans ce chantier.

## Sous-prompt UI-13 D — Quality, Security et GitFlow

Harmonise les trois onglets autour des actions principales, d’un menu ••• pour les actions secondaires et de résultats structurés avec détails rétractables. Conserve la navigation validée, les autorisations, les animations et Arrêter lorsqu’il existe pour l’action en cours. Assure une seule zone principale de défilement et conserve la position et les paramètres au retour. Aucune action déclenchée simplement en ouvrant un menu ou un onglet.

| Onglet | Actions directement visibles | Autres fonctions à préserver |
|---|---|---|
| Quality | Analyser, Corriger les issues | Afficher le rapport Sonar, pagination, couverture mesurée et cible, augmenter la couverture, nombre maximal de tentatives, avertissement de consommation, arrêt, provenance, rapport de correction et PDF |
| Security | Générer rapport Xray, Corriger les issues | Générer et télécharger le SBOM, afficher le rapport, tentatives, avertissement de consommation, arrêt, provenance, rapport de correction et PDF |
| GitFlow | État, Voir le diff | Cloner, Fetch, Pull, créer une branche, commit sélectionné, Push, changelog, release notes, préparer la description IA et créer une MR |

Conserve les prérequis, confirmations, politiques et différences métier. Mets en évidence la provenance et la fraîcheur des données disponibles. Pour les anomalies, présente titre, sévérité, fichier, ligne, description et état réel lorsqu’ils existent. Distingue analyse terminée, anomalies détectées, correction proposée, appliquée, partielle ou vérifiée. Un succès d’exécution ne signifie pas absence de vulnérabilité. Conserve l’accès aux détails de validation, nouvelles anomalies et exports existants. Ne crée aucune métrique fictive.

## Sous-prompt UI-14 D — Dimensions, thèmes et accessibilité

Suis automatiquement le thème VS Code sans rechargement. En sombre, respecte UI-05. En clair, utilise #e4f1ff avec texte #172d45 pour le LLM. En contraste élevé, utilise les couleurs système et les contours de focus visibles, y compris en couleurs forcées. Conserve un repère textuel ou graphique distinct de la couleur. Respecte les préférences de réduction des animations. Assure navigation clavier, noms accessibles, ordre de focus, rôle des panneaux et annonces utiles sans lecture de chaque token.

Utilise la largeur et la hauteur réelles après zoom. En faible hauteur, réduis d’abord les espacements puis rends les commandes secondaires accessibles à la demande. Préserve le choix manuel du plan. Si nécessaire, borne les contenus internes du plan, de la saisie et des autorisations sans masquer les commandes. Évite les doubles ascenseurs, le débordement horizontal global et les changements de focus involontaires. Conserve Starter et vérifie son fonctionnement avec les styles partagés.



## Sous-prompt transversal · Reproduire les animations et leurs déclencheurs

Conserve les six animations nommées dans style.css. Les valeurs sont exprimées en secondes. Garde les SVG dans le DOM entre deux fragments de réponse. Ne reconstruis ni le bouton ni son orbite à chaque transition. Ne déduis aucun mouvement du contenu de la réponse.

| État de l’envoi | Symbole | Rotation et transition |
|---|---|---|
| Repos | Avion d’origine dans le flux | Aucun data-phase. SVG d’activité masqué. Dimensions dictées par l’avion |
| active | Étincelle | Orbite 4,8 s et groupe imbriqué 12 s en rotation continue, accélération en pause |
| thinking | Noyau | Même rotation, pulsation de 0,88 à 1,13 en 1,25 s ease-in-out alternate |
| executing | Engrenage | Ajouter le groupe 10 s, anneau segmenté 13 7, épaisseur 2 |
| streaming | Plume | Seule l’orbite de 4,8 s poursuit sa rotation. Les deux autres groupes sont en pause |

- Conserver le viewBox 32 × 32, le centre 16 × 16, les dégradés, le halo et la superposition absolue. Faire varier l’opacité des symboles et l’épaisseur de l’anneau en 160 ms ease. Garder l’avion invisible dans le flux pendant l’activité. Les rotations imbriquées s’additionnent. Modifier animation-play-state pour maintenir la continuité angulaire.
- Sur busy, marquer le seul déclencheur avec aria-busy=true. Envoyer démarre en active. Accepter une phase seulement si le traitement est actif et son identifiant courant. Ignorer les doublons. Une phase inconnue revient à active. Les autres boutons sollicités reçoivent ods-active, halo jusqu’à 9 px en 1,6 s ease-in-out alternate. Aucune animation du bouton Envoyer lors d’une action indépendante. Sur fin, échec ou arrêt confirmé, retirer l’état actif, data-phase et aria-description, recalculer la disponibilité réelle et restaurer l’avion. Ne réactiver aucune commande interdite.
- La demande d’autorisation est une carte intégrée dans le panneau actif. À l’ouverture, ods-consent-in passe d’une opacité de 0,5 et d’un décalage vertical de 3 px au rendu normal en 180 ms ease-out. L’icône centrale reste fixe. Seul le cercle pointillé de rayon 14 tourne en 9 s linéaires, indéfiniment, tirets 16 14. Garder la croix, le titre, le périmètre, le texte et les décisions. Si les décisions sortent de la zone visible, rendre « Voir les choix ↓ » accessible et déplacer le focus dans le groupe à la demande. Ne jamais replacer le focus à chaque mise à jour.
- Le pied de page contient #status avec rôle status et la version réelle à droite. Sur un statut HARNESS de catégorie PROCESSING, rendre le SVG de harnessKinds et « Traitement en cours… » dans la capsule grise. Seul le SVG tourne avec harness-spin en 1,4 s linear infinite. L’autorisation et ce statut peuvent coexister. Sur approvalWait vrai, afficher « En attente de votre autorisation », sur faux « Traitement de la décision ». Le changement de statut remplace le contenu précédent et arrête son cercle. Préserver la distinction entre statut transitoire et entrée historique. Ne jamais injecter artificiellement ce statut dans la conversation.
- Avec prefers-reduced-motion ou vscode-reduce-motion, supprimer les mouvements et maintenir symbole, texte, focus et compréhension de l’état. En couleurs forcées, contrôler le contraste du contour et des glyphes. Aucun setInterval pour simuler l’activité.

## Sous-prompt final · Validation, correction et livraison

Dans le dossier temporaire, exécute `node demo.mjs` une seule fois après extraction. Ouvre demo.html dans un navigateur local avec les paramètres ci-dessous. Le simulateur isole l’interface et intercepte les commandes sans connexion à un hôte. Il simule quelques variables sombres, le nom de version et les événements. Sans generated/marked.js il utilise le texte de secours. Pour valider le Markdown complet, place d’abord le lexer local autorisé à cet emplacement. N’embarque ni demo.mjs, ni demo.html, ni theme.css, ni les événements fictifs dans le VSIX. Les boutons métier doivent être testés dans la vraie extension.

| Scénario local | Résultat attendu |
|---|---|
| demo.html | Étincelle, autorisation de lecture, Arrêter et capsule de traitement simultanés |
| demo.html?phase=thinking&plan&long=100 | Réflexion, trois statuts du plan, historique long et repli possible |
| demo.html?phase=executing&kind=command&once | Engrenage, demande orange sans autorisation de session |
| demo.html?phase=streaming&kind=none | Plume, aucun espace réservé à la carte |
| demo.html?phase=active&kind=git&wait | Icône Git, attente explicite au lieu du cercle de traitement |
| demo.html?phase=idle | Avion au repos, sans traitement ni demande |

1. Rejoue également kind=read, edit, create, delete, command et git. Compare à données, thème, police, zoom, densité et dimensions identiques. Contrôle les cinq onglets en 980 × 680, 500 × 651, 449 × 650, 400 × 780, 320 × 530, 280 × 480 et 245 × 340. Teste les deux côtés de chaque seuil CSS. Rejoue clair, sombre, contraste élevé, mouvement réduit et zoom 125 % puis 150 %. N’impose pas la largeur de la capture à l’utilisateur.
2. Mesure les rectangles du bouton avant, pendant et après chaque phase. Exige zéro variation de taille imputable au SVG. Avec getAnimations(), relève les noms, durées et pauses. Vérifie que le temps avance sur deux échantillons, que l’angle ne revient pas à zéro à chaque token et que les mouvements cessent en fin. Pour les captures comparatives uniquement, fige les animations au même instant après chargement des polices. Compare les pixels, le texte, les styles calculés et les cadres. Corrige chaque écart inexpliqué. Vérifie séparément le mouvement réel.
3. Automatise une discussion longue et un déplacement manuel vers le passé en plein flux. Vérifie que le document ne défile pas, que le premier message visible reste ancré, que le retour en bas fonctionne et que le brouillon, le modèle et le plan restent disponibles. Vérifie les chemins longs, tableaux, code, erreurs et texte non fiable. Redimensionne pendant le flux, déploie le plan, ouvre une autorisation longue puis referme-la. Aucun saut global.
4. Teste les sept statuts du plan, les révisions obsolètes, la reprise et l’archivage unique. Vérifie le double clic, la croix, Échap, l’expiration, la révocation, la déconnexion et le changement de conversation. Aucune action réelle en test. Utilise des doubles locaux. Contrôle que les nouveaux messages ne modifient jamais un autre traitement et que l’interface ne génère ni requête supplémentaire ni permission implicite.
5. Exécute les scripts réels de compilation, tests et fabrication du VSIX disponibles. Inspecte le paquet et teste son chargement sous CSP. Rends un bilan UI-01 à UI-14 avec fichiers modifiés, preuves, commandes, écarts et points non testés. Ne déclare la parité visuelle acquise qu’après comparaison effective. Laisse les changements prêts à relire sans publication externe.

## Annexes techniques · Référence visuelle intégrale

Les cinq premiers blocs constituent la référence de présentation. Le dernier sert uniquement aux essais. Les références aux opérations dans view.js illustrent les interactions de la WebView. Mappe-les aux contrats locaux. Ne remplace jamais le service hôte.

### presentation.ts

<!-- ASSET presentation.ts -->
```ts
/** Escapes product metadata before inserting it in a trusted HTML template. Exigences : DEVAI-018. */
export function escapeHtml(value: string): string { return value.replace(/[&<>"']/g, character => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[character]!)); }

/** Renders local monochrome icons without loading fonts, remote scripts or images. Exigences : DEVAI-013, DEVAI-019. */
export function icon(name: string): string {
  const paths: Record<string, string> = {
    starter: '<path d="M14 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 3h7a2 2 0 0 1 2 2v3M3 11h12m3 4v6m-3-3h6"/>',
    ai: '<rect x="5" y="8" width="14" height="11" rx="4"/><path d="M12 4v4m-4 5v2m8-2v2M10 4h4"/>',
    quality: '<path d="M8 3H4v4m12-4h4v4M4 17v4h4m12-4v4h-4"/><circle cx="11" cy="11" r="4"/><path d="m14 14 3 3"/>',
    security: '<path d="m12 3 8 3v6c0 5-5 8-8 9-3-1-8-4-8-9V6l8-3Z"/><path d="m8 12 3 3 5-6"/>',
    git: '<circle cx="6" cy="5" r="2"/><circle cx="6" cy="19" r="2"/><circle cx="18" cy="19" r="2"/><path d="M6 7v10m12 0V9a4 4 0 0 0-4-4h-2m2-2-2 2 2 2"/>',
    send: '<path d="m21 3-7 18-4-8-8-3 19-7ZM10 13 21 3"/>',
    attach: '<path d="m8 12 6-6a3 3 0 0 1 4 4l-8 8a5 5 0 0 1-7-7l8-8m-5 12 8-8"/>',
    layout: '<rect x="3" y="4" width="18" height="16" rx="2"/><path d="M9 4v16"/>'
  };
  return `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">${paths[name] ?? paths.layout}</svg>`;
}

/** Keeps the original plane in flow and layers a local, decorative activity dial over it. DEVAI-019, DEVAI-077, DEVAI-078. */
function sendActivityIcon(): string {
  return `<svg class="send-activity" viewBox="0 0 32 32" width="32" height="32" fill="none" aria-hidden="true" focusable="false">
    <defs>
      <linearGradient id="send-spectrum" x1="0" y1="1" x2="1" y2="0">
        <stop stop-color="#b497ff"/><stop offset=".52" stop-color="#799dff"/><stop offset="1" stop-color="#9fefff"/>
      </linearGradient>
      <radialGradient id="send-glow">
        <stop stop-color="#fff"/><stop offset=".38" stop-color="#8bddff" stop-opacity=".85"/>
        <stop offset=".7" stop-color="#8682ff" stop-opacity=".45"/><stop offset="1" stop-color="#9665ff" stop-opacity="0"/>
      </radialGradient>
    </defs>
    <circle cx="16" cy="16" r="12" stroke="currentColor" opacity=".18"/>
    <g class="send-orbit"><g class="send-cruise"><g class="send-boost">
      <circle class="send-ring" cx="16" cy="16" r="12" pathLength="120" stroke="url(#send-spectrum)" stroke-width="1.7" stroke-linecap="round" stroke-dasharray="101 19"/>
      <circle cx="28" cy="16" r="3.8" fill="url(#send-glow)"/>
      <circle cx="28" cy="16" r="1.65" fill="currentColor"/>
    </g></g></g>
    <g class="send-symbols" fill="currentColor">
      <path class="send-spark" d="M16 10Q16.9 15.1 22 16Q16.9 16.9 16 22Q15.1 16.9 10 16Q15.1 15.1 16 10Z"/>
      <g class="send-core">
        <circle cx="16" cy="16" r="9" fill="url(#send-glow)"/>
        <circle cx="16" cy="16" r="2.8"/>
      </g>
      <path class="send-gear" fill-rule="evenodd" d="M21.7 14.6 23.7 14.8 23.7 17.2 21.7 17.4 21.1 19.0 22.3 20.6 20.6 22.3 19.0 21.1 17.4 21.7 17.2 23.7 14.8 23.7 14.6 21.7 13.0 21.1 11.4 22.3 9.7 20.6 10.9 19.0 10.3 17.4 8.3 17.2 8.3 14.8 10.3 14.6 10.9 13.0 9.7 11.4 11.4 9.7 13.0 10.9 14.6 10.3 14.8 8.3 17.2 8.3 17.4 10.3 19.0 10.9 20.6 9.7 22.3 11.4 21.1 13.0ZM16 13.4a2.6 2.6 0 1 0 0 5.2 2.6 2.6 0 1 0 0-5.2Z"/>
      <path class="send-pen" d="m9 23 1.1-4.3 8.5-8.5 3.2 3.2-8.5 8.5Zm10.7-13.9.9-.9a1.5 1.5 0 0 1 2.1 0l1.1 1.1a1.5 1.5 0 0 1 0 2.1l-.9.9ZM15.5 21.3H23V23h-9.2Z"/>
    </g>
  </svg>`;
}

/** Builds the five accessible tabs and a compact agent composer from local trusted resources. Exigences : DEVAI-013, DEVAI-018, DEVAI-019, DEVAI-065, DEVAI-151, DEVAI-192, DEVAI-193, DEVAI-199. */
export function renderView(script: string, style: string, nonce: string, csp: string, product: string, version: string): string {
  const tabs = [['starter', 'Starter'], ['ai', 'IA'], ['quality', 'Quality'], ['security', 'Security'], ['git', 'GitFlow']];
  return `<!doctype html><html lang="fr"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src ${csp}; script-src 'nonce-${nonce}';"><link rel="stylesheet" href="${style}"><title>${escapeHtml(product)}</title></head><body>
  <header id="masthead">
    <div class="topbar">
      <button id="open-nav" class="square" aria-label="Onglets" data-sheet="navigation" hidden>☰</button>
      <h1>${icon('layout')}<span>${escapeHtml(product)}</span></h1>
      <span id="capabilities" class="badge neutral" role="status">IA indisponible</span>
      <button id="settings" class="square" aria-label="Connexion et projet" title="Connexion et projet" data-sheet="settings-sheet">⚙</button>
      <button id="expand" class="square" aria-label="Mode étendu" title="Mode étendu" aria-pressed="false">⤢</button>
    </div>
    <div id="tab-home">
  <nav role="tablist" aria-label="Outils de développement">${tabs.map(([id, label]) => `<button id="tab-${id}" role="tab" aria-label="${label}" title="${label}" data-tab="${id}" aria-controls="${id}" aria-selected="${id === 'ai'}" tabindex="${id === 'ai' ? 0 : -1}">${icon(id)}<span>${label}</span></button>`).join('')}</nav>
    </div>
    <div id="project-line">
      <button id="connection-indicator" data-sheet="settings-sheet"><span id="connection" class="sr-only">Hors connexion</span></button>
      <button id="show-context" data-sheet="context-sheet" aria-label="Contexte du projet">
        <strong id="project-name">Aucun projet</strong><span id="technology"></span><span id="file-count">${icon('attach')}<span>0</span></span><span aria-hidden="true">⌄</span>
      </button>
    </div>
  </header>
  <div id="connection-alert" role="alert" hidden><button data-sheet="settings-sheet"></button><button aria-label="Masquer la notification">×</button></div>
  <span id="tab-tooltip" role="tooltip" hidden></span>
  <div class="sr-only" id="announcement" role="status"></div>
  <main>
  <section id="starter" class="panel" role="tabpanel" aria-labelledby="tab-starter" hidden><h2>Créer sur une base standard</h2><p>Choisissez votre stack. Les kits standards peuvent être remplacés par ceux de votre organisation.</p><label>Ligne de développement<select id="stack"><option value="JAVA">Java · Spring Boot / Maven</option><option value="ANGULAR">Angular · CLI officielle</option><option value="PYTHON">Python · package PyPA</option><option value="DOTNET">.NET · templates SDK</option></select></label><label>Nom du projet<input id="name" placeholder="mon-projet" maxlength="49"></label><button id="create" class="primary">Choisir le dossier et créer</button><p class="hint">Après génération, lancez le build et les tests du nouveau projet.</p></section>
  <section id="ai" class="panel" role="tabpanel" aria-labelledby="tab-ai">
  <div id="chat-session">
    <div class="history-frame">
  <div id="conversation" role="log" aria-live="off" tabindex="0" aria-label="Conversation"><div id="welcome"><p>Comment puis-je vous aider sur votre projet ?</p><div class="suggestions"><button data-suggestion="Explique l’architecture de ce projet et ses points d’entrée.">Comprendre le projet</button><button data-suggestion="Implémente l’exigence DEVAI-… et vérifie les critères d’acceptation.">Implémenter une exigence</button><button data-suggestion="Recherche les causes de cet échec de test et propose une correction.">Corriger un problème</button></div></div></div>
      <button id="jump" hidden><span aria-hidden="true">↓</span><span id="jump-label"></span></button>
    </div>
  <section id="consent" role="region" aria-labelledby="consent-title" tabindex="-1" hidden>
    <div class="consent-head"><svg width="30" height="30" viewBox="0 0 32 32" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><circle cx="16" cy="16" r="14" opacity=".22"/><circle class="orbit" cx="16" cy="16" r="14" stroke-dasharray="16 14"/><path id="consent-mark"/></svg>
    <div><strong id="consent-title"></strong><small id="consent-scope"></small><button type="button" id="show-decisions" hidden>Voir les choix ↓</button></div>
    <button id="consent-close" aria-label="Annuler la demande d’autorisation">×</button></div>
    <div id="consent-text" tabindex="0"></div>
    <div class="consent-actions" role="group" tabindex="-1" aria-label="Décider de cette action"><button id="consent-once">Autoriser cette action</button><button id="consent-session">Autoriser pour cette session</button><button id="consent-cancel">Annuler</button></div>
  </section>
  <div id="pinned-plan" role="region" aria-label="Plan d’exécution" hidden></div>
  <div class="composer"><label class="sr-only" for="message">Votre demande à l’assistant</label><span id="counter" hidden></span><textarea id="message" rows="1" maxlength="4000" placeholder="Posez une question sur votre code ou demandez une correction…" aria-describedby="composer-help"></textarea>
  <div class="composer-toolbar"><button id="attach" data-action="attach" class="icon-button" title="Ajouter des fichiers au contexte" aria-label="Ajouter des fichiers">${icon('attach')}</button><label class="sr-only" for="mode">Mode</label><select id="mode" title="Mode de travail"><option value="QUESTION">Question</option><option value="MODIFICATION">Modification</option><option value="AGENT">Agent</option></select><label class="sr-only" for="model-choice">Modèle autorisé</label><span class="model-field"><select id="model-choice" disabled aria-describedby="model-choice-help"><option value="">Aucun modèle disponible</option></select><span id="model-short" aria-hidden="true"></span></span><button id="session-menu" class="square" aria-label="Options de session" title="Options de session" data-sheet="session-sheet">•••</button><button id="stop" data-action="stop" class="stop-button" hidden>Arrêter</button><button id="send" class="primary icon-button" title="Envoyer (Entrée)" aria-label="Envoyer la demande" disabled>${icon('send')}${sendActivityIcon()}</button></div>
    <div id="wide-options"><div class="chat-options"><label class="check"><input type="checkbox" id="includeActive"> Joindre le fichier actif</label><button data-action="newChat" class="text-button">Nouvelle conversation</button></div></div></div>
  </div></section>
  <section id="quality" class="panel" role="tabpanel" aria-labelledby="tab-quality" hidden><h2>Quality · SonarQube</h2><p>Analysez les fichiers enregistrés, y compris avant un commit.</p>
    <div class="toolbar main-actions">
      <button data-scan="SONAR" class="primary">Analyser</button>
      <button data-remediate="SONAR">Corriger les issues</button>
      <button data-action="stop" data-correction-stop hidden>Arrêter</button>
      <button id="quality-more" data-sheet="quality-menu" aria-label="Autres actions Quality" title="Autres actions Quality">•••</button>
    </div>
    <div class="coverage-controls"><label for="coverage-target">Couverture souhaitée (%)</label><input id="coverage-target" type="number" min="1" max="100" step="0.1" value="80"><button id="increase-coverage" data-coverage class="primary">Augmenter la couverture</button><p id="coverage-measured" class="hint">Couverture : lancer une analyse Sonar.</p></div>
    <div class="coverage-controls"><label for="sonar-attempts">Nombre maximal de tentatives</label><input id="sonar-attempts" data-attempts type="number" min="1" max="100" step="1" value="3"><span class="hint">Chaque tentative peut consommer des appels au modèle IA.</span></div><div id="sonar-correction" class="correction-report" aria-live="polite" hidden></div>
    <div id="sonar-summary" class="scan-summary" role="status"></div><div id="sonar-findings" class="findings"></div><div class="toolbar pagination"><button id="sonar-previous" disabled>Précédent</button><span id="sonar-page">Page 1</span><button id="sonar-next" disabled>Suivant</button></div><details><summary>Rapport et provenance</summary><pre id="sonar" class="report"></pre></details></section>
  <section id="security" class="panel" role="tabpanel" aria-labelledby="tab-security" hidden><h2>Security · JFrog Xray</h2><p>Générez un SBOM CycloneDX local puis recherchez les CVE et violations avec Xray.</p>
    <div class="toolbar main-actions">
      <button data-scan="XRAY" class="primary">Générer rapport Xray</button>
      <button data-remediate="XRAY">Corriger les issues</button>
      <button data-action="stop" data-correction-stop hidden>Arrêter</button>
      <button id="security-more" data-sheet="security-menu" aria-label="Autres actions Security" title="Autres actions Security">•••</button>
    </div>
    <div class="coverage-controls"><label for="xray-attempts">Nombre maximal de tentatives</label><input id="xray-attempts" data-attempts type="number" min="1" max="100" step="1" value="3"><span class="hint">Chaque tentative peut consommer des appels au modèle IA.</span></div><div id="xray-correction" class="correction-report" aria-live="polite" hidden></div>
    <div id="xray-summary" class="scan-summary" role="status"></div><div id="xray-findings" class="findings"></div><details><summary>Rapport et provenance</summary><pre id="xray" class="report"></pre></details></section>
  <section id="git" class="panel" role="tabpanel" aria-labelledby="tab-git" hidden><h2>GitFlow</h2><p>Gérez vos branches et préparez une merge request avec votre compte.</p>
    <div class="toolbar main-actions">
      <button data-git="status">État</button>
      <button data-git="diff">Voir le diff</button>
      <button id="git-more" data-sheet="git-menu" aria-label="Autres actions GitFlow" title="Autres actions GitFlow">•••</button>
    </div>
    <section id="git-result" aria-live="polite" hidden>
      <h3 id="git-summary"></h3><dl id="git-fields" class="evidence"></dl>
      <div id="git-contents"></div>
      <details><summary>Détails du résultat</summary><pre id="git-output" class="report"></pre></details>
    </section></section>
  </main><footer><span id="status" role="status">Prêt</span><span>v${escapeHtml(version)}</span></footer>
  <dialog id="quality-menu" aria-labelledby="quality-menu-title" class="action-menu">
    <div class="sheet-heading"><h2 id="quality-menu-title">Quality</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <button data-report="SONAR">Afficher le rapport</button>
  </dialog>
  <dialog id="security-menu" aria-labelledby="security-menu-title" class="action-menu">
    <div class="sheet-heading"><h2 id="security-menu-title">Security</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <button data-action="sbom">Générer SBOM</button>
    <button data-action="downloadSbom">Télécharger SBOM</button>
    <button data-report="XRAY">Afficher le rapport</button>
  </dialog>
  <dialog id="git-menu" aria-labelledby="git-menu-title" class="action-menu">
    <div class="sheet-heading"><h2 id="git-menu-title">GitFlow</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <button data-git="clone">Cloner</button>
    <button data-git="fetch">Fetch</button>
    <button data-git="pull">Pull</button>
    <button data-git="branch">Créer une branche</button>
    <button data-git="commit">Commit sélectionné</button>
    <button data-git="push">Push</button>
    <button data-action="changelog" data-policy-action="CHANGELOG" disabled>Changelog</button>
    <button data-action="releaseNotes" data-policy-action="RELEASE_NOTES" disabled>Release notes</button>
    <button data-action="mrDescription" data-policy-action="MR_DESCRIPTION" disabled>Préparer la description IA</button>
    <button data-action="mr" data-policy-action="MR_DESCRIPTION" disabled class="primary">Créer une MR</button>
  </dialog>
  <dialog id="settings-sheet" aria-labelledby="settings-sheet-title">
    <div class="sheet-heading"><h2 id="settings-sheet-title">Connexion et projet</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <strong id="connection-state">Hors connexion</strong>
    <p id="connection-detail" class="hint"></p><p id="policy-label"></p>
    <div class="toolbar"><button data-action="refresh">Actualiser</button><button data-action="root">Choisir le projet</button><button data-action="signOut">Déconnexion</button></div>
    <div class="usage"><div class="heading"><span>Consommation du projet ce mois</span><strong id="quota-label">Non disponible</strong></div><progress id="quota" max="1" value="0" aria-label="Quota de tokens utilisé"></progress><p id="usage" class="hint">Consommation en attente de mesure</p></div>
    <p id="status-detail" class="hint"></p><p class="hint">v${escapeHtml(version)}</p>
  </dialog>
  <dialog id="context-sheet" aria-labelledby="context-sheet-title">
    <div class="sheet-heading"><h2 id="context-sheet-title">Contexte du projet</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <strong id="context-name"></strong>
    <p id="context" class="muted">Ouvrez un workspace approuvé pour commencer.</p>
    <div class="context-summary"><p>Technologies détectées localement</p><div id="context-chips" class="chips"></div><p class="hint" id="active-file">Fichier actif non vérifié.</p><p id="context-status" class="hint" role="status">Aucun fichier sélectionné. La détection des technologies ne transmet pas le code.</p><p id="model-capabilities" class="hint"></p><div id="attachments" class="chips" aria-label="Fichiers joints"></div></div>
    <span id="model-identity" class="badge neutral" role="status">Modèle non disponible</span>
    <p class="hint">L’ajout de fichiers n’autorise pas leur envoi. Vérifiez le contenu dans l’aperçu avant de donner votre accord.</p>
  </dialog>
  <dialog id="reuse-sheet" aria-labelledby="reuse-title">
    <div class="sheet-heading"><h2 id="reuse-title">Réutiliser le message</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <p id="reuse-info"></p><div class="toolbar"><button id="insert" class="primary">Insérer au curseur</button><button id="cancel-insert">Annuler</button></div>
  </dialog>
  <dialog id="session-sheet" aria-labelledby="session-sheet-title">
    <div class="sheet-heading"><h2 id="session-sheet-title">Options de session</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <div id="secondary"></div><p id="composer-help" class="hint">Entrée pour envoyer · Maj+Entrée pour une nouvelle ligne</p><p class="hint" id="model-choice-help">Changer de modèle démarre une nouvelle conversation.</p>
  <details class="advanced"><summary>Instructions et outils de session</summary><label>Prompt de l’organisation<select id="task"><option value="code-generation">Génération</option><option value="code-review">Revue</option><option value="implement-requirement">Implémenter une exigence</option></select></label><div class="toolbar"><button data-action="prompts">Consulter les instructions</button><button data-action="resume">Reprendre</button><button data-action="restore">Restaurer un checkpoint</button><button data-action="deleteSession">Effacer la conversation</button></div><p id="provenance" class="hint"></p>
  <section class="session-access" aria-label="Autorisations de la session"><strong>Autorisations de la session</strong>
    <p class="hint">Les révocations concernent les prochaines actions dans cette conversation.</p>
    <div id="grant-list" aria-live="polite">Aucun accord de session actif</div>
    <button id="revoke-all" type="button" disabled>Tout révoquer</button>
  </section></details>
  </dialog>
  <dialog id="navigation" aria-labelledby="navigation-title">
    <div class="sheet-heading"><h2 id="navigation-title">Onglets</h2><button class="square" data-close aria-label="Fermer">×</button></div>
    <div id="tab-sheet"></div>
  </dialog>
  <script nonce="${nonce}" src="${script.replace(/view[.]js$/, 'generated/marked.js')}"></script>
  <script nonce="${nonce}" src="${script.replace(/view[.]js$/, 'markdown.js')}"></script>
  <script nonce="${nonce}" src="${script.replace(/view[.]js$/, 'workspace.js')}"></script>
  <script nonce="${nonce}" src="${script}"></script></body></html>`;
}
```

### style.css

<!-- ASSET style.css -->
```css
/* Theme-aware, keyboard accessible five-tab workspace. DEVAI-013, DEVAI-019, DEVAI-192. */
#ai > .heading { flex-wrap:wrap; } #model-identity { white-space:normal; overflow-wrap:anywhere; max-width:100%; }
:root { color-scheme: light dark; --border: var(--vscode-panel-border,#dedee3); --muted: var(--vscode-descriptionForeground,#666); --surface: var(--vscode-editor-background,#fff); --soft: var(--vscode-button-secondaryBackground,#f3f3f4); --accent: var(--vscode-textLink-foreground,#007b65); }
* { box-sizing: border-box; } body { margin: 0; padding: 14px; font: var(--vscode-font-size,13px)/1.5 var(--vscode-font-family,system-ui,sans-serif); color: var(--vscode-foreground,#242424); background: var(--vscode-sideBar-background,#fafafa); }
header { padding: 4px 8px 14px; } .heading,.project-line { display:flex; align-items:center; justify-content:space-between; gap:10px; } h1 { display:flex; align-items:center; gap:8px; font-size:14px; font-weight:600; margin:0; } h1 svg { flex:none; } h1 span { overflow-wrap:anywhere; } h2 { margin:0; font-size:17px; font-weight:600; } .project-line { margin-top:22px; } .muted,.hint { color:var(--muted); font-size:12px; } #context { margin:9px 0; overflow-wrap:anywhere; } .badge { background:color-mix(in srgb,#28b765 16%,var(--surface)); color:var(--vscode-testing-iconPassed,#168344); padding:2px 9px; border-radius:16px; font-size:11px; font-weight:600; white-space:nowrap; } .badge.neutral { background:var(--soft); color:var(--muted); }
nav { display:grid; grid-template-columns:repeat(5,minmax(0,1fr)); gap:4px; margin:0 0 14px; } nav button { display:flex; flex-direction:column; gap:5px; align-items:center; justify-content:center; padding:11px 1px; font-size:10px; min-height:60px; border-radius:10px; background:color-mix(in srgb,var(--vscode-foreground,#242424) 4%,var(--surface)); color:inherit; } nav button[aria-selected=true] { box-shadow:inset 0 -2px var(--accent); background:color-mix(in srgb,var(--accent) 9%,var(--surface)); color:var(--accent); }
.panel { border:1px solid var(--border); border-radius:13px; padding:16px; background:var(--surface); } button { font:inherit; border:1px solid transparent; border-radius:6px; padding:7px 11px; background:var(--soft); color:var(--vscode-button-secondaryForeground,inherit); cursor:pointer; } button:hover:not(:disabled) { background:color-mix(in srgb,var(--accent) 15%,var(--soft)); } button:disabled { opacity:.5; cursor:default; } button:focus-visible,summary:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible { outline:2px solid var(--vscode-focusBorder,#007acc); outline-offset:2px; } .primary { background:var(--vscode-button-background,#007b65); color:var(--vscode-button-foreground,#fff); } .toolbar { display:flex; flex-wrap:wrap; gap:6px; margin:12px 0; } label { display:block; margin:14px 0; font-size:12px; } input:not([type=checkbox]),select,textarea { width:100%; padding:9px; margin-top:6px; border:1px solid var(--vscode-input-border,var(--border)); border-radius:6px; background:var(--vscode-input-background,var(--surface)); color:var(--vscode-input-foreground,inherit); font:inherit; }
.context-summary { border-bottom:1px solid var(--border); padding:16px 0; } .context-summary p { margin:8px 0; } .chips { display:flex; flex-wrap:wrap; gap:5px; } .chip { font-size:11px; background:var(--soft); padding:2px 8px; border-radius:14px; overflow-wrap:anywhere; } #attachments { margin-top:7px; } button.chip { text-align:left; } #conversation { min-height:0; } #welcome { color:var(--muted); } .suggestions { display:flex; flex-wrap:wrap; gap:5px; margin:14px 0; } .suggestions button { background:transparent; border-color:var(--border); color:var(--muted); font-size:11px; }
.composer { border:1px solid var(--border); border-radius:10px; background:var(--vscode-input-background,var(--surface)); padding:9px; } .composer:focus-within { border-color:var(--vscode-focusBorder,#007acc); box-shadow:0 0 0 1px var(--vscode-focusBorder,#007acc); } .composer textarea { border:0; outline:none; padding:3px; margin:0; resize:none; min-height:65px; max-height:220px; background:transparent; line-height:1.5; } .composer textarea:focus-visible { outline:none; } .composer-toolbar { display:flex; align-items:center; gap:5px; } .composer-toolbar select { width:auto; max-width:140px; margin:0; padding:4px; border:0; font-size:11px; background:transparent; } .spacer { flex:1; } .icon-button { display:inline-flex; justify-content:center; align-items:center; padding:6px; min-width:30px; min-height:30px; } #attach { background:transparent; color:var(--muted); } .chat-options { display:flex; gap:8px; flex-wrap:wrap; align-items:center; justify-content:space-between; } .check { display:flex; gap:5px; align-items:center; margin:3px 0; font-size:11px; } .text-button { background:transparent; font-size:11px; color:var(--accent); padding:3px; } #composer-help { margin:6px 0; font-size:10px; } details { font-size:12px; } summary { cursor:pointer; color:var(--muted); } .connection-settings { font-size:11px; } .advanced { margin:14px 0; } .usage { margin-top:18px; padding-top:16px; border-top:1px solid var(--border); font-size:11px; } progress { appearance:none; width:100%; height:7px; margin-top:10px; border:0; border-radius:20px; background:var(--soft); } progress::-webkit-progress-bar { background:var(--soft); border-radius:20px; } progress::-webkit-progress-value { background:var(--accent); border-radius:20px; }
.entry { border:1px solid var(--border); border-radius:8px; margin:9px 0; padding:10px; overflow-wrap:anywhere; } .entry.user { background:color-mix(in srgb,var(--accent) 6%,var(--surface)); } .entry strong { font-size:11px; color:var(--muted); } .entry pre { margin:6px 0 0; } .entry.tool { font-size:11px; } pre { white-space:pre-wrap; overflow-wrap:anywhere; font:12px/1.6 var(--vscode-editor-font-family,monospace); } .report { max-height:45vh; overflow:auto; } .finding { border-bottom:1px solid var(--border); padding:10px 0; } .finding p { margin:3px 0; overflow-wrap:anywhere; } .pagination { align-items:center; justify-content:space-between; font-size:11px; } footer { display:flex; justify-content:space-between; gap:10px; padding:12px 4px 0; color:var(--muted); font-size:10px; } .sr-only { position:absolute; width:1px; height:1px; overflow:hidden; clip-path:inset(50%); } [hidden] { display:none !important; }
@media(max-width:400px) { body { padding:8px; } header { padding:4px 3px 12px; } h1 { font-size:11px; } .heading { gap:6px; } .badge { padding:2px 6px; font-size:10px; } .panel { padding:12px; } .project-line { margin-top:16px; } .suggestions button { text-align:left; } }

.coverage-controls{display:flex;flex-wrap:wrap;align-items:center;gap:8px;padding:12px 0}.coverage-controls input{width:80px}.coverage-controls p{flex-basis:100%;margin:0}.correction-report{margin:16px 0;padding:16px;border:1px solid var(--vscode-panel-border);border-radius:12px;background:var(--vscode-editor-background)}.correction-card{margin:12px 0;padding:14px;border:1px solid var(--vscode-panel-border);border-left:4px solid var(--vscode-descriptionForeground);border-radius:8px}.correction-card.corrected{border-left-color:var(--vscode-testing-iconPassed)}.correction-card.partial{border-left-color:var(--vscode-editorWarning-foreground)}.correction-card h4{margin:8px 0}.correction-report pre{white-space:pre-wrap;overflow-wrap:anywhere}.correction-report p{overflow-wrap:anywhere}

#pinned-plan, .plan { background:color-mix(in srgb,#36688c 16%,var(--surface)); border:1px solid #6aaed9; padding:9px; border-radius:8px; margin:4px 0; font-size:12px; }
.plan-title,.identity { display:flex; gap:6px; flex-wrap:wrap; align-items:center; font-size:11px; }
.plan-title b { margin-right:auto; } .plan-toggle,.identity button { padding:3px 6px; font-size:11px; }
#pinned-plan ol,.plan ol { overflow:auto; max-height:min(23vh,220px); margin:6px 0; padding-left:22px; }
#pinned-plan ol, .plan ol, .current-step { overscroll-behavior:contain; scrollbar-width:thin; }
#pinned-plan ol { max-height:clamp(36px, calc(100dvh - 320px), min(23vh,220px)); }
#pinned-plan .current-step { max-height:min(4.8em,12vh); overflow:auto; }
#pinned-plan .plan-title, .plan .plan-title { overflow-wrap:anywhere; }
#pinned-plan li,.plan li,.current-step { overflow-wrap:anywhere; padding-top:4px; }
#pinned-plan progress::-webkit-progress-value,.plan progress::-webkit-progress-value { background:#12c5ea; }
.IN_PROGRESS { font-weight:700; color:var(--vscode-textLink-foreground); }
.FAILED,.BLOCKED { color:var(--vscode-errorForeground); }
.entry.user,.entry.assistant { border:0; background:none; padding:0; margin:14px 0; }
.user .identity { justify-content:flex-end; } .identity time,.tool time,.message-state { font-size:10px; color:var(--muted); }
.bubble { padding:9px 11px; border:1px solid var(--border); border-radius:10px; margin-top:5px; background:var(--soft); overflow-wrap:anywhere; }
.entry.user .bubble { margin-left:auto; width:fit-content; max-width:96%; background:#075b94; color:white; border-color:#4bc3ee; font:inherit; }
.bubble p,.bubble h4 { white-space:pre-wrap; margin:4px 0; }
.bubble code,.fence { background:var(--vscode-textCodeBlock-background,var(--surface)); padding:3px; border-radius:4px; }
.avatar { position:relative; flex:none; width:21px; height:21px; display:inline-grid; place-items:center; border-radius:50%; background:#176bc4; color:white; font-size:14px; }
.avatar::before { content:"✦"; } .user .avatar { background:#007ea6; }
.user .avatar::before { content:""; position:absolute; border:1.5px solid white; border-radius:50%; width:5px; height:5px; top:4px; }
.user .avatar::after { content:""; position:absolute; width:10px; height:4px; border:1.5px solid white; border-bottom:none; border-radius:6px 6px 0 0; bottom:4px; }
.mode-switch { display:inline-flex; margin-left:auto; border:1px solid var(--border); border-radius:5px; overflow:hidden; }
.mode-switch button { border-radius:0; background:transparent; color:inherit; }
.mode-switch [aria-pressed=true] { background:var(--vscode-button-background,#176bc4); color:var(--vscode-button-foreground,white); }
.copy::before { content:"⧉ "; } .entry.tool { border-color:#c49b32; border-left-width:3px; padding:7px; }
.tool summary { color:inherit; overflow-wrap:anywhere; } .tool .badge { display:inline-block; padding:2px 6px; margin:0 6px; background:var(--soft); border-radius:8px; }
.tool .ok { color:#fff; background:#157044; } .tool pre { max-height:24vh; overflow:auto; margin-bottom:5px; }
button[aria-busy=true] { outline:1px solid var(--accent); animation:ods-active 1.6s ease-in-out infinite alternate; }
@keyframes ods-active { to { box-shadow:0 0 9px var(--accent); } }
@media (prefers-reduced-motion:reduce) { button[aria-busy=true] { animation:none; } }
.vscode-reduce-motion button[aria-busy=true] { animation:none; }
/* The in-flow paper plane alone determines the footprint, including in narrow sidebars. DEVAI-019, DEVAI-151. */
#send { position:relative; }
#send .send-activity { position:absolute; inset:0; margin:auto; width:100%; height:100%; pointer-events:none; display:none; }
#send[data-phase] {
  opacity:1; outline:none; animation:none;
  color:#f6fcff;
  background:radial-gradient(circle at 50% 45%, #303675, color-mix(in srgb, var(--vscode-button-background,#1266cb) 26%, #100e32) 80%);
  box-shadow:inset 0 0 0 1px #99bfff52;
}
#send[data-phase] > svg:first-child { visibility:hidden; }
#send[data-phase] .send-activity { display:block; }
#send .send-symbols > * { opacity:0; }
#send[data-phase=active] .send-spark, #send[data-phase=thinking] .send-core,
#send[data-phase=executing] .send-gear, #send[data-phase=streaming] .send-pen { opacity:1; }
#send[data-phase=executing] .send-ring { stroke-dasharray:13 7; stroke-width:2; }

/* Pausing additive rotations preserves the orbital angle when the speed changes. */
@keyframes ods-send-orbit { to { transform:rotate(1turn); } }
@keyframes ods-send-breathe { from { transform:scale(.88); } to { transform:scale(1.13); } }
#send[data-phase] :is(.send-orbit,.send-cruise,.send-boost,.send-core) { transform-origin:16px 16px; }
#send[data-phase] .send-orbit { animation:ods-send-orbit 4.8s linear infinite; }
#send[data-phase] .send-cruise { animation:ods-send-orbit 12s linear infinite; }
#send[data-phase] .send-boost { animation:ods-send-orbit 10s linear infinite paused; }
#send[data-phase=streaming] .send-cruise { animation-play-state:paused; }
#send[data-phase=executing] .send-boost { animation-play-state:running; }
#send[data-phase=thinking] .send-core { animation:ods-send-breathe 1.25s ease-in-out infinite alternate; }
#send[data-phase] .send-symbols > * { transition:opacity .16s ease; }
#send[data-phase] .send-ring { transition:stroke-width .16s ease; }

.vscode-reduce-motion #send[data-phase] .send-activity * { animation:none; transition:none; }
@media (prefers-reduced-motion:reduce) {
  #send[data-phase] .send-activity * { animation:none; transition:none; }
}
:is(.vscode-high-contrast,.vscode-high-contrast-light) #send[data-phase] {
  background:var(--vscode-button-background,ButtonFace); color:var(--vscode-button-foreground,ButtonText);
  border-color:currentColor; box-shadow:none;
}
:is(.vscode-high-contrast,.vscode-high-contrast-light) #send .send-ring { stroke:currentColor; }
@media (forced-colors:active) {
  #send[data-phase] { background:ButtonFace; color:ButtonText; border-color:currentColor; box-shadow:none; }
  #send .send-ring { stroke:currentColor; }
}
.plan-title span { color:var(--vscode-textLink-foreground); }
.tool summary { display:flex; align-items:center; flex-wrap:wrap; gap:4px; }
.tool summary::after { margin-left:auto; content:"›"; font-weight:bold; }
.tool[open] summary::after { content:"⌄"; }
.tool summary b::first-letter { color:var(--vscode-charts-yellow,#d0ab3c); }
.tool.entry { background:color-mix(in srgb,#c49b32 7%,var(--surface)); }
.session-access { margin-block:8px; padding:8px; border:1px solid var(--border); border-radius:8px; }
.grant-row { display:flex; flex-wrap:wrap; gap:5px; align-items:center; justify-content:space-between; margin-block:6px; }
.grant-row span { overflow-wrap:anywhere; min-width:0; }
.session-access button { background:var(--vscode-button-secondaryBackground); color:var(--vscode-button-secondaryForeground); margin-block:3px; }

/* Scoped permission card. The tint describes the operation, never its safety. DEVAI-018, DEVAI-072. */
#consent { --tone:#638de8; margin:5px 0; padding:10px; border-radius:12px; color:inherit;
  border:1px solid color-mix(in srgb,var(--tone) 65%,var(--border)); background:linear-gradient(115deg,color-mix(in srgb,var(--tone) 12%,transparent),transparent 82%),var(--surface);
  box-shadow:inset 0 1px color-mix(in srgb,var(--tone) 16%,transparent),0 3px 14px color-mix(in srgb,var(--tone) 9%,transparent);
  max-height:clamp(128px,38dvh,350px); overflow:auto; overflow-wrap:anywhere; font-size:12px; }
#consent:not([hidden]) { display:flex; flex-direction:column; gap:7px; animation:ods-consent-in .18s ease-out; }
#consent[data-kind=edit] { --tone:#a477ee; } #consent[data-kind=create] { --tone:#13b6a4; }
#consent[data-kind=delete] { --tone:#ee626f; } #consent[data-kind=command] { --tone:#d7952c; } #consent[data-kind=git] { --tone:#7877ea; }
.consent-head { display:grid; grid-template-columns:30px minmax(0,1fr) auto; gap:9px; align-items:center; }
.consent-head svg { color:color-mix(in srgb,var(--tone) 82%,currentColor); }
.consent-head .orbit { transform-origin:center; animation:ods-guard 9s linear infinite; }
.consent-head small { display:block; color:var(--muted); font-size:11px; }
#consent-text { min-height:3em; overflow:auto; white-space:pre-wrap; scrollbar-width:thin; }
#consent button { background:var(--surface); color:inherit; border:1px solid var(--border); padding:4px 7px; font-size:11.5px; }
#consent-close { font-size:17px !important; line-height:1; }
#consent button:hover { border-color:var(--tone); }
.consent-actions { display:flex; flex-wrap:wrap; gap:5px; }
.consent-actions button { flex:auto; }
#consent:focus-visible,#consent-text:focus-visible { outline:2px solid var(--vscode-focusBorder,#087dc0); outline-offset:-2px; }
@keyframes ods-consent-in { from { opacity:.5; transform:translateY(3px); } }
@keyframes ods-guard { to { transform:rotate(360deg); } }
.vscode-reduce-motion #consent,.vscode-reduce-motion #consent .orbit { animation:none; }
@media (prefers-reduced-motion:reduce) { #consent:not([hidden]),#consent .orbit { animation:none; } }
@media (forced-colors:active) { #consent,#consent button { border-color:CanvasText; } }

/* Internal Harness notices share one neutral surface. DEVAI-018, DEVAI-019, DEVAI-151. */
.harness-message {
  display:flex;
  align-items:flex-start;
  gap:8px;
  box-sizing:border-box;
  width:fit-content;
  max-width:92%;
  min-width:0;
  margin:8px auto;
  padding:8px 12px;
  border:0;
  border-radius:10px;
  color:var(--vscode-foreground,inherit);
  background:color-mix(in srgb,var(--vscode-editor-background,var(--surface)) 86%,#858585);
  font-family:var(--vscode-font-family,inherit);
  font-size:clamp(12px,var(--vscode-font-size,13px),13px);
  font-weight:400;
  line-height:1.45;
  text-align:left;
}
.harness-message .harness-text { min-width:0; white-space:pre-wrap; overflow-wrap:anywhere; }
.harness-message > svg {
  flex:0 0 16px;
  width:16px;
  height:16px;
  margin-top:1px;
  fill:none;
  stroke:currentColor;
  stroke-width:1.85;
  stroke-linecap:round;
  stroke-linejoin:round;
  color:var(--vscode-charts-blue,#57b7f5);
}
.harness-message[data-category="INFORMATION"] > svg { color:var(--vscode-editorInfo-foreground,#63beff); }
.harness-message[data-category="SUCCESS"] > svg { color:var(--vscode-testing-iconPassed,var(--vscode-charts-green,#36ad73)); }
.harness-message[data-category="WARNING"] > svg { color:var(--vscode-charts-orange,#e48a24); }
.harness-message[data-category="ERROR"] > svg { color:var(--vscode-errorForeground,#f45e61); }
.harness-message[data-category="RECOVERY"] > svg { color:var(--vscode-textLink-foreground,#348cf7); }
.harness-message[data-category="PROCESSING"] > svg { color:var(--vscode-progressBar-background,#318ce7); animation:harness-spin 1.4s linear infinite; }
@keyframes harness-spin { to { transform:rotate(360deg); } }
#status:has(> .harness-message) { flex:1; min-width:0; }
body.vscode-high-contrast .harness-message,body.vscode-high-contrast-light .harness-message {
  outline:1px solid var(--vscode-contrastBorder,currentColor);
}
@media (prefers-reduced-motion:reduce) {
  .harness-message[data-category="PROCESSING"] > svg { animation:none; }
}
@media (forced-colors:active) {
  .harness-message { background:Canvas; color:CanvasText; outline:1px solid CanvasText; }
  .harness-message[data-category] > svg { color:CanvasText; }
}

/* The document is a shell. Only a panel, or the AI history, owns vertical scrolling. DEVAI-013, DEVAI-019, DEVAI-072. */
html,body { height:100%; min-width:0; margin:0; }
body { display:flex; flex-direction:column; padding:8px; gap:5px; }
body > *, #chat-session > *, .composer > *, .panel > *, main, .panel, .composer { min-width:0; }
main { flex:1 1 0; min-height:0; display:grid; grid-template: minmax(0,1fr) / minmax(0,1fr); }
.panel { min-height:0; overflow:auto; overflow-wrap:anywhere; overscroll-behavior:contain; scrollbar-width:thin; }
.panel:not(#ai) :is(button,input,select,pre,summary,details) { max-width:100%; min-width:0; overflow-wrap:anywhere; }
.panel:not(#ai) label { min-width:0; }
#ai { display:flex; border:0; background:none; padding:0; overflow:visible; }
#chat-session { display:flex; flex-direction:column; flex:1; min-height:0; min-width:0; }
.history-frame { position:relative; flex:1 1 0; min-height:min(48px,10dvh); }
#conversation { position:absolute; inset:0; padding:4px 3px; overscroll-behavior:contain; overflow-anchor:none; overflow:auto; scrollbar-width:thin; overflow-wrap:anywhere; }
#conversation:focus-visible { outline:1px solid var(--vscode-focusBorder,var(--accent)); outline-offset:-1px; }
#jump { position:absolute; right:8px; bottom:4px; padding:4px 9px; font-size:12px; line-height:18px; border-radius:20px; color:var(--vscode-button-foreground,white); background:var(--vscode-button-background,#1268a0); border:1px solid var(--border); box-shadow:0 2px 6px #0002; }
#jump-label:not(:empty) { margin-left:6px; }
#jump:hover { background:var(--vscode-button-hoverBackground,#084a84); }
#conversation:has(+ #jump:not([hidden])) { scroll-padding-bottom:36px; }
#pinned-plan { min-height:0; flex:0 1 auto; max-height:min(32dvh,310px); overflow:auto; overscroll-behavior:contain; }
#chat-session > #consent { flex:0 1 auto; min-height:0; max-height:min(38dvh,350px); overscroll-behavior:contain; }
#consent .consent-head,#consent .consent-actions { flex:none; }
#consent-text { flex:1 1 auto; overscroll-behavior:contain; }
.consent-actions.stacked { flex-direction:column; }
#consent .consent-actions button { min-width:0; white-space:normal; overflow-wrap:anywhere; }
.composer { flex:none; position:relative; padding:6px; }
.composer textarea { display:block; min-height:65px; width:100%; height:65px; max-height:min(220px,24dvh); overflow:auto; overscroll-behavior:contain; font:inherit; }
.composer-toolbar { min-width:0; display:grid; grid-template-columns:auto minmax(0,1fr) minmax(0,1.35fr) auto auto auto; gap:4px; }
.composer-toolbar select { width:100%; min-width:0; max-width:100%; text-overflow:ellipsis; padding:5px 2px; }
#send { grid-column:-2; }
#stop { min-width:0; padding-inline:7px; }
#masthead { display:flex; flex-direction:column; padding:0; gap:5px; min-width:0; }
.topbar, #project-line, #show-context, #technology, #file-count,.sheet-heading { display:flex; align-items:center; gap:5px; min-width:0; }
.topbar h1 { flex:1; min-width:0; font-size:12px; letter-spacing:.02em; }
.topbar h1 span, #project-name, .topbar .badge, #technology .chip, #status:not(:has(.harness-message)) { white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.topbar .badge { flex-shrink:0; }
.square, #connection-indicator,#show-context { background:transparent; color:inherit; border-radius:5px; }
.square { display:inline-grid; place-items:center; min-width:26px; height:26px; padding:0 3px; line-height:1; font-size:16px; }
#session-menu { font-size:11px; }
#project-line { border-radius:7px; background:color-mix(in srgb,var(--vscode-foreground,#888) 6%,transparent); gap:0; }
#connection-indicator { display:grid; place-items:center; flex:none; width:25px; padding:0; height:25px; }
#connection-indicator::before { content:""; width:8px; height:8px; background:var(--link-status,var(--muted)); border-radius:50%; }
#connection-indicator[data-state=checking] { --link-status:#e29530; }
#connection-indicator[data-state=connected] { --link-status:#28b765; }
#connection-indicator[data-state=failed] { --link-status:#ec5353; }
#connection-indicator[data-state=failed]::before { content:"!"; width:15px; height:15px; line-height:15px; color:white; font-weight:bold; }
#show-context { padding:2px 6px 2px 0; font-size:12px; flex:1; text-align:left; }
#project-name { min-width:0; max-width:45%; font-weight:600; }
#technology { flex:1; justify-content:flex-end; }
#technology .chip { font-size:10px; padding:1px 5px; color:var(--vscode-badge-foreground,inherit); background:var(--vscode-badge-background,var(--soft)); flex:none; }
#file-count { flex:none; margin-left:auto; font-variant-numeric:tabular-nums; gap:2px; }
#file-count svg { width:14px; height:14px; }
#connection-alert { position:fixed; z-index:5; right:6px; top:34px; display:flex; background:var(--surface); box-shadow:0 3px 14px #0003; max-width:calc(100vw - 12px); border:1px solid var(--vscode-errorForeground,#b34944); border-radius:8px; }
#connection-alert button { padding:6px; font-size:12px; overflow-wrap:anywhere; }
#tab-home nav { margin:0; gap:3px; }
#tab-home nav button { min-height:37px; min-width:0; gap:4px; padding:5px 1px; flex-direction:row; border-radius:7px; }
#tab-home nav button svg { flex:none; }
#tab-home nav button span { overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
#tab-sheet nav { display:flex; flex-direction:column; margin:0; }
#tab-sheet nav button { flex-direction:row; justify-content:flex-start; padding:6px 12px; min-height:36px; }
.expanded #masthead { display:grid; grid-template-columns:minmax(0,1fr); }
.expanded .topbar { display:contents; }
.expanded #masthead { grid-template-columns:auto minmax(0,1fr) auto auto auto; align-items:center; }
.expanded :is(#tab-home,.topbar h1,#technology) { display:none; }
.expanded #project-line { grid-row:1; grid-column:2; }
.expanded #project-name { max-width:100%; }
.expanded #open-nav { grid-row:1; grid-column:1; }
.expanded #capabilities { grid-row:1; grid-column:3; max-width:24vw; }
.expanded #settings { grid-row:1; grid-column:4; }
.expanded #expand { grid-row:1; grid-column:5; }
dialog { background:var(--vscode-editorWidget-background,var(--surface)); color:inherit; padding:0 14px 14px; width:min(440px,calc(100vw - 16px)); max-width:calc(100vw - 16px); max-height:calc(100dvh - 16px); border-radius:12px; border:1px solid var(--border); box-shadow:0 8px 28px #0004; overscroll-behavior:contain; overflow:auto; overflow-wrap:anywhere; }
dialog::backdrop { background:#0005; }
.sheet-heading { position:sticky; top:0; z-index:1; justify-content:space-between; padding:10px 0; margin-bottom:9px; background:inherit; border-bottom:1px solid var(--border); }
.sheet-heading h2 { font-size:14px; }
dialog button,dialog select { min-width:0; max-width:100%; overflow-wrap:anywhere; }
dialog .context-summary { padding:4px 0 10px; margin-bottom:10px; }
dialog .badge { display:inline-block; max-width:100%; white-space:normal; }
footer { flex:none; align-items:center; padding:0 4px; min-width:0; font-size:11px; }
#status { min-width:0; max-height:12dvh; overflow:auto; overscroll-behavior:contain; }
#status .harness-message { margin:8px auto; }
#tab-home nav[data-labels=active] { display:flex; }
#tab-home nav[data-labels=active] button { flex:1; }
#tab-home nav[data-labels=active] button[aria-selected=true] { flex:0 1 auto; min-width:25%; padding-inline:6px; }
#tab-home nav[data-labels=active] button:not([aria-selected=true]) span,
#tab-home nav[data-labels=icons] button span { display:none; }
#tab-tooltip { position:fixed; z-index:6; pointer-events:none; max-width:calc(100vw - 6px); overflow-wrap:anywhere; color:var(--vscode-editorHoverWidget-foreground,inherit); background:var(--vscode-editorHoverWidget-background,var(--surface)); border:1px solid var(--border); padding:4px 7px; border-radius:5px; font-size:12px; box-shadow:0 2px 6px #0002; }
#counter { display:block; font-size:11px; text-align:right; color:var(--muted); line-height:15px; }
.model-field { position:relative; min-width:0; }
#model-short { pointer-events:none; position:absolute; inset:0 16px 0 3px; align-content:center; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-size:11px; }
.model-field select:not(:focus) { color:transparent; }
.model-field select option { color:var(--vscode-dropdown-foreground,CanvasText); background:var(--vscode-dropdown-background,Canvas); }
.model-field:focus-within #model-short { display:none; }
.model-field:not(:focus-within)::after { content:""; position:absolute; right:6px; top:36%; width:5px; height:5px; border-bottom:1px solid; border-right:1px solid; transform:rotate(45deg); pointer-events:none; }
#consent-text { min-height:2lh; }
@media(min-height:651px) {
  .history-frame { min-height:20dvh; }
}
@media(max-width:449px) {
  #jump-label { display:none; }
  #jump.unread::after { content:""; background:currentColor; width:6px; height:6px; display:inline-block; margin-left:4px; border-radius:50%; vertical-align:middle; }
}
@media(max-width:499px) {
  .composer-toolbar { display:flex; flex-wrap:wrap; }
  .composer-toolbar #mode, .model-field { flex:1 1 calc(50% - 3px); width:calc(50% - 3px); order:-1; }
  #session-menu { margin-right:auto; }
}
@media(max-height:650px) {
  body { padding:4px; gap:3px; }
  #masthead { gap:3px; }
  #tab-home nav button { min-height:29px; padding-block:2px; }
  .composer { padding:4px; }
  .history-frame { min-height:12dvh; }
  #chat-session:has(#consent:not([hidden])) .composer textarea { min-height:34px; height:34px; max-height:12dvh; }
  #chat-session:has(#consent:not([hidden])) #pinned-plan { max-height:19dvh; }
  #chat-session:has(#consent:not([hidden])) #pinned-plan ol { max-height:5dvh; }
  #chat-session > #consent { max-height:30dvh; }
  footer { font-size:10px; }
}
@media(max-height:490px) {
  #chat-session .composer textarea { min-height:35px; height:35px; max-height:12dvh; }
  .composer-toolbar { row-gap:1px; }
  #masthead { gap:1px; }
  #status { max-height:5dvh; }
  #chat-session > #consent { max-height:28dvh; }
  #pinned-plan { max-height:21dvh; }
}
@media(max-width:245px) {
  body { padding:2px; }
  .topbar { gap:1px; }
  .topbar h1 { overflow:hidden; }
  #masthead .badge { max-width:32vw; }
  .expanded #file-count, .expanded #show-context > span:last-child { display:none; }
  #technology { display:none; }
  #stop { padding:3px; font-size:10px; }
  .composer { padding:2px; }
  .composer-toolbar { gap:2px; }
}
@media(max-height:340px) {
  body { gap:1px; }
  .history-frame { min-height:8dvh; }
  #chat-session .composer textarea { min-height:22px; max-height:14dvh; height:25px; font-size:12px; padding:1px; }
  #chat-session .composer-toolbar select { padding:1px; }
  #chat-session .composer-toolbar .icon-button { min-width:22px; min-height:22px; padding:1px; }
  #masthead .square,#connection-indicator { height:20px; }
  #tab-home nav button { min-height:21px; padding:0 1px; }
  #show-context { padding-block:0; }
  #chat-session > #consent,#pinned-plan { padding:3px; margin-block:1px; }
}
@media(forced-colors:active) {
  #connection-indicator::before { outline:1px solid CanvasText; }
  [aria-selected=true] { outline:1px solid Highlight; }
  #masthead button:focus-visible,button:focus-visible { outline:2px solid Highlight; }
}

/* Rich conversation content stays inside its own message. DEVAI-018, DEVAI-078. */
.vscode-dark .entry.assistant .bubble[data-view=preview] { --answer-bg:#102C50; background:var(--answer-bg); color:var(--vscode-editor-foreground,#edf4ff); }
.vscode-light .entry.assistant .bubble[data-view=preview] { --answer-bg:#e4f1ff; background:var(--answer-bg); color:#172d45; }
.bubble[data-view=preview] { line-height:1.55; }
.bubble[data-view=preview] :is(p,li) { white-space:pre-wrap; }
.bubble[data-view=preview] > :first-child { margin-top:0; }
.bubble[data-view=preview] > :last-child { margin-bottom:0; }
.bubble[data-view=preview] strong { color:inherit; font-size:inherit; }
.bubble :is(h1,h2,h3,h4,h5,h6) { display:block; font-size:1em; margin:.75em 0 .35em; line-height:1.3; color:inherit; font-weight:650; }
.bubble h1 { font-size:1.34em; }
.bubble h2 { font-size:1.23em; }
.bubble h3 { font-size:1.12em; }
.bubble :is(ul,ol) { margin:.25em 0; padding-inline-start:1.55em; }
.bubble blockquote { margin:.5em 0; padding:2px 8px; border-left:3px solid currentColor; background:color-mix(in srgb,currentColor 6%,transparent); }
.bubble details { font-size:inherit; }
.bubble summary { color:inherit; }
.bubble summary:has(h1,h2,h3,h4,h5,h6) > * { display:inline; }
.response-section + .response-section { margin-top:10px; padding-top:7px; border-top:1px solid var(--border); }
.table-frame { overflow-x:auto; overscroll-behavior-inline:contain; max-width:100%; margin:.6em 0; }
.bubble table { width:100%; border-collapse:collapse; text-align:left; font-size:.94em; }
.bubble :is(th,td) { min-width:7em; max-width:24em; border:1px solid color-mix(in srgb,currentColor 28%,transparent); padding:4px 7px; }
.bubble th { background:color-mix(in srgb,currentColor 17%,transparent); }
.bubble tr:nth-child(even) { background:color-mix(in srgb,currentColor 7%,transparent); }
.bubble .file-link { color:inherit; text-decoration:underline; padding:0; background:none; }
.bubble .literal-link { overflow-wrap:anywhere; text-decoration:underline dotted; text-underline-offset:2px; }
.bubble code,.bubble .code-block { color:var(--vscode-editor-foreground,#262629); background:var(--vscode-textCodeBlock-background,var(--surface)); }
.vscode-dark .bubble code,.vscode-dark .code-block { color:var(--vscode-editor-foreground,#eee); }
.bubble code { font:12px/1.5 var(--vscode-editor-font-family,monospace); }
.bubble .code-block { border-radius:6px; margin:.45em 0; min-width:0; border:1px solid var(--border); }
.code-block summary { font-size:11px; padding:5px 7px; }
.code-block .copy,.harness-text .copy { font-size:11px; margin:0 0 0 6px; padding:2px 5px; }
.bubble .fence { margin:0; padding:8px; max-height:40dvh; overflow:auto; overscroll-behavior:contain; border-top:1px solid var(--border); white-space:pre; }
.fence code { padding:0; }
.syntax-keyword { color:#7040b0; }
.syntax-string { color:#9c381e; }
.syntax-comment { color:#28703b; }
.vscode-dark .syntax-keyword { color:#c7a6fa; }
.vscode-dark .syntax-string { color:#ffb794; }
.vscode-dark .syntax-comment { color:#91ca8b; }
.entry.user .bubble.clamped { max-height:calc(12lh + 20px); overflow:clip; }
.entry.user .chips,.user-controls { display:flex; flex-wrap:wrap; justify-content:flex-end; gap:5px; margin-top:5px; }
.user-controls button { font-size:11px; padding:3px 6px; }
.harness-text details { font-size:inherit; }
.harness-text summary { color:inherit; }
:is(.vscode-high-contrast,.vscode-high-contrast-light) :is(.entry .bubble,.code-block,code,.fence,[class^=syntax-]) { background:Canvas; color:CanvasText; border-color:CanvasText; }
:is(.vscode-high-contrast,.vscode-high-contrast-light) :focus-visible { outline:2px solid Highlight; outline-offset:-2px; }
@media(forced-colors:active) {
  .entry .bubble, .bubble code, .code-block { color:CanvasText; background:Canvas; border-color:CanvasText; }
  .model-field select:not(:focus) { color:ButtonText; }
  #model-short,.model-field::after { display:none; }
  :focus-visible { outline:2px solid Highlight; outline-offset:-2px; }
}

/* Native actions keep their own policy checks; only the secondary group uses a sheet. */
.main-actions { display:flex; flex-wrap:wrap; gap:5px; padding:6px 0; align-items:center; }
.main-actions button { padding:6px 9px; }
.main-actions [data-sheet] { margin-left:auto; }
.action-menu button:not([data-close]) { display:block; width:100%; margin-top:5px; text-align:left; }
.scan-summary:not(:empty), #git-summary { background:var(--soft); color:var(--vscode-button-secondaryForeground,inherit); font-size:12px; font-weight:600; padding:9px; border-radius:7px; }
.finding summary { color:inherit; }
.finding summary .hint { display:block; margin-top:4px; }
.finding p, .correction-card p { white-space:pre-wrap; }
.panel:not(#ai) > details .report, #git-output { max-height:none; overflow:visible; }
.panel:not(#ai) details { margin-top:9px; }
.panel:not(#ai) .coverage-controls { border-top:1px solid var(--border); }

.vscode-dark #capabilities:not(.neutral) { color:var(--vscode-testing-iconPassed,#8cdeb3); }
.vscode-light #capabilities:not(.neutral) { color:#146533; }
#jump.jump-left { left:8px; right:auto; }
#jump.jump-raised { bottom:min(40px,calc(100% - 28px)); }
#consent-title:has(~ #show-decisions:not([hidden])) { display:block; }
#consent-scope:has(+ #show-decisions:not([hidden])) { display:inline; }
#consent #show-decisions { margin-inline-start:5px; padding:1px 5px; }
#consent .consent-actions:focus-visible { outline:1px solid var(--vscode-focusBorder,var(--tone)); }
.vscode-reduce-motion .harness-message[data-category=PROCESSING] > svg { animation:none; }
@media(max-height:500px) {
  #consent #show-decisions { font-size:11px; }
  #chat-session > #consent { padding-block:5px; }
  #chat-session > #consent:not([hidden]) { gap:4px; }
}

.evidence { display:grid; grid-template-columns:minmax(0,auto) minmax(0,1fr); gap:5px 10px; font-size:12px; }
.evidence dt { color:var(--muted); }
.evidence dd { margin:0; overflow-wrap:anywhere; }
.evidence:empty { display:none; }
#git-contents pre { padding:7px; background:var(--vscode-textCodeBlock-background,var(--soft)); border-radius:5px; }
```

### workspace.js

<!-- ASSET workspace.js -->
```js
/* Local UI state only. The host remains the sole authority for actions. DEVAI-018, DEVAI-019. */
'use strict';

/** Keep a stable visible message, or follow the end, in this conversation only. DEVAI-072, DEVAI-078. */
function historyViewport() {
  const feed = element('conversation'), jump = element('jump');
  const positions = new Map();
  let current = {}, frame = 0, serial = 0, overflow = 0;
  const bottom = () => feed.scrollHeight - feed.clientHeight - feed.scrollTop <= 16;
  const visible = () => feed.clientHeight > 0;
  const offset = el => el.getBoundingClientRect().top - feed.getBoundingClientRect().top;
  const snapshot = () => {
    current.top = feed.scrollTop;
    if (current.follow) { current.anchor = null; return; }
    const items = feed.children;
    let lo = 0, hi = items.length;
    const edge = feed.getBoundingClientRect().top;
    while (lo < hi) {
      const mid = (lo + hi) >> 1;
      if (items[mid].getBoundingClientRect().bottom <= edge) lo = mid + 1;
      else hi = mid;
    }
    const hit = items[lo];
    if (hit) current.anchor = { id: hit.dataset.historyId, offset: offset(hit), el: hit };
  };
  // Move the floating control off commands without changing the history's scroll geometry.
  const placeJump = () => {
    if (jump.hidden || !visible()) return;
    jump.classList.remove('jump-left','jump-raised');
    const box = jump.getBoundingClientRect(), container = feed.getBoundingClientRect();
    const items = feed.children;
    let lo = 0, hi = items.length;
    while (lo < hi) {
      const mid = (lo + hi) >> 1;
      if (items[mid].getBoundingClientRect().bottom <= box.top) lo = mid + 1;
      else hi = mid;
    }
    const controls = [];
    for (let i=lo; i<items.length && items[i].getBoundingClientRect().top < box.bottom; i++) {
      for (const control of items[i].querySelectorAll('button,summary')) {
        const rect = control.getBoundingClientRect();
        if (rect.height && rect.top < box.bottom && rect.bottom > box.top) controls.push(rect);
      }
    }
    if (controls.some(rect => rect.right > box.left)) {
      if (controls.some(rect => rect.left < container.left + box.width + 8)) jump.classList.add('jump-raised');
      else jump.classList.add('jump-left');
    }
  };
  const button = () => {
    const label = current.unread || 'Revenir en bas';
    jump.hidden = current.follow;
    jump.classList.toggle('unread', !!current.unread);
    jump.setAttribute('aria-label', label);
    jump.title = label;
    element('jump-label').textContent = current.unread || '';
    placeJump();
  };
  const flush = () => {
    frame = 0;
    if (!visible()) return;
    let target = current.top;
    if (current.follow) target = feed.scrollHeight;
    else if (current.anchor) {
      const { id, el } = current.anchor;
      const hit = el?.parentElement === feed ? el : [...feed.children].find(item => item.dataset.historyId === id);
      if (hit) target = feed.scrollTop + offset(hit) - current.anchor.offset;
    }
    feed.scrollTop = target;
    overflow = feed.scrollHeight - feed.clientHeight;
    current.top = feed.scrollTop;
    if (!current.follow && !current.anchor) snapshot();
    button();
  };
  const queue = () => { if (!frame) frame = requestAnimationFrame(flush); };
  const follow = () => {
    current.follow = true;
    current.anchor = null;
    current.unread = '';
    button(); queue();
  };
  let interacting = false, restoring = false;
  const read = () => {
    if (!visible() || Math.abs(feed.scrollTop - current.top) < .5) return;
    // Ignore clamping due to layout while the current anchor is being restored.
    if (!interacting && frame && overflow !== feed.scrollHeight - feed.clientHeight) return;
    current.follow = bottom();
    if (current.follow) current.unread = '';
    snapshot(); button();
    interacting = false;
  };
  const before = () => {
    if (!frame && visible()) read();
  };
  const changed = (kind = '') => {
    if (!restoring && !current.follow && kind) {
      if (kind === 'stream') current.unread = 'Réponse en cours';
      else if (kind === 'answer') current.unread = 'Réponse terminée';
      else if (!['Réponse terminée','Réponse en cours'].includes(current.unread)) current.unread = 'Nouveaux messages';
    }
    queue();
  };
  const resized = new ResizeObserver(queue);
  const register = (child,key) => {
    child.dataset.historyId = key || (child.id === 'welcome' ? 'welcome' : 'message/' + ++serial);
    resized.observe(child);
  };
  const reset = run => {
    if (current.anchor) current.anchor.el = null;
    restoring = !!run;
    if (run && positions.has(run)) current = positions.get(run);
    else current = { follow: true, top: 0, unread: '' };
    if (!run) positions.clear();
    else {
      positions.set(run, current);
      if (positions.size > 16) positions.delete(positions.keys().next().value);
    }
    if (current.anchor) current.anchor.el = null;
    serial = 0;
    resized.disconnect(); resized.observe(feed);
    for (const child of feed.children) register(child);
    button(); queue();
  };
  const track = run => {
    if (!run) return;
    positions.set(run,current);
    if (positions.size > 16) positions.delete(positions.keys().next().value);
  };
  feed.addEventListener('scroll', read, { passive: true });
  for (const type of ['wheel','touchstart','pointerdown','keydown']) {
    feed.addEventListener(type, () => { interacting = true; }, { passive: true });
  }
  jump.addEventListener('click', () => { follow(); feed.focus({ preventScroll: true }); });
  reset();
  return { before, changed, register, reset, track, restored: () => { restoring = false; queue(); } };
}

/** Bind focus-safe sheets, reflow and presentation hints to the existing WebView. DEVAI-013, DEVAI-018, DEVAI-019. */
function createWorkspace() {
  const history = historyViewport();
  const nav = document.querySelector('[role=tablist]'), tabs = [...nav.children];
  const root = document.body, connection = element('connection-indicator');
  const alert = element('connection-alert');
  let dialog, opener, stacks = [], failed = false;
  const close = () => {
    if (!dialog) return;
    const previous = opener;
    dialog.close();
    dialog = opener = undefined;
    if (previous?.isConnected && previous.getClientRects().length) previous.focus({preventScroll:true});
  };
  const open = button => {
    close();
    dialog = element(button.dataset.sheet);
    opener = button;
    if (dialog.id === 'settings-sheet') {
      element('status-detail').textContent = element('status').textContent;
      alert.hidden = true;
      if (button.closest('#connection-alert')) opener = connection;
    }
    dialog.showModal();
    if (dialog.id === 'navigation') element('tab-' + document.querySelector('.panel:not([hidden])').id).focus({preventScroll:true});
  };
  document.querySelectorAll('[data-sheet]').forEach(button => {
    button.setAttribute('aria-haspopup','dialog');
    button.setAttribute('aria-controls',button.dataset.sheet);
    button.addEventListener('click', () => open(button));
  });
  document.querySelectorAll('dialog').forEach(sheet => {
    sheet.querySelector('[data-close]').addEventListener('click', close);
    sheet.addEventListener('cancel', event => { event.preventDefault(); close(); });
    sheet.addEventListener('click', event => {
      const box = sheet.getBoundingClientRect();
      if (event.target === sheet && (event.clientX < box.left || event.clientX > box.right || event.clientY < box.top || event.clientY > box.bottom)) close();
      else if (event.target.closest('[data-action],[data-git],[data-report],[data-policy-action],[data-tab]')) close();
    });
  });
  window.addEventListener('keydown', event => {
    if (dialog && event.key === 'Escape') { event.preventDefault(); event.stopImmediatePropagation(); close(); }
  },true);
  alert.lastElementChild.addEventListener('click', () => { alert.hidden = true; connection.focus({preventScroll:true}); });
  const state = (name, reason = '') => {
    const text = { checking: 'Vérification en cours', connected: 'Connecté', failed: 'Échec de connexion', offline: 'Hors connexion' }[name];
    connection.dataset.state = name;
    connection.title = text;
    connection.setAttribute('aria-label', text + ' · Connexion et projet');
    element('connection').textContent = element('connection-state').textContent = text;
    if (name === 'offline') activeFile();
    if (name === 'failed') {
      failed = true;
      alert.firstElementChild.textContent = text + ' · Détails';
      alert.hidden = false;
    } else if (name !== 'checking') {
      failed = false;
      alert.hidden = true;
    }
    if (name !== 'checking' || !failed) element('connection-detail').textContent = reason || '';
  };
  const capabilities = data => {
    const valid = ['checking','connected','failed','offline'];
    state(valid.includes(data.connection) ? data.connection : data.projectId ? 'connected' : 'offline', data.reason);
    element('policy-label').textContent = [
      data.policyVersion != null ? 'Politique ' + data.policyVersion : '',
      data.rule?.modelAlias, modelLabel(data,'')
    ].filter(Boolean).join(' · ');
    element('capabilities').title = element('capabilities').textContent;
  };
  const technologies = () => {
    const strip = element('technology');
    strip.replaceChildren();
    if (!stacks.length) return;
    const more = node('span','','chip');
    const chosen = stacks.slice(0, 3).map(name => node('span',name,'chip'));
    strip.append(...chosen,more);
    while (true) {
      more.textContent = '+' + (stacks.length - chosen.length);
      more.hidden = chosen.length === stacks.length;
      const required = [...strip.children].reduce((width,chip) => width + (chip.hidden ? 0 : chip.offsetWidth + 5),-5);
      if (required <= strip.clientWidth || !chosen.length) break;
      chosen.pop().remove();
    }
  };
  const activeFile = available => {
    element('active-file').textContent = available === true ? 'Un fichier du projet est actif dans l’éditeur.'
      : available === false ? 'Aucun fichier du projet actif dans l’éditeur.' : 'Fichier actif non vérifié.';
  };
  const context = data => {
    if (typeof data.activeFileAvailable === 'boolean') activeFile(data.activeFileAvailable);
    stacks = Array.isArray(data.stacks) ? data.stacks : [];
    element('project-name').textContent = data.name || 'Aucun projet';
    element('context-name').textContent = [data.name,data.path].filter(Boolean).join(' · ');
    element('show-context').title = [data.name, ...stacks].filter(Boolean).join(' · ');
  };
  state('offline');
  const files = count => {
    element('file-count').lastElementChild.textContent = count;
    technologies();
    element('show-context').setAttribute('aria-label', 'Contexte du projet · ' + element('project-name').textContent + ' · ' + count + ' pièce(s) jointe(s)');
  };
  const input = element('message'), counter = element('counter');
  const options = document.querySelector('.chat-options');
  const choose = element('model-choice'), short = element('model-short');
  const drafts = new Map();
  let conversation, pending;
  const announce = text => { element('announcement').textContent = text; };
  const resizeDraft = () => {
    counter.textContent = input.value.length + ' / ' + input.maxLength;
    counter.hidden = input.value.length < 3200;
    if (!input.clientWidth) return;
    const top = input.scrollTop;
    input.style.height = 'auto';
    input.style.height = input.scrollHeight + 'px';
    input.scrollTop = top;
  };
  const trackDraft = run => { conversation = run; };
  const restoreDraft = run => {
    if (run && conversation === run) return;
    if (conversation && input.value) drafts.set(conversation, input.value);
    else drafts.delete(conversation);
    if (!run) drafts.clear();
    conversation = run;
    pending = undefined;
    if (dialog?.id === 'reuse-sheet') close();
    input.value = drafts.get(run) ?? '';
    resizeDraft(); composerState();
  };
  const insert = () => {
    if (!pending || input.value.length + pending.text.length > input.maxLength) return;
    const { text, at } = pending;
    pending = undefined;
    close();
    input.setRangeText(text,at,at,'end');
    input.focus({preventScroll:true});
    input.dispatchEvent(new Event('input'));
  };
  const reuse = (button,text) => {
    const fits = text.length + input.value.length <= input.maxLength;
    pending = {text, at:input.selectionStart};
    if (!input.value && fits) return insert();
    element('insert').disabled = !fits;
    element('reuse-info').textContent = fits
      ? 'Le brouillon sera conservé. Seul le texte sera inséré.'
      : 'Limite de 4 000 caractères dépassée. Le message et le brouillon restent intacts.';
    button.dataset.sheet = 'reuse-sheet';
    open(button);
  };
  element('insert').addEventListener('click',insert);
  element('cancel-insert').addEventListener('click',close);
  input.addEventListener('input',resizeDraft);
  input.addEventListener('paste', event => {
    const text = event.clipboardData?.getData('text/plain')?.replace(/\r\n?/g,'\n');
    if (!text || text.length + input.value.length - (input.selectionEnd - input.selectionStart) <= input.maxLength) return;
    event.preventDefault();
    const reason = 'Limite de 4 000 caractères dépassée. Collage annulé.';
    counter.textContent = reason;
    counter.hidden = false;
    announce(reason);
  });
  const model = () => {
    const label = choose.selectedOptions[0]?.textContent || 'Aucun modèle disponible';
    choose.title = label;
    short.textContent = label.split(' · ').pop().split('/').pop();
  };
  const tooltip = element('tab-tooltip');
  const hideTip = () => { tooltip.hidden = true; };
  const tip = (target,text) => {
    if (dialog) return;
    tooltip.textContent = text;
    tooltip.hidden = false;
    const rect = target.getBoundingClientRect();
    tooltip.style.left = Math.max(3, Math.min(rect.left, innerWidth - tooltip.offsetWidth - 3)) + 'px';
    tooltip.style.top = Math.max(0,rect.bottom + tooltip.offsetHeight < innerHeight ? rect.bottom : rect.top - tooltip.offsetHeight) + 'px';
  };
  for (const tab of tabs) {
    for (const type of ['focus','mouseenter']) tab.addEventListener(type,() => tip(tab,tab.textContent.trim()));
    for (const type of ['blur','mouseleave','click']) tab.addEventListener(type,hideTip);
  }
  choose.addEventListener('focus',() => tip(choose,choose.title));
  choose.addEventListener('blur',hideTip);
  const fitTabs = () => {
    if (root.classList.contains('expanded')) return;
    nav.dataset.labels = 'all';
    if (innerWidth < 450 || tabs.some(tab => tab.scrollWidth > tab.clientWidth || tab.lastElementChild.scrollWidth > tab.lastElementChild.clientWidth)) {
      nav.dataset.labels = 'active';
      const selected = nav.querySelector('[aria-selected=true]');
      if (innerWidth < 320 || selected.scrollWidth > selected.clientWidth || selected.lastElementChild.scrollWidth > selected.lastElementChild.clientWidth) nav.dataset.labels = 'icons';
    }
  };
  let consentPanel, panelTop;
  const showPanelConsent = panel => {
    consentPanel = panel;
    panelTop = panel.scrollTop;
    panel.scrollTop = 0;
  };
  const restorePanelScroll = () => {
    if (consentPanel) consentPanel.scrollTop = panelTop;
    consentPanel = undefined;
  };
  const card = element('consent'), choices = card.querySelector('.consent-actions');
  const shortcut = element('show-decisions');
  const measureConsent = () => {
    if (!card.clientHeight) return;
    shortcut.hidden = choices.getBoundingClientRect().top + card.scrollTop - card.getBoundingClientRect().top + 24 <= card.clientHeight;
  };
  shortcut.addEventListener('click', () => {
    card.scrollTop = card.scrollHeight;
    choices.focus({preventScroll:true});
  });
  const consentObserver = new ResizeObserver(measureConsent);
  consentObserver.observe(card);
  const geometry = () => {
    const destination = element(innerWidth < 500 || innerHeight <= 650 ? 'secondary' : 'wide-options');
    if (options.parentNode !== destination) {
      const focused = options.contains(document.activeElement);
      destination.append(options);
      if (focused) (dialog ? dialog.querySelector('[data-close]') : element('session-menu')).focus({preventScroll:true});
    }
    resizeDraft(); fitTabs();
    history.changed(); technologies();
    if (!card.hidden) {
      const group = card.querySelector('.consent-actions');
      group.classList.remove('stacked');
      const actions = [...group.children].filter(button => !button.hidden);
      group.classList.toggle('stacked',actions.some(button => button.offsetTop !== actions[0].offsetTop));
      measureConsent();
    }
  };
  const expand = element('expand');
  const mode = value => {
    history.before();
    root.classList.toggle('expanded',value);
    expand.setAttribute('aria-pressed',String(value));
    expand.title = value ? 'Mode normal' : 'Mode étendu';
    expand.setAttribute('aria-label',expand.title);
    expand.textContent = value ? '⤡' : '⤢';
    element('open-nav').hidden = !value;
    element(value ? 'tab-sheet' : 'tab-home').append(nav);
    geometry();
  };
  mode(vscode.getState()?.expanded === true);
  expand.addEventListener('click', () => {
    const expanded = !root.classList.contains('expanded');
    mode(expanded);
    vscode.setState({...vscode.getState(),expanded});
  });
  window.addEventListener('resize',geometry);
  return { history, close, context, activeFile, showPanelConsent, restorePanelScroll, capabilities, files, geometry, model, resizeDraft, trackDraft, restoreDraft, reuse, announce };
}
```

### markdown.js

<!-- ASSET markdown.js -->
```js
/* Rendering only. No HTML parser, injected markup, fetch, href, src or command URI. DEVAI-018, DEVAI-078. */
'use strict';

/** Copy verbatim, even when the displayed text is folded or highlighted. DEVAI-018. */
function copyControl(label, getText, feedback) {
  const button = node('button',label,'copy');
  button.addEventListener('click',async () => {
    try { await navigator.clipboard.writeText(getText()); button.title = 'Copie effectuée'; }
    catch { button.title = 'Copie impossible'; }
    if (feedback) feedback.textContent = button.title;
    layout?.announce(button.title);
  });
  return button;
}

/** Color frequent code tokens without evaluating the text or loading language modules. DEVAI-018. */
function highlight(code, value, language) {
  if (!/^(?:js|jsx|ts|tsx|typescript|javascript|java|py|python|sh|bash|json|go|rs|rust|c|cpp|csharp|sql|css|html|xml|yaml)$/i.test(language)) {
    code.textContent = value; return;
  }
  const tokens = /\/\/[^\n]*|#[^\n]*|"(?:\\.|[^"\\\n])*"|'(?:\\.|[^'\\\n])*'|\b(?:async|await|function|return|const|let|var|if|else|for|in|while|def|from|import|class|export|new|public|private|static|void|int|boolean|true|false|null|None|SELECT|WHERE|FROM|INSERT|UPDATE|\d+)\b/gi;
  let start = 0;
  for (const match of value.slice(0,16384).matchAll(tokens)) {
    if (match.index > start) code.append(document.createTextNode(value.slice(start,match.index)));
    const kind = /^[#\/]/.test(match[0]) ? 'comment' : /^['"]/.test(match[0]) ? 'string' : 'keyword';
    code.append(node('span',match[0],'syntax-' + kind));
    start = match.index + match[0].length;
  }
  code.append(document.createTextNode(value.slice(start)));
}

/** Preserve the original line endings and the final newline before a closing fence. DEVAI-018. */
function codeBlock(value, info, previous) {
  const language = info?.trim().split(/\s+/)[0] || '';
  const block = node('details','','code-block');
  block.open = previous?.open ?? true;
  const line = node('summary'), pre = node('pre','','fence'), code = node('code');
  line.append(node('span',language || 'Code'),copyControl('Copier le code',() => value));
  highlight(code,value,language);
  pre.append(code);
  block.append(line,pre);
  return block;
}

/** Only an explicit click on an attached path may ask the host to revalidate that path. DEVAI-065. */
function reference(token) {
  const path = token.href;
  const local = token.type === 'link' && selectedPaths.includes(path) && !/[\\:%?#\0-\x1f]/.test(path)
    && path.split('/').every(part => !!part && part !== '.' && part !== '..');
  const label = token.text || path;
  const result = node(local ? 'button' : 'span',label,local ? 'file-link' : 'literal-link');
  if (local) {
    result.title = path;
    result.addEventListener('click', () => {
      if (selectedPaths.includes(path)) send({type:'openReference',path});
    });
  } else if (label !== path) result.append(document.createTextNode(' (' + path + ')'));
  return result;
}

/** Translate a bounded lexer token tree to an allowlist of locally created DOM elements. DEVAI-018. */
function richNodes(tokens,depth = 0) {
  const result = [];
  for (const token of tokens) {
    const { type, text, raw } = token;
    if (depth > 24) { result.push(document.createTextNode(raw)); continue; }
    const children = item => richNodes(item.tokens || [],depth+1);
    let block;
    switch (type) {
      case 'space': continue;
      case 'heading': block = node('h' + token.depth); break;
      case 'paragraph': block = node('p'); break;
      case 'strong': case 'em': case 'del': case 'blockquote': block = node(type); break;
      case 'br': case 'hr': result.push(node(type)); continue;
      case 'codespan': result.push(node('code',text)); continue;
      case 'code': result.push(codeBlock(text,token.lang)); continue;
      case 'link': case 'image': result.push(reference(token)); continue;
      case 'list':
        block = node(token.ordered ? 'ol' : 'ul');
        if (token.ordered) block.start = token.start;
        for (const item of token.items) {
          const li = node('li');
          if (item.task) li.append(node('span',item.checked ? '☑ ' : '☐ ','task-marker'));
          li.append(...children(item));
          block.append(li);
        }
        result.push(block); continue;
      case 'checkbox': continue;
      case 'table': {
        const wrap = node('div','','table-frame'), table = node('table');
        wrap.tabIndex = 0;
        wrap.setAttribute('role','region'); wrap.setAttribute('aria-label','Tableau');
        const row = (cells,tag) => {
          const tr = node('tr');
          for (const cell of cells) {
            const td = node(tag);
            td.append(...children(cell)); tr.append(td);
          }
          return tr;
        };
        const head = node('thead'), body = node('tbody');
        head.append(row(token.header,'th'));
        for (const cells of token.rows) body.append(row(cells,'td'));
        table.append(head,body); wrap.append(table); result.push(wrap); continue;
      }
      case 'text': if (token.tokens) result.push(...children(token)); else result.push(document.createTextNode(text)); continue;
      default: result.push(document.createTextNode(raw)); continue;
    }
    block.append(...children(token));
    result.push(block);
  }
  return result;
}

/** Isolate complete Markdown blocks and bound work per lexer invocation, including unclosed fences. DEVAI-078. */
function nextPart(source, start) {
  const window = source.slice(start, start + 16384);
  const fence = /^ {0,3}(\x60{3,}|~{3,})([^\r\n]*)(?:\r?\n|$)/.exec(window);
  if (fence) {
    const end = /^ {0,3}(\x60{3,}|~{3,})[ \t]*\r?$/gm;
    end.lastIndex = start + fence[0].length;
    let close;
    while ((close = end.exec(source)) && !close[1].startsWith(fence[1])) { /* A shorter run is code. */ }
    const offset = close ? close.index + close[0].length : source.length;
    return { end:offset, info:fence[2], code:source.slice(start + fence[0].length,close?.index ?? source.length) };
  }
  // An individual unbroken line larger than the cap is emitted in literal slices.
  let stop = 0, lines = 0;
  for (const match of window.matchAll(/[^\n]*\n|[^\n]+$/g)) {
    const line = match[0];
    if (stop && (/^ {0,3}(?:\x60{3,}|~{3,}|#{1,6}\s)/.test(line) || ++lines >= 180)) break;
    if (stop && !line.endsWith('\n') && start + window.length < source.length) break;
    stop += line.length;
    if (!line.trim() || /^ {0,3}#{1,6}\s/.test(line)) break;
  }
  return {end:start + (stop || window.length)};
}

/** Defer only a mutation that would destroy a focused control or an existing text selection. DEVAI-078. */
function protectedContent(nodes) {
  const selection = document.getSelection?.();
  return nodes.some(el => el.contains?.(document.activeElement)
    || (selection?.rangeCount && !selection.isCollapsed && selection.getRangeAt(0).intersectsNode(el)));
}

/** Retain completed chunks and section nodes across deltas. Only re-lex the unsealed tail. DEVAI-078. */
function richMessage(host, role) {
  const parts = [], folded = new Map();
  let original = '', source = false, cursor = 0, queued = false, retry, section, literal;
  const schedule = () => {
    if (queued) return;
    queued = true;
    requestAnimationFrame(() => { queued = false; if (host.isConnected && !source) paint(); });
  };
  const paint = () => {
    const started = Date.now();
    let count = 0;
    while (cursor < original.length) {
      const part = nextPart(original,cursor);
      const raw = original.slice(cursor,part.end);
      let nodes;
      if (part.code !== undefined) nodes = [codeBlock(part.code,part.info,folded.get(cursor))];
      else {
        try {
          const tokens = marked.lexer(raw,{gfm:true,breaks:role === 'user'});
          nodes = richNodes(tokens);
          const title = tokens[0]?.type === 'heading';
          const large = role === 'assistant' && (original.length > 2400 || original.split('\n',31).length > 30);
          if (large && (title || !section)) {
            const group = node('details','','response-section'), summary = node('summary');
            group.open = folded.get(cursor)?.open ?? true;
            if (title) summary.append(nodes.shift());
            else summary.textContent = 'Réponse';
            group.append(summary,...nodes);
            section = group;
            nodes = [group];
          } else if (title) section = undefined;
        } catch { nodes = [node('p',raw)]; }
      }
      const parent = section && nodes[0] !== section ? section : host;
      parent.append(...nodes);
      parts.push({ start:cursor, nodes, section });
      cursor = part.end;
      if (++count >= 48 || Date.now() - started > 8) {
        if (cursor < original.length && typeof requestAnimationFrame === 'function') { schedule(); break; }
      }
    }
    layout?.history.changed();
  };
  const stopWaiting = () => {
    if (!retry) return;
    document.removeEventListener('selectionchange',retry);
    document.removeEventListener('focusin',retry);
    document.removeEventListener('focusout',retry);
    retry = undefined;
  };
  const update = value => {
    if (value === original) return;
    if (source) {
      if (value.startsWith(original)) literal.append(document.createTextNode(value.slice(original.length)));
      else literal.textContent = value;
      original = value;
      return;
    }
    // A replacement may correct an earlier fragment. Keep its longest unchanged prefix.
    let index = parts.length;
    if (!value.startsWith(original)) {
      index = 0;
      while (index < parts.length && value.startsWith(original.slice(parts[index].start,parts[index+1]?.start ?? cursor),parts[index].start)) index++;
    }
    if (index && (index === parts.length && cursor === original.length || value.length < original.length)) index--;
    if (protectedContent(parts.slice(index).flatMap(p => p.nodes))) {
      stopWaiting();
      retry = () => { stopWaiting(); if (host.isConnected) queueMicrotask(() => update(value)); };
      document.addEventListener('selectionchange',retry);
      document.addEventListener('focusin',retry);
      document.addEventListener('focusout',retry);
      return;
    }
    stopWaiting();
    if (index < parts.length) cursor = parts[index].start;
    for (const part of parts.splice(index)) {
      for (const child of part.nodes) {
        if (typeof child.open === 'boolean') folded.set(part.start,{open:child.open});
        child.remove();
      }
    }
    section = parts.at(-1)?.section;
    original = value;
    paint();
  };
  const select = (raw,text) => {
    host.dataset.view = raw ? 'source' : 'preview';
    if (raw !== source) {
      stopWaiting();
      source = raw;
      for (const part of parts) {
        const first = part.nodes[0];
        if (typeof first?.open === 'boolean') folded.set(part.start,{open:first.open});
      }
      cursor = 0; section = undefined; parts.length = 0; original = '';
      host.replaceChildren();
      if (raw) { literal = node('pre',text); original = text; host.append(literal); }
    }
    update(text);
  };
  return { update, select };
}

/** Measure visual lines, keeping a deliberate expansion across a resize. DEVAI-018. */
function userControls(article,body,text,files,state) {
  const controls = node('div','','user-controls');
  const more = node('button','Afficher la suite'), reuse = node('button','Réutiliser');
  more.hidden = true;
  if (Array.isArray(files)) {
    const list = node('div','','chips');
    for (const file of files) if (typeof file === 'string') list.append(node('span',file,'chip'));
    article.append(list);
  }
  reuse.addEventListener('click',() => layout?.reuse(reuse,text));
  controls.append(more,copyControl('Copier',() => text,state),reuse);
  article.append(controls);
  if (typeof ResizeObserver === 'undefined') return;
  let expanded = false;
  const measure = () => {
    if (!body.clientWidth) return;
    const css = getComputedStyle(body);
    const tall = body.scrollHeight - parseFloat(css.paddingTop) - parseFloat(css.paddingBottom) > 12 * parseFloat(css.lineHeight) + 1;
    more.hidden = !tall;
    more.setAttribute('aria-expanded',String(expanded));
    more.textContent = expanded ? 'Réduire' : 'Afficher la suite';
    body.classList.toggle('clamped',tall && !expanded);
    for (const el of body.querySelectorAll('button,summary,[tabindex]')) {
      el.inert = tall && !expanded && el.getBoundingClientRect().bottom > body.getBoundingClientRect().bottom;
    }
  };
  more.addEventListener('click',() => { expanded = !expanded; measure(); });
  const observer = new ResizeObserver(measure);
  observer.observe(body);
  observer.observe(article);
  body.addEventListener('toggle',measure,true);
  measure();
}
```

### view.js

<!-- ASSET view.js -->
```js
/* Presentation only. All filesystem, process and network effects use the native host. Exigences : DEVAI-002, DEVAI-018. */
const vscode = acquireVsCodeApi();
let activeButton;
let busy = false, allowed = false, sonarPage = 1;
let documentActions = new Set();
let selectedPaths = [], modelCapabilities = {};
/** Resolves a static DOM element without evaluating external selectors. Exigences : DEVAI-018. */
function element(id) { return document.getElementById(id); }
/** Posts a typed UI action without tokens, paths or native permissions. Exigences : DEVAI-018. */
function send(message) { vscode.postMessage(message); }
/** Formats authoritative model metadata without substituting an alias or a default provider. Exigences : DEVAI-192, DEVAI-196. */
function modelLabel(data, fallback) {
  const provider = data?.provider, model = data?.model;
  const name = provider === 'OPENAI' ? 'OpenAI' : provider === 'MISTRAL' ? 'Mistral' : provider === 'LITELLM' ? 'LiteLLM' : provider === 'OPENROUTER' ? 'OpenRouter' : provider;
  return typeof name === 'string' && typeof model === 'string' && name && model ? `${name} · ${model}` : fallback;
}
// Static local SVG paths. Only native presentation metadata selects an icon.
const harnessKinds = Object.freeze({
  INFORMATION: ['Information', 'M12 21a9 9 0 1 1 0-18 9 9 0 0 1 0 18M12 11v5M12 7.5v.1'],
  SUCCESS: ['Succès', 'M12 21a9 9 0 1 1 0-18 9 9 0 0 1 0 18M8 12l2.7 2.7L16.5 9'],
  WARNING: ['Avertissement', 'M10.7 4.2a1.5 1.5 0 0 1 2.6 0l8 14a1.5 1.5 0 0 1-1.3 2.2H4a1.5 1.5 0 0 1-1.3-2.2zM12 9v4.5M12 17v.1'],
  ERROR: ['Erreur', 'M12 21a9 9 0 1 1 0-18 9 9 0 0 1 0 18M9 9l6 6M15 9l-6 6'],
  RECOVERY: ['Restauration', 'M3 4v6h6M3.3 10a9 9 0 1 1 2 8M12 7v5l3 2'],
  PROCESSING: ['Traitement en cours', 'M12 3a9 9 0 1 1-8.5 6']
});
const displayedNotices = new Set();
const panelNotices = new Map();

/** Moves a live panel notice back to its original place in the conversation without cloning it. DEVAI-018, DEVAI-067. */
function returnNotices() {
  for (const [notice, anchor] of panelNotices) {
    notice.removeAttribute('role');
    anchor.replaceWith(notice);
    layout?.history.register(notice);
  }
  panelNotices.clear();
}

/** Renders only explicitly sourced internal messages, keeping all content inert. DEVAI-018, DEVAI-019, DEVAI-151. */
function HarnessMessage(event) {
  if (event?.source !== 'HARNESS' || (event.role && event.role !== 'system')) return;
  const text = event.message ?? event.text;
  if (typeof text !== 'string') return;
  const category = Object.hasOwn(harnessKinds, event.category) ? event.category : 'INFORMATION';
  const [label, path] = harnessKinds[category];
  const block = node('span', '', 'harness-message');
  block.dataset.category = category;
  const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
  svg.setAttribute('viewBox', '0 0 24 24');
  svg.setAttribute('aria-hidden', 'true');
  svg.setAttribute('focusable', 'false');
  const shape = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  shape.setAttribute('d', path);
  svg.append(shape);
  const body = node('span',text,'harness-text');
  block.append(svg, node('span', label + '. ', 'sr-only'),body);
  if (typeof event.details === 'string' && event.details) {
    const info = node('details');
    info.open = event.details.length < 360;
    info.append(node('summary','Détails'),node('span',event.details));
    body.append(info);
  }
  if (typeof event.checkpoint === 'string' && /^[a-f0-9]{8}-(?:[a-f0-9]{4}-){3}[a-f0-9]{12}$/i.test(event.checkpoint)) {
    body.append(copyControl('Copier le checkpoint',() => event.checkpoint));
  }
  return block;
}

/** Preserves the original system bubble without provenance and deduplicates real event IDs only. DEVAI-067, DEVAI-151. */
function internalEntry(event, live = false) {
  const block = HarnessMessage(event);
  if (!block) { entry('system', event.message ?? event.text ?? ''); return; }
  if (typeof event.messageId === 'string' && event.messageId) {
    if (displayedNotices.has(event.messageId)) return;
    displayedNotices.add(event.messageId);
  }
  element('welcome')?.remove();
  if (live && element('ai').hidden) {
    const panel = document.querySelector('.panel:not([hidden])');
    if (panel) {
      const anchor = document.createComment('notice');
      element('conversation').append(anchor);
      panelNotices.set(block, anchor);
      block.setAttribute('role', 'status');
      panel.prepend(block);
      return;
    }
  }
  appendConversation(block,event.messageId && 'notice/' + event.messageId);
}

/** Renders the signed per-project choice list as inert labels and retains an explicit revoked-selection state. Exigences : DEVAI-018, DEVAI-199. */
function renderModels(data) {
  const select = element('model-choice'); select.replaceChildren();
  const choices = allowed ? (Array.isArray(data.models) ? data.models : data.modelAlias ? [data] : []) : [];
  if (!choices.length || data.selectionRequired) { const option = document.createElement('option'); option.value = ''; option.textContent = choices.length ? 'Sélectionner un modèle autorisé' : 'Aucun modèle disponible'; option.disabled = true; select.append(option); }
  for (const model of choices) { const option = document.createElement('option'); option.value = model.modelAlias; option.textContent = modelLabel(model, 'Modèle non communiqué'); select.append(option); }
  select.value = data.selectionRequired ? '' : data.modelAlias || '';
  layout?.model();
}
/** Distinguishes pending file selection, local stack detection and effective read-tool availability. Exigences : DEVAI-065, DEVAI-193, DEVAI-195. */
function contextStatus() {
  const selected = selectedPaths.length ? `${selectedPaths.length} fichier(s) sélectionné(s), soumis à aperçu avant envoi.` : 'Aucun fichier sélectionné.';
  element('context-status').textContent = `${selected}${element('includeActive').checked ? ' Fichier actif demandé ; sa présence sera vérifiée avant envoi.' : ''} La détection des technologies ne transmet pas le code.`;
  const tools = !allowed ? 'Outils de lecture indisponibles.' : modelCapabilities.tools === false || modelCapabilities.rule?.contextMode === 'SERVER_VERIFIED' ? 'Outils de lecture désactivés : joignez les fichiers utiles pour une question sur le projet.' : modelCapabilities.tools === true ? 'Outils de lecture disponibles après votre autorisation.' : 'Disponibilité des outils de lecture non communiquée.';
  element('model-capabilities').textContent = tools + (allowed && Number.isInteger(modelCapabilities.maxOutputTokens) ? ` Réponse limitée à ${modelCapabilities.maxOutputTokens} tokens.` : '');
}
/** Appends inert text and preserves each response's own provider/model across policy refreshes. Exigences : DEVAI-018, DEVAI-151, DEVAI-192. */
function entry(role, text, identity = {}) {
  element('welcome')?.remove();
  const article = node('article', '', 'entry ' + role);
  const header = node('div', '', 'identity');
  if (role === 'assistant' || role === 'user') {
    const avatar = node('span', '', 'avatar');
    avatar.setAttribute('aria-hidden', 'true');
    header.append(avatar);
  }
  header.append(node('strong', role === 'assistant' ? modelLabel(identity, 'Assistant · modèle non communiqué') : { user: 'VOUS', tool: 'Outil' }[role] || 'ODS'));
  if (identity.time) header.append(node('time', clock(identity.time)));
  const rich = role === 'assistant' || role === 'user';
  const content = node(rich ? 'div' : 'pre', '', 'bubble');
  const state = node('small', '', 'message-state');
  const renderer = rich ? richMessage(content,role) : undefined;
  let streaming = false;
  if (role === 'assistant') {
    const group = node('span', '', 'mode-switch');
    const preview = node('button', 'Aperçu'), raw = node('button', 'Source');
    group.append(preview, raw);
    const select = source => {
      preview.setAttribute('aria-pressed', String(!source));
      raw.setAttribute('aria-pressed', String(source));
      renderer.select(source,text);
    };
    preview.addEventListener('click', () => select(false));
    raw.addEventListener('click', () => select(true));
    header.append(group,copyControl('Copier',() => text,state));
    select(false);
  } else if (role === 'user') renderer.select(false,text);
  else content.textContent = text;
  article.append(header, content, state);
  appendConversation(article);
  if (role === 'user') userControls(article,content,text,identity.attachments,state);
  return { article, update: (value, meta) => {
    layout?.history.before();
    text = value;
    if (role === 'assistant') header.querySelector('strong').textContent = modelLabel(meta, 'Assistant · modèle non communiqué');
    state.textContent = meta.partial ? 'Résultat partiel' : meta.streaming ? 'En cours…' : '';
    renderer.update(value);
    if (streaming !== !!meta.streaming) {
      streaming = !!meta.streaming;
      layout?.announce(streaming ? 'Réponse en cours' : 'Réponse terminée');
    }
    layout?.history.changed(meta.streaming ? 'stream' : 'answer');
  } };
}

/** Formats only timestamps provided by the authorized host for this actual event. DEVAI-018. */
function clock(time) { return new Date(time).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }); }

/** Creates inert, local DOM nodes without interpreting any user or provider markup. DEVAI-018. */
function node(tag, value = '', className = '') {
  const part = document.createElement(tag);
  part.textContent = value; part.className = className;
  return part;
}

let streamEntry, planRun, planRevision = -1, snapshotRevision = -1;
const activities = new Map(), archived = new Map();
/** Add a message without scrolling the document or any ancestor of the history. DEVAI-072, DEVAI-078. */
function appendConversation(child,key) {
  layout?.history.before();
  element('conversation').append(child);
  layout?.history.register(child,key);
  layout?.history.changed('new');
}
/** Projects authenticated, correlated native activity without executing commands from the WebView. DEVAI-018, DEVAI-151. */
function toolActivity(message) {
  let card = message.id && activities.get(message.id);
  if (!card) {
    if (message.type === 'toolResult') return;
    const details = node('details', '', 'entry tool');
    const summary = node('summary'), badge = node('span', 'Demandé', 'badge');
    summary.append(node('b', '⚒ ' + message.name), badge);
    if (message.time) summary.append(node('time', clock(message.time)));
    const result = node('pre');
    details.append(summary, node('strong', 'Arguments'), node('pre', message.restored ? 'Détails privés conservés dans le checkpoint.' : JSON.stringify(message.arguments, null, 2)), node('strong', 'Résultat'), result);
    appendConversation(details,message.id && 'tool/' + message.id);
    card = { details, badge, result };
    if (message.id) activities.set(message.id, card);
  }
  if (message.type !== 'toolResult') return;
  card.badge.classList.toggle('ok', message.status === 'Succès');
  card.badge.textContent = (message.status === 'Succès' ? '✓ ' : '') + message.status;
  card.result.textContent = message.result;
  layout?.history.changed('new');
}

/** Updates the original correlated tool card instead of displaying delegated findings as a second author. DEVAI-018, DEVAI-152. */
function missionState(run, mission) {
  if (run !== planRun || !mission || typeof mission.call !== 'string') return;
  const labels = { PROPOSED: 'Proposée', QUEUED: 'Autorisée', RUNNING: 'En cours', DECLINED: 'Refusée', REVIEWED: 'Revue reçue', UNCERTAIN: 'Non confirmée', INCOMPLETE: 'Partielle', INTERRUPTED: 'Interrompue' };
  if (!Object.hasOwn(labels, mission.state)) return;
  toolActivity({ type: 'toolResult', id: run + '/' + mission.call, status: labels[mission.state], result: 'Sous-agent · ' + mission.agent });
}

/** Rebuilds the authorized sequence without posting a command, replaying an action or duplicating a plan. DEVAI-067, DEVAI-072. */
function restoreTimeline(snapshot) {
  if (busy || (planRun && planRun !== snapshot.run && !snapshot.authorized) || !Number.isSafeInteger(snapshot.revision) || !Array.isArray(snapshot.timeline) || typeof snapshot.run !== 'string' ||
      (snapshot.run === planRun && snapshot.revision <= snapshotRevision)) return;
  if (snapshot.timeline.some((event, index) => event?.sequence !== index + 1)) return;
  const open = new Set([...activities].filter(([, value]) => value.details.open).map(([id]) => id));
  returnNotices();
  element('conversation').replaceChildren(); displayedNotices.clear();
  layout?.history.reset(snapshot.run);
  layout?.restoreDraft(snapshot.run);
  unpinPlan(); execution = undefined; planClosed = false;
  activities.clear(); archived.clear(); streamEntry = undefined;
  planRun = snapshot.run; snapshotRevision = snapshot.revision; planRevision = -1;
  const notices = snapshot.authorized && Array.isArray(snapshot.notices)
    ? snapshot.notices.filter(item => item?.source === 'HARNESS' && Number.isSafeInteger(item.time)) : [];
  let index = 0;
  for (const event of snapshot.timeline) {
    while (index < notices.length && notices[index].time < event.time) internalEntry(notices[index++]);
    if (event.type === 'chat' && ['user', 'assistant'].includes(event.role) && typeof event.text === 'string') {
      const current = entry(event.role, event.text, event);
      if (event.role === 'assistant') current.update(event.text, event);
    } else if (['info', 'error', 'harness'].includes(event.type) || (event.type === 'chat' && (event.role === 'system' || (!event.role && event.source === 'HARNESS')))) {
      internalEntry(event);
    } else if (['tool', 'toolResult'].includes(event.type) && typeof event.call === 'string') {
      const id = planRun + '/' + event.call;
      const summary = Object.fromEntries(['applied', 'exitCode', 'revision', 'executed', 'recorded', 'saved']
        .filter(key => typeof event[key] === 'boolean' || Number.isSafeInteger(event[key])).map(key => [key, event[key]]));
      toolActivity({ ...event, id, restored: true, result: Object.keys(summary).length ? JSON.stringify(summary, null, 2) : event.status });
      if (open.has(id) && activities.has(id)) activities.get(id).details.open = true;
    } else if (event.type === 'plan' && event.plan?.run === planRun && event.plan.archived) planPanel(event.plan, true);
  }
  while (index < notices.length) internalEntry(notices[index++]);
  if (snapshot.plan?.run === planRun) planPanel(snapshot.plan, true);
  planClosed = snapshot.plan?.archived === true;
  for (const mission of snapshot.missions ?? []) missionState(planRun, mission);
  layout?.history.restored();
}

const stepLabels = { PENDING: '○ En attente', IN_PROGRESS: '◉ En cours', COMPLETED: '✓ Terminée', FAILED: '× Échec', BLOCKED: '⊘ Bloquée', SKIPPED: '↷ Ignorée', CANCELLED: '– Annulée' };
const planOutcomes = { CANCELLED: 'Exécution arrêtée', FAILED: 'Échec de l’exécution', SUSPENDED: 'Exécution suspendue', INTERRUPTED: 'Exécution interrompue' };
let livePanel, execution, planClosed = false, panelNumber = 0;

/** Drop only the presentation when a plan becomes empty or the active scope changes. DEVAI-072, DEVAI-151. */
function unpinPlan() {
  const panel = element('pinned-plan');
  panel.hidden = true;
  panel.replaceChildren();
  livePanel = undefined;
}

/** Keep one panel through retries but never carry it to a different user request. DEVAI-067, DEVAI-072. */
function planStarted(message) {
  const continuing = execution && message.execution === execution;
  if (message.run === planRun && message.execution === execution) return;
  layout?.history.track(message.run);
  layout?.trackDraft(message.run);
  if (!continuing) unpinPlan();
  if (planRun !== message.run && !continuing) {
    for (const panel of archived.values()) panel.remove();
    archived.clear();
  }
  if (Number.isSafeInteger(message.resumed)) {
    const key = message.run + '/' + message.resumed;
    archived.get(key)?.remove();
    archived.delete(key);
  }
  if (planRun !== message.run) snapshotRevision = -1;
  planRun = message.run; execution = message.execution; planRevision = -1; planClosed = false;
  streamEntry = undefined;
}

/** Allocate one accessible header and one user-owned toggle for the lifetime of a panel. DEVAI-019, DEVAI-072. */
function createPlanPanel(plan) {
  const head = node('div', '', 'plan-title'), title = node('b', 'PLAN D’EXÉCUTION');
  const count = node('span'), toggle = node('button', '', 'plan-toggle');
  const bar = node('progress'), current = node('div', '', 'current-step'), steps = node('ol');
  bar.setAttribute('aria-label', 'Étapes terminées');
  count.setAttribute('aria-live', 'polite');
  steps.id = 'plan-steps-' + ++panelNumber;
  steps.setAttribute('aria-label', 'Étapes du plan');
  steps.setAttribute('tabindex', '0');
  toggle.type = 'button'; toggle.setAttribute('aria-controls', steps.id);
  head.append(title, count, toggle);
  const preference = vscode.getState?.();
  const compact = preference?.execution === execution && (execution || preference?.run === plan.run) && preference?.compact === true;
  const panel = { head, count, toggle, bar, current, steps, rows: new Map(), compact, archived: plan.archived };
  toggle.addEventListener('click', () => {
    panel.compact = !panel.compact;
    displayPlanMode(panel);
    if (panel === livePanel) vscode.setState({ ...vscode.getState(), run: planRun, execution, compact: panel.compact });
  });
  return panel;
}

/** Preserve every hidden row while exposing only active work in compact mode. DEVAI-019, DEVAI-072. */
function displayPlanMode(panel) {
  const { compact, steps, current, toggle } = panel;
  steps.hidden = compact;
  current.hidden = !compact || !current.textContent;
  toggle.textContent = compact ? '⌄ Déployer' : '⌃ Réduire';
  toggle.setAttribute('aria-expanded', String(!compact));
}

/** Patch keyed rows without losing the list's scroll offset, keyboard focus or native numbering. DEVAI-018, DEVAI-072. */
function patchPlan(panel, plan) {
  const { count, bar, current, steps, rows } = panel;
  const summary = plan.done + '/' + plan.steps.length + ' · ' + plan.percent + ' %';
  if (count.textContent !== summary) {
    count.textContent = summary;
    bar.max = plan.steps.length; bar.value = plan.done;
    bar.setAttribute('aria-valuetext', summary);
  }
  const scroll = steps.scrollTop;
  const ids = new Set(plan.steps.map(step => step.id));
  for (const [id, row] of rows) if (!ids.has(id)) { row.item.remove(); rows.delete(id); }
  const active = [];
  plan.steps.forEach((step, index) => {
    let row = rows.get(step.id);
    if (!row) {
      row = { item: node('li'), badge: node('span'), text: document.createTextNode('') };
      row.item.append(row.badge, row.text);
      rows.set(step.id, row);
    }
    if (row.badge.className !== step.status) {
      row.badge.className = step.status;
      row.badge.textContent = stepLabels[step.status] + ' · ';
    }
    if (row.text.textContent !== step.title) row.text.textContent = step.title;
    if (steps.children[index] !== row.item) steps.insertBefore(row.item, steps.children[index] || null);
    if (step.status === 'IN_PROGRESS') active.push(step.title);
  });
  const label = active.length > 1 ? active.length + ' étapes en cours' : active[0] || planOutcomes[plan.outcome] || '';
  if (current.textContent !== label) current.textContent = label;
  displayPlanMode(panel);
  if (scroll) steps.scrollTop = scroll;
}

/** Keep the chat, list and composer in distinct scroll areas; never steal focus on a revision. DEVAI-019, DEVAI-072. */
function revealPlan() {
  layout?.history.changed();
}

/** Apply ordered host projections and transfer the final panel to history exactly once. DEVAI-072, DEVAI-151. */
function planPanel(plan, history = false) {
  if (plan.run !== planRun || !Number.isSafeInteger(plan.revision) || plan.revision < 1 ||
      (!history && (plan.execution !== execution || planClosed)) ||
      plan.revision < planRevision || (plan.revision === planRevision && !plan.archived)) return;
  const key = plan.run + '/' + plan.revision;
  if (archived.has(key) || !Array.isArray(plan.steps) || plan.steps.length > 30 ||
      new Set(plan.steps.map(step => step?.id)).size !== plan.steps.length ||
      plan.steps.some(step => !step || typeof step.id !== 'string' || typeof step.title !== 'string' || !Object.hasOwn(stepLabels, step.status))) return;
  if (!plan.carried) planRevision = plan.revision;
  if (plan.archived && !history) planClosed = true;
  if (!plan.steps.length) { unpinPlan(); return; }
  const first = !livePanel;
  const panel = livePanel ?? createPlanPanel(plan);
  if (plan.archived) { panel.compact = true; panel.archived = true; }
  patchPlan(panel, plan);
  if (plan.archived) {
    const archive = node('div', '', 'plan');
    archive.append(panel.head, panel.bar, panel.current, panel.steps);
    archived.set(key, archive);
    unpinPlan();
    appendConversation(archive,'plan/' + key);
  } else if (first) {
    const pinned = element('pinned-plan');
    livePanel = panel;
    pinned.replaceChildren(panel.head, panel.bar, panel.current, panel.steps);
    pinned.hidden = false;
    revealPlan();
  }
}

const consentKinds = {
  read: ['Lire le projet', 'M10 8h8l4 4v3M10 8v16h6 M18 8v5h4 M22 19a3.5 3.5 0 1 1-7 0 3.5 3.5 0 1 1 7 0m-1 2.5 3 3'],
  edit: ['Modifier des fichiers', 'M9 10h8M9 10v13h10v-3M13 19l1-4 7-7 3 3-7 7-4 1 M19 10l3 3'],
  create: ['Créer des fichiers', 'M10 8h8l4 4v3M10 8v16h6M18 8v5h4M20 17v7m-3.5-3.5h7'],
  delete: ['Supprimer des fichiers', 'M10 8h8l4 4v3M10 8v16h6M18 8v5h4M18 18l5 5m0-5-5 5'],
  command: ['Exécuter une commande', 'M9 11l5 5-5 5m7 0h7'],
  git: ['Opération Git', 'M12 12a2 2 0 1 1 0-4 2 2 0 1 1 0 4v8a2 2 0 1 0 0 4 2 2 0 1 0 0-4c0-5 9 0 9-7a2 2 0 1 1 0-4 2 2 0 1 1 0 4']
};
let consentId, previousFocus;
const closedConsents = new Set();
/** Keeps the current request in the visible sidebar tab without obscuring stop or the pinned plan. DEVAI-018, DEVAI-072. */
function placeConsent() {
  const panel = document.querySelector('.panel:not([hidden])');
  const card = element('consent');
  if (panel?.id === 'ai') element('pinned-plan').before(card);
  else panel?.prepend(card);
  if (panel && panel.id !== 'ai' && !card.hidden) layout?.showPanelConsent(panel);
  layout?.geometry();
}
/** Displays a host-owned disclosure and gives focus to the neutral title, never an acceptance. DEVAI-018, DEVAI-065. */
function showConsent(m) {
  if (consentId || !m.id || closedConsents.has(m.id) || !Object.hasOwn(consentKinds, m.category)) return;
  const [title, path] = consentKinds[m.category];
  layout?.close();
  previousFocus = document.activeElement;
  consentId = m.id;
  const card = element('consent');
  card.scrollTop = 0;
  card.dataset.kind = m.category;
  element('consent-mark').setAttribute('d', path);
  element('consent-title').textContent = title;
  element('consent-scope').textContent = 'Projet ' + m.project + (m.scope ? ' · ' + m.scope : '');
  element('consent-text').textContent = m.description;
  element('consent-text').scrollTop = 0;
  element('consent-session').hidden = !m.session;
  card.querySelectorAll('button').forEach(button => { button.disabled = false; });
  card.hidden = false;
  placeConsent();
  card.focus({ preventScroll: true });
}
/** Sends only a single opaque reply. Only the extension may confirm or expire the request. DEVAI-018, DEVAI-072. */
function answerConsent(choice) {
  if (!consentId || element('consent-cancel').disabled) return;
  element('consent').querySelectorAll('button').forEach(button => { button.disabled = true; });
  send({ type: 'consentDecision', id: consentId, choice });
}
/** Drops all displayed disclosure text after a correlated response or invalidation. DEVAI-018, DEVAI-158. */
function closeConsent(m) {
  if (!consentId || m.id !== consentId) return;
  const card = element('consent'), restore = card.contains(document.activeElement) || document.activeElement === document.body;
  closedConsents.add(consentId);
  if (closedConsents.size > 64) closedConsents.delete(closedConsents.values().next().value);
  card.hidden = true; consentId = undefined;
  layout?.restorePanelScroll();
  element('consent-text').textContent = ''; element('consent-scope').textContent = '';
  element('status').textContent = m.expired ? 'Demande expirée ou révoquée' : m.confirmed ? 'Choix confirmé' : 'Demande annulée';
  if (restore && previousFocus?.isConnected) previousFocus.focus({ preventScroll: true });
  previousFocus = undefined;
}
for (const key of ['once', 'session', 'cancel', 'close']) element('consent-' + key).addEventListener('click', () => answerConsent(key === 'close' ? 'cancel' : key));
window.addEventListener('keydown', event => {
  if (consentId && event.key === 'Escape') { event.preventDefault(); answerConsent('cancel'); }
});

const sendDescriptions = {
  active: 'Demande en cours',
  thinking: 'Réflexion en cours',
  executing: 'Exécution d’un outil',
  streaming: 'Rédaction de la réponse'
};
/** Reflects only live chat activity without changing the controls or retaining a completed phase. DEVAI-019, DEVAI-077, DEVAI-078. */
function sendPhase(phase) {
  const button = element('send');
  if (!busy) {
    delete button.dataset.phase;
    button.removeAttribute('aria-description');
    return;
  }
  if (activeButton !== button) return;
  const state = Object.hasOwn(sendDescriptions, phase) ? phase : 'active';
  if (button.dataset.phase === state) return;
  button.dataset.phase = state;
  button.setAttribute('aria-description', sendDescriptions[state]);
}

/** Keeps send, mode and stop controls consistent with the actual host task state. Exigences : DEVAI-019, DEVAI-151, DEVAI-180, DEVAI-181. */
function composerState() { document.querySelectorAll('[data-correction-stop]').forEach(button => { button.hidden = !busy; }); document.querySelectorAll('[data-attempts]').forEach(input => { input.disabled = busy; }); element('model-choice').disabled = busy || !allowed || element('model-choice').options.length < 2; for (const option of element('mode').options) option.disabled = option.value !== 'QUESTION' && modelCapabilities.tools === false; if (modelCapabilities.tools === false && element('mode').value !== 'QUESTION') element('mode').value = 'QUESTION'; element('send').disabled = busy || !allowed || !!modelCapabilities.selectionRequired || !element('message').value.trim(); element('stop').hidden = !busy; element('mode').disabled = busy; element('task').disabled = busy; element('attach').disabled = busy; document.querySelectorAll('[data-policy-action]').forEach(button => { button.disabled = busy || !allowed || !documentActions.has(button.dataset.policyAction); }); document.querySelectorAll('[data-scan], [data-remediate], [data-coverage]').forEach(button => { button.disabled = busy || ((button.hasAttribute('data-remediate') || button.hasAttribute('data-coverage')) && !allowed); }); }
/** Submits one draft while retaining its text until the native host acknowledges acceptance. Exigences : DEVAI-063, DEVAI-077. */
function submit() { if (busy || element('send').disabled) return; activeButton = element('send'); busy = true; composerState(); send({ type: 'chat', mode: element('mode').value, task: element('task').value, message: element('message').value, includeActive: element('includeActive').checked }); }
/** Uses one roving tab stop and standard arrow navigation for the five panels. Exigences : DEVAI-013, DEVAI-019. */
function selectTab(button) {
  layout?.history.before();
  returnNotices();
  layout?.restorePanelScroll();
  document.querySelectorAll('.panel').forEach(panel => { panel.hidden = panel.id !== button.dataset.tab; });
  document.querySelectorAll('[data-tab]').forEach(tab => { tab.setAttribute('aria-selected', String(tab === button)); tab.tabIndex = tab === button ? 0 : -1; });
  if (consentId) placeConsent();
  else if (button.dataset.tab === 'ai') revealPlan();
  layout?.geometry();
}
/** Renders measured monthly project consumption independently of the last model response. Exigences : DEVAI-013, DEVAI-075. */
function quota(data, limit) { const used = Number(data?.consumed || 0), reserved = Number(data?.reserved || 0); if (Number.isFinite(limit) && limit > 0) { element('quota').max = limit; element('quota').value = Math.min(limit, used + reserved); element('quota-label').textContent = `${used.toLocaleString('fr-FR')} / ${limit.toLocaleString('fr-FR')}`; element('quota').title = `${reserved} tokens réservés`; } }
/** Shows normalized provider findings as text with explicit revision and pagination. Exigences : DEVAI-088, DEVAI-097. */
function report(m) {
  const source = m.source === 'SONAR' ? 'sonar' : 'xray', data = m.data;
  element(source).textContent = JSON.stringify(data, null, 2); element(`${source}-findings`).replaceChildren();
  const issues = Array.isArray(data.issues) ? data.issues : [];
  const count = data.paging?.total ?? (Array.isArray(data.issues) ? issues.length : undefined);
  element(source + '-summary').textContent = [data.source || m.source,data.freshness,data.status,
    data.fingerprint?.slice(0,12) || data.commit, count == null ? '' : count + ' anomalie(s) signalée(s)'].filter(Boolean).join(' · ');
  for (const finding of issues) {
    const item = node('details','','finding'), title = node('summary');
    const location = [finding.path, finding.line != null ? 'Ligne ' + finding.line : '', finding.component].filter(Boolean).join(' · ');
    title.append(node('strong',[finding.severity,finding.title || finding.message || finding.summary || finding.key].filter(Boolean).join(' · ')));
    if (location) title.append(node('span',location,'hint'));
    item.append(title);
    for (const value of [finding.description, finding.status || finding.state, finding.resolution, finding.key]) {
      if (typeof value === 'string' && value) item.append(node('p',value));
    }
    element(source + '-findings').append(item);
  }
  if (source === 'sonar') element('coverage-measured').textContent = Number.isFinite(data.coverage?.coverage) ? `Couverture Sonar mesurée : ${data.coverage.coverage}%` : 'Couverture non mesurée : configurer le rapport de couverture du projet.';
  if (source === 'sonar' && data.paging) { sonarPage = data.paging.pageIndex || 1; const pages = Math.max(1, Math.ceil(data.paging.total / (data.paging.pageSize || 50))); element('sonar-page').textContent = `Page ${sonarPage} / ${pages}`; element('sonar-previous').disabled = sonarPage <= 1; element('sonar-next').disabled = sonarPage >= pages; }
}
/** Keep the native result intact and present only available typed fields on the first level. DEVAI-018, DEVAI-045. */
function gitResult(data) {
  const box = element('git-result');
  box.hidden = false;
  const title = element('git-summary'), summary = element('git-fields');
  title.textContent = ['Git',Number.isInteger(data?.exitCode) ? 'Code retour ' + data.exitCode : '',
    data?.updated === true ? 'Modification appliquée' : data?.updated === false ? 'Modification non appliquée' : ''].filter(Boolean).join(' · ');
  summary.replaceChildren();
  for (const [label,value] of [['Branche',data?.branch],['Commit',data?.commit],['Document',data?.document]]) {
    if (typeof value === 'string' && value) summary.append(node('dt',label),node('dd',value));
  }
  const output = element('git-output');
  output.textContent = typeof data === 'string' ? data : JSON.stringify(data,null,2);
  const contents = element('git-contents');
  const sections = [['État',data?.status],['Sortie de la commande',data?.output]].filter(([,v]) => typeof v === 'string' && v);
  contents.replaceChildren();
  for (const [label,value] of sections) {
    const details = node('details');
    details.open = true;
    details.append(node('summary',label),node('pre',value));
    contents.append(details);
  }
  output.parentElement.open = !summary.children.length && !sections.length;
}

/** Renders verification separately from declarative model explanations, with accessible status labels. Exigences : DEVAI-090, DEVAI-098. */
function correctionReport(source, data, notification) {
  const host = element(source === 'SONAR' ? 'sonar-correction' : 'xray-correction'); host.hidden = false; host.replaceChildren();
  const title = document.createElement('h3'); title.textContent = 'Rapport de correction';
  const summary = document.createElement('p'); summary.textContent = `${data.validated ? '✓ Compilation et tests validés' : '⚠ Validation incomplète'} · ${data.rounds} tentative(s)`;
  const message = HarnessMessage({ ...notification, message: data.message }) ?? node('p', data.message);
  const branch = document.createElement('p'); branch.className = 'hint'; branch.textContent = `Branche : ${data.branch}`;
  const download = document.createElement('button'); download.textContent = '↓ Télécharger le PDF'; download.addEventListener('click', () => send({ type: 'downloadCorrectionReport', source }));
  host.append(title, summary, message, branch, download);
  const proof = node('dl','','evidence');
  for (const [label,value] of [
    ['Rapport',source],['Date',data.created],['Analyse initiale',data.initialAnalysis],
    ['Empreinte initiale',data.initialFingerprint],['Nouvelle analyse',data.finalAnalysis],['Empreinte finale',data.finalFingerprint]
  ]) {
    if (typeof value === 'string' && value) proof.append(node('dt',label),node('dd',value));
  }
  const provenance = node('details');
  provenance.append(node('summary','Provenance de la correction'),proof);
  host.append(provenance);
  if (data.newFindings?.length) { const warning = document.createElement('p'); warning.textContent = `⚠ ${data.newFindings.length} nouvelle(s) anomalie(s) : ${data.newFindings.map(item => item.message || item.key).join(' · ')}`; host.append(warning); }
  if (data.target !== undefined) { const coverage = document.createElement('p'); coverage.textContent = `Couverture : ${data.before}% → ${data.after ?? 'non mesurée'}% · Objectif : ${data.target}%`; host.append(coverage); }
  for (const item of data.items) {
    const card = document.createElement('article'); card.className = `correction-card ${item.status}`;
    const status = document.createElement('strong'); status.textContent = { corrected: '✓ Corrigé', partial: '◐ Corrigé partiellement', unimplemented: '○ Non implémenté' }[item.status];
    const heading = document.createElement('h4'); heading.textContent = `${/CRITICAL|BLOCKER|HIGH|High/.test(item.severity) ? '▲' : '◆'} ${item.severity} · ${item.title}`;
    const key = document.createElement('p'); key.className = 'hint'; key.textContent = `${item.key} · ${item.path}`;
    const evidence = document.createElement('p'); evidence.textContent = item.description;
    const explanation = document.createElement('p'); explanation.textContent = `Explication de l’assistant IA : ${item.explanation || 'Non fournie pour cette anomalie.'}`;
    const original = document.createElement('details'), label = document.createElement('summary'), raw = document.createElement('pre'); label.textContent = 'Constat du rapport initial'; raw.textContent = JSON.stringify(item.initial, null, 2); original.append(label, raw);
    card.append(status, heading, key, evidence, explanation, original); host.append(card);
  }
  const details = document.createElement('details'), label = document.createElement('summary'), log = document.createElement('pre'); label.textContent = 'Fichiers modifiés et validation'; log.textContent = `${data.files.join('\n')}\n\n${data.validationLog}`; details.append(label, log); host.append(details);
  selectTab(element(source === 'SONAR' ? 'tab-quality' : 'tab-security'));
}
document.querySelectorAll('[data-scan], [data-remediate], [data-coverage], [data-git], [data-policy-action]').forEach(button => button.addEventListener('click', () => { if (!busy) activeButton = button; }));
element('increase-coverage').addEventListener('click', () => { const input = element('coverage-target'); if (input.reportValidity() && input.value.trim() && element('sonar-attempts').reportValidity()) send({ type: 'coverage', target: Number(input.value), attempts: Number(element('sonar-attempts').value) }); });
document.querySelectorAll('[data-tab]').forEach(button => { button.addEventListener('click', () => selectTab(button)); button.addEventListener('keydown', event => { const tabs = [...document.querySelectorAll('[data-tab]')]; let index = tabs.indexOf(button); if (['ArrowRight','ArrowDown'].includes(event.key)) index = (index + 1) % tabs.length; else if (['ArrowLeft','ArrowUp'].includes(event.key)) index = (index + tabs.length - 1) % tabs.length; else if (event.key === 'Home') index = 0; else if (event.key === 'End') index = tabs.length - 1; else return; event.preventDefault(); selectTab(tabs[index]); tabs[index].focus(); }); });
document.querySelectorAll('[data-suggestion]').forEach(button => button.addEventListener('click', () => { element('message').value = button.dataset.suggestion; layout?.resizeDraft(); element('message').focus(); composerState(); }));
document.querySelectorAll('[data-action]').forEach(button => button.addEventListener('click', () => send({ type: button.dataset.action })));
document.querySelectorAll('[data-git]').forEach(button => button.addEventListener('click', () => send({ type: 'git', action: button.dataset.git })));
document.querySelectorAll('[data-scan]').forEach(button => button.addEventListener('click', () => send({ type: 'scan', source: button.dataset.scan })));
document.querySelectorAll('[data-report]').forEach(button => button.addEventListener('click', () => send({ type: 'report', source: button.dataset.report })));
document.querySelectorAll('[data-remediate]').forEach(button => button.addEventListener('click', () => { const input = element(button.dataset.remediate === 'SONAR' ? 'sonar-attempts' : 'xray-attempts'); if (input.reportValidity() && input.value.trim()) send({ type: 'remediate', source: button.dataset.remediate, attempts: Number(input.value) }); }));
element('create').addEventListener('click', () => send({ type: 'starter', stack: element('stack').value, name: element('name').value }));
element('revoke-all').addEventListener('click', () => send({ type: 'revokeAccess', id: 'all' }));
element('send').addEventListener('click', submit);
element('message').addEventListener('input', () => { composerState(); });
element('includeActive').addEventListener('change', contextStatus);
element('model-choice').addEventListener('change', () => { layout?.model(); const alias = element('model-choice').value; if (alias) send({ type: 'selectModel', modelAlias: alias }); });
element('message').addEventListener('keydown', event => { if (event.key === 'Enter' && !event.shiftKey && !event.isComposing) { event.preventDefault(); submit(); } });
element('sonar-previous').addEventListener('click', () => send({ type: 'report', source: 'SONAR', page: sonarPage - 1 }));
element('sonar-next').addEventListener('click', () => send({ type: 'report', source: 'SONAR', page: sonarPage + 1 }));
const layout = typeof createWorkspace === 'function' ? createWorkspace() : undefined;
window.addEventListener('message', event => {
  const m = event.data;
  layout?.history.before();
  switch (m.type) {
    case 'activeFile': layout?.activeFile(m.available); break;
    case 'context': element('project-name').textContent = `Projet : ${m.name || 'Aucun'}`; element('context').textContent = `${m.branch || 'Sans branche'} · ${(m.stacks || []).join(' / ') || 'Stack à détecter'}`; element('context-chips').replaceChildren(); for (const stack of m.stacks || []) { const chip = document.createElement('span'); chip.className = 'chip'; chip.textContent = stack; element('context-chips').append(chip); } layout?.context(m); layout?.files(selectedPaths.length); break;
    case 'capabilities': allowed = !!m.rule?.aiEnabled; modelCapabilities = m; renderModels(m); documentActions = new Set(m.rule?.allowedActions || []); element('capabilities').textContent = allowed ? 'IA autorisée' : 'IA indisponible'; element('capabilities').classList.toggle('neutral', !allowed); element('connection').textContent = m.projectId ? 'Connecté' : 'Non connecté'; element('connection').classList.toggle('neutral', !m.projectId); element('connection-detail').textContent = m.reason || `Politique ${m.policyVersion} · ${m.rule?.modelAlias || 'Aucun modèle'}`; element('model-identity').textContent = allowed ? modelLabel(m, 'Modèle non communiqué') : 'Modèle non disponible'; element('model-identity').title = allowed ? 'Modèle sélectionné par la politique du projet' : ''; element('model-identity').classList.toggle('neutral', !allowed || !m.provider || !m.model); contextStatus(); quota(m.usage, m.rule?.monthlyTokenQuota); composerState(); layout?.capabilities(m); break;
    case 'busy': busy = m.value; composerState();
      if (busy && m.send) activeButton = element('send');
      if (busy && activeButton) activeButton.setAttribute('aria-busy', 'true');
      if (!busy) { activeButton?.removeAttribute('aria-busy'); activeButton = undefined; }
      sendPhase('active'); break;
    case 'sendPhase':
      if (busy && m.runId === planRun) sendPhase(m.phase);
      break;
    case 'remediation': element('mode').value = m.mode; element('task').value = m.task; selectTab(element('tab-ai')); composerState(); break;
    case 'accepted': if (element('message').value === m.text) element('message').value = ''; layout?.resizeDraft(); composerState(); break;
    case 'attachments': selectedPaths = m.paths; layout?.files(selectedPaths.length); contextStatus(); element('attachments').replaceChildren(); for (const path of m.paths) { const chip = document.createElement('button'); chip.className = 'chip'; chip.textContent = `${path} ×`; chip.setAttribute('aria-label', `Retirer ${path}`); chip.addEventListener('click', () => send({ type: 'detach', path })); element('attachments').append(chip); } break;
    case 'quota': quota(m.usage, m.limit); break;
    case 'status': {
      const current = HarnessMessage(m);
      if (current) element('status').replaceChildren(current);
      else element('status').textContent = m.message;
      break;
    }
    case 'harness':
    case 'error':
    case 'info':
      internalEntry(m, true);
      if (m.source !== 'HARNESS') element('status').textContent = m.type === 'error' || busy ? m.message : 'Opération terminée ; consulter le résultat';
      break;
    case 'sessionSnapshot': restoreTimeline(m); break;
    case 'mission': missionState(m.run, m.mission); break;
    case 'clearChat':
      returnNotices(); snapshotRevision = -1; displayedNotices.clear();
      element('conversation').replaceChildren(); layout?.history.reset(); layout?.restoreDraft(); unpinPlan(); execution = undefined; planClosed = false;
      activities.clear(); archived.clear(); streamEntry = undefined; planRun = undefined; planRevision = -1; break;
    case 'planRun': planStarted(m); break;
    case 'chat': {
      if (m.role === 'system' || (!m.role && m.source === 'HARNESS')) { internalEntry(m, true); break; }
      const current = m.role === 'assistant' && streamEntry ? streamEntry : entry(m.role, m.text, m);
      if (m.role === 'assistant') current.update(m.text, m);
      streamEntry = undefined;
      if (m.role === 'assistant' && allowed) { element('model-identity').textContent = modelLabel(m, 'Modèle non communiqué'); element('model-identity').title = 'Modèle utilisé pour la dernière réponse'; element('model-identity').classList.toggle('neutral', !m.provider || !m.model); }
      break;
    }
    case 'progress':
      if (m.runId !== planRun) break;
      streamEntry ??= entry('assistant', m.text, m);
      streamEntry.update(m.text, { ...m, streaming: true }); break;
    case 'tasks': {
      const selected = element('task').value; element('task').replaceChildren();
      for (const task of m.tasks || []) { const option = document.createElement('option'); option.value = task.id; option.textContent = task.label; element('task').append(option); }
      if ([...element('task').options].some(option => option.value === selected)) element('task').value = selected;
      break;
    }
    case 'tool': case 'toolResult': toolActivity(m); break;
    case 'plan': planPanel(m); break;
    case 'access': {
      const list = element('grant-list');
      list.replaceChildren();
      for (const item of m.items) {
        const row = node('div', '', 'grant-row');
        const revoke = node('button', 'Révoquer');
        revoke.setAttribute('aria-label', 'Révoquer · ' + item.label);
        revoke.addEventListener('click', () => send({ type: 'revokeAccess', id: item.id }));
        row.append(node('span', item.label), revoke);
        list.append(row);
      }
      if (!m.items.length) list.append(node('span', 'Aucun accord de session actif'));
      element('revoke-all').disabled = !m.items.length;
      break;
    }
    case 'consent': showConsent(m); break;
    case 'consentClosed': closeConsent(m); break;
    case 'approvalWait':
      element('status').textContent = m.value ? 'En attente de votre autorisation' : 'Traitement de la décision';
      break;
    case 'process': element('status').textContent = m.running ? `Commande en cours… ${m.output.slice(-150)}` : `Commande terminée : code ${m.exitCode}`; if (!m.running && !m.hasActivity) entry('tool', `Code retour : ${m.exitCode}\n${m.output}`); break;
    case 'usage': element('usage').textContent = Number.isInteger(m.prompt_tokens) ? `${m.prompt_tokens} tokens d'entrée · ${m.completion_tokens} de sortie · ${m.total_tokens} au total` : 'Consommation en attente de mesure'; break;
    case 'provenance': element('provenance').textContent = `Recommandations ${m.origin} · empreinte ${String(m.hash).slice(0, 12)}`; break;
    case 'report': report(m); break;
    case 'correctionSettings': document.querySelectorAll('[data-attempts]').forEach(input => { input.value = String(m.maxAttempts); }); break;
    case 'correctionReport': correctionReport(m.source, m.data, m.notification); break;
    case 'clearCorrections': for (const id of ['sonar-correction', 'xray-correction']) { element(id).replaceChildren(); element(id).hidden = true; } break;
    case 'git': gitResult(m.data); break;
  }
});
```

### demo.mjs

<!-- ASSET demo.mjs -->
```mjs
// Hors production uniquement. Node 24, dans le répertoire temporaire des extraits.
import fs from 'node:fs';
import {stripTypeScriptTypes} from 'node:module';
import {randomBytes} from 'node:crypto';
const code = stripTypeScriptTypes(fs.readFileSync('presentation.ts','utf8'));
const {renderView}=await import('data:text/javascript;base64,'+Buffer.from(code).toString('base64'));
const nonce=randomBytes(18).toString('hex');
const tag=s=>'<script nonce="'+nonce+'">'+s+'</script>';
function mock(){
  let state={};
  window.acquireVsCodeApi=()=>({getState:()=>state,setState:v=>state=v,postMessage:m=>{
    if(m.type==='consentDecision') fire({type:'consentClosed',id:m.id,confirmed:m.choice!=='cancel'});
    if(m.type==='stop') stopDemo();
  }});
  window.fire=data=>window.dispatchEvent(new MessageEvent('message',{data}));
}
function fixture(){
  const q=new URLSearchParams(location.search);
  const phase=q.get('phase')||'active', run='demo',execution='test';
  document.getElementById('tab-ai').click();
  fire({type:'context',name:'Projet local',branch:'test',stacks:['Java']});
  fire({type:'capabilities',projectId:'test',rule:{aiEnabled:true},modelAlias:'local',provider:'IA',model:'Modèle local',policyVersion:'test'});
  fire({type:'planRun',run,execution});
  for(let i=0;i<Math.min(200,Number(q.get('long')||0));i++) fire({type:'chat',role:'user',text:'Question '+i});
  fire({type:'chat',role:'user',text:'Peux-tu vérifier les imports ?'});
  fire({type:'chat',role:'assistant',text:'Je commence par le module principal.',provider:'IA',model:'Modèle local'});
  document.getElementById('mode').value='AGENT';
  document.getElementById('message').value='Vérifie les imports du module.';
  document.getElementById('message').dispatchEvent(new Event('input'));
  window.stopDemo=()=>{fire({type:'consentClosed',id:'local'});fire({type:'busy',value:false});fire({type:'status',message:'Prêt'});};
  if(phase==='idle')return stopDemo();
  fire({type:'busy',value:true,send:true});
  fire({type:'sendPhase',runId:run,phase});
  if(q.has('plan'))fire({type:'plan',run,execution,revision:1,done:1,percent:33,steps:['COMPLETED','IN_PROGRESS','PENDING'].map((status,i)=>({status,id:String(i),title:['Identifier le module','Lire les imports','Vérifier le résultat'][i]}))});
  if(q.get('kind')!=='none')fire({type:'consent',id:'local',category:q.get('kind')||'read',project:'test',scope:'module',session:!q.has('once'),description:'Démonstration locale. Vérifiez le périmètre de la demande. Aucune opération réelle ne sera exécutée.'});
  fire({type:'status',source:'HARNESS',category:'PROCESSING',message:'Traitement en cours…'});
  if(q.has('wait'))fire({type:'approvalWait',value:true});
}
let html=renderView('view.js','style.css',nonce,"'self'",'ODS Company','test');
const theme=':root{--vscode-panel-border:#303236;--vscode-descriptionForeground:#9b9ba0;--vscode-editor-background:#121314;--vscode-button-secondaryBackground:#242526;--vscode-sideBar-background:#1b1b1b;--vscode-foreground:#ccc;--vscode-input-background:#1b1b1b;--vscode-button-background:#176bc4;--vscode-textLink-foreground:#74a9fc;--vscode-font-family:"Segoe UI",sans-serif}';
fs.writeFileSync('theme.css',theme,{flag:'wx'});
html=html.replace('</head>','<link rel="stylesheet" href="theme.css"></head>').replace('<body>','<body class="vscode-dark">'+tag('('+mock.toString()+')()')).replace('</body>',tag('('+fixture.toString()+')()')+'</body>');
if(!fs.existsSync('generated/marked.js'))html=html.replace(/<script [^>]+src="generated\/marked.js"><\/script>/,'');
fs.writeFileSync('demo.html',html,{flag:'wx'});
```
