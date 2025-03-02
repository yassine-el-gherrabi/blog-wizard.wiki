## 📋 1. Objectif
Le module RAG permet :
- D’enrichir les prompts avec des données pertinentes via des embeddings.
- D'améliorer la précision des réponses du LLM.

## 📦 2. Composants
- **Embeddings:** Générés à partir des données scrapées et stockés dans Pinecone.
- **LLM:** Utilisation de l'API OpenAI pour générer des articles enrichis.

## 🔄 3. Flow des données
1. **Création d’embeddings:** Conversion des articles en vecteurs avec Pinecone.
2. **Récupération:** Utilisation des embeddings pour enrichir les prompts.
3. **Génération d’article:** Envoi du prompt enrichi à l’API OpenAI.

## 🔧 4. Technologies utilisées
- **Pinecone:** Stockage et recherche des embeddings.
- **OpenAI API:** Génération d'articles à partir des prompts.

## 📋 5. Références
- [Pinecone SDK](https://docs.pinecone.io/)
- [OpenAI API](https://platform.openai.com/docs/)