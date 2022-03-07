## Rysowanie połaczeń

```cpp
void Symulator::DrawConnections() {
    int i = 1;
    for (auto &con : connections) {
        float y1 = con->start->pos.y;
        float y2 = con->end->pos.y;
        float w1 = (con->end->pos.x - con->start->pos.x) * i++ / 10;
        DrawLineEx({con->start->pos.x, y1}, {con->start->pos.x + w1, y1}, 3.0, RAYWHITE);
        DrawLineEx({con->start->pos.x + w1, y2}, {con->end->pos.x, y2 }, 3.0, RAYWHITE);
        DrawLineEx({con->start->pos.x + w1, y1}, {con->start->pos.x + w1, y2}, 3.0, RAYWHITE);
    }
}
```
