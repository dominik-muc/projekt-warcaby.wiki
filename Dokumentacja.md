## board.h
1. `void setField(int x, int y, int type)` - aktualizuje planszę zmieniając wartość w tablicy.  
Parametry:  
a) x, y - współrzędne,  
b) type - typ figury (0 - puste, 1 - biały pionek, 2 - czarny bionek, 3 - biała damka, 4 - czarna damka).
###
2. `int getField(int x, int y)` - zwraca wartość pola o współrzędnych x, y.
###
3. `std::array<std::array<int, 8>, 8> getBoard()` - pobiera aktualny stan planszy.
###
## game.h
1. `GameState gameState` - aktualny stan gry.
###
2. `Symbol currentMove` - aktualny ruch (biały lub czarny).
###
3. `std::string update(int xp, int yp, int xk, int yk)` - aktualizuje grę po każdym ruchu.  
Parametry:  
a) xp - współrzędna x początkowa,  
b) xy - współrzędna y początkowa,  
c) xk - współrzędna x końcowa,  
d) yk - współrzędna y końcowa.  
###
4. `std::array<std::array<int, 8>, 8> getBoard()`
###
5. `bool isOpponentPiece(int row, int column)` - sprawdza, czy na podanym polu znajduje się figura przeciwnika.
###
6. `bool isCaptureLegal` funkcja bedzie zmieniana
###
7. `bool isCapturePossible(int row, int column, int rowModifier)` - funkcja potrzebna do sprawdzenia, czy jest możliwe jakiekolwiek bicie w danej rundzie przez aktualnego gracza.  
Parametry:  
a) row, column - rząd, kolumna,  
b) rowModifier - dla białych pionków -1 (ponieważ mogą iść tylko w górę, więc współrzędna x musi być mniejsza), dla czarnych 1.
###
8. `std::array<int, 8> piece_counts = {12, 12}` - ilość białych i czarnych figur.
###
9. `Board board` - plansza.