# **Automated Judging System Documentation**
***
# Introduction
<p>The project scope involves the design and development of an automated judge system tailored for the evaluation of assignments submitted in Object-Oriented Programming 1 courses. The primary focus is on Java program assignments within the OOP 1 curriculum. It is a system that aims to streamline 
the evaluation process, ensuring efficiency and consistency in assessing the correctness of submitted Java code.<br\></p>

* [Group 5 Project Scope.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13370468/Group.5.Project.Scope.pdf)

# Analysis
## 1. Major Requirements
The major requirements for the Automated Judge System project are outlined to address the evaluation of assignments submitted in Object-Oriented Programming 1. The system is expected to perform the following tasks:

* 1.1 **Acceptance of Student Submissions:**
The system should accept a zipped file containing Java program files from students.
* 1.2 **Processing Java Files:**
It must be capable of extracting and processing Java files from the submitted zipped file.
* 1.3 **Evaluation of Java Classes:**
The system should evaluate Java classes against an assignment specification, considering aspects such as naming conventions, types, behavior, and inheritance hierarchies.
* 1.4 **Test Report Generation:**
Generate a properly structured PDF report within the student's submissions folder that contains a list of tests that Java classes passed or failed, inclusive of corrective feedback for failed tests. 
* 1.5 **Overall Score Calculation:**
Calculate an overall score for each submission based on an assignment rubric criteria specified and its associated breakdown of marks per test for each class evaluated.

## 2. Use Cases
* [Automated Judging System Use Cases.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13417172/Automated.Judging.System.Use.Cases.pdf)


## 3. Target Students
### 3.1 Audience
The target students for this project are those enrolled in the Object-Oriented Programming 1 course. 

### 3.2 Skill Level
* Students should have a basic understanding of Java programming.
* Students are required to have familiarity with Object-Oriented Programming concepts .

# Design
## 1. Design Patterns Used
* ### **Template Design Pattern**
  <p>The Template Design Pattern is employed to standardize the extraction and processing of zipped files. The pattern defines a template class outlining common steps for file extraction. The subclass would then provide specific implementations, ensuring a scalable and modular approach to file processing while maintaining a clear separation of concerns.<br\></p>

  Benefits:
  * Enables a modular approach and easy addition of new behaviors without altering existing code.
  * Promotes clear separation between the core algorithm and specific variations, enhancing code readability.
  * Facilitates easy modifications to the algorithm in one place, reducing errors and enhancing maintainability.
  * Encourages code reuse by providing a common template, minimizing redundancy across subclasses.

  [Template Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13417596/Template.Design.Pattern.pdf)

* ### **Strategy Design Pattern**
  <p>The Strategy Pattern empowers the flexible evaluation of Java classes within the context of an automated grading system. This pattern allows for the implementation of diverse strategies to accommodate various assessment approaches. By employing this dynamic framework, the system can dynamically select the most suitable evaluation strategy at runtime based on specific criteria or adjustments made to the provided rubric.<br\></p>

  Benefits:
  * The Strategy Design Pattern allows for a modular and extensible approach to implementing different evaluation strategies.
  * It promotes a clean separation between the client code and the specific evaluation algorithms, facilitating maintainability and code readability.
  * Adding or modifying strategies is straightforward without affecting the core logic of the client.

  
  [Strategy Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13445481/Strategy.Design.Pattern.pdf)



* ### **Observer Design Pattern**
  <p>The Observer Pattern plays a crucial role in generating test reports within the Automated Judging System. Observers, represented by classes like TestResultObserver, are notified of changes in the state of evaluated Java classes. This mechanism ensures the system's ability to produce thorough and current test reports, adapting to alterations in the behavior or structure of the classes being evaluated. The implementation fosters a flexible and dynamic approach to report generation, aligning with the system's design that incorporates the principles of the Observer Design Pattern.<br\></p>
  
  Benefits:
  * Enables a modular and extensible architecture by allowing subjects to have multiple observers without tight coupling.
  * Ensures loose coupling between subjects and observers, enhancing flexibility and maintainability.
  * Supports a clean separation of concerns, with subjects managing state and observers reacting to changes.

  [Observer Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13444553/Observer.Design.Pattern.pdf)

  

## 2. SOLID Principles
* ### **Template Design Pattern**
  
  [SOLID Principles- Template Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13444602/SOLID.Principles-.Template.Design.Pattern.pdf)


* ### **Strategy Design Pattern**

  [SOLID Principles- Strategy Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13445259/SOLID.Principles-.Strategy.Design.Pattern.pdf)


* ### **Observer Design Pattern**
  
  [SOLID Principles- Observer Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13444562/SOLID.Principles-.Observer.Design.Pattern.pdf)

## 3. Class Diagram
   * ![Class Diagram Part 1](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/assets/124291804/35798a6a-8c82-4090-87a4-a8c366650581)

  * ![Class Diagram Part 2](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/assets/124291804/5649d0c3-f363-4a57-a5af-0772c30e2a2d)

  * ![Class Diagram Part 3](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/assets/124291804/081746c1-8782-4292-af45-69a5f7379806)

  * ![Class Diagram Part 4](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/assets/124291804/b8454b61-adb6-4160-b5a2-79e2da248b6b)


# API Documentation
## 1. Template Design Pattern 

[API Documentation for the Template Design Pattern Implementation.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13444798/API.Documentation.for.the.Template.Design.Pattern.Implementation.pdf)


## 2. Strategy Design Pattern

[API Documentation for the Strategy Design Pattern Implementation.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13445387/API.Documentation.for.the.Strategy.Design.Pattern.Implementation.pdf)


## 3. Observer Design Pattern 

[API Documentation for the Observer Design Pattern Implementation.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13444802/API.Documentation.for.the.Observer.Design.Pattern.Implementation.pdf)

# Implementation
## How to Run and Setup Requirements
[How to Run and Setup Requirements.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13444930/How.to.Run.and.Setup.Requirements.pdf)

# Testing and Evaluation
## 1. Test Cases and Suites

* [Test Cases and Test Suites.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13445406/Test.Cases.and.Test.Suites.pdf)

## 2. Demo Video Link
https://youtu.be/xp09bbSHrBU 






