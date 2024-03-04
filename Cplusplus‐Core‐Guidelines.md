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

 * Programmation défensive
  
   * Vérifiez les données (domaine de définition, format, checksum). 
   * Verifiez les pointeurs (nullptr). 
   * Encapsulez les objets dangereux (pointeurs, objets système) / les algorithmes bas niveau (c, asm). 
   * Initialisez les données ({}-initializer). 
   * Préférez la déclaration des données immutables (const, constexpr).
   * Principe DRY (Don't Repeat Yourself) 

## Interfaces

Les interfaces sont probablement l’aspect le plus important de l’organisation du code. Une interface définit un contrat entre un fournisseur de service et un utilisateur de service.

 * Isolation du code

   * Evitez les variables globales non const.
   * Evitez les singletons.

 * Librairie ABI

    ABI signifie « Application Binary Interface ». Elle constitue l’interface entre deux programmes binaires. Pour des considérations de maintenabilité, une ABI doit être stable. En effet, la modification d’une dépendance ne doit pas entraîner la recompilation de l’intégralité du programme. Afin d’arriver à cette objectif, il est nécessaire de fournir une interface avec un couplage faible, séparant l’interface
accessible au client et son implémentation. Il existe deux modèles de conception :
   * Pimpl idiom
   * Dual inheritance