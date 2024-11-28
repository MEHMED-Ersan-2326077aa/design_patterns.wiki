[[div class="row"]]
[[div class="col-lg-5 col-md-6"]]
+ Bienvenue sur notre Wiki Design Patterns.

Ce site explore les patterns de conception logiciels, avec des explications claires et des exemples concrets. Plongez dans les détails des patterns tels que l'Observateur et le Décorateur, et découvrez comment ils améliorent la flexibilité et la modularité de vos projets.

[[div class="btn-get-started btn-clone-login"]]
[[module Clone]]
[[module Join button="Commencer"]]
[[/div]]
[[/div]]
[[div class="col-lg-7 col-md-6 hidden-xs hidden-sm text-center" style="margin-top: 0;"]]
[[image http://css.wikidot.com/local--files/admin:template-files/wikidot_hollowAvatar_386x326.png style="max-width: 348px; margin-top: 24px;"]]
[[/div]]
[[/div]]


[[div class="feature feature-center"]]
[[div class="row"]]
[[div class="col-lg-12"]]
+ **Design Patterns : Observateur et Décorateur**
Bienvenue sur ce wiki consacré aux deux patterns de conception essentiels : **Observateur** et **Décorateur**. Ces outils puissants permettent d’améliorer la modularité et la flexibilité de vos applications logicielles.
[[/div]]
[[/div]]
[[/div]]

[[div class="feature offcolor"]]
[[div class="row"]]
[[div class="col-lg-12 text-center"]]
[[span style="font-size: 2em; font-weight: bold; text-transform: uppercase;"]] Observateur [[/span]]
[[/div]]
[[/div]]
[[/div]]

[[div class="feature"]]
[[div class="row"]]
[[div class="col-lg-12"]]
+ **Qu’est-ce que le pattern Observateur ?**
Le **pattern Observateur** est un patron comportemental permettant de créer une relation "un-à-plusieurs". Lorsqu’un objet principal (le Sujet) subit une modification d’état, il en informe automatiquement tous les objets dépendants (les Observateurs).
[[/div]]
[[/div]]
[[/div]]

[[div class="feature"]]
[[div class="row"]]
[[div class="col-md-5 text-center"]]
[[span class="fa fa-eye" style="font-size: 12em;"]]@<&nbsp;>@[[/span]]
[[/div]]
[[div class="col-md-7"]]
+ **Description**
Ce pattern est souvent utilisé dans :
- Les systèmes de notifications (e-mails, alertes push).
- Les interfaces graphiques où des éléments visuels dépendent d’un même état.
- Les applications météo, où un changement de prévision est propagé automatiquement à différents dispositifs.

Le Sujet central gère l’état principal et notifie les Observateurs dès qu’un changement se produit.
[[/div]]
[[/div]]
[[/div]]

[[div class="feature offcolor"]]
[[div class="row"]]
[[div class="col-md-7"]]
+ **Fonctionnement**
1. **Le Sujet** : Maintient un état et une liste d’Observateurs à informer.
2. **L’Observateur** : Définit comment réagir lorsqu’un changement est détecté.
3. **Les Observateurs Concrets** : Effectuent des actions spécifiques, comme afficher une notification ou actualiser une interface.
[[/div]]
[[div class="col-md-5 text-center"]]
[[span class="fa fa-sitemap" style="font-size: 12em;"]]@<&nbsp;>@[[/span]]
[[/div]]
[[/div]]
[[/div]]

[[div class="feature"]]
[[div class="row"]]
[[div class="col-md-7"]]
+ **Avantages**
- Synchronisation automatique entre le Sujet et les Observateurs.
- Faible couplage entre les composants.
- Modularité : les Observateurs peuvent être ajoutés ou retirés à tout moment.

+ **Inconvénients**
- Risque de surcharge en cas de modifications fréquentes dans le Sujet.
- La gestion d’un grand nombre d’Observateurs peut compliquer le système.
[[/div]]
[[div class="col-md-5 text-center"]]
[[span class="fa fa-balance-scale" style="font-size: 12em;"]]@<&nbsp;>@[[/span]]
[[/div]]
[[/div]]
[[/div]]

[[div class="feature offcolor"]]
[[div class="row"]]
[[div class="col-lg-12 text-center"]]
[[span style="font-size: 2em; font-weight: bold; text-transform: uppercase;"]] Décorateur [[/span]]
[[/div]]
[[/div]]
[[/div]]

[[div class="feature"]]
[[div class="row"]]
[[div class="col-lg-12"]]
+ **Qu’est-ce que le pattern Décorateur ?**
Le **pattern Décorateur** est un patron structurel permettant d’ajouter dynamiquement des fonctionnalités à un objet existant, tout en respectant son interface. Chaque fonctionnalité supplémentaire est encapsulée dans un "décorateur" qui enveloppe l’objet d’origine.
[[/div]]
[[/div]]
[[/div]]

[[div class="feature"]]
[[div class="row"]]
[[div class="col-md-5 text-center"]]
[[span class="fa fa-puzzle-piece" style="font-size: 12em;"]]@<&nbsp;>@[[/span]]
[[/div]]
[[div class="col-md-7"]]
+ **Description**
Ce pattern est particulièrement utile pour :
- Étendre les fonctionnalités d’un objet sans modifier son code.
- Combiner dynamiquement plusieurs options ou comportements.

Exemple : un système de commandes où un café de base peut être enrichi de lait, de sucre ou d’arômes supplémentaires.
[[/div]]
[[/div]]
[[/div]]

[[div class="feature offcolor"]]
[[div class="row"]]
[[div class="col-md-7"]]
+ **Fonctionnement**
1. **Composant** : Définit les opérations de base d’un objet.
2. **Composant Concret** : L’objet d’origine auquel on ajoute des fonctionnalités.
3. **Décorateur** : Enveloppe l’objet pour ajouter de nouvelles fonctionnalités.
4. **Décorateurs Concrets** : Ajoutent des comportements spécifiques, comme un supplément ou une option.

Chaque décorateur peut être empilé dynamiquement pour modifier ou enrichir les fonctionnalités d’un objet.
[[/div]]
[[div class="col-md-5 text-center"]]
[[span class="fa fa-sitemap" style="font-size: 12em;"]]@<&nbsp;>@[[/span]]
[[/div]]
[[/div]]
[[/div]]

[[div class="feature"]]
[[div class="row"]]
[[div class="col-md-7"]]
+ **Avantages**
- Flexibilité pour ajouter des fonctionnalités à la volée.
- Réduit la prolifération de sous-classes.
- Respecte le principe de responsabilité unique.

+ **Inconvénients**
- Augmentation du nombre de classes dans le projet.
- Peut devenir complexe à gérer si les décorateurs s’empilent de manière excessive.
[[/div]]
[[div class="col-md-5 text-center"]]
[[span class="fa fa-balance-scale" style="font-size: 12em;"]]@<&nbsp;>@[[/span]]
[[/div]]
[[/div]]
[[/div]]

[[div class="feature feature-center"]]
[[div class="row"]]
[[div class="col-lg-12"]]
+ **Liens et Références**
- [*https://refactoring.guru/design-patterns/observer Observer]
- [*https://refactoring.guru/design-patterns/decorator Décorateur]

+ **Groupe**
- ALLASIO Maxime
- EGEA Allan
- MEHMED Ersan
- SEBAA Ayrton
- THÉLU Nathan
[[/div]]
[[/div]]
[[/div]]

