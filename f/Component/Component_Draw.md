## Rysowanie komponentu

```cpp
void Component::Draw() {
    Vector2 pos = GetMousePosition();
    for (auto& out : outConns) {
        if (CheckCollisionPointCircle(pos, out.pos, 5)) {
            DrawRectangleLines(out.pos.x - 5, out.pos.y - 5, 10, 10, PINK);
        }
    }
    for (auto& in : inConns) {
        if (CheckCollisionPointCircle(pos, in.pos, 5)) {
            DrawRectangleLines(in.pos.x - 5, in.pos.y - 5, 10, 10, PINK);
        }
    }
    if (CheckCollisionPointRec(pos, rect)) {
        DrawRectangleLines(rect.x, rect.y, rect.width, rect.height, PINK);
    }
    if (collide) {
        DrawLine(rect.x, rect.y, rect.x + rect.width, rect.y + rect.height, RED);
        DrawLine(rect.x, rect.y + rect.height, rect.x + rect.width, rect.y, RED);
    }
}
```