## MED-101 — Exécution des tests en local

* **Ce que j'ai trouvé :** Sur 17 tests unitaires (4 classes), 14 passent et 3 échouent dans `ServiceEmpruntTest` (`un_dvd...`, `une_bd...`, `un_livre...`), tandis que les 3 tests d'intégration (`*IT.java`) sont ignorés (`Skipped: 3`).
* **Ce que j'ai changé :** Aucun code modifié (ticket d'observation et de diagnostic).
* **Pourquoi / Ce qui m'a surpris :** Les 3 tests échouent uniquement parce que nous sommes **lundi** (30/11/2026) : ajouter 7, 14 ou 21 jours retombe un lundi, que le service reporte au mardi, contrairement au test. Les tests d'intégration sont ignorés via `@EnabledIfEnvironmentVariable` (`MEDIATHEQUE_DB_URL`) en l'absence de base PostgreSQL locale.