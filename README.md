# Sénégal – Maroc : la finale sous enquête

Une timeline interactive pour comprendre la finale de la CAN 2025 (Rabat, 18 janvier 2026) et ses suites : comment chaque acteur (arbitre, commissaire, coordinateur, Jury disciplinaire, Jury d'appel de la CAF, TAS) a lu les mêmes faits.

## Principe

- **Au centre**, les faits du match, dans l'ordre chronologique.
- **Sous chaque fait**, une carte par acteur. Sa position indique à qui sa lecture profite : à gauche le Sénégal, à droite le Maroc, au centre personne.
- **Un tap sur une carte** déplie la justification, avec un lien vers le document officiel et vers la presse.
- **Un tap sur un acteur** en haut affiche qui il est et met ses cartes en évidence.
- **En bas** : les trois verdicts successifs, puis la position de chaque fédération.

## Organisation

```
can-2025-enquete/
├── site/                  # la page publiée
│   ├── index.html         # mise en forme et affichage
│   └── data.json          # toutes les données : acteurs, faits, lectures, verdicts, sources
├── sources/               # documents officiels (PDF)
└── .github/workflows/     # publication automatique de site/ sur GitHub Pages
```

Pour corriger ou ajouter un avis, on modifie uniquement `site/data.json`. Chaque modification de `site/` republie la page automatiquement.

### Modifier une lecture

Chaque lecture dans `site/data.json` suit ce format :

```json
{
  "acteur": "tas",
  "camp": "SEN",
  "court": "Retrait temporaire",
  "detail": "Texte affiché quand la carte est dépliée.",
  "source": "g360",
  "doc": "tas_sentence",
  "page": 46,
  "para": "164-165"
}
```

- `camp` : `SEN`, `MAR` ou `NEUTRE`. C'est lui qui décide de la position de la carte.
- `source` : clé d'un article de presse dans `sources`.
- `doc` : clé d'un document officiel dans `documents`.
- `page` : numéro de page dans le document officiel. Renseigné, le lien ouvre le PDF à cette page.
- `para` : numéro du paragraphe (§) dans le document, affiché à côté de la page.

## Voir la page en local

La page charge `data.json`, il faut donc un petit serveur :

```bash
cd site
python3 -m http.server
```

Puis ouvrir http://localhost:8000.

## Sources

Les rapports de l'arbitre, du commissaire et du coordinateur ne sont pas publics. Ils sont connus par les citations qu'en font la décision d'appel de la CAF et la sentence du TAS (TAS 2026/A/12295), relayées par la presse. La liste complète des sources est en bas de la page.

## Référence principale

La sentence du TAS (`sources/12295 sentence finale.pdf`, 53 pages) cite mot pour mot :

- les rapports de l'arbitre (§ 8, p. 3), du commissaire (§ 9, p. 4) et du coordinateur général (§ 10, p. 4) ;
- les motifs du Jury disciplinaire (§ 16, p. 5-7) et du Jury d'appel (§ 22, p. 8-10) ;
- son propre raisonnement (§ 138-184, p. 41-50) et son dispositif (p. 53).
