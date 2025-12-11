# Instrucciones para ejecutar el proyecto *Library API*

Este proyecto corresponde a una *API* creada con *ASP.NET Core (.NET 8)* y utiliza *MySQL/MariaDB* como motor de base de datos.  
A continuación se describen los pasos necesarios para preparar el entorno y poner la aplicación en funcionamiento.

---

## Requisitos previos

### 1. Comprueba que tienes instalado el SDK de .NET 8

Verifica que tu sistema cuenta con la versión 8 del SDK de .NET instalada:

```powershell
dotnet --version
```

Si no tienes .NET 8 instalado, descárgalo desde [dot.net](https://dot.net).

### 2. Confirma el acceso a una base de datos MySQL o MariaDB

Asegúrate de disponer de los datos de conexión necesarios:

- **Servidor** (host): ejemplo `localhost` o `127.0.0.1`
- **Puerto**: típicamente `3306`
- **Nombre de base de datos**: nombre de la BD a utilizar
- **Usuario**: usuario con permisos para crear/modificar tablas
- **Contraseña**: contraseña del usuario

### 3. Instala la CLI de Entity Framework Core (opcional)

Esta herramienta permite ejecutar migraciones y otros comandos relacionados con la base de datos:

```powershell
dotnet tool install --global dotnet-ef
```

Si ya la tienes instalada, puedes actualizar a la última versión:

```powershell
dotnet tool update --global dotnet-ef
```

---

## Configuración del proyecto

### 4. Configura el archivo de entorno `.env`

1. Duplica el archivo `.env.example`:
   ```powershell
   Copy-Item ".env.example" ".env"
   ```

2. Abre el archivo `.env` y reemplaza las variables con tus credenciales de conexión:
   ```
   BD_HOST=localhost
   DB_PORT=3306
   DB_NAME=base_de_datos
   DB_USER=root
   DB_PASSWORD=tu_contraseña
   ```

### 5. Crea la base de datos en MySQL/MariaDB

Antes de iniciar la aplicación, asegúrate de que la base de datos requerida exista. Ejecuta en tu servidor MySQL:

```sql
CREATE DATABASE library_db;
```

---

## Ejecución del proyecto

### 6. Aplica las migraciones de Entity Framework

```powershell
dotnet ef database update --project src\Library.Infrastructure\Library.Infrastructure.csproj --startup-project src\Library.API\Library.API.csproj
```

### 7. Inicia la aplicación

```powershell
dotnet run --project src\Library.API\Library.API.csproj
```

### 8. Accede a la API

Una vez que la aplicación esté ejecutándose, abre tu navegador y dirígete a:

```
http://localhost:5185/swagger
```

Aquí podrás ver y probar todos los endpoints disponibles mediante Swagger UI.

---

## Información adicional

**Puerto por defecto**: `http://localhost:5185`  
**Swagger UI**: `http://localhost:5185/swagger`

Si el puerto es diferente, revisa la salida de `dotnet run` para ver la URL exacta.

Para más detalles sobre los endpoints y ejemplos de uso, consulta la sección de [Ejemplos rápidos de uso](#ejemplos-rápidos-de-uso) más adelante en este README.