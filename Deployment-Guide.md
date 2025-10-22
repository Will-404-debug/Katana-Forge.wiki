## Deployment_Guide.md
### Environment Variables
| Key | Description |
|-----|-------------|
| `DATABASE_URL` | Connection string |
| `JWT_SECRET` | Token signature secret |
| `NEXTAUTH_SECRET` | NextAuth encryption |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | OAuth credentials |
| `BASE_PRICE` | Default quote base price |

### Commands
```bash
npm install
npm run build
npm run start
```
Local development:
```bash
npm run dev
```