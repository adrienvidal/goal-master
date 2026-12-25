# 2026-12-25 · Guérison simple du héros

## Reprise

```
✅ Fait      3 candidatures et le héros perd tous ses malus, en prod
⛔ Bloqué    Aucun
🎯 Priorité  Trancher le duel final de l'objectif (échéance 31/12)
```

## Réalisé
- Demande d'Adrien : retrouver son personnage sans malus après quelques candidatures
- Déchu : 3 candidatures depuis la chute, le même jour ou non (`avatarState`, `comebackLeft`)
- Blessé : 3 candidatures du joueur depuis le duel perdu, ou le boss suivant à terre (`woundLeft`, remplace `isWounded`)
- Une seule ligne sous le titre pour les deux malus (`recoveryHint`) ; textes du duel, de la notification et de l'intro corrigés ; « Encore N coups pour guérir » retiré de la carte du boss
- Parcours joué en local sur une base jetable (déchu et blessé, 3 ajouts, « Retour en grâce »)
- Mise en production sur accord d'Adrien (PR #178, #179), déploiement Vercel réussi
- Session du 21/11 archivée, son point ouvert est dans `reste-a-faire.md`

## Reste à faire
- Boss à l'échéance (31/12) : deux cas à trancher (backlog)

## Blockers
- Aucun

## Décisions
- 3 candidatures pour les deux malus (accord d'Adrien) ; la guérison du bandage est personnelle
- Pas de nouvel écran d'intro : un texte existant est corrigé
