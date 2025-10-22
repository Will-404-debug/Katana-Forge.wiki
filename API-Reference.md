## 6️⃣ API_Reference.md
### Authentication
| Endpoint | Method | Description |
|-----------|---------|-------------|
| `/api/auth/register` | POST | Create user |
| `/api/auth/login` | POST | Authenticate |
| `/api/auth/logout` | POST | Logout |
| `/api/auth/me` | GET | Fetch user profile |

### Katana Management
| Endpoint | Method | Description |
|-----------|---------|-------------|
| `/api/katanas` | GET | List user’s katanas |
| `/api/katanas` | POST | Save new katana |
| `/api/katanas/:id` | PUT | Update existing katana |
| `/api/katanas/:id` | DELETE | Delete katana |

### Quotes & Preferences
| Endpoint | Method | Description |
|-----------|---------|-------------|
| `/api/quotes` | POST | Calculate price and ETA |
| `/api/preferences/background` | PUT | Update user background color |