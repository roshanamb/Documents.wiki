## 🏗️ Architecture

This project follows **Clean Architecture** principles with clear separation of concerns:

```
ECommerce/
├── ECommerce.Domain/          # Enterprise business rules
│   ├── Entities/              # Domain entities (Product, Order, Customer, OrderItem)
│   ├── Enums/                 # Domain enumerations (OrderStatus)
│   └── Repositories/          # Repository interfaces
│
├── ECommerce.Application/     # Application business rules
│   ├── DTOs/                  # Data Transfer Objects
│   └── Services/              # Business logic services
│       ├── Interfaces/        # Service contracts
│       └── Implementations/   # Service implementations
│
├── ECommerce.Infrastructure/  # External concerns
│   ├── Data/                  # Database context
│   └── Repositories/          # Repository implementations
│   └── Migrations/            # DB Migration
│   └── Caching/               # Redis Caching implementations
│
└── ECommerce.API/            # Presentation layer
    ├── Controllers/          # API endpoints
    └── Program.cs            # Application entry point
```

### Architecture Layers

1. **Domain Layer**: Contains core business entities, enums, and repository interfaces. No dependencies on other layers.
2. **Application Layer**: Contains business logic, DTOs, and service interfaces. Depends only on Domain layer.
3. **Infrastructure Layer**: Handles data persistence and external dependencies. Implements repository interfaces.
4. **API Layer**: Presentation layer exposing RESTful endpoints. Depends on Application and Infrastructure layers.

## 📚 API Documentation

Once the application is running, access the interactive API documentation at `/swagger`.

### Available Endpoints

#### Products
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `POST /api/products` - Create new product
- `PUT /api/products/{id}` - Update product
- `DELETE /api/products/{id}` - Delete product

#### Customers
- `GET /api/customers` - Get all customers
- `GET /api/customers/{id}` - Get customer by ID
- `POST /api/customers` - Create new customer
- `PUT /api/customers/{id}` - Update customer
- `DELETE /api/customers/{id}` - Delete customer

#### Orders
- `GET /api/orders` - Get all orders
- `GET /api/orders/{id}` - Get order by ID
- `POST /api/orders` - Create new order
- `PUT /api/orders/{id}` - Update order
- `DELETE /api/orders/{id}` - Delete order

#### Order Items
- `GET /api/orderitems` - Get all order items
- `GET /api/orderitems/{id}` - Get order item by ID
- `POST /api/orderitems` - Create new order item
- `PUT /api/orderitems/{id}` - Update order item
- `DELETE /api/orderitems/{id}` - Delete order item

## 📁 Project Structure

```
ECommerce/
├── ECommerce.sln                          # Solution file
├── ECommerce.API/                         # Web API project
│   ├── Controllers/                       # API controllers
│   │   ├── ProductsController.cs
│   │   ├── CustomersController.cs
│   │   ├── OrdersController.cs
│   │   └── OrderItemsController.cs
│   ├── Program.cs                         # Application startup
│   ├── appsettings.json                   # Configuration
│   └── ECommerce.API.csproj
├── ECommerce.Application/                 # Application layer
│   ├── DTOs/                              # Data Transfer Objects
│   │   ├── ProductDto.cs
│   │   ├── CustomerDto.cs
│   │   ├── OrderDto.cs
│   │   └── OrderItemDto.cs
│   ├── Services/
│   │   ├── Interfaces/                    # Service contracts
│   │   └── Implementations/               # Service implementations
│   └── ECommerce.Application.csproj
├── ECommerce.Domain/                      # Domain layer
│   ├── Entities/                          # Domain entities
│   │   ├── Product.cs
│   │   ├── Customer.cs
│   │   ├── Order.cs
│   │   └── OrderItem.cs
│   ├── Enums/
│   │   └── OrderStatus.cs
│   ├── Repositories/                      # Repository interfaces
│   └── ECommerce.Domain.csproj
└── ECommerce.Infrastructure/              # Infrastructure layer
    ├── Data/
    │   └── AppDbContext.cs               # Database context
    ├── Repositories/                      # Repository implementations
    │   ├── ProductRepository.cs
    │   ├── CustomerRepository.cs
    │   ├── OrderRepository.cs
    │   └── OrderItemRepository.cs
    └── ECommerce.Infrastructure.csproj
```

<img width="834" height="168" alt="image" src="https://github.com/user-attachments/assets/033824ff-5fa0-4934-91d6-a07049d7d4a5" />

<img width="539" height="351" alt="image" src="https://github.com/user-attachments/assets/c2a301ce-80a8-4a42-a072-b94a5a2cdad6" />

<img width="382" height="427" alt="image" src="https://github.com/user-attachments/assets/8d620713-1dcd-431f-97fc-0843d19a907c" />

<img width="473" height="641" alt="image" src="https://github.com/user-attachments/assets/490af2d7-e8e6-49a4-8e06-98a44c53fecf" />

<img width="425" height="237" alt="image" src="https://github.com/user-attachments/assets/03bd46c1-2aa9-460f-ae25-9891d97d4c54" />

### Create Solution

* mkdir eCommerce
* cd eCommerce
* dotnet new sln -n ECommerce

### Create Project (WebApi,Classlib)

* dotnet new webapi -n ECommerce.API
* dotnet new classlib -n ECommerce.Application
* dotnet new classlib -n ECommerce.Domain
* dotnet new classlib -n ECommerce.Infrastructure

### Add Projects to Solution

* dotnet sln add ECommerce.API\ECommerce.API.csproj
* dotnet sln add ECommerce.Application\ECommerce.Application.csproj
* dotnet sln add ECommerce.Domain\ECommerce.Domain.csproj
* dotnet sln add ECommerce.Infrastructure\ECommerce.Infrastructure.csproj

### Add References to Project

* dotnet add ECommerce.API reference ECommerce.Application
* dotnet add ECommerce.Application reference ECommerce.Domain
* //dotnet add ECommerce.Infrastructure reference ECommerce.Application
* dotnet add ECommerce.Application reference ECommerce.Infrastructure
* dotnet add ECommerce.Infrastructure reference ECommerce.Domain

### Add Swagger Package

* Build the project (dotnet build & then dotnet run)
* dotnet add ECommerce.API package Swashbuckle.AspNetCore --version 6.6.2

### Add Entity Framework(EF) Core Packages

* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Abstractions --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Relational --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Tools --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Design --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer --version 8.0.21

### Configuration Packages

* dotnet add ECommerce.Infrastructure package Microsoft.Extensions.Configuration
* dotnet add ECommerce.Infrastructure package Microsoft.Extensions.Configuration.FileExtensions
* dotnet add ECommerce.Infrastructure package Microsoft.Extensions.Configuration.Json

### Redis Package

* dotnet add ECommerce.Infrastructure package StackExchange.Redis

### RabbitMQ Package

dotnet add ECommerce.Infrastructure package RabbitMQ.Client --version 6.8.1
dotnet add ECommerce.Infrastructure package Microsoft.Extensions.Configuration.Binder
dotnet add ECommerce.Infrastructure package Microsoft.Extensions.Hosting --version 8.0.1

### DB Integration

1. Pull & run SQL Server from Docker Hub (`docker pull mcr.microsoft.com/mssql/server:2022-latest`)
1. Or Run the container (works in PowerShell / Bash) [`docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Admin123!" -p 1433:1433 --name ecommerce-sqlserver -d mcr.microsoft.com/mssql/server:2022-latest`]
1. Update connection string appsettings.json

       {
        "DatabaseProvider": "SqlServer", // "MySql" or "SqlServer"
        "ConnectionStrings": {
          "MySQL": "Server=localhost;Port=3306;Database=ECommerceDb;User=root;Password=Admin123!;",
          "SqlServer": "Server=localhost,1433;Database=ECommerceDb;User Id=sa;Password=Admin123!;TrustServerCertificate=True;"
         },
        "Logging": {`
          "LogLevel": {
            "Default": "Information",
            "Microsoft.AspNetCore": "Warning"
          }
         },
        "AllowedHosts": "*"
       }

1. Now Install SQL Server Package [`dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer --version 8.0.21`]
1. Create New MySqlDbContext or SqlServerDbContext for different Databases.
1. dotnet ef migrations add InitSqlServer -p ECommerce.Infrastructure -s ECommerce.API --context SqlServerDbContext --output-dir "Migrations/SqlServer"


