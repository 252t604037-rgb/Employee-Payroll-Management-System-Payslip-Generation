#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

class Payslip {
private:
    int employeeId;
    string employeeName;
    string department;
    float basicSalary;
    float hra;
    float da;
    float pf;
    float grossSalary;
    float netSalary;

public:
    void getDetails() {
        cout << "===== Payslip Generation =====" << endl;

        cout << "Enter Employee ID: ";
        cin >> employeeId;

        cout << "Enter Employee Name: ";
        getline(cin >> ws, employeeName);

        cout << "Enter Department: ";
        getline(cin, department);

        cout << "Enter Basic Salary: Rs. ";
        cin >> basicSalary;

        // Salary calculation
        hra = basicSalary * 0.20;
        da = basicSalary * 0.10;
        pf = basicSalary * 0.12;

        grossSalary = basicSalary + hra + da;
        netSalary = grossSalary - pf;
    }

    void generatePayslip() {
        cout << "\n====================================" << endl;
        cout << "           EMPLOYEE PAYSLIP         " << endl;
        cout << "====================================" << endl;

        cout << "Employee ID   : " << employeeId << endl;
        cout << "Employee Name : " << employeeName << endl;
        cout << "Department    : " << department << endl;

        cout << fixed << setprecision(2);
        cout << "\n----------- Earnings ---------------" << endl;
        cout << "Basic Salary  : Rs. " << basicSalary << endl;
        cout << "HRA (20%)     : Rs. " << hra << endl;
        cout << "DA (10%)      : Rs. " << da << endl;
        cout << "Gross Salary  : Rs. " << grossSalary << endl;

        cout << "\n----------- Deduction --------------" << endl;
        cout << "PF (12%)      : Rs. " << pf << endl;

        cout << "------------------------------------" << endl;
        cout << "Net Salary    : Rs. " << netSalary << endl;
        cout << "====================================" << endl;
    }
};

int main() {
    Payslip employee;

    employee.getDetails();
    employee.generatePayslip();

    return 0;
}
