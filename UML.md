# 🔄 Diagramme de Séquence : Flux de Génération d'Histoire

Ce diagramme illustre le cycle de vie complet d'une requête utilisateur, depuis le formulaire frontend jusqu'à la génération finale des assets multimédias par les agents.

```mermaid
sequenceDiagram
    autonumber
    participant U as 👤 Utilisateur
    participant F as 🌐 FastAPI
    participant G as 📊 LangGraph
    participant M as 🤖 Manager
    participant W as ✍️ Writer
    participant MO as ⚖️ Moderator
    participant P as 🎨 Painter
    participant S as 🗣️ Speech
    participant T as 🌍 Translator
    participant DB as 🗄️ PostgreSQL
    participant API as ☁️ APIs Externes

    Note over U, F: Phase 1 : Initialisation
    U->>F: POST /create (age, theme, durée)
    F->>G: Initialise StoryState
    
    Note over G, M: Phase 2 : Planification
    G->>M: Appel Manager Agent
    M->>API: Groq API (Llama)
    API-->>M: Plan JSON (titre, chapitres)
    M-->>G: State + Plan

    Note over G, T: Phase 3 : Boucle de Production (Orchestrateur)
    loop Pour chaque chapitre
        G->>W: Appel Writer Agent
        W->>API: Groq API (rédaction)
        API-->>W: Texte du chapitre
        W-->>G: State + contenu

        G->>MO: Appel Moderator Agent
        MO->>API: Groq API (validation)
        API-->>MO: OK / Rejeté
        
        alt Texte Rejeté (Auto-Correction)
            MO-->>G: Feedback
            G->>W: Réécriture demandée (Loop)
        else Texte Approuvé
            MO-->>G: Validé
        end

        par Génération Parallèle (Background Tasks)
            G->>P: Appel Painter Agent
            P->>API: Replicate API (image)
            API-->>P: URL image
            P-->>G: State + image_url

            G->>S: Appel Speech Agent
            S->>API: ElevenLabs API (TTS)
            API-->>S: Fichier audio
            S-->>G: State + audio_path

            G->>T: Appel Translator Agent
            T->>API: Groq API (traduction)
            API-->>T: Textes traduits
            T-->>G: State + traductions
        end
    end

    Note over G, U: Phase 4 : Persistance & Livraison
    G->>DB: Sauvegarde Story + Chapters
    DB-->>G: Confirmation
    G-->>F: Histoire complète
    F-->>U: Redirection /story/{id}