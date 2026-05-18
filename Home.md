# Software Engineering Learning Guide Curriculum

## **Overview**

This curriculum is designed for teens (13-18) to understand software engineering fundamentals **before** committing to a specific language.

---

## **Phase 1: Foundations (Weeks 1-4)**
### *"How Computers Think"*

### Week 1: What is a Computer?
- How computers work (CPU, Memory, Storage)
- Binary numbers (0s and 1s)
- How computers understand instructions
- **Activity:** Convert your name to binary

### Week 2: What is Programming?
- What is an algorithm?
- How humans communicate with computers
- What programming languages are and why they exist
- **Activity:** Write instructions to make a peanut butter sandwich (teaching algorithmic thinking)

### Week 3: Logic & Problem Solving
- Breaking problems into smaller pieces
- If/Then/Else thinking (decision making)
- True/False (Boolean) logic
- **Activity:** Draw a flowchart for your morning routine

### Week 4: Data & Information
- What is data?
- Types of data (numbers, text, true/false)
- How computers store information
- **Activity:** Design a system to organize your music playlist

---

## **Phase 2: Programming Fundamentals (Weeks 5-12)**
### *"Universal Concepts Across All Languages"*

### Week 5: Variables & Data Types
- What is a variable? (Think of it as a labeled box)
- Numbers, Text (strings), True/False (booleans)
- **Sample in Python:**
```python
name = "Pelumi"
age = 17
is_student = True
```
- **Same concept in JavaScript:**
```javascript
let name = "Pelumi";
let age = 17;
let isStudent = true;
```
- **Key Lesson:** Same concept, different syntax

### Week 6: Conditions (Making Decisions)
- If/Else statements
- Comparison operators (>, <, ==)
- **Sample in Python:**
```python
if age >= 18:
    print("You can vote")
else:
    print("Too young to vote")
```
- **Same concept in Java:**
```java
if (age >= 18) {
    System.out.println("You can vote");
} else {
    System.out.println("Too young to vote");
}
```
- **Key Lesson:** Every language makes decisions the same way

### Week 7: Loops (Repeating Things)
- Why loops exist
- For loops vs While loops
- **Sample in Python:**
```python
for i in range(5):
    print("Hello!")
```
- **Same in JavaScript:**
```javascript
for (let i = 0; i < 5; i++) {
    console.log("Hello!");
}
```
- **Key Lesson:** Loops save you from writing the same thing 1000 times

### Week 8: Functions (Reusable Instructions)
- What is a function?
- Input (parameters) and Output (return values)
- Why we reuse code
- **Sample in Python:**
```python
def greet(name):
    return "Hello " + name

print(greet("Pelumi"))
```
- **Same in JavaScript:**
```javascript
function greet(name) {
    return "Hello " + name;
}
console.log(greet("Pelumi"));
```

### Week 9: Data Structures (Organizing Information)
- Lists/Arrays (ordered collection)
- Dictionaries/Objects (key-value pairs)
- When to use what
- **Sample in Python:**
```python
# List
students = ["Pelumi", "John", "Mary"]

# Dictionary
student = {
    "name": "Pelumi",
    "age": 17,
    "grade": "A"
}
```

### Week 10: Input & Output
- Getting information from users
- Displaying information
- Reading and writing files
- **Activity:** Build a simple quiz that accepts user answers

### Week 11: Error Handling
- What are errors/bugs?
- Types of errors (syntax, logic, runtime)
- How to handle errors gracefully
- Debugging strategies
- **Activity:** Find and fix 5 bugs in broken code

### Week 12: Code Organization
- Why clean code matters
- Comments and documentation
- Naming conventions
- DRY principle (Don't Repeat Yourself)
- **Activity:** Clean up messy code samples

---

## **Phase 3: How Software is Built (Weeks 13-18)**
### *"The Bigger Picture"*

### Week 13: How the Internet Works
- What happens when you visit a website
- Client vs Server
- HTTP requests and responses
- APIs (how apps talk to each other)
- **Activity:** Inspect a website using browser dev tools

### Week 14: Databases
- What is a database?
- Structured vs Unstructured data
- How apps store and retrieve data
- Introduction to SQL thinking
- **Activity:** Design a database for a school management system

### Week 15: Version Control (Git)
- Why version control exists
- How Git works
- Branches, commits, merging
- **Hands-on:**
```bash
git init
git add .
git commit -m "My first commit"
git push
```
- **Activity:** Create a GitHub account and push your first project

### Week 16: Software Development Process
- How software teams work
- Agile methodology
- Planning, building, testing, deploying
- What a software engineer's day looks like
- **Activity:** Plan a simple app from scratch using Agile

### Week 17: Testing
- Why testing matters
- Types of testing (unit, integration, end-to-end)
- Writing your first test
- **Key Lesson:** Good engineers test their code

### Week 18: Security Basics
- Why security matters
- Common vulnerabilities (never trust user input)
- Passwords and encryption basics
- **Activity:** Find security flaws in a sample application

---

## **Phase 4: Choosing Your Path (Weeks 19-22)**
### *"Where Do You Want to Go?"*

### Week 19: Frontend Development
- What frontend engineers do
- HTML, CSS, JavaScript overview
- UI/UX basics
- **Mini project:** Build a personal webpage

### Week 20: Backend Development
- What backend engineers do
- Servers, APIs, databases
- How data flows through an application
- **Mini project:** Design a simple REST API on paper

### Week 21: Mobile Development
- Native vs Cross-platform apps
- iOS vs Android overview
- Flutter, React Native overview
- **Activity:** Wireframe a mobile app idea

### Week 22: Other Paths
- Data Science & Machine Learning
- DevOps & Cloud Engineering
- Cybersecurity
- Game Development
- **Activity:** Research and present your chosen path

---

## **Phase 5: Build Something Real (Weeks 23-26)**
### *"Your First Real Project"*

### Week 23: Project Planning
- Choose a project idea
- Define features and requirements
- Design the database
- Create wireframes
- Choose a programming language based on the project

### Week 24-25: Build the Project
- Apply all learned fundamentals
- Use Git for version control
- Write clean, documented code
- Handle errors properly

### Week 26: Launch & Present
- Deploy the project online
- Write a README
- Present to peers/family
- Add to portfolio (GitHub)

---

## **Recommended Tools (Language-Agnostic)**

| Tool | Purpose |
|------|---------|
| **Scratch** | Visual programming for beginners |
| **GitHub** | Version control & portfolio |
| **Figma** | UI/UX design |
| **Draw.io** | Flowcharts & diagrams |
| **Replit** | Browser-based coding (any language) |
| **VS Code** | Code editor |
| **Postman** | API testing |

---

## **Milestone Projects**

| Phase | Project | Skills Used |
|-------|---------|-------------|
| Phase 1 | Flowchart of a real-world system | Logic, problem solving |
| Phase 2 | Simple calculator (any language) | Variables, conditions, functions |
| Phase 3 | Push a project to GitHub | Git, version control |
| Phase 4 | Personal portfolio website | Frontend basics |
| Phase 5 | Full working app | Everything combined |

---

## **Key Principles Throughout the Curriculum**

```
1. Think first, code second
2. Every language shares the same fundamentals
3. Google is your best friend (real engineers do this too!)
4. Bugs are normal, debugging is a skill
5. Clean code is better than clever code
6. Build things, don't just watch tutorials
7. Share your work, get feedback
8. Never stop learning
```

---

## **Recommended Learning Order by Language (After Phase 2)**

```
Interested in Web?        → JavaScript
Interested in Data/AI?    → Python
Interested in Mobile?     → Flutter (Dart) or Swift
Interested in Enterprise? → Java or C#
Interested in Games?      → C++ or C#
Interested in Everything? → Python first, then branch out
```

---

## **Assessment Checkpoints**

| Checkpoint | What to Evaluate |
|-----------|-----------------|
| End of Phase 1 | Can the teen explain how computers work? |
| End of Phase 2 | Can they write basic logic in any language? |
| End of Phase 3 | Do they understand how apps are built? |
| End of Phase 4 | Have they chosen a path? |
| End of Phase 5 | Do they have a working project? |

---

This curriculum ensures the teen understands **how to think like an engineer** before worrying about which language to learn. The language becomes just a tool, not the focus. 🚀