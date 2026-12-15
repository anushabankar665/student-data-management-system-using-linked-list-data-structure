STUDENT RECORD MANAGEMENT SYSTEM
Objective

To develop a menu-driven Student Record Management System in C that manages student records using a singly linked list, dynamic memory allocation, searching, sorting, and file handling.

Features
Add Student Record
Adds new student records.
Automatically assigns the smallest available unique roll number.
Delete Student Record
Deletes records using roll number or name.
Display Student Records
Displays all student details in tabular format.
Modify Student Record
Modifies student details by searching using roll number, name, or percentage.
Save and Load Records
Saves student records in student.dat.
Loads saved records automatically when the program starts.
Sorting
Sorts records alphabetically by name.
Sorts records by percentage in descending order.
Delete All Records
Deletes all student records from the linked list.
Reverse List
Reverses the singly linked list.
Technologies Used
C Programming
GCC Compiler
Ubuntu
Singly Linked List
Dynamic Memory Allocation
Makefile
Project Files
stud_main.c
stud_add.c
stud_del.c
stud_show.c
stud_mod.c
stud_save.c
student.h
Makefile
Compilation
bash
make

Execution
bash
./student

Output

The program displays a menu to perform different student record management operations.

Student records are stored in a file named student.dat.

Clean
bash
make clean

Concepts Used
Structures and Pointers
Singly Linked List
Dynamic Memory Allocation
File Handling
Searching and Sorting
Modular Programming
Memory Management
Input Validation


