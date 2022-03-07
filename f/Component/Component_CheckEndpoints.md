## Sprawdzenie zakończeń komponentu

```cpp
Connector* Component::CheckEndpoints(const Vector2& pos) {
    for (auto &in : inConns) {
        if (CheckCollisionPointRec(pos, {in.pos.x - 5, in.pos.y - 5, 10, 10})) {
            return &in;
        }
    }
    for (auto& out : outConns) {
        if (CheckCollisionPointRec(pos, {out.pos.x - 5, out.pos.y - 5, 10, 10})) {
            return &out;
        }
    }
    return nullptr;
}
```