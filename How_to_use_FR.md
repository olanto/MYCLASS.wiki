# Un premier exemple: détection des langues

Pour notre premier exemple, nous allons construire un classifieur qui détecte la langue d'un document (ou d'une phrase). Ce cas est simple car les documents sont classés avec un seul symbole (Mono-classement) etle classement est défini par un seul niveau.

Le prototypage d'un classifieur a trois étapes

- la constitution du corpus d'entrainement
- l'indexation des documents
- tests et validation du classifieur

La mise en production est complétée par:

- construction et stockage des réseaux de neurones des classifieurs de la hiérarchie de classification.
- publication du classifieur avec un WebService
- élaboration des applications clientes.

## Le corpus d'entrainement

Le corpus d'entrainement est défini par:
- les documents.
- le catalogue.

Cette séparation permet de manipuler les catalogues indépendamment des documents.

**Les documents**

Le classifieur pour apprendre à prédire la langue d'une phrase doit posséder des exmples de phrases pour chaque langue.

Nous avons établi un format pour le corpus de documents (.mflf Many FiLe Format). Ce format permet de rendre compact l'ensemble des documents (en effet si chaque document se trouve dans un fichier séparé, le temps d'accès et le volume de stockage va considérablement augmenter. Il faut compter 10ms pour ouvrir un fichier sur un disque. Les corpus peuvent avoir plusieurs millions de documents.

***Format mflf***

Chaque document est séparé par une ligne qui commence et se termine avec la séquece de caratère #####. Le texte entre les deux séquences est l'identifiant du document.

Exemple de fichier documents:

_####CS1#####_

_o podmínkách a pravidlech přijetí Bulharské republiky a Rumunska do Evropské unie._

_#####DA1#####_

_om vilkårene og de nærmere bestemmelser for optagelse af Republikken Bulgarien og Rumænien i den Europæiske Union._

_#####DE1#####_

_über die Bedingungen und Einzelheiten der Aufnahme der Republik Bulgarien und Rumäniens in die Europäische Union._

_#####EL1#####_

_σχετικά με τους όρους και τις λεπτομέρειες της προσχώρησης της Δημοκρατίας της Βουλγαρίας και της Ρουμανίας στην Ευρωπαϊκή Ένωση._

_#####EN1#####_

_..._

***Format cat***

Le catalogue détermine la classe du documents (ou les classes).
Chaque ligne décrit le classement d'un document avec la forme suivante:

IDDOC CLASS1 CLASS2 ... CLASSn

Exemple de fichier catalogue:

_CS1	CS_

_DA1	DA_

_DE1	DE_

_EL1	EL_

_EN1	EN_


**Choix du corpus d'entrainement et préparation**

Comme source du corpus d'entrainement, nous avons choisi un extrait de 1000 phrases du DGT2014 (corpora of the european committee (voir [DGT2014](https://ec.europa.eu/jrc/en/language-technologies/dgt-translation-memory)) containing 85 million sentences from 24 languages).

La construction du corpus nécessite toujours un travail d'adaptation au format .mflf et .cat

Dans le dossier




