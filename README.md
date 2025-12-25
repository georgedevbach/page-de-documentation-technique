1. Objectif et Contenu
Le site sert de guide de référence rapide pour les développeurs. Il couvre les concepts fondamentaux de JavaScript, notamment :

- Les bases : Introduction au langage, différences majeures entre JavaScript et Java, et le classique "Hello World".

- La gestion des données : Déclaration des variables (var, let, const), types de données primitifs et portée des variables (scope).

- La logique de programmation : Structures de contrôle (if...else, while) et déclaration de fonctions.

- Source : Le contenu est intégralement tiré de la documentation officielle MDN (Mozilla Developer Network).

2. Structure HTML
Le code suit une structure sémantique claire pour favoriser l'accessibilité et le référencement :

- Navigation (<nav>) : Un menu latéral fixe contenant des liens (nav-link) permettant de naviguer instantanément vers les différentes sections de la page.

- Contenu Principal (<main>) : Identifié par id="main-doc", il regroupe l'ensemble des articles techniques.

- Sections (<section>) : Chaque sujet possède sa propre section avec une classe main-section, facilitant la lecture et le ciblage via les ancres de navigation.

- Blocs de Code (code) : Des exemples de syntaxe sont intégrés pour illustrer concrètement les concepts abordés.  
3. Design et Mise en page (CSS)
L'esthétique est minimaliste et professionnelle, rappelant les documentations techniques modernes :

- Disposition "Sidebar" : Le menu de navigation est fixé à gauche (position: fixed), occupant 22% de la largeur, tandis que le contenu défile à droite.

- Typographie et Lisibilité : Utilisation d'une police sans-serif (sans-serif), d'un interlignage aéré (1.5) et de couleurs sobres (gris foncé pour le texte, noir pour les titres).

- Mise en relief du code : Les blocs de code possèdent un fond gris clair, des bordures arrondies et une police monospace pour une distinction claire avec le texte explicatif.

- Navigation fluide : L'utilisation de scroll-behavior: smooth permet un défilement doux lors de l'utilisation des liens du menu.

4. Responsivité
Le projet intègre des Media Queries pour s'adapter aux écrans plus petits (mobiles et tablettes) :

- Lorsque la largeur de l'écran est inférieure à 600px, la disposition s'ajuste pour garantir que le contenu reste lisible et accessible sur mobile.

  
