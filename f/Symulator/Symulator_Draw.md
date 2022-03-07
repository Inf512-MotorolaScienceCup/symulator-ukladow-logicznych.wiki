## Wyświetlanie wszystkiego na ekranie

Funkcja `Draw` odpowiada za rysowanie okna aplikacji i jego zawartości na ekranie albo dokładniej na sprawdzenie stanu okna i uruchomieniu właściwej mu funkcji. Zanim jednak to się wydarzy jest ustawiany kolor tła. Na przykład kiedy stan aplikacji odpowiada *MENU* i typ dialogu nie jest *NONE*, w takim wypadku uruchamiana jest funkcja [blockDialog.Draw](./Symulator_blockDialog-Draw). Jeżeli zaś typ stanu dialogu jest *NONE* uruchamiane jest [mainMenu.Draw](./Symulator_mainMenu-Draw).  

---

```cpp
void Symulator::Draw() {
    BeginDrawing();

    ClearBackground(GetColor(0x052c46ff));

    if (state == State::MENU) {
        if (blockDialog.type != Dialog::Type::NONE)
            blockDialog.Draw();
        else
            mainMenu.Draw();
    } else {
        if (blockDialog.type == Dialog::Type::CREATE_BLOCK) {
            blockDialog.Draw();
        } else {
            DrawPanel();
            DrawConnections();
            DrawComponents();
            int width = GetScreenWidth();
            if (width > 775) {
                int heigth = GetScreenHeight();
                DrawTextEx(font, "LMB + Ctrl: Delete", { width - 150.0f, heigth - 35.0f }, 15, 1, RAYWHITE);
                DrawTextEx(font, "RMB: Change value", { width - 300.0f, heigth - 35.0f }, 15, 1, RAYWHITE);
                DrawTextEx(font, "Mouse + Shitf: Look into block", { width - 300.0f, heigth - 20.0f }, 15, 1, RAYWHITE);
            }
        }
    }

    EndDrawing();
}
```
