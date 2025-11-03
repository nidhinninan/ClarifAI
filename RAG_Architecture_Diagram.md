graph TD
    subgraph User Interface
        U[/"User (Employee)"/]
        A[/"Admin"/]
        WebApp[("AWS Amplify Web App \n (React/Vue/Angular)")]
        U -- "1. Logs in & queries documents" --> WebApp
        A -- "2. Logs in & uploads documents" --> WebApp
    end

    subgraph Authentication
        Cognito[("Amazon Cognito \n User Pools for Authentication")]
        WebApp -- "Handles Auth" --> Cognito
    end

    subgraph "API Layer"
        APIGW[("Amazon API Gateway \n (REST API)")]
        WebApp -- "3. User sends query (API Call)" --> APIGW
        WebApp -- "4. Admin uploads document (API Call)" --> APIGW
    end

    subgraph "Backend Compute & Pipelines"
        subgraph "Query Pipeline"
            QueryLambda[("AWS Lambda \n Query Handler")]
            APIGW -- "5. /query endpoint" --> QueryLambda
            QueryLambda -- "6. Invokes Bedrock KB" --> BedrockKB
            BedrockKB -- "11. Returns generated answer" --> QueryLambda
            QueryLambda -- "12. Returns answer to frontend" --> APIGW
            APIGW -- "13. Displays result" --> WebApp
        end

        subgraph "Data Ingestion Pipeline"
            UploadLambda[("AWS Lambda \n Upload Handler")]
            APIGW -- "14. /upload endpoint" --> UploadLambda
            UploadLambda -- "15. Puts document in S3" --> S3Source
        end
    end

    subgraph "Knowledge Base & Data Store"
        BedrockKB[("Amazon Bedrock \n Knowledge Base & Flow")]
        S3Source[("S3 Bucket \n Raw Document Storage")]
        TitanEmbed[("Amazon Titan Embeddings \n Converts text to vectors")]
        OpenSearch[("Amazon OpenSearch Serverless \n Vector Database")]
        Claude[("Foundation Model \n e.g., Anthropic Claude")]

        S3Source -- "16. Source for Knowledge Base" --> BedrockKB
        BedrockKB -- "17. Syncs data: chunks & creates embeddings" --> TitanEmbed
        TitanEmbed -- "18. Stores vectors" --> OpenSearch
        
        BedrockKB -- "7. Retrieves relevant documents" --> OpenSearch
        OpenSearch -- "8. Returns document chunks" --> BedrockKB
        BedrockKB -- "9. Augments prompt with context" --> Claude
        Claude -- "10. Generates answer" --> BedrockKB
    end

    style WebApp fill:#FF9900,stroke:#333,stroke-width:2px
    style Cognito fill:#FF9900,stroke:#333,stroke-width:2px
    style APIGW fill:#FF9900,stroke:#333,stroke-width:2px
    style QueryLambda fill:#FF9900,stroke:#333,stroke-width:2px
    style UploadLambda fill:#FF9900,stroke:#333,stroke-width:2px
    style S3Source fill:#2E73B8,stroke:#333,stroke-width:2px
    style BedrockKB fill:#C71585,stroke:#333,stroke-width:2px
    style TitanEmbed fill:#C71585,stroke:#333,stroke-width:2px
    style Claude fill:#C71585,stroke:#333,stroke-width:2px
    style OpenSearch fill:#2E73B8,stroke:#333,stroke-width:2px

### How to View the Diagram

You can view this diagram in a few ways:
1.  **Cursor**: If you have the Mermaid extension installed in Cursor, you can open the preview for `RAG_Architecture_Diagram.md`.
2.  **Online Mermaid Editors**: Copy the code inside the `mermaid` block and paste it into an online editor like [Mermaid Live](https://mermaid.live).
3.  **GitHub**: If you commit this file to a GitHub repository, GitHub will automatically render the diagram in the markdown view.
