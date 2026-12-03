# Preuve P2P : musée des réussites de l'Humanité

Nuit de l'Info 2026, défi « Débranchez le serveur ! ». Aucun back-end à nous.

| Service | Rôle |
|---|---|
| GitHub Pages | envoie la page statique |
| esm.sh | fournit Yjs, Trystero, y-indexeddb |
| Relais publics Nostr (via Trystero) | mise en relation des navigateurs |

Les données passent directement entre navigateurs (WebRTC) et sont copiées dans IndexedDB.

## Limites
- Un nouveau visiteur ne reçoit les données que si un pair qui les a est connecté.
- Aucun contrôle de confiance : tout pair de la salle peut écrire.
- Pas de relais TURN : certains réseaux bloquent la connexion.
- Les pairs connectés peuvent voir l'adresse IP des autres.
