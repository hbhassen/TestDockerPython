Correction du pilote E2E de test_automatique

Le rapport de campagne indique que les scénarios E2E_REAL_GLM restent NOT_EXERCISED en raison de l'absence ou de l'indisponibilité d'un pilote UI CDP/WebSocket opérationnel pour la WebView de l'extension.

Cette limitation doit être corrigée dans l'application Python indépendante "test_automatique".

Mission

Implémente réellement le mécanisme de pilotage automatique de VS Code et de la WebView d'ODS-Entreprise afin de rendre exécutables les scénarios E2E déjà définis.

Ne te limite pas à documenter cette limitation.

Exigences techniques

1. Analyse le mécanisme de lancement de VS Code actuellement implémenté.
2. Réutilise le profil VS Code TEST indépendant en thème clair.
3. Lance l'instance de test avec un port de débogage distant dédié, accessible uniquement localement.
4. Implémente la connexion Python à cette instance via Playwright et CDP.
5. Découvre les cibles CDP, les contextes Electron, les frames et les WebViews réellement disponibles.
6. Identifie précisément la WebView d'ODS-Entreprise.
7. Gère sa création, son rechargement, sa disparition et sa reconnexion.
8. Implémente des sélecteurs robustes fondés sur le DOM réellement observé.
9. Utilise des attentes conditionnelles plutôt que des temporisations fixes systématiques.
10. Si CDP ne permet pas de piloter certains contrôles, qualifie une solution complémentaire compatible, notamment Pywinauto ou l'automatisation d'accessibilité Windows.

Fonctionnalités obligatoires du pilote

Le pilote doit permettre automatiquement de :

- Activer l'extension.
- Naviguer entre tous les onglets.
- Sélectionner GLM.
- Sélectionner les modes QUESTION, MODIFICATION et AGENT.
- Saisir et envoyer des prompts.
- Remplir les formulaires Starter.
- Déclencher les scans Sonar et Xray.
- Sélectionner les anomalies et vulnérabilités.
- Déclencher les remédiations.
- Piloter les fonctionnalités Git.
- Observer le streaming et le plan d'exécution.
- Accepter ou refuser les autorisations prévues par les scénarios.
- Piloter la revue des modifications.
- Arrêter, annuler et reprendre les traitements.
- Détecter les états terminaux et les erreurs.
- Collecter les captures d'écran et les journaux associés.

Qualification progressive

Avant de relancer la campagne complète, démontre successivement :

- UI-SMOKE-01 : lancement réel de VS Code TEST.
- UI-SMOKE-02 : installation et activation du VSIX DEBUG.
- UI-SMOKE-03 : connexion CDP.
- UI-SMOKE-04 : découverte effective de la WebView.
- UI-SMOKE-05 : navigation automatique entre les onglets.
- UI-SMOKE-06 : sélection réelle de GLM.
- UI-SMOKE-07 : saisie et envoi automatique d'un prompt.
- UI-SMOKE-08 : réception et observation du streaming.
- UI-SMOKE-09 : détection de la fin du traitement.
- UI-SMOKE-10 : interaction avec une proposition de modification.
- UI-SMOKE-11 : reconnexion après rechargement de la WebView.
- UI-SMOKE-12 : collecte des preuves et restauration du projet.

Après réussite de ces vérifications, connecte le pilote à l'intégralité des scénarios E2E_REAL_GLM existants et exécute la campagne autorisée.

Contraintes impératives

- Ne modifier aucun fichier source du harnais.
- Ne pas remplacer le VSIX réel par une WebView simulée.
- Ne pas remplacer GLM par un mock dans la campagne réelle.
- Ne pas contourner les autorisations.
- Ne pas utiliser les API internes comme substitut systématique au pilotage graphique.
- Ne pas modifier le VS Code habituel du développeur.
- Ne pas supprimer les scénarios non exécutés.
- Préserver la restauration des projets et la suppression des branches créées par les tests.
- Conserver les logs de l'extension et des tests dans le dossier de campagne non suivi par Git.
- Préserver l'intégralité du plan de qualification des Phases 1 et 2 et de C01.
- Tester le harnais et non les capacités intellectuelles de GLM.

Conditions de terminaison

La simple implémentation d'une classe de pilotage ne constitue pas une réussite.

Le pilote doit être effectivement utilisé par les scénarios existants.

Produis les preuves de connexion, les captures d'écran, les interactions réalisées, les résultats des tests et les erreurs rencontrées.

Aucun scénario ne doit rester NOT_EXERCISED uniquement parce que son pilote UI n'a pas été implémenté.

Si une restriction technique réelle empêche encore une interaction, documente précisément la cause, les solutions essayées et les preuves disponibles.

Travaille par micro-lots, conserve des checkpoints durables et reprends après interruption sans recommencer les travaux déjà validés.

Commence immédiatement l'implémentation réelle et la qualification du pilote.