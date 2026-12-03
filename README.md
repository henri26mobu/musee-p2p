# Musée des réussites de l'Humanité (P2P)

Nuit de l'Info 2026. Sujet national : un musée des inventions, découvertes et aventures humaines de 2006 à 2046, accessible au plus grand nombre. Défi AXOPEN [« Débranchez le serveur ! »](https://www.nuitdelinfo.com/defis/01a1ef0c-f62a-700e-ba82-d70f0da6c70f) : les échanges entre utilisateurs passent en pair-à-pair.

**En ligne :** https://henri26mobu.github.io/musee-p2p/  
**Fin de la Nuit :** vendredi 4 décembre, 8h01.

## Où on en est

La **preuve technique** fonctionne. Le musée a une première version : 4 salles, 16 fiches (8 réelles, 8 imaginées).

- [x] Données partagées en P2P (Yjs sur Trystero)
- [x] Tableau de bord : nombre de seeders dans la salle
- [x] Persistance locale (IndexedDB)
- [x] Mise en ligne sur GitHub Pages
- [ ] Confirmer la connexion entre deux réseaux différents (Wi-Fi et 4G)
- [x] Salles et fiches d'œuvres générées depuis `musee.json`
- [ ] Sources des fiches réelles
- [x] Restauration collective des œuvres « qui s'effacent » (3 fragments par fiche imaginée)
- [ ] Livre d'or
- [ ] Accessibilité (clavier, textes alternatifs, contrastes, animations réduites) et mobile
- [ ] Réponses au défi : code et temps économisés, coût, pouvoir rendu aux utilisateurs

## Lancer le projet

Aucune installation ni compilation. Il faut Internet (bibliothèques chargées depuis esm.sh).

```bash
git clone https://github.com/henri26mobu/musee-p2p.git
cd musee-p2p
python3 -m http.server 8123
```

Ouvrir `http://localhost:8123/#ma-salle` dans deux onglets : 2 seeders, et une restauration se voit des deux côtés. Hors `localhost`, le HTTPS est obligatoire.

Un push sur `main` met le site à jour (GitHub Pages).

## Comment ça marche

```mermaid
flowchart LR
  P[GitHub Pages] -- page --> A[Navigateur A]
  P -- page --> B[Navigateur B]
  A -. mise en relation .-> N[Relais Nostr publics] 
  B -. mise en relation .-> N
  A <== données, WebRTC ==> B
  A --- IA[(IndexedDB)]
  B --- IB[(IndexedDB)]
```

Le code est dans `index.html`, le contenu dans `musee.json` (`annee`, `titre`, `texte`, `imagine`) :

- Le `#…` de l'adresse désigne la **salle**. Sans lui, une salle aléatoire est créée.
- Les données vivent dans un document **Yjs** (`fragments`, un tableau de titres : deux restaurations simultanées comptent toutes les deux).
- À l'arrivée d'un pair, on lui envoie l'état complet, puis chaque modification.
- **y-indexeddb** garde une copie par salle dans le navigateur (base intégrée, rien à installer).
- Les seeders sont les pairs connectés à la salle, vous compris (pas un total toutes salles).

## Services tiers (aucun back-end à nous, coût nul)

| Service | Rôle | Voit les données partagées ? |
|---|---|---|
| GitHub Pages | envoie la page statique | non |
| esm.sh | fournit Yjs 13.6.33, Trystero 0.27.0, y-indexeddb 9.0.12 | non |
| Relais Nostr publics (via Trystero) | mise en relation des navigateurs | non |

On avait d'abord essayé `y-webrtc` : son serveur de signalisation par défaut ne se connectait pas, d'où Trystero.

## Limites connues

- Un nouveau visiteur ne reçoit les données que si un pair qui les a est connecté.
- Aucun contrôle de confiance : tout pair de la salle peut écrire. Pour le livre d'or : limiter la longueur et afficher avec `textContent`, jamais en HTML.
- Pas de relais TURN : certains réseaux bloquent la connexion.
- Les pairs connectés peuvent voir l'adresse IP des autres.
- Effacer les données du site (ou la navigation privée) supprime la copie locale.

## Compatibilité (indicative, non testée navigateur par navigateur)

Chrome et Edge 92+, Firefox 95+, Safari 15.4+. Brave, VPN et bloqueurs peuvent empêcher la connexion.
