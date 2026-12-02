# Encodage CP · séances

Application web d'encodage (dictée) pour le CP, calée sur une progression de lecture en 25 semaines.
Chaque semaine du calendrier affiche les séances de dictée (leçon, modelage, entraînements, évaluations) tirées du tableau de répartition. Voix de synthèse (Web Speech API, fr-FR), clavier de graphèmes progressif, lignage Seyès 3 mm avec la police Cursive Dumont.

Site statique : `index.html` + `dumont.otf`. Aucune étape de build.

## Déployer sur Vercel
1. Pousser ce dossier sur un dépôt GitHub.
2. Sur vercel.com : *Add New… → Project*, importer le dépôt.
3. *Framework Preset* : **Other**. Laisser *Build Command* et *Output Directory* vides, puis *Deploy*.

## Modifier la progression
Le calendrier, les séances et leur contenu sont dans `index.html`, dans la constante `PLAN`.

## Police
La police Cursive Dumont (`dumont.otf`) a été fournie par l'enseignante : vérifier sa licence avant de rendre le dépôt public.
