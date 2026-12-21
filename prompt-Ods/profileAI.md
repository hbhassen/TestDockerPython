Oui. Pour éviter qu’il confonde le JDK d’ODS avec celui du projet ouvert, je recommande ces ajouts ciblés. Je ne les ai pas appliqués.
Les passages concernés sont [DEVAI-005/006 (line 64)](dev-ai-organisation/specification.md:64), [DEVAI-155/162 (line 1732)](dev-ai-organisation/specification.md:1732), [le prompt global](dev-ai-organisation/prompt-content/system/global.md) et [le profil Java](dev-ai-organisation/prompt-content/stacks/java.md).
1. Clarifier la portée de DEVAI-005 et DEVAI-006
À ajouter à DEVAI-005 :
La cible Java 21 de cette exigence s'applique exclusivement aux modules ODS
(moteur et gateway) et au starter Java standard généré par ODS selon DEVAI-048.
Elle ne doit jamais être appliquée automatiquement à un projet utilisateur
existant. L'agent ne doit pas abaisser la version Java d'un projet, modifier
son pom.xml ni ajouter des options Maven ciblant Java 21 au seul motif que
le moteur ODS utilise Java 21.
À ajouter à DEVAI-006 :
Le paramètre ods.javaPath sélectionne Java pour démarrer les composants ODS
uniquement. Il ne sélectionne pas le JDK d'un build lancé dans le workspace.
Les builds du projet utilisent les outils et l'environnement visibles par
l'extension VS Code, ainsi que la configuration propre du projet.
2. Préciser DEVAI-155 sur le choix des outils de build
À ajouter à DEVAI-155 :
Pour un build du workspace, l'agent doit utiliser l'exécutable installé sur la
machine de l'extension lorsque l'utilisateur le demande explicitement. Sinon,
il suit le wrapper fourni par le projet, s'il existe, puis les outils résolus
depuis PATH dans l'environnement de l'extension.

Pour Maven, l'agent vérifie le JDK réellement utilisé par Maven avec
mvn -version, dans le même workspace et le même environnement que le build.
Il transmet JAVA_HOME et PATH de l'environnement de l'extension sans les
remplacer par ods.javaPath. Les toolchains explicitement configurées par le
projet sont prises en compte et tout conflit est signalé.

L'agent ne doit pas ajouter d'option Maven fixant Java 21 (par exemple
-Djava.version=21 ou -Dmaven.compiler.release=21), ni modifier la configuration
du projet pour contourner un échec. Si le JDK demandé n'est pas sélectionné,
il diagnostique la résolution de l'outil et s'arrête sans altérer les fichiers.
Cela donne priorité à une demande explicite comme « utilise Maven installé et JDK 25 ». Sans demande particulière, le wrapper du projet peut rester le choix par défaut. Une permission native d’exécution peut encore être requise par l’extension, mais elle doit concerner la commande de build, pas une modification du POM.
3. Empêcher DEVAI-162 d’imposer Java 21 aux projets existants
Je remplacerais la phrase « Le profil Java impose Maven » par :
Le profil Java fournit les règles Java et Maven applicables aux composants
nouveaux concernés. Pour un projet existant, l'agent respecte le build tool,
la version Java et les toolchains déclarés par le projet ou explicitement
demandés par l'utilisateur. Le profil Java ne doit pas modifier ces versions
pour les aligner sur le runtime ODS. En cas de conflit avec une règle
organisationnelle signée, l'agent le signale avant toute modification.
4. Ajouter une règle au prompt global
Dans prompt-content/system/global.md, ajouter :
Lors d'un build d'un projet existant, utiliser les outils installés et
l'environnement visibles par l'extension VS Code. Distinguer le runtime
d'ODS de celui du projet. Inspecter les fichiers de build et respecter leurs
versions. Une demande explicite de l'utilisateur concernant un outil ou un
JDK prévaut sur les valeurs par défaut d'ODS, sous réserve d'une politique
organisationnelle explicite. Ne jamais modifier un fichier de build ni ajouter
une option de version pour faire correspondre le projet au runtime d'ODS.
Avant le build, vérifier et annoncer la commande, Maven et le JDK effectifs.
5. Remplacer la première règle du profil Java
Dans prompt-content/stacks/java.md, remplacer la première phrase par :
Java 21 s'applique aux composants internes d'ODS et au starter standard Java
généré par ODS. Pour un workspace Java existant, préserver la version déclarée
dans le projet et utiliser le JDK configuré par son environnement ou ses
toolchains. Si l'utilisateur demande explicitement le Maven et le JDK installés
sur la machine, les utiliser depuis l'environnement de l'extension. Ne jamais
ajouter une option Maven Java 21 ni abaisser java.version pour satisfaire
DEVAI-005.
6. Ajouter un critère de recette
Le test de conformité le plus utile serait :
Avec Java 21 utilisé par le moteur ODS, mais JAVA_HOME et PATH du processus
d'extension pointant vers JDK 25, ouvrir un projet Maven dont pom.xml déclare
java.version=25. À la demande « exécuter mvn clean install avec le JDK 25
installé », l'agent vérifie que Maven utilise JDK 25, lance la commande sans
argument ramenant la cible à 21 et conserve le pom.xml inchangé. Si Maven
n'utilise pas le JDK demandé, l'agent signale le conflit sans modifier le
projet.
Le prompt rend la règle claire pour l’agent, mais le critère de recette est nécessaire pour vérifier qu’elle est réellement respectée.
