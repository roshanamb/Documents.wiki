
<img width="834" height="168" alt="image" src="https://github.com/user-attachments/assets/033824ff-5fa0-4934-91d6-a07049d7d4a5" />

<img width="539" height="351" alt="image" src="https://github.com/user-attachments/assets/c2a301ce-80a8-4a42-a072-b94a5a2cdad6" />

<img width="382" height="427" alt="image" src="https://github.com/user-attachments/assets/8d620713-1dcd-431f-97fc-0843d19a907c" />

<img width="473" height="641" alt="image" src="https://github.com/user-attachments/assets/490af2d7-e8e6-49a4-8e06-98a44c53fecf" />

<img width="425" height="237" alt="image" src="https://github.com/user-attachments/assets/03bd46c1-2aa9-460f-ae25-9891d97d4c54" />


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
* //dotnet add ECommerce.Infrastructure reference ECommerce.Application
* dotnet add ECommerce.Application reference ECommerce.Infrastructure
* dotnet add ECommerce.Infrastructure reference ECommerce.Domain

* Build the project (dotnet build & then dotnet run)
* dotnet add ECommerce.API package Swashbuckle.AspNetCore --version 6.6.2

* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Abstractions --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Relational --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Tools --version 8.0.21**
* dotnet add ECommerce.Infrastructure package Microsoft.EntityFrameworkCore.Design --version 8.0.21**

