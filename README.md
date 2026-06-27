#include <iostream>
#include <windows.h>
#include <conio.h>
#include <string>

using namespace std;
void ClearScreen() { COORD coord = { 0,0 };
SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), coord);
}

struct Shipyard_building {
    int Varangian;
    int Aurora;
    int Merchant_ship;
    int Cargo_ship;
};

int main() {
    setlocale(LC_ALL, "Russian");

    string choice;

    cout << "Запуск игры нажмите 1." << endl;
    cin >> choice;

    int game_map[20][20];
    int playerX = 4;
    int playerY = 4;

    for (int x = 0; x < 20; x++) {
        for (int y = 0; y < 20; y++) {
            game_map[x][y] = 0;
        }
    }

    bool isGameOn = true;
    bool isMenuOpen = true;

    system("cls");

    while (isGameOn) {
        ClearScreen();
        ClearScreen();
        cout << "Меню построек" << endl;
        cout << "------------------------------------------------------------" << endl;
        cout << "Построить Верфь '1'." << "Дорога '2'." << "Склад '3'." << endl;
        cout << "------------------------------------------------------------" << endl;
        for (int x = 0; x < 20; x++) {
            for (int y = 0; y < 20; y++) {

                if (x == playerX && y == playerY) cout << "x";
                else if (game_map[x][y] == 0) cout << ".  ";
                else if (game_map[x][y] == 1) cout << "[В]";
                else if (game_map[x][y] == 2) cout << "[ ]";
                else if (game_map[x][y] == 3) cout << "[С]";
            }
            cout << endl;
           

        }
        cout << "------------------------------------------------------------" << endl;
        if (game_map[playerX][playerY] == 1) {
            cout << "Верфь" << endl;
            
        }
        else if (game_map[playerX][playerY] == 2) {
            cout << "Дорога" << endl;
        }
        else if (game_map[playerX][playerY] == 3) {
            cout << "Склад" << endl;
        }
        else {
            cout << "      " << endl;
        }
        cout << "------------------------------------------------------------" << endl;
        
        char key = _getch();
        if (key == 'w' && playerX > 0) playerX--;
        if (key == 's' && playerX < 19) playerX++;
        if (key == 'a' && playerY > 0) playerY--;
        if (key == 'd' && playerY < 19) playerY++;
        
        
        if (key == '1' && game_map[playerX][playerY] == 0) game_map[playerX][playerY] = 1;
        if (key == '2' && game_map[playerX][playerY] == 0) game_map[playerX][playerY] = 2;
        if (key == '3' && game_map[playerX][playerY] == 0) game_map[playerX][playerY] = 3;

    }

    
}
