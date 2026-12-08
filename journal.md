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


