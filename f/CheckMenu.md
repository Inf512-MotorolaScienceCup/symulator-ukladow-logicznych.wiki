## Sprawdzanie przycisków w menu

Funkcja odpowiada za sprawdzenie czy przycisk menu został naciśnięty, jeśli tak to zwraca jakie menu zostało kliknięte.

---

```cpp
MenuButton* Symulator::CheckMenu(const Vector2 &pos) {
    if (state == State::MENU) {
        for (auto& button : mainMenu.buttons) {
            if (CheckCollisionPointRec(pos, button.rec)) {
                mainMenu.selected = &button;
                return mainMenu.selected;
            }
        }
    } else {
        for (auto& button : menu.buttons) {
            if (CheckCollisionPointRec(pos, button.rec)) {
                menu.selected = &button;
                return menu.selected;
            }
        }
    }
    menu.selected = nullptr;
    return menu.selected;
}
```
