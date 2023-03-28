``` mermaid

---
title: Investran Data Island
---
erDiagram
    FUND {
        int FundId PK
        string FundName
    }

    DEAL {
        int DealId PK
        string DealName
    }

    SPECDEAL {
        int FundId PK "FK"
        int DealId PK "FK"
    }

    FUND ||..|{ SPECDEAL: has
    DEAL ||..|{ SPECDEAL: has

```