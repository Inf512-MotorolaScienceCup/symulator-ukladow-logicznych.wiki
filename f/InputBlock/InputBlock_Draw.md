## Rysowanie bloku wejścia

```cpp
void InputBlock::Draw() {
    if (isIcon) {
        Color color = GRAY;
        DrawRectangle(rect.x, rect.y, 20, HEIGHT, color);
        DrawTriangle({rect.x + 20, rect.y}, {rect.x + 20, rect.y + HEIGHT},
                     {rect.x + 30, rect.y + HEIGHT / 2}, color);
        DrawCircle(outConns[0].pos.x, outConns[0].pos.y, 5, color);
        DrawTextEx(font, TextFormat("%.2s", text.c_str()), { rect.x + 5, rect.y + 5 }, 18, 1, RAYWHITE);
    } else {
        int value = 0;
        int mod = 1;

        Vector2 pos = GetMousePosition();

        for (int i = outConns.size() - 1; i >= 0; i--) {
            Color connColor = outConns[i].value ? RED : GRAY;
            DrawCircle(outConns[i].pos.x, outConns[i].pos.y, 5, connColor);

            value += outConns[i].value * mod;
            mod *= 2;
        }
        if (isSigned && outConns[0].value) {
            value -= pow(2, outConns.size() - 1);
            value *= -1;
        }
        float saturation = value; // 0.5 (1) - 1.0 (255)
        Color color = value ? ColorFromHSV(360, 0.5 + abs((float)value) / 512, 1) : GRAY;
        DrawRectangleRounded({rect.x, rect.y, rect.width - 10, rect.height}, 0.3, 5, color);
        if (isSigned) {
            char sign = !outConns[0].value ? '+' : ' ';
            DrawTextEx(font, TextFormat("%c%d", sign, value), { rect.x, rect.y + 5 }, 16, 1, RAYWHITE);
        } 
        else
            DrawTextEx(font, TextFormat("%d", value), { rect.x + 5, rect.y + 5 }, 16, 1, RAYWHITE);
    }

    Component::Draw();
}
```