## 2️⃣ Architecture.md


### 📂 Layered Architecture
| Layer | Description | Technologies |
|-------|--------------|---------------|
| **UI Layer** | 3D configurator, authentication, account pages | Next.js App Router, TailwindCSS, React Three Fiber |
| **Business Logic** | Draft management, quotation logic, validation | TypeScript modules in `/lib` |
| **Data Access Layer** | ORM and queries | Prisma |
| **Persistence** | Database layer | SQLite (default), compatible with PostgreSQL |
| **Security Layer** | Auth tokens, input validation, cookies | NextAuth, JWT, Zod |
| **DevOps & CI/CD** | Automated builds, tagged releases | GitHub Actions, Release Please |


### 📦 Project Structure
```
katana-forge/
├── app/ # Next.js App Router
├── components/ # UI components
├── lib/ # Business logic & helpers
├── prisma/ # Database schema
├── public/ # Static assets
├── tests/ # Unit & e2e tests
└── .github/workflows/ # CI/CD pipelines
```