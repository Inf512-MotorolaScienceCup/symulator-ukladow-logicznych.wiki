## Rysowanie menu z bramkami i blokami

```cpp
void Symulator::DrawComponentMenu() {
    float width = 20;
    float height = 40;
    for (auto& comp : compMenu) {
        comp->Draw();
    }

    Color color = ColorAlpha(YELLOW, 0.8);
    if (compMenu[0]->rect.x < 20) {
        Vector2 pos1 = {0, 0};
        DrawTriangle({pos1.x, pos1.y}, {pos1.x, pos1.y + height},
                     {pos1.x + width, pos1.y + height / 2}, color);
    }
    if (compMenuNextX > GetScreenWidth()) {
        Vector2 pos2 = {(float)GetScreenWidth() - 20, 0};
        DrawTriangle({pos2.x + width, pos2.y}, {pos2.x, pos2.y + height / 2},
                     {pos2.x + width, pos2.y + height}, color);
    }
}
```
