## 📋 1. Objectif
Le module de scraping est responsable de :
- Récupérer des données structurées depuis des APIs externes.
- Stocker ces données dans la collection `scraped_data` de MongoDB.

## 🔧 2. Technologies utilisées
- **Langage:** Rust.
- **Bibliothèques:** `reqwest` pour les requêtes HTTP, `serde` pour le parsing JSON.

## 🛠️ 3. Fonctionnement
1. **Requête API:** Utilisation de `reqwest` pour interroger des APIs externes.
2. **Parsing JSON:** Transformation des réponses en objets Rust via `serde`.
3. **Stockage:** Enregistrement des données dans MongoDB.

## 🛑 4. Limitations et bonnes pratiques
- **Rate Limiting:** Respecter les quotas d’appels des APIs.
- **Timeout:** Configurer un timeout de 10s pour les appels externes.

## 📋 5. Références
- [MongoDB Rust SDK](https://docs.rs/mongodb/)