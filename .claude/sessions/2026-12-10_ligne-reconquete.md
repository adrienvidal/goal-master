# 2026-12-10 · Ligne de reconquête pour l'avatar déchu

## Reprise

```
✅ Fait      Ligne « tu retrouves ton armure » sous le titre du joueur déchu, en prod
⛔ Bloqué    Aucun
🎯 Priorité  Vérifier le boss à 34 PV, puis trancher les 3 cas du boss à l'échéance (31/12)
```

## Réalisé
- Faux bug signalé par Adrien : avatar gris « Écuyer déchu · blessé ». C'est la règle : plus de 7 jours ouvrés sans candidature entre le 19/11 et le 8/12 (base de production lue en lecture seule). Les 4 candidatures du 9/12 seules ne suffisent pas : la reconquête demande 3 candidatures sur 2 jours consécutifs
- Ligne d'aide sous le titre quand le joueur est déchu : `reconquestHint` (`src/game/avatar.ts`), champ `comeback` de la vue joueur, affichée sur l'accueil pour sa propre carte seulement (PR #175, test écrit d'abord, 362 tests verts)
- Mise en production sur accord d'Adrien (PR #176), déploiement Vercel réussi
- Session du 20/11 archivée, ses points ouverts reportés dans `reste-a-faire.md` (le duel du 20/11 à vérifier est abandonné : date passée)

## Reste à faire
- Vérifier le boss à 34 PV, puis trancher les 3 cas du boss à l'échéance (31/12) (backlog)
- Nicolas est déchu aussi (dernière candidature le 19/11) : il verra « 3 candidatures sur 2 jours d'affilée… »
- Backlog : `reste-a-faire.md`

## Blockers
- Aucun

## Décisions
- La ligne de reconquête ne s'affiche que sur sa propre carte, pas sur celle du binôme : elle parle à « tu »
- Pas de maquette pour une ligne de texte sous un titre existant
