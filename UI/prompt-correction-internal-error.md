# Prompt de correction INTERNAL_ERROR — ODS Company

```text
Corrige durablement l’incident INTERNAL_ERROR dans ODS Company.

Analyse le code actuel et les tests avant toute modification.
Les numéros de ligne fournis sont indicatifs.
Les chemins utilisent une nomenclature anonymisée.
Adapte-les aux chemins réels du dépôt sans renommer les packages.

1. CORRIGER LA CAUSE RACINE

Fichier concerné
ods-gateway/src/main/java/fr/company/ext/data/Store.java

Méthode registerRead().

Rechercher les conversions directes suivantes

(Long) row.get("range_start")
(Long) row.get("range_end")

SQLite JDBC peut retourner Integer ou Long selon la valeur.

Utiliser une conversion numérique sûre, en conservant SQL NULL
comme null et en refusant explicitement les types inattendus.

Exemple de principe

private static Long nullableLong(Object value) {
    if (value == null) {
        return null;
    }
    if (value instanceof Integer || value instanceof Long) {
        return ((Number) value).longValue();
    }
    throw new IllegalStateException(
        "Unexpected numeric type: " + value.getClass().getName()
    );
}

Adapter cette conversion aux types réellement supportés par
les pilotes utilisés dans le projet.

Préserver la comparaison des plages et la déduplication des
références de lecture.

2. AUDITER LES CONVERSIONS SIMILAIRES

Rechercher dans le code Java les casts directs de résultats JDBC,
queryForList et Map<String, Object> vers Long ou Integer.

Corriger les occurrences réellement exposées au même défaut.
Utiliser des RowMapper typés lorsque cela améliore la fiabilité.
Avec getLong(), utiliser immédiatement wasNull() pour conserver
la distinction entre SQL NULL et zéro.

3. SÉCURISER L’IDEMPOTENCE

Dans AiService.toolResult(), examiner l’ordre entre

- validation du callId et de son propriétaire ;
- calcul et comparaison de l’empreinte du résultat ;
- contrôle d’un résultat déjà reçu ;
- withReadRef() et registerRead() ;
- persistance et reprise de l’agent.

Une soumission identique déjà acceptée doit retourner le résultat
d’acceptation existant sans réexécuter registerRead().

Une soumission avec le même callId et un contenu différent doit
respecter le contrat de conflit existant.

Préserver les verrous, les transactions et les garanties de
concurrence.

Vérifier les états après une erreur de persistance.

4. ÉVITER LES DISCUSSIONS BLOQUÉES

Analyser le comportement lors d’un échec de création de readRef.

Préserver les garanties de preuve de lecture et les contrôles
de changes_propose.

Ne jamais fabriquer une référence de lecture.

Prévoir une erreur exploitable et une récupération cohérente.

Ne pas activer de retry automatique aveugle sur INTERNAL_ERROR
ou sur une opération dont l’effet est incertain.

Conserver les détails techniques dans les journaux autorisés,
sans exposer de secrets ni de contenu sensible.

5. TESTS DE NON-RÉGRESSION OBLIGATOIRES

Ajouter des tests avec une vraie base SQLite et le pilote du projet.

Couvrir

- première lecture partielle ;
- répétition de la même lecture partielle ;
- lecture complète après lecture partielle ;
- lecture partielle après lecture complète ;
- répétition d’une lecture complète ;
- plages nulles et valeurs zéro ;
- valeurs dépassant Integer.MAX_VALUE si autorisées ;
- fichier modifié avec nouveau SHA-256 ;
- référence existante provenant d’une conversation précédente ;
- soumission identique d’un tool-result déjà accepté ;
- soumission conflictuelle avec le même callId ;
- échec du registre et comportement de récupération ;
- absence de régression des contrôles de lecture avant modification.

Vérifier les références retournées et les états persistés.

6. VALIDATION

Exécuter les tests ciblés puis les tests pertinents du gateway.

Exécuter la compilation de l’extension si du TypeScript est modifié.

Respecter les versions Java, Maven et Node déclarées dans le dépôt
ainsi que les dépôts de dépendances autorisés par l’entreprise.

Ne pas modifier les migrations SQL déjà appliquées.

Ne pas supprimer gateway.db ou read_registry.

Ne pas désactiver la gouvernance, l’idempotence ou les contrôles
de sécurité pour contourner l’incident.

7. LIVRABLE FINAL

Effectuer les modifications directement dans le dépôt.

Fournir un rapport indiquant

- cause racine confirmée ;
- fichiers modifiés ;
- corrections réalisées ;
- tests exécutés et résultats ;
- risques résiduels ;
- procédure de reprise d’une discussion déjà bloquée.

Si un test ne peut pas être exécuté, préciser la raison exacte.

Préserver toutes les fonctionnalités existantes d’ODS Company.
```

Ce prompt utilise Company uniquement pour anonymiser les noms.
Il ne demande aucun renommage dans le dépôt de l’entreprise.
