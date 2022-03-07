## Rysowanie głównego panelu

```cpp
void MenuPanel::Draw() {
    Vector2 pos = GetMousePosition();
    for (auto &button : buttons) {
        bool selected = CheckCollisionPointRec(pos, button.rec);
        Color bg = selected ? ORANGE : DARKBLUE;
        Color fg = selected ? DARKBLUE : ORANGE;
        DrawRectangleRec(button.rec, bg);
        DrawTextEx(font, button.text, { button.rec.x + 20, button.rec.y }, 20, 1, fg);
    }
}
```