# The SOLID Acronym
- **S -> Single Responsibility Principle**
- **O -> Open/Closed Principle**
- **L -> Liskov Substitution Principle**
- **I -> Interface Segregation Principle**
- **D -> Dependency Inversion Principle**

# Principle Descriptions
**The Single Responsibility Principle (SRP):** States that a class should have only one reason to change. In other words, it should have a single, well-defined responsibility or task within a software system.

<img width="1022" height="260" alt="image" src="https://github.com/user-attachments/assets/54b33b12-9baa-4aa2-a55c-b3a457c307eb" />

**The Open/Closed Principle (OCP):** States that software entities, such as classes, should be open for extension but closed for modification. This means you can add new functionality without altering existing code.

<img width="1042" height="275" alt="image" src="https://github.com/user-attachments/assets/e613d6fb-ce4a-4229-98d3-353696315be1" />

**The Liskov Substitution Principle (LSP):** States that objects of a derived class should be able to replace objects of the base class without affecting the correctness of the program.

<img width="865" height="243" alt="image" src="https://github.com/user-attachments/assets/b9c1f794-78ab-4eaf-8002-c1aef9e77d91" />

**The Interface Segregation Principle (ISP):** Emphasizes that classes or components that use interfaces should not be forced to depend on interfaces they don't use.

<img width="1032" height="206" alt="image" src="https://github.com/user-attachments/assets/15403275-e532-4c76-ad75-299da578e04d" />

**The Dependency Inversion Principle (DIP):** States that high-level modules (or classes) should not depend on low-level modules; both should depend on abstractions, such as interfaces.

<img width="1024" height="286" alt="image" src="https://github.com/user-attachments/assets/ec4308a8-00b4-409b-910d-d4e4b39b64bd" />

---

# Here is how I rank them by importance:

1. 1️⃣ Single Responsibility Principle (SRP)
1. 2️⃣ Dependency Inversion Principle (DIP)
1. 3️⃣ Open-Closed Principle (OCP)
1. 4️⃣ Interface Segregation Principle (ISP)
1. 5️⃣ Liskov Substitution Principle (LSP)

* **Single Responsibility** and **Dependency Inversion principles** are what you start your codebase with. They give you benefits from the very beginning.

* **Open-Closed** and **Interface Segregation** are something you come up with eventually as the project grows. They help you scale without breaking existing logic.

* ❌ But here's the most important part:

   - You should stop blindly following Liskov. Liskov is all about Inheritance.
   - Subclasses should behave the same as their base classes.
   - And Inheritance is something developers avoid nowadays.

* Inheritance often creates more problems than it solves:
   - ❌ Tight coupling
   - ❌ Complex hierarchies
   - ❌ And broken abstractions

* ✅ Favor composition over inheritance and don't bother with Liskov Principle in most of cases.
* SOLID is powerful, but not all principles are equal in practice.

👉 My advice: don't follow SOLID blindly. Use it when it solves your problems, not makes your codebase more complex.
Sometimes it's better to have one class that does 2-3 things but is easy to change and maintain. Than having 5 classes and complex abstractions.

---