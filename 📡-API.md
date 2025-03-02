## 📋 1. Endpoints disponibles
### 🔍 `GET /api/articles`
- **Description:** Récupère la liste des articles publiés.
- **Réponse:**
   ```json
   {
     "articles": [
       {
         "id": "123",
         "title": "Match OM-PSG",
         "summary": "Résumé du match...",
         "content": "..."
       }
     ]
   }
   ```

### 📝 `POST /api/articles`

-   **Description:** Publie un nouvel article généré.
-   **Corps de la requête:**
    
    ```json
    {
      "title": "string",
      "content": "string",
      "tags": ["sport", "foot"]
    }
    
    ```
    

## 🔑 2. Authentification

-   **Type:** OAuth2 avec tokens JWT.
-   **Scope:** `read:articles`, `write:articles`.

## 🔄 3. Gestion des erreurs

-   **400 Bad Request:** Format JSON invalide.
-   **401 Unauthorized:** Token manquant ou invalide.

## 📋 4. Références

-   [OAuth2](https://oauth.net/2/)