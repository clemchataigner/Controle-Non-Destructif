# Contrôle non destructif par ultrasons mono et multi-éléments

> Groupe Projet n°13 – BUT2 Mesures Physiques, IUT de Bordeaux – juin 2026
> Tuteur : Mathieu Renier

Création d'une séance de travaux pratiques (TP) sur le **contrôle non destructif (CND) par ultrasons**, destinée aux étudiants du DU CND : de la sonde mono-élément à l'imagerie par **sonde multi-éléments** (*phased array*) avec l'appareil **Olympus Omniscan SX**. Le projet comprend aussi la fabrication de nouvelles pièces d'étude contenant des défauts artificiels.

> [!NOTE]
> Ce projet est publié tel qu'il a été soumis à l'évaluation (note obtenue : **16/20**). Il peut donc comporter des erreurs ou des approximations, qui n'ont pas été corrigées depuis.


📊 **[Infographie du projet (PDF)](docs/infographie.pdf)** · 📄 **[Résumé / Abstract (PDF)](docs/resume-abstract.pdf)** · 📝 **[Sujet du TP (PDF)](docs/tp/TP_CND_Ultrasons.pdf)**


## Sommaire

1. [Contexte et objectifs](#contexte-et-objectifs)
2. [Ce qui a été réalisé](#ce-qui-a-été-réalisé)
3. [Notions clés](#notions-clés)
4. [Déroulé du TP](#déroulé-du-tp)
5. [Bilan : mono-élément vs multi-éléments](#bilan--mono-élément-vs-multi-éléments)
6. [Équipe](#équipe)
7. [Organisation du dépôt](#organisation-du-dépôt)
8. [Sources et crédits](#sources-et-crédits)

## Contexte et objectifs

Le CND par ultrasons « ausculte » l'intérieur d'une structure sans l'endommager : une sonde envoie une onde sonore de haute fréquence, qui rebondit sur toute anomalie (fissure, vide) et revient sous forme d'écho. Les responsables du DU CND souhaitaient une nouvelle séance pratique centrée sur les **sondes multi-éléments**, technologie importante dans l'industrie mais encore peu présente dans leurs supports.

Quatre axes de travail :

- **Créer un TP** destiné aux étudiants du DU CND
- **Créer un tutoriel** d'utilisation de l'Omniscan SX
- **Concevoir et fabriquer de nouvelles pièces d'étude** contenant des défauts modèles artificiels
- **Comparer** objectivement les performances d'une sonde classique (mono-élément) et d'une sonde moderne (multi-éléments)

## Ce qui a été réalisé

**Pièces d'étude** (modélisées en 3D avec FreeCAD, puis fabriquées) :

| Pièce | Contenu | Intérêt |
|---|---|---|
| Plaque en aluminium | 4 trous de rivets, dont 3 défectueux | Détection de criques autour de rivets, faibles épaisseurs (5 mm) |
| Bloc en résine époxy opaque | Défaut interne | Limites de la méthode sur un matériau atténuant |
| Bloc en résine époxy transparent | Défaut interne | Visualiser en même temps le défaut et son signal ultrasonore |

**Documents pédagogiques** :

- Un **TP de 4 heures** : rappel théorique, questions guidées et manipulations
- Un **tutoriel de l'Omniscan SX** en ondes transversales (étalonnage en vitesse, du sabot et en sensibilité)
- Une **correction** à destination des enseignants
- Une **infographie** et un résumé de synthèse

Le TP est présenté sous forme de **jeu de rôle** : une équipe d'inspecteurs doit contrôler les assemblages d'une station pétrolière offshore fictive envahie par un crustacé imaginaire, le « Nurbid ».

## Notions clés

### Ondes longitudinales et transversales

Dans un sabot en Plexiglas, la sonde émet une onde longitudinale. Au passage dans la pièce, elle se divise en une onde longitudinale et une onde transversale. En choisissant un angle d'incidence supérieur au **premier angle critique**, l'onde longitudinale disparaît et il ne reste que l'onde transversale, plus sensible aux petits défauts.

Loi de Snell-Descartes :

$$\frac{\sin\theta_1}{v_1} = \frac{\sin\theta_2}{v_2}$$

Vitesses utilisées dans le TP :

| Milieu | Onde | Vitesse |
|---|---|---|
| Plexiglas (sabot) | longitudinale | 2730 m/s |
| Acier | longitudinale / transversale | 5900 m/s / 3250 m/s |
| Aluminium | longitudinale / transversale | 6300 m/s / 3100 m/s |

Angles critiques obtenus :

| Matériau | 1er angle critique | 2e angle critique |
|---|---|---|
| Acier | 27,56° | 57,14° |
| Aluminium | 25,67° | 61,72° |

### Résolution et fréquence

La plus petite dimension détectable est de l'ordre de la demi-longueur d'onde :

$$\lambda = \frac{c}{f}$$

À 10 MHz, la longueur d'onde transversale vaut 0,325 mm dans l'acier (0,31 mm dans l'aluminium), contre 0,59 mm pour l'onde longitudinale dans l'acier. Les ondes transversales permettent donc de détecter de plus petits défauts. Une fréquence plus élevée améliore la résolution mais augmente l'atténuation.

### Sonde multi-éléments et S-scan

La sonde (16 éléments, 10 MHz) est une barrette de pastilles piézoélectriques excitées avec des **lois de retard** : par interférences constructives, les ondes forment un front d'onde sur mesure. Cela permet :

- la **déflexion angulaire** : balayer une plage d'angles (par exemple 40° à 70°) sans bouger la sonde ;
- la **focalisation** : concentrer l'énergie à une profondeur précise.

Le **S-scan** (balayage sectoriel) affiche le résultat sous forme d'une image 2D en éventail.

## Déroulé du TP

1. **Limites du mono-élément** : calibrage d'un palpeur à angle fixe (60°) et tentative de localiser une fissure près d'un rivet, avec un balayage mécanique long.
2. **Prise en main de l'Omniscan SX** : étalonnage dans l'ordre vitesse → délai du sabot → sensibilité, puis configuration de l'imagerie sectorielle.
3. **Inspection** de la zone rivetée et d'un cordon de soudure (avec rebond de l'onde sur le fond de la pièce) : relevé du parcours sonore, de la distance projetée et de la profondeur, mesure de la longueur de la crique par la méthode à -6 dB.
4. **Évaluation de conformité** : comparaison des longueurs mesurées aux seuils du TP (longueur ≤ 3 mm tolérée, > 3 mm rejetée).
5. **Limites physiques** : contrôle de blocs en époxy, où le bruit de structure (« herbe acoustique ») empêche de voir les défauts à 10 MHz. Il faut une sonde de fréquence plus basse.

## Bilan : mono-élément vs multi-éléments

| | Mono-élément | Multi-éléments |
|---|---|---|
| Faisceau | fixe | orientable et focalisable électroniquement |
| Inspection | balayage mécanique manuel, lent | zone complète depuis une position fixe |
| Affichage | A-scan (courbe d'amplitude) | S-scan (image 2D en coupe) |
| Dimensionnement | indirect | mesure directe de la longueur et de la hauteur à l'écran |
| Limites | positionnement fastidieux | menus lourds, étalonnage strict, sensibilité au bruit dans les matériaux atténuants |

## Équipe

| Nom | LinkedIn |
|---|---|
| Clément Chataigner | [LinkedIn](https://www.linkedin.com/in/clement-chataigner/) |
| Cyprien Deveze | [LinkedIn](https://www.linkedin.com/in/cyprien-deveze/) |
| Jules Lecoq | [LinkedIn](https://www.linkedin.com/in/jules-lecoq1/) |
| Antonin Gayraud | [LinkedIn](https://www.linkedin.com/in/antonin-gayraud/) |

Tuteur : Mathieu Renier

## Organisation du dépôt

```
.
├── docs/
│   ├── infographie.pdf
│   ├── resume-abstract.pdf
│   └── tp/
│       └── TP_CND_Ultrasons.pdf
└── README.md
```

## Sources et crédits

- Documentation technique de l'Omniscan SX (IUT et constructeur Olympus / Evident)
- Normes ISO de contrôle des assemblages soudés
- Cours de CND par ultrasons de première et deuxième année

Omniscan et Olympus sont des marques de leurs propriétaires respectifs.
