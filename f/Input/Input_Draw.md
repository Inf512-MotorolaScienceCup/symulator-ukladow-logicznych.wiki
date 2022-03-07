## Rysowanie wejścia

```cpp
void Input::Draw() {
    Color color = outConns[0].value ? RED : GRAY;

    DrawRectangle(rect.x, rect.y, 20, HEIGHT, color);
    DrawTriangle({rect.x + 20, rect.y}, {rect.x + 20, rect.y + HEIGHT}, {rect.x + 30, rect.y + HEIGHT / 2}, color);
    DrawCircle(outConns[0].pos.x, outConns[0].pos.y, 5, color);
    DrawTextEx(font, TextFormat("%.2s", text.c_str()), { rect.x + 5, rect.y + 5 }, 18, 1, RAYWHITE);

    Component::Draw();
}
```