
### Rapports d'analyse Todos et Todolist via Lighthouse

[Rapport d'analyse Lighthouse de notre application](https://vaaaaalentin.github.io/OC-projet-8/docs/lighthouse_reports/todos_desktop.html)

[Rapport d'analyse Lighthouse de Todolist](https://vaaaaalentin.github.io/OC-projet-8/docs/lighthouse_reports/todolistme_desktop.html)

### Analyse via l'outil *Réseau* de *Firefox*

| Donnée | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Nombre de requêtes |13|13|13|13|13|
| Poids total |64.40Ko|64.40Ko|64.40Ko|64.40Ko|64.40Ko|
| Poids transféré |34.91Ko|34.98Ko|34.99Ko|34.99Ko|34.99Ko|
| Temps chargement DOM |378ms|288ms|733ms|228ms|191ms|
| Temps total chargement |1.03s|438ms|1.11s|424ms|327ms|
| | | |
| Nombre d'images |0|0|0|0|0|
| Nombre de scripts |10|10|10|10|10|

### Todolist

| Donnée | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Nombre de requêtes |93|86|86|86|88|
| Poids total |3.06Mo|2.98Mo|2.98Mo|2.98Mo|2.98Mo|
| Poids transféré |1.20Mo|1.17Mo|1.17Mo|1.17Mo|1.17Mo|
| Temps chargement DOM |1.65s|1.25s|1.16s|1.40s|1.22s|
| Temps total chargement |4.92s|7.51s|6.83s|4.91s|5.78s|
| | | |
| Nombre d'images |33|32|32|32|34|
| Nombre de scripts |37|37|37|37|37|

## Comparaison
### Todos
#### +

 - Aucune images
 - Peu de scripts

#### -

 - Peu de fonctionnalités 
 - Pas responsive

### Todolist
#### +

 - Plus de fonctionnalités que notre application (rappels, tri, compte, ...)

#### -

 - Beaucoup d'images
 - Plus de scripts
 - Présence de pubs
 - Pas responsive

## Conclusion

Notre application est plus rapide que Todolist. En effet, Todolist comprend plus de fonctionnalités que notre application ce qui implique le chargement de plus de ressources (scripts et images) et charge un DOM plus complexe. De plus l'application propose des pubs, ce qui ralenti encore le chargement de l'application.

Les performances des 2 applications pourraient êtres améliorées:
 - Minifier et mettre en cache les scripts qui ne le sont pas
 - Mettre en cache les images qui ne le sont pas et les mettre dans un format plus léger comme .webp