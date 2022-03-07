## Rysowanie głównego menu

```cpp
void MainMenu::Draw() {
    Vector2 pos = GetMousePosition();
    for (auto &button : buttons) {
        bool selected = CheckCollisionPointRec(pos, button.rec);
        Color bg = selected ? ORANGE : DARKBLUE;
        Color fg = selected ? DARKBLUE : ORANGE;
        DrawRectangleRec(button.rec, bg);
        DrawTextEx(font, button.text, { button.rec.x + 45, button.rec.y + 25 }, 40, 1, fg);
    }
}
```