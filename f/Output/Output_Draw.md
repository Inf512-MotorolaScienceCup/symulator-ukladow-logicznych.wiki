## Rysowanie wyjścia

```cpp
void Output::Draw() {
    Color color = inConns[0].value ? RED : GRAY;

    DrawRectangle(rect.x + 20, rect.y, 20, HEIGHT, color);
    DrawTriangle({rect.x + 20, rect.y}, {rect.x + 10, rect.y + HEIGHT / 2 }, {rect.x + 20, rect.y + HEIGHT}, color);
    DrawCircle(inConns[0].pos.x, inConns[0].pos.y, 5, color);
    DrawTextEx(font, TextFormat("%.2s", text.c_str()), { rect.x + 18, rect.y + 5 }, 18, 1, RAYWHITE);

    Component::Draw();
}
```