# Versionamiento y Detalles Técnicos

  ## Stack y versiones

  ### Backend
  - **.NET SDK:** 10.0.400
  - **ASP.NET Core:** net10.0
  - **Entity Framework Core:** 10.0.11 (SqlServer, Design, Tools)
  - **Microsoft.AspNetCore.Authentication.JwtBearer:** 10.0.11
  - **BCrypt.Net-Next:** 4.2.0
  - **Swashbuckle.AspNetCore (Swagger):** 6.9.0
  - **Base de datos:** SQL Server LocalDB (`(localdb)\MSSQLLocalDB`)

  ### Frontend
  - **Node.js:** v22.19.0
  - **Angular:** 20.3.30
  - **TypeScript:** 5.8.2
  - **PrimeNG:** 20.4.0
  - **RxJS:** 7.8.0
  - **Chart.js:** 4.5.1

  ## Ejecutar el proyecto localmente

  ### Backend
  cd bdo-sales-app-backend/bdo-sales-app-backend
  dotnet user-secrets set "Jwt:Key" "<tu-clave-secreta>"
  dotnet ef database update
  dotnet run --urls "http://localhost:5199"
  Swagger disponible en: http://localhost:5199/swagger

  ### Frontend
  cd bdo-sales-app-frontend
  npm install
  npx ng serve --port 4200
  Aplicación disponible en: http://localhost:4200

  ## Usuarios demo

  | Rol    | Email               | Password   |
  |--------|---------------------|------------|
  | ADMIN  | admin@example.com   | Admin123!  |
  | CLIENT | client@example.com  | Client123! |

  ## Endpoints principales

  | Recurso   | Endpoints |
  |-----------|-----------|
  | Auth      | `POST /api/auth/login`, `POST /api/auth/register` |
  | Products  | `GET /api/products`, `GET /api/products/{id}`, `POST /api/products`, `PUT /api/products/{id}`, `DELETE /api/products/{id}` |
  | Sales     | `POST /api/sales`, `GET /api/sales`, `GET /api/sales/{id}` |
  | Dashboard | `GET /api/dashboard/summary`, `GET /api/dashboard/sales-by-day`, `GET /api/dashboard/top-products` |

  ## Roles y permisos

  - **ADMIN:** gestión de productos (CRUD), consulta de todas las ventas, dashboard.
  - **CLIENT:** consulta de catálogo, carrito de compras, compra, consulta de su propio historial de ventas.