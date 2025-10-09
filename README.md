#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
    string foodeaten;
    int x;
    cout << "How many things have you eaten today? " << endl;
    cin >> x;
    cin.ignore();

    ofstream file("foods.txt");
    for (int i = 1; i <= x; i++)
    {
        cout << "What is # " << i << " thing you have eaten today? ";
        getline(cin, foodeaten);
        file << foodeaten << endl;
    }
    file.close();
    cout << "All foods saves to foods.txt!" << endl;
