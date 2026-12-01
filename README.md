# Expense.SIB · Flutter app

Phone app for field staff. API: [SIB_mobileApp-back-](https://github.com/mohamedmabsout/SIB_mobileApp-back-).

```mermaid
flowchart LR
  L[Login] --> R{Role}
  R --> E[Employee dashboard<br/>tasks · daily log · expenses · leave]
  R --> M[Manager dashboard<br/>projects · assignments · approvals · stock]
  E --> Q[(Offline queue)]
  Q -- network back --> API[Spring Boot API]
  M --> API
```

| Folder | What it holds |
|---|---|
| `lib/screens/` | 34 screens: dashboards, projects, tasks, clients, equipment, expenses, leave |
| `lib/services/` | authentication, role guard |
| `lib/models/` | data classes and the offline queue |
| `lib/config/` | Dio HTTP client, environment |

```bash
flutter pub get
flutter run
```

Create your own `.env`; never commit keys.
