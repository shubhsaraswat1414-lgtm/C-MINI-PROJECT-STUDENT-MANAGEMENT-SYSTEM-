📚 Student Management System (C++)

A simple console-based Student Management System written in C++ that allows users to manage student records efficiently using a CSV file for persistent storage.


✨ Features
	•	➕ Add new student records
	•	📋 Display all students
	•	🔍 Search student by roll number
	•	📊 Calculate average, highest & lowest marks
	•	❌ Delete a student record
	•	💾 Data stored permanently in a CSV file (students.csv)


🛠️ Technologies Used
	•	Language: C++
	•	File Handling: CSV (fstream)
	•	Compiler: GCC / G++
	•	Platform: Windows / Linux / macOS


  📂 Project Structure
  Student-Management-System/
│
├── main.cpp
├── students.csv
└── README.md

🧠 How It Works
	•	Student data is stored using parallel arrays:
	•	Roll Numbers
	•	Names
	•	Marks
	•	Grades
	•	Grades are automatically calculated based on marks.
	•	Data is saved to students.csv after every add or delete operation.
	•	Existing data is automatically loaded when the program starts.

🚀 Future Enhancements (Optional)
	•	Update student details
	•	Sort students by marks
	•	Password-protected admin access
	•	Switch to OOP using classes
	•	Use dynamic memory or STL vectors

