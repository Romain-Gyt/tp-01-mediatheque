## MED-101 — Exécution des tests en local

* **Ce que j'ai trouvé :** Sur 17 tests unitaires (4 classes), 14 passent et 3 échouent dans `ServiceEmpruntTest` (`un_dvd...`, `une_bd...`, `un_livre...`), tandis que les 3 tests d'intégration (`*IT.java`) sont ignorés (`Skipped: 3`).
* **Ce que j'ai changé :** Aucun code modifié (ticket d'observation et de diagnostic).
* **Pourquoi / Ce qui m'a surpris :** Les 3 tests échouent uniquement parce que nous sommes **lundi** (30/11/2026) : ajouter 7, 14 ou 21 jours retombe un lundi, que le service reporte au mardi, contrairement au test. Les tests d'intégration sont ignorés via `@EnabledIfEnvironmentVariable` (`MEDIATHEQUE_DB_URL`) en l'absence de base PostgreSQL locale.

## MED-102 — CI GitHub Actions et sensibilité à la casse

* **Ce que j'ai trouvé :** Sur Ubuntu, `GrilleTarifaireTest` échoue (`Configuration introuvable dans le classpath : /penalites.properties`) car le fichier dans `src/main/resources/` comportait une majuscule.
* **Ce que j'ai changé :** Ajout du workflow `.github/workflows/ci.yml` (Java 21 Temurin sur `ubuntu-latest`) et renommage du fichier en minuscules (`penalites.properties`) en deux étapes via `git mv` et un fichier temporaire.
* **Pourquoi / Ce qui m'a surpris :** Windows étant insensible à la casse, le bug passait inaperçu en local depuis juin et Git ignorait un simple renommage de majuscule sans passer par un nom intermédiaire.