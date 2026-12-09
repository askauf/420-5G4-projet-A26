+++
title = "Atelier"
weight = 3
[params]
  author = 'Anne-Sophie Kauffmann'
+++

**Durée estimée :** ~10 à 20 minutes 

**Outil :** [strudel](https://strudel.cc) (aucune installation requise, exécution dans le navigateur)

---

## Préparation

1. Ouvrez **[https://strudel.cc](https://strudel.cc)** dans votre navigateur et retirez le code génrer par défaut.
2. Appuyez sur **`Ctrl + Entrée`** pour exécuter le code, et sur **`Ctrl + .`** pour l'arrêter.

## Exercice : « Frère Jacques » et ciel étoilé

Reproduisez l'exemple des notes de cours en 3 étapes :

1. **Initialisation et tempo :** Écrivez `await initHydra()` pour lancer Hydra et modifiez le tempo à `0.25` cycle par seconds avec `setcps(0.25)`.
```
// Initialisation du moteur visuel d’Hydra de manière asynchrone
await initHydra()
```

2. **Visuel (Hydra) :** Créez le fond bleu nuit (`solid(0.02, 0.03, 0.15)`), superposez (`.add(..., 1)`) les étoiles (`noise(60, 0.02).thresh(0.9, 0.02).scrollX(0, 0.01)`), puis ajoutez (`.add(..., 0.9)`) la forme géométrique qui représente la lune (`shape(H(sides), 0.15, 0.3).color(1, 0.95, 0.7).scrollY(0.25)`) avant `.out(o0)`.
```
// Initialisation du moteur visuel d’Hydra de manière asynchrone
{...}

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
```

3. **Audio (Strudel) :** Définissez `melody` et `sides`, puis ajoutez la mélodie au piano et la percussion avec `stack(...)`.
```
// Initialisation du moteur visuel d’Hydra de manière asynchrone
{...}

// Instanciation des variables (mélodie en notation et séquence du # de côtés de la forme)
let melody = "0 1 2 0 0 1 2 0 2 3 4 ~ 2 3 4 ~"
let sides = "3 4 5 6"

// Attribution d’une valeur pour représenter le tempo (cycles/s)
setcps(0.25)

// Visuel : ciel foncé, étoiles en mouvement et « lune » lumineuse (représenter par une forme géométrique)
{...}

// Audio 
// Exécution du code (piano+percussion) pour jouer une mélodie similaire à « Frère Jacques »
stack(
  n(melody).scale("C:major").piano().room(.5),
  s("bd ~ sd ~")
  )
```

---

{{% expand title="**Corrigé de l'exercice**" %}} 

## Corrigé 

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

{{% /expand %}} 