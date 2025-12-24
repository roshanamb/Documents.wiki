
# What is Clean Architecture?
Clean Architecture is a set of guidelines for designing software that ensures that business logic is independent from things like the user interface, database, or external frameworks. It help us write more maintainable, scalable, and testable code.

The term Clean Architecture was popularized by Uncle Bob (Robert C. Martin), and its core idea is organizing code in layers, with the most important layer (your business logic) in the center, and less critical components (UI, databases) on the outer edges.

The further you move away from the core, the less stable and less important the code should be. The central layers should be the most stable, and things like databases and UI frameworks, which are likely to change, are kept on the outside.

# The Layers of Clean Architecture
Clean Architecture is often depicted as a set of concentric circles, with each circle representing a layer. Here’s a quick rundown of these layers:

**Entities:** These are the core business rules. They are the most important part of the system and should not depend on anything outside of the business logic.

**Use Cases:** This layer defines the application-specific business rules. It’s all about what the application does. This layer interacts with the entities and defines the flows of the application.

**Interface Adapters:** This layer contains the code that converts data from the outside world into a format that the use cases and entities can understand, and vice-versa. It can include controllers, presenters, or gateways to communicate with external systems.

**Frameworks & Drivers:** This is the outermost layer, which contains the web framework, database, and other details. These are tools that are often subject to change, and they should have minimal impact on the inner layers.

# Why Use Clean Architecture?
Now, you might be asking yourself, "Why go through all this effort?" Good question! Here are some of the benefits of using Clean Architecture:

**Testability:** Since the core logic is independent of the UI and databases, it’s much easier to write tests for it.

**Maintainability:** Changes to one part of the system, like the UI or the database, don’t cascade into the core business logic. This isolation helps reduce bugs and makes the system easier to understand.

**Flexibility:** Need to switch from a SQL database to NoSQL? Or maybe migrate from an old UI framework to a new one? Clean Architecture makes these changes easier since the core of your system is decoupled from these details.

# Where Does the Business Logic Go?
A common misconception is that we should put business logic directly into our entities. However, in Clean Architecture, this is discouraged. 

The entities should only represent the essential business rules, while the complex application logic—such as executing a workflow like processing payroll—should reside in the use cases.

Entities should remain simple and self-contained, with minimal business logic. The real "meat" of the application logic, like calculating payroll or validating input, belongs in the Use Cases layer. This separation allows us to keep our core business rules clean and reusable, while also allowing flexibility in how the application logic operates.

# Starting Small: A Simple Payroll Example
To make this more concrete, let’s start with a simple example. Over the course of this series, we’ll be building a payroll processing system using Clean Architecture principles. In this first post, we’ll create a basic entity: Employee.

Here’s how the first layer, Entities, might look in C#:

    public class Employee 
    {
     public int Id { get; set; }
     public string Name { get; set; }
     public decimal Salary { get; set; }
     public decimal TaxRate { get; set; }

     public Employee(int id, string name, decimal salary, decimal taxRate)
     {
         Id = id;
         Name = name;
         Salary = salary;
         TaxRate = taxRate;
     }

     public void ValidateTaxRate()
     {
         if (TaxRate < 0 || TaxRate > 1)
         {
             throw new ArgumentException("Invalid tax rate");
         }
     }
    }

# What’s happening here?
We’ve created a simple Employee class that represents an entity in our payroll system. The Employee class defines the basic attributes like Id, Name, Salary, and TaxRate. It also includes a method ValidateTaxRate() to ensure the tax rate is within valid bounds.

Notice, though, that we haven’t included any business logic here—like calculating net salary. That’s intentional. The business logic should live in a Use Case.

# Handling Business Logic in a Use Case
Now, let’s take the business logic that calculates the net salary and place it in a use case. Here’s what that might look like:

     public class ProcessPayrollUseCase
     {
       public decimal CalculateNetSalary(Employee employee)
       {
          employee.ValidateTaxRate();
          return employee.Salary - (employee.Salary * employee.TaxRate);
       }
     }

In this ProcessPayrollUseCase, we handle the calculation of the employee's net salary after taxes. The use case is responsible for executing the business logic that makes use of our Employee entity, and it validates the tax rate before performing the calculation.

This separation ensures that entities remain simple, and the business logic is organized in use cases where it belongs.

# The Role of Entities in Clean Architecture
In Clean Architecture, Entities are the core business objects. They represent the fundamental data and logic that govern the domain you're working in. These should be independent of any application-specific logic or external systems, such as databases or the user interface.

An **Entity:**

* Should encapsulate core business rules and data.
* Must be independent of frameworks, UI, databases, or other external systems.
* Should have no knowledge of how it is used within the application.

For example, in a payroll system, an Employee entity would store basic information like the employee's name, salary, and tax rate and could include simple behaviors directly tied to the employee’s attributes (e.g., validating the tax rate). However, complex business logic—like calculating the employee’s total salary based on benefits, deductions, or specific use cases—would not live in the entity. This is where Use Cases come into play.

# Best Practices for Entities
To ensure your entities adhere to best practices, consider the following guidelines:

1. **Keep It Simple:** Entities should focus solely on attributes and basic behaviors. Avoid adding complex business logic or validation that can clutter the entity and make it hard to maintain.

1. **Single Responsibility Principle:** Each entity should have one reason to change. This means it should only contain the logic directly related to the data it encapsulates.

1. **Encapsulation:** Protect your entity's state by exposing properties through public methods or properties, rather than allowing direct access. This helps maintain integrity and ensures that any invariants are enforced.

1. **Avoid Side Effects:** Methods within an entity should not cause side effects outside of the entity itself. This keeps your entities predictable and easier to test.

1. **Use Value Objects for Simple Data:** If you have complex types (like monetary values or dates), consider creating Value Objects to represent these. This can help enforce rules and maintain consistency.

# Keep Your Entities Simple
Let's recap how our Employee entity looks:

     public class Employee
     {
       public int Id { get; private set; }
       public string Name { get; private set; }
       public decimal Salary { get; private set; }
       public decimal TaxRate { get; private set; }
       public decimal Benefits { get; private set; }

       public Employee(int id, string name, decimal salary, decimal taxRate, decimal benefits)
       {
        Id = id;
        Name = name;
        Salary = salary;
        TaxRate = taxRate;
        Benefits = benefits;
       }

       public void ValidateTaxRate()
       {
        if (TaxRate < 0 || TaxRate > 1)         {
            throw new ArgumentException("Invalid tax rate");
        }
       }

       public decimal CalculateTotalBeforeTax()
       {
        return Salary + Benefits;
       }
     }

# Adding More Rules to Our Entity
Let's say we want to introduce the concept of benefits that influence the total salary. We could expand our Employee entity to include benefits as an attribute and provide a method to calculate the total salary before taxes.

Here’s how we might modify the Employee entity to include benefits:

     public class Employee
     {
       public int Id { get; private set; }
       public string Name { get; private set; }
       public decimal Salary { get; private set; }
       public decimal TaxRate { get; private set; }
       public decimal Benefits { get; private set; }

       public Employee(int id, string name, decimal salary, decimal taxRate, decimal benefits)
       {
        Id = id;
        Name = name;
        Salary = salary;
        TaxRate = taxRate;
        Benefits = benefits;
       }

       public void ValidateTaxRate()
       {
        if (TaxRate < 0 || TaxRate > 1) {
            throw new ArgumentException("Invalid tax rate");
        }
       }

       public decimal CalculateTotalBeforeTax()
       {
        return Salary + Benefits;
       }
     }

# What Changed?
1. **Private Setters:** We changed the setters for the properties to private, enforcing encapsulation and ensuring the entity's state can only be modified through methods.

2. **Validation:** The ValidateTaxRate method checks the tax rate’s validity.

3. **CalculateTotalBeforeTax Method:** This method provides a simple calculation related to the employee's salary, keeping the logic directly tied to its data.

# Business Logic in Use Cases, Not in Entities
Now, let’s discuss where to place more complex logic. Suppose we want to calculate the net salary (after taxes and deductions). This calculation might involve multiple rules and should be placed in the Use Case layer, not in the entity.

Let’s create a new Use Case that handles this logic. Here’s an example of how we might implement a payroll use case that calculates the employee's net salary:

     public class ProcessPayrollUseCase
     {
       public decimal CalculateNetSalary(Employee employee)
       {
        employee.ValidateTaxRate();
        decimal totalBeforeTax = employee.CalculateTotalBeforeTax();
        return totalBeforeTax - (totalBeforeTax * employee.TaxRate);
       }
     }

# In this use case, we:

1. **Validate the employee’s tax rate ** using a method provided by the Employee entity.
2. **Calculate the total salary before tax** by summing the salary and benefits.
3. **Apply the tax** to get the final net salary.

By putting this logic in the use case, we ensure that the **Employee **entity remains clean and focused on its core responsibility: representing an employee’s data. Meanwhile, the **ProcessPayrollUseCase **encapsulates the more complex logic that involves calculations and workflows specific to payroll processing.

# Keep Entities Reusable and Independent
One of the biggest advantages of keeping your entities simple is that they become reusable across multiple use cases. For example, the same Employee entity can be reused in different workflows, such as:

* Salary calculation
* Tax reporting
* Performance evaluation
* Employee benefits administration

Because the entity itself doesn’t contain any use case-specific logic, it can be adapted to different contexts without modification.

# What are Use Cases?
In the context of Clean Architecture, Use Cases represent the application-specific business rules. They define what the application does and how it interacts with the core business logic encapsulated in the Entities. Use Cases orchestrate the flow of data between the user interface, the entities, and any external systems, ensuring that the application behaves as expected.

A **Use Case** should:

* Describe a specific business process or functionality.
* Contain the logic necessary to fulfill that business process.
* Interact with one or more entities to execute the required behavior.

# Best Practices for Use Cases
To ensure your Use Cases adhere to best practices, consider the following guidelines:

1. **Single Responsibility Principle:** Each Use Case should have one responsibility, which makes it easier to understand, maintain, and test.

1. **Keep it Simple:** Avoid adding unnecessary complexity to your Use Cases. They should focus on orchestrating the flow of data and executing the business logic defined in the entities.

1. **Dependency Injection:** Use dependency injection to decouple your Use Cases from specific implementations of services or repositories. This will help improve testability and maintainability.

1. **Error Handling:** Handle errors gracefully within your Use Cases to ensure that your application can respond to unexpected situations without crashing.

1. **Encapsulate Business Rules:** Business rules should be encapsulated within the Use Cases, leveraging the entities to enforce invariants.

# Implementing a Payroll Processing Use Case
Now, let’s implement a Process Payroll Use Case for our payroll system. This Use Case will be responsible for calculating the net salary of an employee and possibly triggering additional business processes like saving the results to a database or notifying relevant parties.

Here’s how we might implement the **ProcessPayrollUseCase**:

     public class ProcessPayrollUseCase
     {
       private readonly IEmployeeRepository _employeeRepository;

       public ProcessPayrollUseCase(IEmployeeRepository employeeRepository)
       {
        _employeeRepository = employeeRepository;
       }

    public decimal CalculateNetSalary(int employeeId)
    {
        var employee = _employeeRepository.GetEmployeeById(employeeId);
        if (employee == null)
        {
            throw new ArgumentException("Employee not found.");
        }

        employee.ValidateTaxRate();
        decimal totalBeforeTax = employee.CalculateTotalBeforeTax();
        return totalBeforeTax - (totalBeforeTax * employee.TaxRate);
    }

    public void ProcessPayroll(int employeeId)
    {
        var netSalary = CalculateNetSalary(employeeId);
        // Here you could add additional logic like saving to a database or notifying the employee
        Console.WriteLine($"Net salary for employee {employeeId}: {netSalary:C}");
    }
    }

# Breakdown of the Code
1. **Dependency Injection:** The ProcessPayrollUseCase constructor takes an IEmployeeRepository as a parameter. This repository interface abstracts away the data access layer, allowing for easier testing and flexibility in implementation.

1. **CalculateNetSalary Method:**

   * Fetches the employee using the repository.
   * Validates the employee's tax rate.
   * Calculates the total salary before tax and returns the net salary.


1. **ProcessPayroll Method:** This method serves as the entry point for processing payroll. It calculates the net salary and could include additional steps like saving the result to a database or notifying other systems.

# Testing the Use Case
Testing is a crucial aspect of Clean Architecture. By following the principles we’ve discussed, we can write unit tests for our Use Case without being concerned about the underlying data access implementations.

Here’s a simple example of how you might test the ProcessPayrollUseCase:

    [TestClass]
    public class ProcessPayrollUseCaseTests
    {
    private Mock<IEmployeeRepository> _employeeRepositoryMock;
    private ProcessPayrollUseCase _processPayrollUseCase;

    [TestInitialize]
    public void Setup()
    {
        _employeeRepositoryMock = new Mock<IEmployeeRepository>();
        _processPayrollUseCase = new ProcessPayrollUseCase(_employeeRepositoryMock.Object);
    }

    [TestMethod]
    public void CalculateNetSalary_ValidEmployee_ReturnsCorrectNetSalary()
    {
        var employee = new Employee(1, "John Doe", 5000, 0.2m, 500);
        _employeeRepositoryMock.Setup(repo => repo.GetEmployeeById(1)).Returns(employee);

        var netSalary = _processPayrollUseCase.CalculateNetSalary(1);

        Assert.AreEqual(4000, netSalary); // 5000 + 500 - (5000 + 500) * 0.2 = 4000
    }

    [TestMethod]
    [ExpectedException(typeof(ArgumentException))]
    public void CalculateNetSalary_EmployeeNotFound_ThrowsException()
    {
        _employeeRepositoryMock.Setup(repo => repo.GetEmployeeById(1)).Returns((Employee)null);
        _processPayrollUseCase.CalculateNetSalary(1);
    }
    }

# Breakdown of the Tests
1. **Setup Method:** This method initializes a mock repository and the ProcessPayrollUseCase before each test.

1. **CalculateNetSalary_ValidEmployee_ReturnsCorrectNetSalary:** This test verifies that the CalculateNetSalary method returns the expected net salary for a valid employee.

1. **CalculateNetSalary_EmployeeNotFound_ThrowsException:** This test checks that the method throws an exception when the employee is not found in the repository.

# What are Interface Adapters?
**Interface Adapters** serve as the bridge between the core application logic (Entities and Use Cases) and external components like databases, user interfaces, or external services. This layer is crucial because it translates data and commands between the outside world and the application, ensuring that the core logic remains isolated and independent of any external concerns.

# Responsibilities of Interface Adapters
1. **Data Transformation:** Convert data formats between the external world (like JSON or XML) and the internal structures used by your Entities and Use Cases.

1. **Communication:** Handle communication with external services or databases. This includes making API calls, querying databases, and processing responses.

1. **Routing:** Direct incoming requests to the appropriate Use Cases or application services.

1. **Error Handling:** Manage errors that may occur during communication with external systems and translate them into user-friendly messages or exceptions.

# Implementing an Interface Adapter for Payroll Processing
Let’s implement a simple Interface Adapter for our payroll system. This adapter will handle HTTP requests to process payroll for an employee. We’ll use ASP.NET Core for our web API.

**Example: Payroll Controller**

Here’s an example of a basic PayrollController that acts as an Interface Adapter:

     [ApiController]
     [Route("api/[controller]")]
     public class PayrollController : ControllerBase
     {
          private readonly ProcessPayrollUseCase _processPayrollUseCase;
     
          public PayrollController(ProcessPayrollUseCase processPayrollUseCase)
          { 
          _processPayrollUseCase = processPayrollUseCase;
          }
         
          [HttpPost("{employeeId}")] public IActionResult ProcessPayroll(int employeeId)
          {
               try
               {
                  _processPayrollUseCase.ProcessPayroll(employeeId);     
                   return Ok("Payroll processed successfully.");
               }
               catch (ArgumentException ex) {
                   return NotFound(ex.Message);
               }
               catch (Exception ex){
                   return StatusCode(500, "An error occurred while processing payroll.");
               }
         }
     }

# Breakdown of the Code
1. **Controller Setup:** The PayrollController is decorated with [ApiController] and [Route] attributes to define it as an API controller that handles HTTP requests.

1. **Dependency Injection:** The ProcessPayrollUseCase is injected into the controller, ensuring that we adhere to the Dependency Injection principle and keeping the controller decoupled from concrete implementations.

1. **ProcessPayroll Action:** This action method handles HTTP POST requests. It:

* Calls the ProcessPayroll method from the Use Case.
* Returns appropriate responses based on the outcome:
     * 200 OK for successful processing.
     * 404 Not Found for invalid employee IDs.
     * 500 Internal Server Error for unexpected issues.

# Benefits of Using Interface Adapters
1. **Decoupling:** Interface Adapters help decouple your core application logic from external systems, making it easier to test and maintain your code.

1. **Flexibility:** By separating the concerns, you can easily change or replace external components without affecting the core logic. For example, if you decide to switch from a REST API to a message queue, you only need to update the adapter.

1. **Testing:** Interface Adapters allow you to test your core logic independently by mocking or stubbing external systems during unit testing.

1. **Consistency:** They ensure a consistent interface for the core application logic, regardless of how data is sourced or delivered.

# Build 𝗲𝗻𝘁𝗲𝗿𝗽𝗿𝗶𝘀𝗲-𝗴𝗿𝗮𝗱𝗲, 𝘀𝗰𝗮𝗹𝗮𝗯𝗹𝗲 & 𝗺𝗮𝗶𝗻𝘁𝗮𝗶𝗻𝗮𝗯𝗹𝗲 solutions with a clear structure:

📂 𝗔𝗣𝗜 / 𝗣𝗿𝗲𝘀𝗲𝗻𝘁𝗮𝘁𝗶𝗼𝗻 𝗟𝗮𝘆𝗲𝗿
🖥 Handles all HTTP requests via Controllers
🔄 Sends commands & queries to the Application layer
⚙ Configures Dependency Injection in Program.cs / Startup.cs

📂 𝗔𝗽𝗽𝗹𝗶𝗰𝗮𝘁𝗶𝗼𝗻 𝗟𝗮𝘆𝗲𝗿
💡 Contains pure business logic, independent of UI or infrastructure
📨 Implements CQRS using MediatR for commands & queries
🛠 Manages DTOs, events, and custom exceptions

📂 𝗗𝗼𝗺𝗮𝗶𝗻 / 𝗖𝗼𝗿𝗲 𝗟𝗮𝘆𝗲𝗿
🏛 Holds core business rules and domain models
📜 Includes Entities, Interfaces, and Domain Services
🚫 Completely independent of EF Core, HTTP, or UI

📂 𝗜𝗻𝗳𝗿𝗮𝘀𝘁𝗿𝘂𝗰𝘁𝘂𝗿𝗲 𝗟𝗮𝘆𝗲𝗿
🔌 Implements persistence, file storage, email, and external services
🗃 Provides concrete repositories & service implementations
🔗 Connected via Dependency Injection

✅ 𝗪𝗵𝘆 𝗜 𝗳𝗼𝗹𝗹𝗼𝘄 𝘁𝗵𝗶𝘀 𝘀𝘁𝗿𝘂𝗰𝘁𝘂𝗿𝗲:
🔹 Strong separation of concerns
🔹 Simplifies unit testing
🔹 Ideal for microservices & enterprise projects
🔹 Keeps core business logic safe from infrastructure changes


<img width="565" height="674" alt="image" src="https://github.com/user-attachments/assets/ba244a31-e8d3-4390-bc1e-7407d18a9372" />> 