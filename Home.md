Welcome to the Elyanna wiki!
```mermaid
graph TD
A[User Input] --> B[Prompt Builder + Context Memory]
B --> C[Phi-4-mini]
C --> D[Response to User]
D --> E[RL Feedback Engine]
E --> F[Update Memory / Knowledge Graph]
F --> B
```