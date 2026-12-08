+++
title = "Notes de cours"
weight = 2
[params]
  author = 'Anne-Sophie Kauffmann'
+++

## Introduction

### Qu’est-ce que le live coding?

Le live coding (aussi appelé « programmation à la volée », « programmation juste-à-temps » ou « programmation conversationnelle ») est une forme d’art et une technique de créativité centrée sur l’écriture de code source et de l’utilisation de la programmation interactive dans une façon dite « improvisée ». [source](https://codeberg.org/toplap/awesome-livecoding#what-is-live-coding)

### Pourquoi s’y intéresser quand on est développeur?

Le live coding est une méthode d’apprentissage où l’écriture et l’exécution du code se fait en temps réel qui a pris de l’ampleur dans les sciences, la technologie, l'ingénierie et les mathématiques, mais plus particulièrement en informatique. C’est une méthode d’apprentissage actif qui met de l’avant la résolution de problème, le débogage et le développement de pratiques itératives (élaborer, tester et perfectionner des projets) pour les étudiants. 

Il a un fort impact sur l’apprentissage actif, car il permet d’observer le processus et pas seulement le résultat, particulièrement pour le débogage qui est souvent un volet moins maîtriser. Des études démontrent que le live coding :
•	Favorise l’engagement des étudiants, permettant d’influencer leur participation aux séances.
•	Soutient les processus de réflexion comme la résolution de problèmes et de raisonnement grâce à la visualisation d’élément lors de l’écriture du code.
•	Offre des rétroactions immédiates, permettant l’adaptation des explications des enseignants (enseignement dynamique). 

Le live coding, étant une méthode d’enseignement active, démontre qu’il y a amélioration des performances et de la rétention de l’information comparativement aux méthodes d’enseignement passives.

Le niveau d’efficacité n’est pas chose de constant lors de méthodes d’apprentissage de live coding, les études suggèrent que :
•	Les personnes qui apprennent de façon active et visuel sont ceux qui en bénéficie le plus
•	Tandis que ceux qui apprennent par réflexion peuvent avoir de la difficulté à suivre son rythme

Un modèle couramment utilisé dans le live coding en 3 étapes est :
1.	Je fais, où l'enseignant présente le code et son raisonnement
2.	Nous faisons, où on guide en les étudiants à coder
3.	Vous faites, où la pratique se fait de façon autonome ou en petits groupes
Ce modèle permet pour les étudiants de transitionner vers un mode d’apprentissage actif plutôt que de n’être que performatif. [source](https://www.teachingcollege.fse.manchester.ac.uk/the-pedagogic-value-of-live-coding/)

En programmation, le live coding permet aux étudiants moins expérimentés de gagner plus de confiance en eux et en leurs compétences puisqu’ils peuvent voir que quiconque qui écrit du code ne l’a pas toujours du premier coup et que les erreurs sont inévitables. La possibilité d’essayer et de « jouer » avec de nouveaux environnements et outils est un atout pour les étudiants. [source](https://www.teachingcollege.fse.manchester.ac.uk/the-pedagogic-value-of-live-coding-computer-science/)

### Un exemple en quelques lignes de code?

Voici un exemple permettant de générer la mélodie de « Frère Jacques » avec un visuel de ciel étoilé dont les étoiles bougeant et un semblant de lune qui change avec la mélodie.

```
// Visuel
// Initialisation du moteur visuel d’Hydra de manière asynchrone
await initHydra()

// Instanciation des variables (mélodie en notation et séquence du # de côtés de la forme)
let melody = "0 1 2 0 0 1 2 0 2 3 4 ~ 2 3 4 ~"
let sides = "3 4 5 6"

// Attribution d’une valeur pour représenter le tempo (cycles/s)
setcps(0.25)

// Visuel : ciel foncé, étoiles en mouvement et « lune » lumineuse (représenter par une forme géométrique)
solid(0.02, 0.03, 0.15)         // ciel foncé
  .add(                         // superposition des étoiles
    noise(60, 0.02)             // conservation des étoiles + brillantes
      .thresh(0.9, 0.02)        // val limite afin de conserver les étoiles + brillantes
      .scrollX(0, 0.01),        // déplacement de la forme sur l’axe X
    1                           // intensité de l’apparence des étoiles
  )
  .add(                         // superposition de la lune
    shape(H(sides), 0.15, 0.3)  // forme géométrique qui change
      .color(1, 0.95, 0.7)      // couleur de la forme géométrique
      .scrollY(0.25),           // décalage de la forme vers le haut
    0.9                         // intensité de l’apparence de la lune
  )
  .out(o0)                      // rendu final en sortie vidéo


// Audio 
// Exécution du code (piano+percussion) pour jouer une mélodie similaire à « Frère Jacques »
stack(
  n(melody).scale("C:major").piano().room(.5),
  s("bd ~ sd ~")
)
```

## Concepts clés (expliquer en détails)

## Audio

## Visuel

## Choisir un outil

Le bon outil dépend de trois choses : ce qu'on veut produire (son, image ou les deux), le temps qu'on veut consacrer à l'installation et à l'apprentissage, et le contexte (seul, en classe et/ou sur scène). Aussi, le répertoire « awesome-livecoding de TOPLAP » permet de vérifier si un projet est toujours actif avant de s’y lancer. [source](https://codeberg.org/toplap/awesome-livecoding#languages)

| Domaine | Outil | Installation | Courbe d'apprentissage | Public visé |
|---|---|---|---|---|
| Audio | Strudel | Aucune, exécution dans le navigateur | Modérée | Débutants curieux, développeurs JavaScript |
| Audio | TidalCycles | Installation lourde (Haskell + SuperCollider + SuperDirt) | Modérée à élevée | Musiciens-programmeurs, scène algorave |
| Audio | Sonic Pi | Simple, application à installer | Faible | Débutants, élèves, enseignants |
| Audio | SuperCollider | Application à installer | Élevée | Utilisateurs avancés |
| Audio | ChucK | Application à installer | Modérée à élevée | Chercheurs, artistes |
| Audio | Orca | Simple, application à installer (+ synthétiseur externe) | Faible à modérée | Curieux, minimalistes |
| Visuel | Hydra | Aucune, exécution dans le navigateur | Faible à modérée | Débutants en visuel, *VJs, développeurs web |
| Visuel | Shaders GLSL | Application à installer (Bonzomatic, KodeLife, Veda) ou exécution dans le navigateur (Shadertoy) | Élevée | Passionnés de GPU, demoscene |
| Visuel | TouchDesigner / Cables.gl (noeuds) | Application à installer (TouchDesigner), exécution dans le navigateur (Cables.gl) | Modérée | Artistes visuels, installations |
| Audio / Visuel | Estuary / Flok | Aucune, exécution dans le navigateur | Variable (dépend des langages utilisés) | Groupes, ateliers, performances à distance |
| Audio / Visuel | Gibber | Aucune, exécution dans le navigateur | Modérée | Étudiants |
*VJs = Visual Jockeys

## Cas d'utilisation

Le live coding peut se trouver dans quatre cas d'utilisation : la création audiovisuelle, l'enseignement, le projet collaboratif et la performance (algorave). Le tableau ci-dessous associe à chaque cas d'utilisation : une situation, des exemples concrets et les outils qui se rattachent à ceux-ci.

| Cas d'utilisation | Situation | Exemple concret | Outils |
|---|---|---|---|
| Création audiovisuelle | Un seul code pilote le son et l'image | `initHydra()` et `H()` dans Strudel, Gibber | Hydra, Strudel, Gibber |
| Enseignement | Enseigner la programmation en codant devant la classe | Sonic Pi dans les écoles, atelier Strudel d'un club de création technologique | Sonic Pi, Strudel |
| Projet Collaboratif | Plusieurs personnes codent dans une session partagée (parfois à distance) | Estuary (ensembles, depuis 2015), Flok | Estuary / Flok |
| Performance (algorave) | Musique codée en direct pour un public qui danse, code visible à l'écran | Premier algorave (17/03/2012), livestream de 24 h pour les 10 ans à Londres | TidalCycles, Strudel |


| Cas d'utilisation | Source #1 | Source #2 | Source #3 |
|---|---|---|---|
|Création audiovisuelle | [source](https://strudel.cc/learn/hydra/) | [source](https://sites.cs.ucsb.edu/~holl/pubs/Roberts-2014-MM.pdf) ||
| Enseignement | [source](https://www.raspberrypi.org/blog/sonic-pi-free-music-and-computing-resource/) | [source](https://strudel.cc/workshop/getting-started/) | [source](https://utcsheffield.github.io/makerclub-strudel/workshop/from-scratch) |
| Projet Collaboratif | [source](https://zenodo.org/records/6767377) | [source](https://codeberg.org/munshkr/flok) ||
| Performance | [source](https://research.chalmers.se/publication/535526/file/535526_Fulltext.pdf) | [source](https://mixmag.net/feature/algorave-live-coding-musical-movement-10-years-interview) ||


## Limites et enjeux

## Conclusion

Le live coding est une approche pédagogique fortement recommandée et utilisée dans l’apprentissage des sciences, de la technologie, de l'ingénierie et des mathématiques. Soutenue par des études pour son efficacité sur l’engagement et la compréhension, sa réussite dépend de son implémentation. Plusieurs modèles comme celui présenté (Je fais, Nous faisons, Vous faites) combinés au live coding et à des technologies interactives, sont indispensables, que ce soit pour l’enseignement individuel, pour de petits ou même de grands groupes. 
(https://www.teachingcollege.fse.manchester.ac.uk/the-pedagogic-value-of-live-coding/)

+ Reprise de la veille technologie

## Références