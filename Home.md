Welcome to the Test2 wiki.

```mermaid
info

flowchart LR
  %% Six Subsystems as C4 Containers (simplified)
  DE[Data Engineering]
  IA[Information Architecture]
  BA[Business Analysis]
  BI[Business Intelligence]
  DS[Data Science]
  AI[AI]

  %% Data flows (relationships)
  DE -->|Curated datasets\n(Batch: Parquet/Delta)| IA
  IA -->|Canonical schema + semantic model\n(SQL/Metadata)| BA
  BA -->|Metrics definitions\n(Metrics layer / SQL views)| BI

  BA -->|Feature definitions / business rules\n(Feature view spec)| DS
  DE -->|Feature datasets\n(Batch/Stream)| DS

  DS -->|Trained model artifacts\n(Model registry)| AI
  AI -->|Predictions + inference logs\n(Stream: events)| DE


