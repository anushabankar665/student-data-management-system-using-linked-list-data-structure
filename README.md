Student Record Management System

A menu-driven Student Record Management System developed using C programming.

This project uses a Singly Linked List to manage student records and file handling to store records permanently.

Features
Add new student records
Delete records by roll number or name
Display all student records
Modify student details
Search records by roll number, name, or percentage
Sort records by name or percentage
Save and load records using file handling
Delete all records
Reverse the linked list
Save and exit or exit without saving
Technologies Used
C Programming
Singly Linked List
Dynamic Memory Allocation
Pointers and Structures
File Handling
Makefile
Project Structure
text
Student-Record-Management-System/
│
├── stud_main.c
├── stud_add.c
├── stud_del.c
├── stud_show.c
├── stud_mod.c
├── stud_save.c
├── student.h
├── Makefile
└── README.md

Compilation

Compile the project using the Makefile:

bash
make

Execution

Run the generated executable:

bash
./student

Clean

To remove the generated executable and object files:

bash
make clean

Data Storage

Student records are stored in a file named student.dat.

Saved records are automatically loaded when the program starts.


