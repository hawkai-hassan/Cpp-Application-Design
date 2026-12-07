
Student Record Manager

A menu driven C++ console app that loads student records from a CSV file and allows you to view, add, sort and search them. There's a mock AI for natural language search and a benchmark that compares linear and binary search.

Features

* View all students loaded from ../students.csv
* Add a student with a validated score and grade and a duplicate ID check.
* Sort students by ID with bubble sort
* Search by ID using binary search.
* AI Search (mock): type a plain-English query such as students who failed
* Date check: validates the YYYY-MM-DD format
* Performance benchmark: times linear search against binary search on generated data
* Class demo: Student, User, and Admin classes (inheritance)

Modules Used

This developed as we progressed through the course modules. All the concepts from each module are in the code.

Column 1	Column 2	Column 3
Module	Topic	Where it appears in the project
2	Menu, switch, input validation, loops	The menu in main() uses do...while and switch. cin.fail() validation rejects non-numeric menu input.
3	Variables and data types	string for IDs, double for scores, char for grades.
4	Arrays, file I/O, pointers	The Student student[21] array. ifstream and stringstream read and parse students.csv. A Student* pointer demo prints the first ID. The dataset came from Kaggle.
5	Functions and headers	Logic is split into functions. The project was once split into main.cpp, records.h, and records.cpp. The current version is a single main.cpp.
6	Classes	The Student class: private members, constructors, getters and setters, this->, and calculateLetterGrade().
7	Inheritance and algorithms	Admin inherits from User. Also binary search and bubble sort.
8	Validation	getValidScore(), getValidId(), getValidGrade(), and isValidDate() with its format checking.
Midterm	Integration	Modules 2 to 8 combined into one commented program, submitted with an output PDF.
9	AI feature	The natural-language search: SearchFilter, mockAiInterpret(), validateFilter(), matchesFilter(), and aiSearch().
12	Search performance	linearSearch(), generateStudent(), and runBenchmark(). Also research on running a local model with llama.cpp, which is not part of the code.
13	Menu-driven refactor	The menu was restored and the work moved into displayAll(), addStudent(), sortStudentsById(), and displayMenu(). The duplicate-ID check was added.


Requirements

* A C++11-compatible compiler such as g++

Build and Run

g++ -std=c++11 main.cpp -o student_records
./student_records

The program opens ../students.csv (relative to the directory you run it from). If it can't open the file it simply prints "Error opening file" and then exits.

CSV Format

The first line is a header and is skipped. Each row has three fields:

student_id,exam_score,performance_grade
STU_000001,90.4,A
STU_000002,86.21,B

The program will read a maximum of 20 rows and provides absolutely zero row validation so the file must be well formed.

Menu

Column 1	Column 2
Option	Action
1	View all students
2	Add a student
3	Sort students by ID
4	Search for a student by ID (binary search)
5	AI Search (mock)
6	Date check
7	Performance benchmark
8	Exit


Important: binary search requires the data to be sorted. You must run option 3 prior to option 4 (especially after you've added a student).

Adding a Student

Option 2 asks for:

1. ID: it can’t be empty and must not already exist (checked with linear search)
2. Score: a number from 0 to 100
3. Grade: one of A, B, C, D, F (uppercase)

The new student is only kept in memory. It's not written back to the CSV so it's gone when the program exits.

AI Feature: Natural-Language Search (Mock)

Option 5 is to just type in plain English.

Why AI fits: it's the freeform language that works so well for a language model rather than any set of rules. There's no live AI service actually connected so mockAiInterpret() is the model in this case. It takes a sentence in and returns a SearchFilter (same input and output as a real model would).

Supported queries

Column 1	Column 2
Example query	Result
students who failed	Students with grade F
students who passed	Students with any other grade
grade A	Students with that grade
score above 80 / score below 50	Scores strictly above or below the number
top student / lowest	The highest or lowest score among the matches


If the query isn't understood the program just prints out a help message. Negation (e.g. 'did not fail') is not attempted to be guessed at, it's just rejected.

Architecture

C++ Application
     |
     +--> User Request       getline(cin, query) in menu option 5
     |
     +--> Prepare Data       lowercase the query, remove punctuation
     |
     +--> AI Service/Model   mockAiInterpret()   (the mock)
     |
     +--> Receive Result     a SearchFilter struct
     |
     +--> Validate Result    validateFilter()
     |
     +--> Display to User    aiSearch() prints the matches and a count

The AI step only produces the filters. It never produces any student records. The C++ code applies the filters to its own data so the feature is completely incapable of ever displaying a student who doesn't exist. It's only the user's query that would ever need to leave the program.

Replacing the mock with a live service

A hosted LLM API (OpenAI, Anthropic Claude or Google Gemini) or a local model via Ollama or llama.cpp could be used instead of mockAiInterpret()

1. Send the query and ask for a JSON reply back with the exact same fields as SearchFilter.
2. Parse the reply into a SearchFilter.
3. Check it with validateFilter().
4. If the service is down or the response is invalid then fall back to the mock rules.

Only that one function would be different.

Performance Benchmark

Option 7 creates 1,000, 10,000 and 100,000 fake students with sorted IDs (STU_000001 and above). It then goes and finds the last ID using both a linear and a binary search and outputs the average time taken by each in nanoseconds. Binary search is of course going to be by far the quicker of the two as the dataset increases.

The generated students use i%101 as the score and C as the grade. They're entirely for the benchmark and are never mixed in with your actual records.

Validation Rules

Column 1	Column 2
Input|	Rule
Menu choice	A number; anything else is rejected and asked again
Score	A number from 0 to 100
Grade	A, B, C, D, or F
ID (add and search)	Must not be empty. Adding also rejects duplicates
Date	YYYY-MM-DD, month 01 to 12, day 01 to 31


Project Structure

.
├── main.cpp          # All source code
└── ../students.csv   # Data file (read only)