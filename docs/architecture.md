```mermaid
flowchart LR
  Dev[Developer Push] --> GH[GitHub]
  GH --> J[Jenkins Pipeline]
  J --> B[Build & Test]
  B --> S[SonarQube Scan]
  S --> Q{Quality Gate}
  Q -- pass --> D[Docker Image]
  D --> A[AWS Deploy]
  Q -- fail --> F[Fail Pipeline]
