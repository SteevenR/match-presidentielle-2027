# Mon match présidentielle 2027

Questionnaire sur une cinquantaine de mesures : pour chacune, tu dis « c'est bien », « pas bien » ou « sans avis », et la page classe les candidats selon leur proximité avec tes réponses.

👉 **Tester : https://steevenr.github.io/match-presidentielle-2027/**

- Tout est calculé dans ton navigateur : aucune requête externe, aucun cookie, rien n'est enregistré ni envoyé.
- Un seul fichier, `index.html`, sans dépendance ni build.
- C'est un outil d'aide à la réflexion, pas une consigne de vote.

## Contribuer

Les positions des candidats sont simplifiées (+1 pour, −1 contre, 0 inconnu/flou) et les programmes évoluent. Les corrections sont bienvenues :

- **Position erronée ou dépassée** → ouvre une [issue](https://github.com/SteevenR/match-presidentielle-2027/issues/new) avec la mesure, le candidat et **une source** (programme officiel ou article de presse daté de préférence).
- **Question de méthode, mesure à ajouter, débat** → [Discussions](https://github.com/SteevenR/match-presidentielle-2027/discussions).
- **Correction directe** → pull request sur `index.html`.

### Où sont les données

Dans `index.html`, dans le `<script>` :

- `C` : la liste des candidats, dans l'ordre des colonnes.
- `T` : les thèmes et leurs mesures, au format `[id, titre, description, [positions des 10 candidats]]`. L'ordre des positions suit celui de `C` : Mélenchon, Glucksmann, Roussel, Attal, Philippe, Retailleau, Lisnard, Le Pen, Zemmour, Riner.
- `SRC` : les sources affichées en bas de page.

Merci d'indiquer la source de chaque changement de position dans la description de la PR. Les contributions restent neutres : on décrit ce que les candidats proposent, sans juger.
