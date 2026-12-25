# Guérison simple : 3 candidatures et le héros redevient normal

Demande d'Adrien (25/12) : retrouver son personnage sans malus après quelques candidatures. Un geste, sans changement de base de données.

## Règle

| Malus | Avant | Maintenant |
| --- | --- | --- |
| Déchu (7 jours ouvrés sans candidature) | 3 candidatures sur 2 jours consécutifs | 3 candidatures depuis la chute, le même jour ou non |
| Blessé (duel perdu) | le boss suivant doit avoir pris assez de coups pour tomber | 3 candidatures depuis le duel perdu, **ou** le boss suivant à terre |

- La guérison du bandage est **personnelle** : chacun se soigne avec ses candidatures. Le boss à terre guérit les deux.
- Seules les candidatures actives comptent. En annuler une peut ramener le malus.
- Tout se calcule sur l'historique, rien ne se stocke : la règle vaut dès la mise en ligne pour les candidatures déjà faites.
- Une nouvelle défaite remet le compteur du bandage à zéro.

## Parcours

```
[Accueil, malus en cours]
  - titre : « Écuyer déchu · blessé »
  - une ligne : « Encore 2 candidatures et tu retrouves ton armure »
  - « + Candidature »
      ↓ à la troisième
[Accueil] « Retour en grâce » si le héros était déchu, sinon le bandage a disparu
```

## Textes

- Déchu, blessé ou non : « Encore N candidatures et tu retrouves ton armure » (Chevalier) ou « … ta forme » (Panda).
- Blessé seulement : « Encore N candidatures et ton bandage tombe ».
- N = 1 : « Encore une candidature et … ».

## Repasse utilisateur

Scène : le soir, sur téléphone, après quelques candidatures ; on ouvre l'accueil et le héros est gris.

1. **Deux malus, deux comptes à rebours.** Les compteurs partent de dates différentes. → Une seule ligne, avec le plus grand des deux nombres : arrivé à zéro, tout est parti.
2. **La carte du boss dit le contraire.** « Encore 34 coups pour guérir » découragerait juste sous « Encore 2 candidatures ». → Cette phrase disparaît de la carte.
3. **Le soir de la défaite, on apprend l'ancienne règle.** → La notification, l'écran du duel et l'intro annoncent les 3 candidatures.
4. **Un panda n'a pas d'armure.** → « ta forme » pour lui.

On garde l'animation « Retour en grâce », les délais avant la chute et le bandage du binôme sur sa carte.

## No-gos

- Délais (endormi, fatigué, déchu), PV du boss, XP, niveau : inchangés.
- Pas de nouvel écran d'intro : un texte existant est corrigé (`INTRO_STEP_COUNT` ne bouge pas).
- Boss à l'échéance (31/12) : décision à part.
