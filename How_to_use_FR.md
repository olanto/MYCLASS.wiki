
**Un premier exemple: détection des langues**

Pour notre premier exemple, nous allons examiner un cas simple:

- les documents sont classés avec un seul symbole (Mono-classement).
- le classement est défini par un seul niveau.

**Le corpus d'entrainement**

Le corpus d'entrainement est défini par:
- les documents.
- le catalogue.
 
**Les documents**

Le classifieur pour apprendre à prédire la langue d'une phrase doit posséder des exmples de phrases pour chaque langue.

Nous avons établi un format pour le corpus de documents (.mflf Many FiLe Format). Ce format permet de rendre compact l'ensemble des documents (en effet si chaque document se trouve dans un fichier séparé, le temps d'accès et le volume de stockage va considérablement augmenter. Il faut compter 10ms pour ouvrir un fichier sur un disque. Les corpus peuvent avoir plusieurs millions de documents.






