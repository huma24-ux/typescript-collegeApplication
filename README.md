🎓 Saint Joseph Admission System (TypeScript)

A simple TypeScript application demonstrating Enums, Interfaces, Classes, Type Narrowing, Async/Await, and basic student admission logic.

📌 Features

Add students manually

Fetch applicants asynchronously

Store and display all admitted students

Find a student using type narrowing (number | string)

Uses TypeScript features like:

enum

interface

classes & access modifiers

async/await

union types

📁 Project Structure
├── src
│   └── index.ts   # Main application
└── README.md

▶️ Run the Project
1. Install Dependencies
npm install

2. Compile TypeScript
npx tsc

3. Run the App
node dist/index.js

🧠 How It Works
1. Course Enum

Defines the available courses:

enum Course {
  science,
  arts,
  commerce
}

2. Student Interface

Defines student structure:

interface Student {
  id: number;
  name: string;
  age: number;
  course: Course;
}

3. SaintJosephAdmission Class

Handles:

Adding students

Listing students

Searching students

4. Async FetchApplicants()

Simulates fetching students from a database.

5. main()

Runs “magic logic” to demonstrate all features.

📷 Example Output
students ALI admitted to science
students SARA admitted to arts

list of admitted students:
Id: 1, Name: ALI, Age: 20, Course: science
Id: 2, Name: SARA, Age: 21, Course: arts

Found : SARA (arts)
Student with id 5 not found

✔️ Purpose

This project is ideal for beginners learning:

TypeScript basics

Object-oriented programming

Async programming

Union types & type narrowing
