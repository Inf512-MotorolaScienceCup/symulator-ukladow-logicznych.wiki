## Rysowanie bramki

```cpp
void Gate::Draw() {
    float x = rect.x;
    float y = rect.y;

    DrawCircle(x + 45, y + 15, 15, BLUE);
    DrawRectangle(x + 15, y, 30, HEIGHT, BLUE);

    Vector2 pos = GetMousePosition();
    if (inConns.size() == 1) {
        DrawLineEx({x + 5, y + 15}, {x + 15, y + 15}, 3.0, BLUE);
        DrawCircle(x + 5, y + 15, 5, inConns[0].value ? RED : GRAY);
    } else {
        DrawLineEx({x + 5, y + 5}, {x + 15, y + 5}, 3.0, BLUE);
        DrawLineEx({x + 5, y + 25}, {x + 15, y + 25}, 3.0, BLUE);
        DrawCircle(x + 5, y + 5, 5, inConns[0].value ? RED : GRAY);
        DrawCircle(x + 5, y + 25, 5, inConns[1].value ? RED : GRAY);
    }

    DrawLineEx({x + 60, y + 15}, {x + 70, y + 15}, 3.0, BLUE);
    DrawCircle(x + 70, y + 15, 5, outConns[0].value ? RED : GRAY);
    DrawTextEx(font, text.c_str(), { x + 23, y + 7 }, 15, 1, RAYWHITE);

    Component::Draw();
}
```