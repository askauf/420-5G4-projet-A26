+++
title = "Veille technologique"
weight = 1
[params]
  author = 'Anne-Sophie Kauffmann'
+++

## Premiers prompts et réponse avec un llm

Modèle : Claude<br>
Version : Sonnet 5.5<br> 
Effort : Medium<br>
Date : 30/11/2026<br>

Quels sont les principaux outils et langages utilisés pour faire du live coding audio et visuel? Quels sont les avantages et les limites de chaque approche? Comment le live coding audio et visuel ont évolué depuis ces dernières années?

#### Live coding audio et visuel : outils, forces et limites

Voici un panorama, basé sur mes connaissances jusqu'à mi-2026. Certains projets évoluent vite, donc vérifiez l'état actuel de ceux qui vous intéressent.

### 1. Les principaux outils

### Audio

| Outil | Langage / paradigme | Particularité |
|---|---|---|
| **TidalCycles** | Haskell, patterns cycliques | Référence de l'algorave, utilise SuperCollider (SuperDirt) comme moteur sonore |
| **Strudel** | JavaScript, port de Tidal | Tourne dans le navigateur, aucune installation |
| **Sonic Pi** | Ruby | Très pédagogique, installation simple, bon pour l'enseignement |
| **SuperCollider** | sclang | Moteur de synthèse très puissant, courbe d'apprentissage raide |
| **ChucK** | Langage dédié, « strongly-timed » | Contrôle précis du temps |
| **Orca** | Grille 2D de caractères | Approche minimaliste et esotérique, génère du MIDI/OSC |
| **Gibber** | JavaScript, navigateur | Audio, visuel et interaction dans un même environnement |
| **Glicol** | Rust/WASM, graphe audio | Orienté synthèse et navigateur |
| **Pure Data / Max** | Patching visuel | Modifiable en direct, mais pas du « code textuel » |
| **FoxDot, Overtone, Extempore** | Python, Clojure, xtlang | Historiquement importants, moins maintenus aujourd'hui |

### Visuel

| Outil | Approche | Particularité |
|---|---|---|
| **Hydra** | JavaScript, synthèse vidéo en chaînes | Inspiré des synthétiseurs analogiques, dans le navigateur |
| **GLSL / shaders** (Bonzomatic, KodeLife, Shadertoy, Veda) | Programmation GPU | Très performant, esthétique « demoscene » |
| **p5.js / Processing / Three.js** | Graphisme généraliste | Grande communauté, beaucoup de ressources |
| **TouchDesigner, Cables.gl** | Nœuds visuels | Puissants pour les installations, moins « codés » |
| **Punctual, Fluxus** | Langages dédiés | Plus niche, mais expressifs |

### Environnements collaboratifs

Estuary et Flok permettent de jouer à plusieurs, souvent à distance, avec un mélange de langages (Tidal, Hydra, Punctual, etc.).

## 2. Avantages et limites par approche

**Langages de patterns (Tidal, Strudel)**
- *Avantages :* très expressifs pour le rythme et la structure, écriture concise, forte communauté.
- *Limites :* il faut penser en motifs et en transformations, ce qui est déroutant au début ; Tidal demande une installation Haskell plus lourde ; la synthèse fine passe par un autre outil.

**Langages généralistes (Sonic Pi, SuperCollider, ChucK)**
- *Avantages :* grande liberté, on peut tout construire (synthèse, structure, logique).
- *Limites :* plus verbeux, donc plus lent à improviser ; SuperCollider est exigeant ; Sonic Pi est plus limité pour l'expressivité avancée.

**Approches minimalistes (Orca)**
- *Avantages :* visuellement lisible pour le public, très ludique, contraintes créatives.
- *Limites :* peu de contrôle sonore direct, dépend d'un synthétiseur externe.

**Outils dans le navigateur (Strudel, Hydra, Gibber)**
- *Avantages :* aucune installation, partage par lien, idéal pour apprendre et collaborer.
- *Limites :* latence audio variable, dépendance au navigateur, performances graphiques ou audio plus limitées que du natif.

**Patching visuel (Pd, Max, TouchDesigner)**
- *Avantages :* intuitif, très riche pour l'installation et le multimédia.
- *Limites :* moins de « geste de code » lisible pour le public, plus difficile à versionner et à collaborer.

**Shaders (GLSL)**
- *Avantages :* rendu GPU très performant, esthétique unique, compétitions de live shader coding.
- *Limites :* demande des bases mathématiques et graphiques, débogage difficile en direct.

## 3. Évolution récente

1. **Fondations (années 2000)** : naissance de TOPLAP en 2004, avec ChucK, SuperCollider et Impromptu. Le live coding est surtout une pratique de chercheurs et d'artistes-programmeurs.
2. **Algorave et communautarisation (2010+)** : le mouvement Algorave (vers 2012) fait sortir le live coding de la sphère académique vers les clubs. TidalCycles et Sonic Pi se démocratisent.
3. **Tournant visuel (milieu des années 2010)** : Hydra (2017) et l'essor des shaders ouvrent le visuel à un public beaucoup plus large.
4. **Le virage web (années 2020)** : Web Audio, WebGL, WebAssembly puis WebGPU permettent de tout faire dans un navigateur. Strudel, Hydra, Gibber et Glicol en profitent, ce qui abaisse nettement la barrière d'entrée.
5. **Pandémie et collaboration à distance** : les algoraves en ligne, Estuary et Flok se développent, avec des performances streamées et des sessions partagées.
6. **Pédagogie et diffusion** : Sonic Pi, Strudel et p5.js sont utilisés en éducation et en ateliers, et le live coding s'intègre davantage dans des festivals et des cursus artistiques.
7. **Interopérabilité** : l'usage de MIDI/OSC permet de relier le live coding à des DAW, des synthétiseurs matériels et des logiciels de VJing.
8. **Tendances actuelles** : portages de Tidal dans d'autres langages (Strudel, Vortex), réflexions sur une nouvelle génération de Tidal, expérimentations autour de l'assistance par IA (génération de code, co-improvisation), et débats sur la lisibilité, l'accessibilité et la durabilité des outils.

## Sources

**Outils**
- Tidal : [Wikipédia](https://en.wikipedia.org/wiki/TidalCycles), [dépôt officiel](https://github.com/tidalcycles/Tidal/)
- Strudel : [Roos & McLean, ICLC 2023](https://zenodo.org/records/7842142/files/mclean_roos_strudel.pdf)
- Sonic Pi : [Wikipédia](https://en.wikipedia.org/wiki/Sonic_Pi), [ressources officielles](https://sonic-pi.net/learn.html)
- SuperCollider : [dépôt](https://github.com/8c6794b6/supercollider)
- ChucK : [thèse de Ge Wang](https://purl.stanford.edu/jv545yc8727)
- Orca : [Orca-c](https://github.com/hundredrabbits/Orca-c)
- Gibber : [Roberts et al.](https://sites.cs.ucsb.edu/~holl/pubs/Roberts-2014-MM.pdf)
- Glicol : [README](https://github.com/chaosprint/glicol/blob/main/README.md)
- Hydra : [documentation](https://github.com/hydra-synth/hydra-docs-v2/blob/a4743e8da01760dbf5182ae2cdaa40899c3d6d3f/content/_index.md)
- Shaders (Bonzomatic, KodeLife, Shadertoy, Veda) : [Bonzomatic](https://github.com/tehe/Bonzomatic), [KodeLife](https://hexler.net/kodelife), [Shadertoy](https://history.siggraph.org/experience/shadertoy-live-coding-for-reactive-shaders-by-jeremias-vila-and-quilez), [Roberts, ICLC 2020](https://zenodo.org/records/3939244/files/paper128e-iclc2020-texturesurface.pdf)
- Nœuds visuels : [TouchDesigner](https://derivative.ca/UserGuide/TouchDesigner), [Cables.gl](https://interactiveimmersive.io/blog/interactive-media/why-you-should-check-out-cables-gl/)
- Collaboratif : [Estuary](https://zenodo.org/records/6767377/files/WAC_2022_paper_41%20(1).pdf), [Flok](https://github.com/munshkr/flok)
- Panorama des outils (dont Punctual) : [awesome-livecoding](https://github.com/lvm/awesome-livecoding/)

**Avantages et limites**
- Installation de Tidal : [tidalcycles-rs](https://docs.rs/crate/tidalcycles-rs/latest)
- Outils web sans installation : [CDM, entretien avec Olivia Jack](https://cdm.link/2019/02/hydra-olivia-jack/)
- Sonic Pi, fonctionnalités volontairement limitées : [Live Coding Education](https://sonic-pi.net/files/articles/Live-Coding-Education.pdf)

**Évolution**
- TOPLAP (2004) : [McLean et al., Computer Music Journal](https://muse.jhu.edu/journals/computer_music_journal/v038/38.1.mclean.html)
- Premier algorave (2012) : [SD Times](https://sdtimes.com/?p=6249)
- Hydra (2017) : [CDM, entretien avec Olivia Jack](https://cdm.link/2019/02/hydra-olivia-jack/)
- Streams en ligne : [Blog TOPLAP](https://blog.toplap.org/?p=7635), [CDM, Eulerroom Equinox 2020](https://cdm.link/eulerroom-equinox-live-coders/)
- Ports de Tidal : [TidalVortex](https://zenodo.org/records/6456380)
- IA : [Live Coder in the Loop](https://zenodo.org/records/17306276), [Multi-Agent Swarm Syntax (NIME 2026)](https://nime.org/proc/nime2026_171/)

## Audit des citations 
Les définitions et les dates reprennent fidèlement les articles originaux tandis que la section « Évolution » et plusieurs des avantages et/ou limites sont des extrapolations des faits. Donc, ils ne proviennent pas réellement des sources. Claude affirme ne pas avoir pu sourcer des points provenant de sa réponse, il dit plutôt que ceux-ci rélèvent de son jugement ou de ses connaissances générales :

- les limites du patching visuel (Pd, Max) : versionnage, lisibilité pour le public ;
- la latence audio variable des navigateurs ;
- la difficulté de débogage des shaders en direct ;
- le caractère « déroutant » de la pensée en motifs ;
- le rôle de WebGPU ;
- le statut « moins maintenu » de FoxDot, Overtone et Extempore ;
- l'affirmation « TOPLAP en 2004 avec ChucK, SuperCollider et Impromptu », dont seule la date de fondation et son contexte (Hambourg) sont confirmés.

## Comparaison méthodologique 
La synthèse produite par un LLM diffère d’une recherche manuelle directe (documentation officielle, dépôts GitHub, moteurs classiques) ou de l’avis d’un second modèle par :

- Rapidité : recherches en quelques secondes
- Transversalité : parcours et regroupe d'emblée différents types de documentation sur un sujet (outils audio, visuels, environnements collaboratifs et évolution historique)

En revanche, cette méthode simplifie les aspects techniques et manque parfois de précision quant à l'entretien réel des projets : 

- Recherche manuelle directe : permet de vérifier l'état réel d'un projet et de ne pas s'en tenir à des conclusions hâtives
- Avis d'un second modèle : utile pour se rattraper sur les aspects négligés, remettre en question ou réévaluer les avantages et les limites techniques

## Source pivot 
Une bonne ressource pivot pour recouper et approfondir l'ensemble de la synthèse (outils audio, visuels, historique et écosystème) est le répertoire communautaire **TOPLAP `awesome-livecoding**` (maintenant hébergé sur Codeberg via `codeberg.org/toplap/awesome-livecoding`, après avoir été archivé sur GitHub), complété par le portail **TOPLAP (`blog.toplap.org`)**.

* **Pourquoi c'est pertinent comme point d'ancrage :** plutôt que de se limiter à un seul outil, ce répertoire regroupe les langages audio, les environnements visuels, les outils collaboratifs et les liens vers la documentation officielle de chaque projet.
* **Usage pratique :** il permet de vérifier rapidement si un outil mentionné par le LLM est toujours actif, de repérer les alternatives modernes (comme Strudel ou Hydra) et de consulter des références académiques ou techniques plus poussées.

## Le corpus pour les notes de cours 
Voici une sélection de sources primaires (documentations officielles, articles fondateurs et dépôts de référence) faciles à exploiter dans des notes de cours, avec les raisons de leur choix :

| Source | Type | Raisons |
|---|---|---|
| [TidalCycles (site officiel)](https://tidalcycles.org) | Documentation | Référence de l'outil, avec un guide pour débuter |
| [Strudel (site officiel)](https://strudel.cc) | Documentation | Version de Tidal pour le navigateur |
| [Roos et McLean, Strudel (ICLC 2023)](https://zenodo.org/records/7842142/files/mclean_roos_strudel.pdf) | Article | Écrit par les auteurs, explique les choix techniques |
| [Sonic Pi, ressources](https://sonic-pi.net/learn.html) | Documentation | Page officielle pour apprendre |
| [Sonic Pi, Live Coding Education](https://sonic-pi.net/files/articles/Live-Coding-Education.pdf) | Article du créateur | Explique pourquoi l'outil est volontairement simple |
| [SuperCollider (site officiel)](https://supercollider.github.io/) | Documentation | Référence du moteur audio |
| [Thèse de Ge Wang sur ChucK](https://purl.stanford.edu/jv545yc8727) | Thèse | Source primaire sur le langage |
| [Orca (dépôt officiel)](https://github.com/hundredrabbits/Orca-c) | Dépôt | Précise ce qu'Orca fait et ne fait pas |
| [Gibber (Roberts et al.)](https://sites.cs.ucsb.edu/~holl/pubs/Roberts-2014-MM.pdf) | Article | Documente les choix de conception du système |
| [Hydra (documentation)](https://github.com/hydra-synth/hydra-docs-v2/blob/a4743e8da01760dbf5182ae2cdaa40899c3d6d3f/content/_index.md) | Documentation | Référence du visuel dans le navigateur |
| [Bonzomatic (dépôt officiel)](https://github.com/Gargaj/Bonzomatic) | Dépôt | Outil utilisé dans les concours de shaders |
| [TouchDesigner (guide officiel)](https://derivative.ca/UserGuide/TouchDesigner) | Documentation | Définit la programmation visuelle par nœuds |
| [Estuary (WAC 2022)](https://zenodo.org/records/6767377/files/WAC_2022_paper_41%20(1).pdf) | Article | Explique comment jouer à plusieurs dans un navigateur |
| [Ward et al. (2004)](https://zenodo.org/record/7139247) | Article fondateur | Texte d'origine de TOPLAP |

**Pourquoi ces choix :**
- Chaque outil est documenté par sa propre source officielle ou par ses créateurs, ce qui limite les erreurs d'interprétation.
- Les articles de recherche (ICLC, NIME) donnent un recul que les sites officiels n'offrent pas.
- Ne sont pas des pages Wikipedia et/ou des articles qui offrent habituellement une vue générale sur les sujets mentionnés, ils ne sont pas des sources primaires. 

## Quelques sources réseaux sociaux / chaînes YouTube

Pour observer l'activité réelle de la communauté, les performances en direct et les discussions autour des outils (au-delà des pages marketing ou des vitrines commerciales), ces espaces sont particulièrement révélateurs :

* **Chaînes et vidéos sur YouTube :** démonstrations et performances de live coding faites avec Strudel. Présentant les actions réelles portées pendant du live coding, comment écrire et faire évoluer le code en temps réel. 

  * **Eulerroom** ([youtube.com/@eulerroom](https://www.youtube.com/@eulerroom)) : diffuse des marathons et des showcases de live coding. Présente une diversité de pratiques, de setups (audio, visuel et hybride) et une portée internationale de la pratique.
  * **Switch Angel** ([youtube.com/@Switch-Angel](https://www.youtube.com/@Switch-Angel)) : musicienne, ingénieure logicielle, contributrice principale et mainteneuse de Strudel. Joue de la musique pop-electro en direct par le code (live coding music) ([WebExpo](https://webexpo.net/prague2026/sessions/patterns-for-restarting-the-world/)). Présente des vidéos éducatives sur « comment faire du live coding avec Strudel? ». Étant à la fois performeuse et développeuse de l'outil, elle constitue une source pertinente pour suivre l'évolution de Strudel.
  * **DJ_Dave** ([youtube.com/@dj_dave____](https://www.youtube.com/@dj_dave____)) : artiste qui utilise Strudel pour faire de la musique et qui cherche des façons créatives de présenter le code visuellement. Il a composé un morceau avec Switch Angel, « Always Learning » ([WBOI, octobre 2026](https://www.wboi.org/2026-10-05/dj-daves-hardcore-software-is-code-you-can-dance-to)).