// Lab_02.cpp
// <Татарський Василь>
// Лабораторна робота №2.
// Лінійні програми.
// Варіант 0.1

#include <iostream>
#include <cmath>     // для cos, sin, sqrt, PI
#include <Windows.h> // для кирилиці у консолі

using namespace std;

int main()
{
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);

    const double PI = 3.141592653589793; //  додали константу
    double alpha; // вхідний параметр (кут у градусах)
    double z1;    // результат обчислення 1-го виразу
    double z2;    // результат обчислення 2-го виразу

    cout << "Введіть кут (у градусах): ";
    cin >> alpha;

    // Перевід градусів у радіани
    double a = alpha * PI / 180.0;

    // Формули
    z1 = cos(a) + sin(a) + cos(3 * a) + sin(3 * a);
    z2 = 2 * sqrt(2) * cos(a) * sin(PI / 4 + 2 * a);

    // Вивід результатів
    cout << endl;
    cout << "z1 = " << z1 << endl;
    cout << "z2 = " << z2 << endl;

    cin.get();
    cin.get(); // щоб консоль не закрилась відразу
    return 0;
}
