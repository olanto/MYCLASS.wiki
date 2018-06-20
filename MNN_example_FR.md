# Comment construire et utiliser une hiérarchie de réseaux de neurones

Dans [Exemple sur les brevets](Patent_example_FR), nous avons vu comment faire le training et le test d'une classification hiérachique.

## Tous les nœuds de classification de la hiérarchie

Dans l'illustration ci-dessous, on voit qu'il existe beaucoup de possibilités pour effectuer une classification d'un document. On peut directement demander la classification au niveau le plus fin ou bien demander la classification à un niveau intermédiaire, guider le choix et continuer depuis ce niveau. On peut même demander une classification à chaque niveau.

![HierarchyOfNN](https://github.com/olanto/EDUCATION/blob/master/imageMYCLASS/HierarchyOfNN.png)

Pour notre exemple sur la collection alpha du Wipo, on doit construire:

- depuis la racine: 4 classifieurs
- depuis le niveau section: 8*3 classifieur pour tous les niveaux suivant
- depuis le niveau classe: 114*2 classifieur pour tous les niveaux suivant
- depuis le niveau sous-classe: 451 classifieur pour le niveau suivant

On doit donc construire 707 classifieurs pour couvrir tous les cas.

## Premier entrainement et test

Le programme à utiliser pour faire le training et le test est `BuildMNN`.

L'ensemble des paramètres est décrit dans [Paramètres pour construire la hiérarchie des classifieurs](BuildMNN_annexe)




