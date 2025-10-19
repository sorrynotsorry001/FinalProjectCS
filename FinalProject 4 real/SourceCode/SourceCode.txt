/* INSTRUCTION:
    Download the input dataDownload the input data
    Process the Given Input Data
    Determine the Maximum x and y
    Create a 2D Array initialized with spaces
    Fill the array with characters from the Input Data
    Print the array to reveal the answer of block annotated letters

*/

#include <iostream>
#include <fstream>
using namespace std;
int  main() {
    //Declarations...
    int maxY = 0;
    int maxX = 0;

    int y = 0;
    int x = 0;
    char symbol;
    char comma;
    //open the file. Or at least try.
    ifstream input("text.txt");
    if (input.fail()) {
        cout << "Error! Couldn't open file.";
        return -1;
    }

    //loop through the input file to find max y and x
    while (input >> x >> comma >> symbol >> comma >> y) {
        
        if (x > maxX) { //If x is greater than MaxX, then x must be the new Max X
            maxX = x;
        }

        if (y > maxY) {
            maxY = y;
        }
    }

    
    cout << "max Y " << maxY << ", max X " << maxX;
    maxY++;
    maxX++; //because we need to get rid of index 0, or else our rows and columns will be wrong.

    //create the array....
    char** grid = new char* [maxY]; //This is some really complicated pointer junk. I hate c++.
    for (int i = 0; i < maxY; ++i) {

        grid[i] = new char[maxX];

        for (int j = 0; j < maxX; ++j) {

            grid[i][j] = ' '; //I HATE LOOPS WITHIN LOOPS

        }
    }

    //We'll just remember to subtract one from x and y if we need the original max.
    //Surely that will work out fine for me...
    input.clear();
    input.seekg(0); //back to the begining of the file.

    while (input >> x >> comma >> symbol >> comma >> y) {
        grid[y][x] = symbol;
    }

    cout << endl << "-------Final Output!-------" << endl;

    for (int i = 0; i < maxY; i++) { //Y loop
        for (int j = 0; j < maxX; ++j) { //X loop
            cout << grid[i][j];
        }
        cout << endl;
    }

    return 0;
}