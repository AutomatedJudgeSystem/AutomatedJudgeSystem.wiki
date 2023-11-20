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
* ### **Observer Design Pattern**
<p>The Observer Pattern is utilized for the generation of the test report. The Observers are notified of changes in the state of the evaluated Java classes. This ensures that the system produces a comprehensive and up-to-date test report, accommodating changes in the classes' behavior or structure.<br\></p>

[Observer Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13372364/Observer.Design.Pattern.pdf)

* ### **Strategy Design Pattern**
<p>The Strategy Pattern enables flexible algorithms for Java class evaluation. It allows diverse strategies to be implemented to account for varied assessment approaches. This dynamic framework lets the system select the most fitting evaluation strategy at runtime based on specific criteria or introduced modifications to the specified rubric.<br\></p>

[Strategy Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13372371/Strategy.Design.Pattern.pdf)

* ### **Factory Design Pattern**
<p>The Factory Pattern is employed in the project to dynamically create file processors for the extraction and processing of Java files from submitted zipped files. The Factory is responsible for instantiating the appropriate processor based on the file type, promoting scalability and maintaining a clear separation of concerns in the file processing module.<br\></p>

[Factory Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13371303/Factory.Design.Pattern.pdf)

* ### **State Design Pattern**
<p>In our Automated Judging System, the State Design Pattern manages diverse submission states through the Context class, enabling smooth transitions between Concrete States. Each state class encapsulates state-specific logic, promoting modularity, maintainability, and extensibility. This approach simplifies the integration of new evaluation scenarios.<br\></p>

[State Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13403788/State.Design.Pattern.pdf)

## 2. SOLID Principles
* ### **Observer Design Pattern**
[SOLID Principles- Observer Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13371478/SOLID.Principles-.Observer.Design.Pattern.pdf)

* ### **Strategy Design Pattern**
[SOLID Principles- Strategy Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13372141/SOLID.Principles-.Strategy.Design.Pattern.pdf)

* ### **Factory Design Pattern**
[SOLID Principles- Factory Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13371456/SOLID.Principles-.Factory.Design.Pattern.pdf)

* ### **State Design Pattern**
[SOLID Principles - State Design Pattern.pdf](https://github.com/AutomatedJudgeSystem/AutomatedJudgeSystem/files/13403791/SOLID.Principles.-.State.Design.Pattern.pdf)
