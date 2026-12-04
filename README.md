# 30 recruteurs : ton CV lu par 30 ESN, avant qu'il parte

Un skill Claude gratuit pour les développeurs qui passent freelance. Par [Johann | Tech](https://www.instagram.com/techwithjohann/).

Tu colles ton CV (ou ton profil LinkedIn, Malt, Free-Work). Claude le fait lire par 30 recruteurs d'ESN simulés, tirés du vrai marché : lieu, années demandées, stack et télétravail suivent 7 902 missions freelance relevées sur Free-Work (2 novembre 2026). Ou par 30 recruteurs sur une offre que tu colles.

## Ce que tu obtiens

- **Ton score :** combien de recruteurs sur 30 te rappellent.
- **Pourquoi les autres non :** les 3 raisons qui se corrigent, et celles qui ne se corrigent pas (années, lieu, stack).
- **Le haut de ton CV, réécrit**, puis ton score après. Il arrange (années arrondies au-dessus, statut simplifié, mots-clés) sans inventer de diplôme, de certification, d'employeur, de mission ni de techno ; ce que Claude ne sait pas reste entre crochets, à toi de le remplir.
- **La suite, si tu veux :** l'appel du recruteur et l'entretien client, joués.

Exemple, sur un profil de test (Java / Angular, 10 ans, Lille, 18 technos à plat, aucun secteur client) : **2 sur 30** au départ, **3 sur 30** après les crochets remplis, **8 sur 30** en écrivant une mobilité vers Paris qui était vraie.

## Installer

**Claude (claude.ai ou l'app)**
1. Télécharge [`30-recruteurs.zip`](https://github.com/JohannHospice/claude-skills/releases/latest/download/30-recruteurs.zip) (ne le décompresse pas).
2. Paramètres → Capacités → Skills → importer le zip.

**Claude Code :** colle ce lien et dis « installe ce skill ».

```
https://github.com/JohannHospice/claude-skills/tree/main/30-recruteurs
```

Ou à la main : copie le dossier `30-recruteurs` dans `~/.claude/skills/`.

**Sans rien installer :** ouvre [`30-recruteurs/SKILL.md`](30-recruteurs/SKILL.md), copie le texte sous le titre dans une conversation avec Claude, puis colle ton CV. Pour l'appel du recruteur et l'entretien, colle aussi [`apres-le-cv.md`](30-recruteurs/references/apres-le-cv.md).

## Utiliser

Écris « Teste mon CV » et colle ton CV (ou joins-le). Pour une offre précise, colle-la aussi. Le poste visé s'affiche en première ligne : s'il est faux, dis-le et Claude relance.

Tu corriges ton CV, tu le recolles : Claude rejoue les mêmes 30 et te donne les deux scores côte à côte.

## Ce que ce n'est pas

- Une simulation, pas une promesse : aucune mission, aucun entretien, aucun TJM n'est garanti.
- Les 30 recruteurs sont fixes (même grille à chaque passage), pour que ton score avant / après se compare. Ils reflètent le marché des missions en France à une date, pas chaque ESN.
- Pour un stage, une alternance ou un CDI, pas de score sur 30 (le relevé ne mesure que les missions freelance) : tu as les raisons de refus et le haut réécrit.
- Ton CV reste dans ta conversation avec Claude. Le skill est un fichier de consignes : il n'envoie rien à Johann ni ailleurs.

## Et après

Le skill est gratuit. Si ton score reste bas ou si tu bloques à l'appel ou à l'entretien, envoie en DM sur [Instagram](https://www.instagram.com/techwithjohann/) ton score avant / après, tes années et ta date de dispo : Johann te répond.

Licence MIT : [`LICENSE`](LICENSE). Les versions sont dans les [releases](https://github.com/JohannHospice/claude-skills/releases).
