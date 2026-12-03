<div align="center">

# 🍕 MultiBD

**CRUD de escritorio para comparar una base de datos relacional con una orientada a objetos.**

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%206-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D4?style=flat-square&logo=windows&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

</div>

Aplicación de escritorio en **C# / Windows Forms** que implementa el mismo CRUD sobre dos motores distintos: **SQL Server** (modelo relacional) y **db4o** (modelo orientado a objetos). Al registrar una pizza o un cliente, la app pregunta cuál de los dos usar.

## ✨ Características

- Menú principal con dos módulos: **Pizzería** y **Cliente**.
- CRUD completo: registrar, consultar, actualizar y eliminar.
- Selector de motor antes de registrar: *México (Relacional)* o *Japón (Orientada a Objetos)*.
- La consulta lee de ambos motores y muestra los datos encontrados.
- Las actualizaciones y eliminaciones se aplican a SQL Server y a db4o.
- Base de datos embebida de db4o en archivos `Pizzas.txt` y `Clientes.txt`.
- Modelos `Pizzas` y `Clientes` con constructores y métodos de acceso.

## 🧱 Stack

- **C#** con **.NET 6** (`net6.0-windows`)
- **Windows Forms**
- **SQL Server** mediante `System.Data.SqlClient`
- **db4o** mediante el paquete `db4o-core` 8.1.6

## 🖥️ Requisitos

- Windows 10 u 11.
- [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0).
- SQL Server Express, LocalDB o una instancia completa con autenticación de Windows.
- Visual Studio 2022 (opcional, pero recomendado).

## 🗄️ Preparar SQL Server

Crea la base de datos `Pizzas` y las dos tablas que usa la aplicación:

```sql
CREATE DATABASE Pizzas;
GO
USE Pizzas;
GO

CREATE TABLE Catalogo (
    codigo INT PRIMARY KEY,
    tipo NVARCHAR(50) NOT NULL,
    ingredientes NVARCHAR(200) NOT NULL,
    tamano NVARCHAR(50) NOT NULL,
    rebanadas INT NOT NULL,
    precio DECIMAL(10, 2) NOT NULL
);

CREATE TABLE Clientes (
    id_cliente VARCHAR(20) PRIMARY KEY,
    nombre NVARCHAR(80) NOT NULL,
    apellido NVARCHAR(80) NOT NULL,
    correo NVARCHAR(120) NOT NULL,
    telefono NVARCHAR(30) NOT NULL,
    direccion NVARCHAR(200) NOT NULL
);
```

La cadena de conexión está en `Form1.cs` y `Form2.cs`:

```csharp
Data Source=localhost; Initial Catalog=Pizzas; Integrated Security=True
```

Ajústala si tu instancia tiene otro nombre o necesitas usuario y contraseña.

## 🚀 Ejecución

Con Visual Studio:

1. Abre `MultiBD.sln`.
2. Restaura los paquetes NuGet.
3. Pulsa **F5**.

Desde la terminal de Windows:

```bash
git clone https://github.com/elias12vr/MultiBD.git
cd MultiBD
dotnet restore
dotnet run
```

Los archivos de db4o se crean junto al ejecutable, en `bin/Debug/net6.0-windows/`.

## 🕹️ Uso

1. Elige **Pizzería** o **Cliente** en el menú.
2. Rellena los campos y pulsa **Registrar**; elige el motor en el diálogo.
3. Para **Consultar**, **Actualizar** o **Eliminar**, escribe primero el código o ID del registro.

## 📁 Estructura

```text
.
├── Menu.cs / Menu.Designer.cs          # Menú principal
├── Form1.cs / Form1.Designer.cs        # CRUD de pizzas (Catalogo)
├── Form2.cs / Form2.Designer.cs        # CRUD de clientes
├── Selector.cs / Selector.Designer.cs  # Elección del motor de base de datos
├── Pizzas.cs                           # Modelo de pizza
├── Clientes.cs                         # Modelo de cliente
├── MultiBD.csproj
└── MultiBD.sln
```

## ⚠️ Limitaciones conocidas

Es un proyecto académico, no una aplicación de producción:

- Las sentencias SQL se construyen concatenando texto, lo que abre la puerta a inyección SQL.
- La actualización de `Catalogo` y `Clientes` no filtra por ID, así que modifica **todas** las filas de la tabla.
- No hay validación de tipos ni manejo detallado de errores.
- db4o está descontinuado.

Si quieres reutilizar el proyecto, empieza por parametrizar las consultas y añadir `WHERE` a los `UPDATE`.

---

<div align="center">
  <sub>Hecho por <a href="https://github.com/elias12vr">elias12vr</a></sub>
</div>
