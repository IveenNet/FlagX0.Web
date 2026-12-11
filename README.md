# FlagX0: gestor de feature flags

Aplicación web en **ASP.NET Core (.NET 8)** para gestionar **feature flags**, es decir, interruptores que activan o desactivan funcionalidades de una aplicación sin volver a desplegarla. Cada usuario gestiona sus propios flags desde una interfaz web, y otras aplicaciones pueden consultarlos a través de una API REST.

## Funcionalidades

- **CRUD de flags** desde la interfaz MVC: crear, listar con paginación, editar y borrar (borrado lógico).
- **API REST** (`/api/v1/flags/{flagName}`) para consultar el valor de un flag desde otras aplicaciones.
- **Autenticación con ASP.NET Core Identity**: interfaz web y endpoints de Identity API (`/account/login`, `/account/register`…).
- Cada flag pertenece a un usuario, así que nadie ve ni modifica los flags de otro.
- Documentación de la API con **Swagger** en desarrollo.

## Arquitectura

El proyecto está organizado por capas, siguiendo ideas de Clean Architecture:

```
Core/            # Entidades e interfaces (repositorios, Unit of Work)
Application/     # Casos de uso (crear, obtener, paginar, actualizar, borrar) y DTOs
Infrastructure/  # EF Core: DbContext, repositorios, migraciones
Transversal/     # Respuestas genéricas, paginación, errores
Controllers/     # Controladores MVC
APIs/            # Controladores de la API REST
```

- Patrón **Repositorio + Unit of Work**.
- **Railway Oriented Programming** (Netmentor.ROP) para encadenar operaciones y gestionar errores sin excepciones.
- **AutoMapper** para mapear entidades a DTOs.

## Tecnologías

`.NET 8` · `ASP.NET Core MVC` · `Entity Framework Core` · `MySQL` · `ASP.NET Core Identity` · `Swagger` · `Docker`

## Puesta en marcha

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/IveenNet/FlagX0.Web.git
   cd FlagX0.Web
   ```

2. **Levanta MySQL con Docker.** Copia `.env.example` como `.env`, pon una contraseña y ejecuta:
   ```bash
   docker compose up -d
   ```

3. **Configura la cadena de conexión con user-secrets** (así la contraseña no se sube al repo):
   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=127.0.0.1;Port=4306;Database=flagdb;User=root;Password=TU_CONTRASEÑA;"
   ```

4. **(Opcional) Crea un usuario de prueba**, que solo se genera en entorno de desarrollo:
   ```bash
   dotnet user-secrets set "SeedUser:Email" "tu-usuario@example.com"
   dotnet user-secrets set "SeedUser:Password" "UnaContraseña123"
   ```

5. **Ejecuta la aplicación.** Las migraciones se aplican automáticamente al arrancar:
   ```bash
   dotnet run
   ```

La URL aparece en la consola. Swagger está en `/swagger`.

## Autor

**Iván David Medina Vallez**: [GitHub](https://github.com/IveenNet) · [LinkedIn](https://www.linkedin.com/in/ivan-david-medina-vallez-656779154)
