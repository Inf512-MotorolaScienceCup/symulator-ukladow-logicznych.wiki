## Przesuwanie komponentu

```cpp
void Component::Move(const Vector2 &delta) {
    rect.x += delta.x;
    rect.y += delta.y;
    for (auto &out : outConns) {
        out.pos.x += delta.x;
        out.pos.y += delta.y;
    }
    for (auto &in : inConns) {
        in.pos.x += delta.x;
        in.pos.y += delta.y;
    }
}
```