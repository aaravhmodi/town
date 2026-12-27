# town

## Architecture diagram

```mermaid
flowchart TD

subgraph group_browser_ui["Browser UI"]
  node_simulator_page["Simulator page<br/>[index.html]"]
  node_town_controls_and_rendering["Town controls and rendering<br/>[app.js]"]
end

subgraph group_backend_api["Backend API"]
  node_fastapi_endpoints["FastAPI endpoints<br/>[main.py]"]
  node_town_data_models["Town data models<br/>[models.py]"]
end

subgraph group_simulation["Simulation"]
  node_townsimulator["TownSimulator<br/>[simulation.py]"]
  node_semantic_affinity["Semantic affinity<br/>[nlp.py]"]
  node_gemini_text_generation["Gemini text generation<br/>[gemini.py]"]
end

node_simulator_user(("Simulator user"))
node_gemini_api{{"Gemini API"}}

node_simulator_user -->|"opens page"| node_simulator_page
node_simulator_page -->|"loads script"| node_town_controls_and_rendering
node_town_controls_and_rendering -->|"calls API"| node_fastapi_endpoints
node_fastapi_endpoints -->|"generates town"| node_townsimulator
node_fastapi_endpoints -->|"validates models"| node_town_data_models
node_townsimulator -->|"builds snapshots"| node_town_data_models
node_townsimulator -->|"scores rumor affinity"| node_semantic_affinity
node_townsimulator -->|"requests narrative"| node_gemini_text_generation
node_gemini_text_generation -->|"generates text"| node_gemini_api

click node_simulator_page "https://github.com/aaravhmodi/town/blob/main/index.html"
click node_town_controls_and_rendering "https://github.com/aaravhmodi/town/blob/main/app.js"
click node_fastapi_endpoints "https://github.com/aaravhmodi/town/blob/main/backend/main.py"
click node_town_data_models "https://github.com/aaravhmodi/town/blob/main/backend/models.py"
click node_townsimulator "https://github.com/aaravhmodi/town/blob/main/backend/simulation.py"
click node_semantic_affinity "https://github.com/aaravhmodi/town/blob/main/backend/nlp.py"
click node_gemini_text_generation "https://github.com/aaravhmodi/town/blob/main/backend/gemini.py"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_simulator_page,node_town_controls_and_rendering,node_simulator_user toneBlue
class node_fastapi_endpoints,node_town_data_models toneAmber
class node_townsimulator,node_semantic_affinity,node_gemini_text_generation,node_gemini_api toneMint
```

Drawn from the code by [GitDiagram](https://gitdiagram.com/aaravhmodi/town), where you can explore it.
