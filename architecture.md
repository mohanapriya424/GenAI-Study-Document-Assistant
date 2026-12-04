# System Architecture
```mermaid
flowchart TD
    A[User] --> B[Gradio Chat Interface]
    B --> C[Rule-Based Tool Selection]
    C --> D[Semantic Search]
    C --> E[Calculator Tool]
    D --> F[FAISS Vector Database]
    F --> G[Retrieved Information]
    E --> H[Calculation Result]
    G --> I[Response Processing]
    H --> I
    I --> J[Agent Memory]
    J --> K[Assistant Response]
