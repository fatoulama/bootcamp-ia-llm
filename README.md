#  Sénégal HistoriBot - Expert en Histoire du Sénégal

Ce projet est un chatbot intelligent basé sur une architecture **RAG (Retrieval-Augmented Generation)**. Il permet d'explorer l'histoire du Sénégal, des royaumes précoloniaux jusqu'à nos jours (2025), avec une précision historique garantie par des citations obligatoires.

##  Fonctionnalités
- **Menu Interactif :** Trois volets couverts (Royaumes, Colonisation & Résistance, Indépendance à nos jours).
- **Citations Systématiques :** Chaque réponse est appuyée par des sources (titre et URL).
- **Guardrails :** Limitation des hallucinations. Si l'information n'est pas dans la base de données, le bot indique ses limites.
- **Sortie Structurée :** Les réponses sont traitées via un format JSON interne pour garantir la fiabilité.

##  Architecture Technique


- **Interface :** Streamlit
- **Pipeline RAG :** LangChain
- **Base de Données Vectorielle :** ChromaDB
- **Embeddings :** Multilingue (Sentence-Transformers)
- **LLM :** Google Gemini / Groq (API gratuite)
- **Chunking :** Segments de 700 tokens avec 75 tokens de chevauchement.

##  Structure du Projet
- `/data` : Contient les documents sources (PDF/HTML).
- `app.py` : L'application Streamlit principale.
- `ingestion.py` : Script pour le nettoyage et l'indexation des documents.
- `dataset_manifest.csv` : Liste détaillée des 20+ sources utilisées.
- `requirements.txt` : Liste des dépendances Python.
- `evaluation_qa.csv` : Jeu de test de 30 questions/réponses.

##  Installation
1. Cloner le dépôt :
   ```bash
   git clone [https://github.com/ton-nom/bootcamp-ia-llm.git](https://github.com/ton-nom/bootcamp-ia-llm.git)
