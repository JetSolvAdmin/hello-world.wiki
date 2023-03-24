``` mermaid

sequenceDiagram

    actor User
    participant UMS as User Management
    participant ESS as Expense Submission

    User ->> UMS: Authenticate
    UMS ->> User: Authorization

    alt Role = User
      UMS ->> ESS: Create and submit
      UMS ->> ESS: Approve if designated
      UMS ->> ESS: View history
    else Role = Admin
      UMS ->> ESS: ALL "User" role items
      UMS ->> ESS: Create and submit as others
      UMS ->> UMS: Create and edit users
    end

```