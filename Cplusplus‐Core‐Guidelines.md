# Présentation C++ Core Guidelines

## Pourquoi des bonnes pratiques en C++ ?

 * C++ est complexe pour les novices

    Tous les bons langages s'accompagnent d'une bonne documentation. Le C++ est un langage qui a été créé en 1985, à partir d'une ancienne version du langage C. En bientôt 40 ans, le langage C++ a beaucoup évolué et la documentation est devenue de plus en plus complexe. Les bonnes pratiques du C++ permettent de simplifier l'apprentissage en se concentrant sur un sous-ensemble de règles qui couvrent 95% des cas d'utilisation. Les C++ Core guidelines ont été écrite pour indiquer au développeur comment le code C++ devrait être écrit.

 * C++ a de nombreux paradigmes de développement

    Le langage C++ est challengeant pour le professionnel. Les mots clé du C++ et la librairie STL permettent d'exprimer une idée très précisément. Il devient donc facile d'utiliser un concept plutôt qu'un autre et de complexifier son code inutilement. Ou à l'inverse, réinventer une fonctionnalité en implémentatnt plusieurs centaines lignes de code alors qu'un mot clé ou une fonction existe et qui permet d'implémenter la même fonctionnalité en moins d'une dizaine de lignes. En terme d'implémentation, penser à tous qu'offre le C++ : les coroutines, les lazy evaluations, les lambda, la déduction de type, les tâches, les templates, les concepts, les constexpr ... Cela va même plus loin, jusqu'à la conception, penser aux différentes formes de polymorphismes que propose le C++ : le polymorphisme dynamique avec les notions de méthodes virtuelles et d'héritage, le polymorphisme de type avec les template et les concepts, le polymorphisme de fonction avec les surcharges et les namespaces.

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

  * Sections