#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
    int choice;
    string username, password;
    string fileUser, filePass;

    cout << "1. Register\n";
    cout << "2. Login\n";
    cout << "Enter your choice: ";
    cin >> choice;

    if(choice == 1)
    {
        cout << "Enter Username: ";
        cin >> username;

        cout << "Enter Password: ";
        cin >> password;

        ofstream file("users.txt", ios::app);
        file << username << " " << password << endl;
        file.close();

        cout << "Registration Successful!" << endl;
    }
    else if(choice == 2)
    {
        cout << "Enter Username: ";
        cin >> username;

        cout << "Enter Password: ";
        cin >> password;

        ifstream file("users.txt");

        bool found = false;

        while(file >> fileUser >> filePass)
        {
            if(username == fileUser && password == filePass)
            {
                found = true;
                break;
            }
        }

        file.close();

        if(found)
            cout << "Login Successful!" << endl;
        else
            cout << "Invalid Username or Password!" << endl;
    }
    else
    {
        cout << "Invalid Choice!" << endl;
    }

    return 0;
}# CodeAlpha-CGPAcalculator
CGPA Calculator project developed in C++ for CodeAlpha Internship Program.
