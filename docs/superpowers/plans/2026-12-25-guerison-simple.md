# Plan : guérison simple

Cadrage : `docs/specs/2026-12-25-guerison-simple-design.md`. Exécution inline, test d'abord sur les règles.

1. **Déchu** (`src/game/avatar.ts`) : compteur cumulé depuis la chute, `comebackLeft` dans `AvatarState`.
2. **Blessé** (`src/game/duel.ts`) : `woundLeft(input, playerId, now)` remplace `isWounded` ; 0 = guéri.
3. **Affichage** : `recoveryHint` (une ligne, le plus grand des deux compteurs), accueil par joueur, carte du boss sans la phrase de guérison.
4. **Textes** : notification du duel perdu, `/duel`, intro, `CLAUDE.md`, cadrage du MVP.
5. **Vérification** : tests, types, lint, parcours joué en local sur une base jetable, PR vers `dev`.
