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
## type.h
`enum GameState` - reprezentuje różne stany gry: BLACK_WIN, WHITE_WIN, ONGOING.
###
`enum Symbol` - reprezentuje figury graczy: SYMBOL_WHITE, SYMBOL_BLACK.
###
## game.h
1. `GameState gameState` - aktualny stan gry.
###
2. `Symbol currentMove` - aktualny ruch.
###
3. `std::string update(int xp, int yp, int xk, int yk)` - aktualizuje grę po każdym ruchu.  
Parametry:  
a) xp - współrzędna x początkowa,  
b) xy - współrzędna y początkowa,  
c) xk - współrzędna x końcowa,  
d) yk - współrzędna y końcowa.  
###
4. `std::array<std::array<int, 8>, 8> getBoard()` - odkrywa board.getBoard dla innych rendererów.
###
5. `bool isOpponentPiece(int row, int column)` - sprawdza, czy na podanym polu znajduje się figura przeciwnika.
###
6. `bool isCapturePossible(int row, int column, int rowModifier)` - funkcja potrzebna do sprawdzenia, czy jest możliwe jakiekolwiek bicie w danej rundzie przez aktualnego gracza.  
Parametry:  
a) row, column - rząd, kolumna,  
b) rowModifier - dla białych pionków -1 (ponieważ mogą iść tylko w górę, więc współrzędna x musi być mniejsza), dla czarnych 1.
###
7. `bool isCaptureLegal(int xp, int yp, int xk, int yk, int pawn, int pawn2, int color_to_capture, int rowModifier)` - służy sprawdzeniu, czy w podanym przez gracza ruchu jest możliwe zbicie przeciwnej figury.
###
8. `std::array<int, 8> piece_counts = {12, 12}` - ilość białych i czarnych figur.
###
9. `Board board` - plansza.
###
## renderer.h
1. `void printBoard(std::array<std::array<int, 8>, 8> board)` - wyświetla aktualny stan planszy.
###
2. `void closeRenderer()` - zamyka renderer.
###
3. `std::array<int, 2> getUserInput()` - pobiera wejście od użytkownika.
###
## text_renderer.hpp
1. `void printBoard(std::array<std::array<int, 8>, 8> board)` - wyświetla aktualny stan planszy.
###
2. `void closeRenderer()` - zamyka renderer.
###
3. `std::array<int, 2> getUserInput()` - pobiera wejście od użytkownika.
###
4. `void reset_selection()` - resetuje zaznaczenie na planszy.
###
5. `void printMessage(std::string message)` - wyświetla wiadomość tekstową.
###
6. `void open_help()` - wyświetla okienko pomocy.
###
7. `void open_win_screen(GameState winner)` - wyświetla ekran z informacją o zwyciężcy.
###
8. `const char* piece_art[5][3]` - tablica zawierająca tekstową reprezentację bierek.
###
9. `std::queue<std::string> messages` - kolejka przechowująca komunikaty do wyświetlenia.
###
10. `WINDOW* board_win` - okno do renderowania planszy.
###
11. `WINDOW* text_win` - okno do renderowania tekstu.
###
12. `WINDOW* open_popup(int x, int y, int size_x, int size_y)` - otwiera popup na określonych współrzędnych i o określonym rozmiarze.
###
13. `void close_popup(WINDOW* popup)` - zamyka podane okienko popup.
###
14. `std::array<int, 2> last_selected` - ostatnio wybrane współrzędne przez użytkownika.
###
15. `std::array<int, 2> select_square()` - pobiera wybrany kwadrat przez użytkownika.
###
16. `void update_square(int x, int y, attr_t rev)` - aktualizuje wybrany kwadrat.
###
## ascii_renderer.hpp
1. `void printBoard(std::array<std::array<int, 8>, 8> board)` - wyświetla aktualny stan planszy.
###
2. `void closeRenderer()` - zamyka renderer.
###
3. `std::array<int, 2> getUserInput()` - pobiera wejście od użytkownika.
###
4. `void printMessage(std::string message)` - wyświetla wiadomość tekstową.
###
5. `const char* piece_art[5]` - tablica zawierająca symbole odpowiadające konkretnym figurom.
###
6. `std::string message` - przechowuje wiadomość do wyświetlenia.
###
7. `std::array<int, 2> select_square()` - pobiera od użytkownika wybrany kwadrat na planszy.
###
## bot.h
1. `int pieces_diff(Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard)` - ocenia bilans pionków na podanej planszy.
###
2. `int center_control(Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard)` - oblicza, ile pionków danego koloru znajduje się w 8 centralnych polach planszy.
###
3. `int last_line_defense(Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard)` - oblicza, ile pól w ostatniej linii jest bronionych dla danego koloru pionków.
###
4. `int uncapturable_pieces(Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard)` - oblicza liczbę figur na krańcach planszy oraz te, które tworzą trójkątny układ na planszy.
###
5. `int evaluate(Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard)` - ocenia pozycję na planszy dla danego koloru pionków na podstawie różnych atrybutów. 
###
6. `pair < bool, std::array<std::array<int, 8>, 8> >  is_move_legal(int xp, int yp, int xk, int yk, Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard, bool captured_before)` - zmodyfikowana na potrzeby bota funkcja isMoveLegal z klasy Game.
###
7. `vector < std::array<std::array<int, 8>, 8> > legal_moves_generator(Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard)` - generuje wszystkie prawidłowe posunięcia w danej pozycji dla gracza o określonnym kolorze.
###
8. `int min_max(int depth, Symbol current_move, bool isMaximizing, std::array<std::array<int, 8>, 8> currentBoard)` - służy ocenieniu pozycji na planszy.  
Parametry:  
a) int depth - głębokość rekurencji algorytmu minmax,  
b) bool isMaximizing - określa, czy obecnie oceniana jest sytuacja, w której gracz maksymalizujący (true) lub minimalizujący (false) wykonuje ruch.
###
9. `std::array<std::array<int, 8>, 8> Bot::move(Symbol current_move, std::array<std::array<int, 8>, 8> currentBoard)` - znajduje najlepszy ruch dla danego gracza.
###