## Rysowanie bloku

```cpp
void Block::Draw() {
    if (isIcon) {
        DrawRectangleRounded({rect.x, rect.y, rect.width, rect.height}, 0.3, 5, color);
        DrawTextEx(font, TextFormat("%.4s", text.c_str()), { rect.x + 3, rect.y + 5 }, 18, 1, RAYWHITE);
    } else {
        DrawRectangleRounded({rect.x + 10, rect.y, rect.width - 2 * 10, rect.height}, 0.3, 5, color);
        DrawTextEx(font, TextFormat("%.4s", text.c_str()), { rect.x + 12, rect.y + 5 }, 18, 1, RAYWHITE);

        Vector2 pos = GetMousePosition();
        for (auto& in : inConns) {
            Color connColor = in.value ? RED : GRAY;
            DrawCircle(in.pos.x, in.pos.y, 5, connColor);

            if (CheckCollisionPointCircle(pos, in.pos, 5)) {
                DrawRectangleLines(in.pos.x - 5, in.pos.y - 5, 10, 10, PINK);
            }
        }
        for (auto& out : outConns) {
            Color connColor = out.value ? RED : GRAY;
            DrawCircle(out.pos.x, out.pos.y, 5, connColor);

            if (CheckCollisionPointCircle(pos, out.pos, 5)) {
                DrawRectangleLines(out.pos.x - 5, out.pos.y - 5, 10, 10, PINK);
            }
        }
    }

    Component::Draw();
}
```