
* mkdir eCommerce
* cd eCommerce
* dotnet new sln -n ECommerce

* dotnet new webapi -n ECommerce.API
* dotnet new classlib -n ECommerce.Application
* dotnet new classlib -n ECommerce.Domain
* dotnet new classlib -n ECommerce.Infrastructure

* dotnet sln add ECommerce.API\ECommerce.API.csproj
* dotnet sln add ECommerce.Application\ECommerce.Application.csproj
* dotnet sln add ECommerce.Domain\ECommerce.Domain.csproj
* dotnet sln add ECommerce.Infrastructure\ECommerce.Infrastructure.csproj

* dotnet add ECommerce.API reference ECommerce.Application
* dotnet add ECommerce.Application reference ECommerce.Domain
* dotnet add ECommerce.Infrastructure reference ECommerce.Application
* dotnet add ECommerce.Infrastructure reference ECommerce.Domain


