#include<iostream>
#include <cctype>   // used for toupper()
#include<string>

using namespace std;

int main() {

//cout << " Hello Shaan " << endl;
//cout << "Unam is bunking class again" << endl;
//cout << "I am not going to college today" << endl;
string shortMessage;
cout << "Enter a short message: " << endl;
    getline(cin, shortMessage);

cout << "\nLetter by Letter Morse Code:\n";

int i = 0;
    while (i < shortMessage.length()) {          // this tells me how many characters are in the string
        char  letter = toupper(shortMessage[i]);  // this convert to uppercase

        if (letter == ' ') {
            cout << "          \n";
            i++;
            continue;
        }
