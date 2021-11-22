
### Rapports d'analyse Todos et Todolist via Lighthouse

[Rapport d'analyse Lighthouse de notre application](https://vaaaaalentin.github.io/OC-projet-8/docs/lighthouse_reports/todos_desktop.html){:target="_blank"}

[Rapport d'analyse Lighthouse de Todolist](https://vaaaaalentin.github.io/OC-projet-8/docs/lighthouse_reports/todolistme_desktop.html){:target="_blank"}

### Analyse via l'outil *Réseau* de *Firefox*

| Donnée | Todos | Todolist |
| --- | --- | --- |
| Nombre de requêtes |13|93|
| Poids total |64.40Ko|3.06Mo|
| Poids transféré |34.91Ko|1.20Mo|
| Temps chargement DOM |378ms|1.65s|
| Temps total chargement |1.03s|4.92s|
| | | |
| Nombre d'images | 0 | 33 |
| Nombre de scripts | 10 | 37 |

### Conclusion

Todolist est globalement plus lent que notre application

#### Todolist

 - L'application comporte des pubs, ce qui ralenti le chargement de la page
 - Le site possède également un grand nombre d'images, ce qui impacte les performances du site pour 2 raisons:
	 - elles sont dans un format qui n'est pas le plus léger
	 - elles ne sont pas toutes mises en cache
 - Todolist propose plus de fonctionnalités que notre application, ce qui complexifie le DOM (augmentant son temps de génération), et nécessite le chargement de plus de scipts:
	 - tous les scripts ne sont pas minifiés
	 - tous les scripts ne sont pas mis en caches

Pubs, bcp d'images (changement format + essayer d'en mettre plus en cache), bcp de scripts (compresser scripts + mise en cache)

#### Todos
Étant plus simple, notre application nécessite bien moins de fichiers et son DOM est donc moins complexe a générer. De plus, elle ne comporte aucune image.

Par contre, pour améliorer encore les performances de notre application, nous pourrions minifier les scripts qui ne  le sont pas encore à l'heure actuelle.