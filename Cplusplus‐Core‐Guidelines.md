# Présentation C++ Core Guidelines

## Pourquoi des bonnes pratiques en C++ ?

 * C++ est complexe pour les novices

    Tous les bons langages s'accompagnent d'une bonne documentation. Le C++ est un langage qui a été créé en 1985, à partir d'une ancienne version du langage C. En bientôt 40 ans, le langage C++ a beaucoup évolué et la documentation est devenue de plus en plus complexe. Les bonnes pratiques du C++ permettent de simplifier l'apprentissage en se concentrant sur un sous-ensemble de règles qui couvrent la majorité des cas d'utilisation. Les C++ Core guidelines ont été écrite pour indiquer au développeur comment le code C++ devrait être écrit.

 * C++ a de nombreux paradigmes de développement

    Le langage C++ demande une veille constante pour le développeur confirmé. Le C++ possède de nombreux concepts et d'idiomes. En terme d'implémentation, penser à tous qu'offre le C++ : les coroutines, les lazy evaluations, les lambda, la déduction de type, les tâches, les templates, les concepts, les constexpr ... En terme de conception, penser aux différentes formes de polymorphismes que propose le C++ : le polymorphisme dynamique avec les notions de méthodes virtuelles et d'héritage, le polymorphisme de type avec les template et les concepts, et le polymorphisme de fonction avec les surcharges et les namespaces.

 * C++ est utilisé dans des logiciels critiques pour la sécurité  

    L'évolution rapide de la technologie a considérablement amplifié notre dépendance aux systèmes informatiques, faisant de la sécurité des logiciels un enjeu crucial. Les applications critiques, telles que celles utilisées dans les secteurs de la santé, de l’automobile, de l’aéronautique, de l'énergie et de la défense, requièrent une approche rigoureuse et méthodique pour répondre aux normes les plus élevées en matière de : 
    * sécurité : Les données utilisées par le logiciel sont sensibles.
    * robustesse : Le logiciel doit pouvoir être disponible dans des situations de stress matériel et opérateur.
    * maintenabilité : Le logiciel sont déployés sur du matériel ayant une longue durée de vie.

## Les C++ Core guidelines

  * https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines

    Les C++ Core Guidelines sont les bonnes pratiques de développement en langage C++. Elles sont accessibles à tous et sont modifiées au fur et à mesure des évolutions du langage.

  * 250 contributeurs 

    On retrouve parmi les contributeurs, les créateurs du C++ : Bjarne Stroutrup et Herb Sutter.

  * Structure 

    Les règles suivent la structure suivante :
    * Une référence de règle 
    * Le titre de la règle
    * Reason : La raison expliquant la règle
    * Example : Un exemple de code mettant en œuvre la règle
    * Alternative : Une alternative aux mauvaises pratiques
    * Exception : Les exceptions à la règle
    * Enforcement : Les moyens pour vérifier la règle automatiquement
    * See also : Les renvois vers d'autres règles
    * Note : Les remarques supplémentaires
    * Discussion : Remarques ou exemples supplémentaires 
    
  * Sections
    * Introduction
    * Philosophy
    * Interfaces
    * Functions
    * Classes and class hierarchies
    * Enumerations
    * Resource management
    * Expressions and statements
    * Performance
    * Concurrency
    * Error handling
    * Constants and immutabilility
    * Templates and generic programming
    * C-style programming
    * Source files
    * The Standard Library
    * Architectural ideas
    * Non-rules and myths
    * References
    * Profiles
    * Guideline support library
    * Naming and layout

## Philosophy

 * Style de codage 

    * Conservez les règles de style définies.
    * Utilisez un nommage expressif. (alias de type ; nommage précis, homogène et sans faute d'orthographe)
    * Limitez le nombre d'argument.
    * Principe "Explicit is better than implicit"

 * Standard ISO C++

   * Ne mixez pas le C et le C++. 
   * Utilisez au maximum la librairie Standard Template Library (STL). 

 * Sécurité des types

   * Evitez les casts, les unions.
   * Utilisez les conteneurs de la STL. 
   * Utilisez la généricité.
   * Utilisez les références.
   * Utilisez les mots-clés de spécification des types et des fonctions.

 * Programmation défensive
  
   * Vérifiez les données (domaine de définition, format, checksum). 
   * Verifiez les pointeurs (nullptr). 
   * Encapsulez les objets dangereux (pointeurs, objets système) / les algorithmes bas niveau (c, asm). 
   * Initialisez les données ({}-initializer). 
   * Préférez la déclaration des données immutables (const, constexpr).
   * Principe DRY (Don't Repeat Yourself) 

## Interfaces

Les interfaces sont probablement l’aspect le plus important de l’organisation du code. Une interface définit un contrat entre un fournisseur de service et un utilisateur de service. On retrouve dans cette partie, les bonnes pratiques concernant les notions :
 * d'isolation du code
 * de librairie ABI

## Fonctions

Les bonnes pratiques concernant les fonctions sont listés dans cette partie. Cette partie rappelle que le C++ a des règles bien définies en terme d'écriture de fonction : 
 * Définition d'une fonction 
 * Passage d'arguments et sémantiques de possession

## Classes 

Les bonnes pratiques de cette partie définissent les règles fondamentales de définition d'une classe et par extension, de typage fort. Par conséquent, cette partie décrit les concepts de : 
 * Type régulier
 * Rule of zéro
 * Rule of six
 * Hierarchie de classes

## Instructions

Cette partie est dédiée à toutes les règles d'analyse statique reconnues et pour la plupart implémentée de manière automatique par les outils d'analyse statique. On retrouve ici les règles MISRA de manière plus complète car les C++ Core guidelines évoluent avec la norme du langage alors que MISRA:2008 ne se rèfère qu'à la norme 98 et MISRA:2023 ne se réfère qu'à la norme 17.

## Gestion des ressources

Une ressource est un objet système qui est limitée en quantité ou qui doit être protégée. Une ressource est, par exemple, un objet relatif : 
  * à la mémoire 
  * au socket
  * au processus 
  * au thread 

Le C++ propose des concepts pour la manipulation de ressources. Ces concepts sont détaillés dans les C++ Core Guidelines : 
  * le principe RAII (Resource Acquisition Is Initialization)
  * Smart pointers

## Gestion des erreurs

Dans cette partie, les C++ Core Guidelines indiquent les bonnes pratiques de conception pour la gestion des erreurs au travers des exceptions et des codes d'erreurs. On retrouve également les règles de bonne utilisation des exceptions et des codes d'erreurs.

## Template

Les bonnes pratiques reviennent sur le bon usage des templates :
  * Utilisez les templates pour élever le niveau d’abstraction du code.
  * Utilisez les templates pour généraliser des algorithmes avec plusieurs types de données.
  * Utilisez les templates en complément des patrons de conception POO.

Cette partie fournit aussi les règles de conception de classes et de fonctions template :
  * Passez des objets fonctions pour généraliser les algorithmes.
  * Imposez des paramètres de type régulier ou semi-régulier.
  * Utilisez les concepts pour définir sémantiquement la généralisation.
  * Utilisez correctement le principe de programmation SFINAE (« Substitution Failure Is Not An Error »).
  * Organisez vos classes template en séparant les paramètres template et les paramètres non template.
  * Utilisez les fonctions « constexpr » pour définir des expressions évaluées à la compilation.

## Concurrence

Cette partie couvre les bonnes pratiques pour l’exécution de code dans un environnement multi-thread : 
 * Elle définit la distinction entre parallélisme et concurrence. 
 * Elle indique les règles de partage de données. 
 * Elle détaille les règles de bonne utilisation des fonctions et des classes de la STL relatifs à la programmation multi-thread.

## Performance

Les C++ Core Guidelines insistent sur les avertissements liés aux optimisations prématurées. Cette partie décrit les règles simples à mettre en place pour conserver son code optimisé.

