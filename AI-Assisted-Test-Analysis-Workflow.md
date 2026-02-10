```
flowchart TD
    A[Newman Test Execution] --> B[Test Results<br/>newman-results.json]
    B --> C[jq Filtering & Signal Extraction]
    C --> D[AI Analysis<br/>(LM Studio – Local LLaMA)]
    D --> E[Human QA Review<br/>and Test Improvements]
```