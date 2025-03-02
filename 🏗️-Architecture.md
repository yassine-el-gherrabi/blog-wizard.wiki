## 🌐 1. Vue d'ensemble
Le projet suit une architecture microservices pour assurer modularité et scalabilité :
- **API Gateway:** Gère l’authentification (OAuth2) et le routage.
- **Microservices:** Modules dédiés (Scraping, RAG, LLM, Génération d'images).
- **CI/CD:** GitHub Actions pour le linting, les tests et le déploiement.

## 📦 2. Composants principaux
### 2.1. Backend
- **Langage:** Rust.
- **Microservices:**
   - `Scraping` — Récupération et stockage des données.
   - `RAG` — Gestion des embeddings via Pinecone.
   - `LLM` — Intégration avec OpenAI API pour la génération d’articles.

### 2.2. Bases de données
- **MongoDB:** Stockage des données scrapées.
- **PostgreSQL:** Données relationnelles (utilisateurs, connecteurs).
- **Pinecone:** Stockage des embeddings.

## 🔄 3. Flow des données
1. Scraping des données → Stockage dans MongoDB.
2. Génération d'embeddings → Stockage dans Pinecone.
3. Envoi du prompt enrichi au LLM → Article stocké dans MongoDB.
4. Publication via connecteurs ou snippets.

## 🔒 4. Sécurité
- **Authentification:** OAuth2 avec tokens JWT.
- **Chiffrement:** SSL pour les échanges API.

## 📋 5. Liens connexes
- [API](https://github.com/TON_REPO/wiki/API)
- [RAG](https://github.com/TON_REPO/wiki/RAG)
