# La Newsletter IA

Mini-site statique qui archive 40 éditions d'une newsletter consacrée à
l'actualité de l'intelligence artificielle. Il est servi directement depuis
la racine, sans build ni dépendance.

## Organisation

- `index.html` : vitrine des couvertures.
- `index-old.html` : sommaire en liste.
- `editions/2025/`, `editions/2026/`, `editions/2027/` : pages HTML et
  couvertures des éditions, rangées par année de parution. Les gabarits
  `n00*.html` restent à la racine de `editions/`.
- `audio/` et `img/` : ressources utilisées par les éditions.
- `outils/` : scripts Python de génération.
- `newsletters/` : archives Markdown de travail.

Le dossier local `Exports PDF/` contient les exports PDF et n'est pas versionné.

## Scripts

- `build-accueil.py` reconstruit `index.html` en intégrant les couvertures.
- `maj-pied-jaquettes.py` met à jour les compteurs de sources des couvertures.
- `recale-chiffre-jaquettes.py` recale le chiffre principal des couvertures.

## Règle éditoriale

Aucun tiret cadratin, jamais.
