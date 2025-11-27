**Design Patterns and SOLID Principles**

**Design Patterns Used**

**Strategy Pattern**

* **Purpose:** Allows defining a family of algorithms or actions and making them interchangeable at runtime.
* **Usage:** Different question-answering strategies or game actions are implemented as separate classes that share a common interface.
* **Example:** AnswerQuestionAction and SelectQuestionAction both implement the ActionTaken interface. This lets the game execute any action without knowing the specific implementation and allows future actions to be added without modifying existing code.
* **Benefit:** Makes adding new behaviors easier and reduces conditional logic in the main game loop.

**Observer Pattern**

* **Purpose:** Allows an object (observer) to automatically get updates when the state of another object (subject) changes.
* **Usage:** Used for logging and report updates.
* **Example:** GameLogger observes the Game class. Whenever a player selects or answers a question, the Game notifies all observers. The logger records the event, and reports can be updated in real-time.
* **Benefit:** Decouples logging from game logic and allows multiple observers (e.g., logging, analytics, UI updates) to respond independently to game events.

**Command Pattern**

* **Purpose:** Encapsulates a request as an object, allowing parameterization of clients with queues, requests, or operations.
* **Usage:** Player actions are wrapped in command objects.
* **Example:** AnswerQuestionAction and SelectQuestionAction store all information needed to execute the action. They could also be extended in the future to support undo/redo.
* **Benefit:** Separates the action execution logic from the game logic, making actions more modular, testable, and reusable.

**SOLID Principles**

**Single Responsibility Principle (SRP)**

* **Definition:** A class should have only one reason to change.
* **Usage:** Vault only manages questions. Player only manages player data and score. GameLogger only handles event logging. ReportGenerator only handles report generation.
* **Benefit:** Classes are easier to understand, maintain, and modify without affecting unrelated features.

**Open/Closed Principle (OCP)**

* **Definition:** Software entities should be open for extension but closed for modification.
* **Usage:** Adding a new report type (e.g., HTMLReportGenerator) does not require changes to the main game logic or existing report generators.
* **Benefit:** Reduces risk of introducing bugs when extending functionality.

**Liskov Substitution Principle (LSP)**

* **Definition:** Subtypes must be substitutable for their base types.
* **Usage:** CSVReader, JSONReader, and XMLReader implement the Reader interface, so any Reader-based code can use them interchangeably.
* **Benefit:** Enables flexibility in file formats and reduces code duplication.

**Interface Segregation Principle (ISP)**

* **Definition:** Clients should not be forced to depend on interfaces they do not use.
* **Usage:** ReportGenerator defines only a generate() method. Each report type implements only what it needs, without extra unused methods.
* **Benefit:** Keeps interfaces simple, focused, and easier to implement for different report types.

**Dependency Inversion Principle (DIP)**

* **Definition:** High-level modules should depend on abstractions, not concrete implementations.
* **Usage:** Game depends on the Reader interface, not CSVReader or JSONReader directly. Game also depends on ActionTaken interface rather than specific action classes.
* **Benefit:** Increases flexibility and testability. For example, mock objects can be injected during testing.

**Class Diagram**

<p align="center">
  <img src="https://github.com/user-attachments/assets/c83e8af1-48a3-4770-8ca0-f59f488b4517" width="850"/>
</p>
