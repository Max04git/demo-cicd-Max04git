## TP 07

| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | 13:59      |  1 minute     | —           |
| 1er run | 13:59      |  21 s     |  https://github.com/Max04git/demo-cicd-Max04git/actions/runs/48065232972/job/147473435221           |
| 2e run  | 14:10      |  28s     |  https://github.com/Max04git/demo-cicd-Max04git/actions/runs/48065232972/job/147480211226           |


Question 5
Cache Maven 
Run 1 : maven cache is not found
Run 2 : Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f


Question 6
Erreur version Java
``` 
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
Error: Process completed with exit code 1.
```
La seule branch qui compile est la build(25)


Question 9 
Artifact version
```json
{
  "version": "0.1.0-SNAPSHOT"
}
```

Question 10
Path inexistant
`Warning: No files were found with the provided path: target/mdr/demo-cicd-*.jar. No artifacts will be uploaded.`
Le run est encore succes mais aucun artifact présent.


## TP 08

Question 1
Identification des 3 temps

**parse_reads_the_three_numbers** 
Préparé : version 1.4.2
Exécuté : Version.parse("1.4.2")
Vérifié : découpage des 3 chiffres de version 

**next_minor_resets_the_patch**
Préparé : version 1.4.2
Exécuté : Version.parse("1.4.2").nextMinor()
Vérifié : prochain patch

**compare_is_numeric**
Préparé : versions 1.10.0 et 1.9.0
Exécuté : Version.parse("1.10.0").compareTo(Version.parse("1.9.0"))
Vérifié : comparaison de nombre et non text

**parse_rejects_garbage**
Préparé : version 1.4
Exécuté : Version.parse("1.4")
Vérifié : format des dates


| Moment  | Tests | Couverture `Version` | Couverture `App` |
| ------- | ----- | -------------------- | ---------------- |
| étape 2 | 4      | 72 %                     | 0 %                 |
| étape 6 | 6      | 77 %                     | 0 %                 |
| étape 8 | 8      | 88 %                     | 0 %                 |



Question 7
Plugin JaCoCo
Prédiction: La couverture est inférieur à 80% donc il y aura une validation des tests failed
Résultat : 7 tests passent, mais JaCoCo bloque le build avec 77 % de couverture.
`Coverage checks have not been met`

Question 12
SpotBugs
[ERROR] Medium: Comparison of String parameter using == or != in org.sebsy.cicd.App.spotbugsExercise(String) [org.sebsy.cicd.App] At App.java:[line 57] ES_COMPARING_PARAMETER_STRING_WITH_EQ
Lien du run : https://github.com/Max04git/demo-cicd-Max04git/actions/runs/48279392942?pr=4

Question 18
Ruleset
Prédiction, le bouton de merge devrait pas être cliquable, et le message devrait être test fail
Résultat:
All checks have failed
et le bouton merge n'est pas cliquable

## TP 09

| Mesure                                        | Valeur |
| --------------------------------------------- | ------ |
| taille de `demo-cicd:local` (étape 3)         | 443MB       |
| taille de `maven:3.9-eclipse-temurin-25`      | 689MB       |
| contexte avant `.dockerignore` (étape 5)      | 613B       |
| contexte après `.dockerignore`                | 7.24kB       |
| premier build en CI (étape 7)                 | 1m 17s       |
| second build en CI                            | 29s       |
| visibilité du paquet à sa création (étape 12) | Public       |


Question 4
Instruction cached
Prédiction modification app.java : c'est la ligne `COPY --from=build /app/target/demo-cicd-*.jar app.jar`
Résultat : #11 [build 5/6] COPY src ./src
Prédiction modification pom.xml : c'est la ligne `COPY pom.xml .`
Résultat : #9 [build 3/6] COPY pom.xml .

Question 9:
```
curl: (22) The requested URL returned error: 503
Error: /health KO
Error: Process completed with exit code 1.
```

Question 11:
Les tags présents:
 - `main`
 - `sha`
Le main designera une autre image lors du prochain merge sur main.

# TP 10

Question 1
Trouver SHA:
```
a9c7b0f06e461e9d4b4d1711f154ee024b8d7ab8 refs/tags/v0.36.0
ed142fd0673e97e23eac54620cfb913e5ce36c25 refs/tags/v0.36.0^{}
 ```

Le commit à utiliser est ed142fd0673e97e23eac54620cfb913e5ce36c25.

Question 2
La CVE la plus grave:
Vulnerability : CVE-2021-44228
Library : org.apache.logging.log4j:log4j-core (app.jar)
Severity : CRITICAL
Status : fixed
Installed Version : 2.14.1     
Fixed Version : 2.15.0, 2.3.1, 2.12.2

Nombre de vulnérabilité total:
Total: 3 (HIGH: 1, CRITICAL: 2)

Question 5
CVE corrigé:
Prédiction: je pense que le scan passera au vert car j'ai mis une des dernière version. Sauf si il y a d'autres vulnérabilités.
Résultat : Total: 3 (HIGH: 3, CRITICAL: 0). Elles concernent le système de l'image (libc-bin, libc6, locales) `CVE-2026-136270`

Question 10
Action SHA
Chaque action tierce porte un SHA hors actions/* et github/*

Question 13
Ligne purl de log4j-core : `pkg:maven/org.apache.logging.log4j/log4j-core@2.25.6?type=jar`
Nombre de composants : 2 (log4j-core, log4j-api)
JUnit est écarté du pom.xml car il est déclaré dans `<scope>test</scope>`.
