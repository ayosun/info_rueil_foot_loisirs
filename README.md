# Rueil Foot · Saison 2026-2027

Infographie des stats du foot du dimanche, générée automatiquement à partir du fichier Excel.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Le site (tout est dedans : design, calculs, graphiques) |
| `Rueil_Foot.xlsx` | Les données, lues en direct par le site (onglet **DATA**) |

## Mettre en ligne sur GitHub Pages

1. Crée un dépôt sur GitHub (ex. `rueil-foot`), public.
2. *Add file → Upload files* : dépose `index.html`, `Rueil_Foot.xlsx` et ce `README.md`, puis *Commit changes*.
3. *Settings → Pages* → Source : **Deploy from a branch** → Branch : `main` / `(root)` → *Save*.
4. Après 1-2 minutes, le site est dispo sur `https://<ton-pseudo>.github.io/rueil-foot/`.

## Mettre à jour après chaque dimanche

1. Remplis ton Excel comme d'habitude (onglet DATA : joueurs à gauche, résultat du match à droite).
2. Sur GitHub : *Add file → Upload files* → dépose le nouveau fichier en le nommant **exactement** `Rueil_Foot.xlsx` → *Commit*.
3. Le site se met à jour tout seul (rafraîchis la page).

Si tu veux un autre nom de fichier, change la ligne `const EXCEL_FILE = "Rueil_Foot.xlsx";` en haut du script dans `index.html`.

## Ce que le site lit dans l'onglet DATA

- Colonnes **A à D** : Date du match, Nom du joueur, Équipe (Bleu/Blanc), Buts
- Colonnes **I à M** : Date du match, Équipe gagnante (Bleu/Blanc/Nul), Total buts, Buts Bleu, Buts Blanc

Les autres onglets (RECAP, CLASSEMENT…) ne sont pas utilisés : tout est recalculé par le site.

Règles : victoire 3 pts, nul 1 pt, défaite 0. Un match daté du lundi est rattaché au dimanche précédent (cas des dimanches à 2 matchs), donc la présence est comptée par dimanche.

## Astuces

- Lien direct vers la fiche d'un joueur : `.../#joueur=Younas`
- En ouvrant `index.html` en local (double-clic), le site utilise les données intégrées de la dernière version ; en ligne il lit toujours l'Excel.
