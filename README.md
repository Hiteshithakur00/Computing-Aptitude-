

#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
class Student {
private:
 int rollNo;
 string name;
 float marks1, marks2, marks3;
 float total, percentage;
 char grade;
public:
 void getData() {
 cout << "\nEnter Roll No: ";
 cin >> rollNo;
 cin.ignore();
 cout << "Enter Name: ";
 getline(cin, name);
 cout << "Enter Marks in 3 Subjects: ";
 cin >> marks1 >> marks2 >> marks3;
 calculate();
 }
 void calculate() {
 total = marks1 + marks2 + marks3;
 percentage = total / 3.0;
 if (percentage >= 85)
 grade = 'A';
 else if (percentage >= 70)
 grade = 'B';
 else if (percentage >= 50)
 grade = 'C';
 else
 grade = 'F';
 }
 void showData() {
 cout << "\nRoll No: " << rollNo;
 cout << "\nName: " << name;
 cout << "\nMarks: " << marks1 << ", " << marks2 << ", " << marks3;
 cout << "\nTotal: " << total;
 cout << "\nPercentage: " << percentage << "%";
 cout << "\nGrade: " << grade << endl;
 }
 void saveToFile() {
 ofstream out("students.dat", ios::app | ios::binary);
 out.write((char*)this, sizeof(*this));
 out.close();
 cout << "\nRecord Saved Successfully!\n";
 }
 void showFromFile() {
 ifstream in("students.dat", ios::in | ios::binary);
 if (!in) {
 cout << "\nNo record found!";
 return;
 }
 while (in.read((char*)this, sizeof(*this))) {
 showData();
 cout << "-----------------------------\n";
 }
 in.close();
 }
};
int main() {
 Student s;
 int choice;
 do {
 cout << "\n===== Student Report Card System =====";
 cout << "\n1. Enter New Record";
 cout << "\n2. Display All Records";
 cout << "\n3. Exit";
 cout << "\nEnter your choice: ";
 cin >> choice;
 switch (choice) {
 case 1:
 s.getData();
 s.saveToFile();
 break;
 case 2:
 s.showFromFile();
 break;
 case 3:
 cout << "\nThank you for using the system!\n";
 break;
 default:
 cout << "\nInvalid choice! Try again.\n";
 }
 } while (choice != 3);
 return 0;
}
