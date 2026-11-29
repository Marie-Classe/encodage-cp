# encodage-cp

Encodage CP
Application web d'encodage (dictée) pour faire des dictées de sons, de mots et de phrases en autonomie pour le CP, calée sur une progression de lecture en 25 semaines.
Syllabes, mots, phrases et mots à apprendre par cœur ; voix de synthèse (Web Speech API, fr-FR) ; clavier de graphèmes progressif ; lignage Seyès 3 mm avec la police Cursive Dumont.
Site statique : `index.html` + `dumont.otf`. Aucune étape de build.
Déployer sur Vercel
Pousser ce dossier sur un dépôt GitHub.
Sur vercel.com : Add New… → Project, importer le dépôt.
Framework Preset : Other. Laisser Build Command et Output Directory vides, puis Deploy.
Modifier la progression
Les semaines sont dans `index.html`, dans la constante `WEEKS` (champs `syll`, `mots`, `phrases`, `coeur`).

