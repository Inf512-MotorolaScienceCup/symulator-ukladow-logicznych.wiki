## Sprawdzenie punktów zakończeń w bramkach

```cpp
Connector* Symulator::CheckComponentEndpoints(Component* comp, const Vector2 &pos) {
    for (auto& in : comp->inConns) {
        if (CheckCollisionPointRec(pos, {in.pos.x - 5, in.pos.y - 5, 10, 10})) {
            return &in;
        }
    }
    for (auto& out : comp->outConns) {
        if (CheckCollisionPointRec(pos, {out.pos.x - 5, out.pos.y - 5, 10, 10})) {
            return &out;
        }
    }
    return nullptr;
}
```

```cpp
Connector* Symulator::CheckComponentEndpoints(const Vector2 &pos) {
    for (auto &comp : block->comps) {
        Connector *endPos = comp->CheckEndpoints(pos);
        if (endPos) return endPos;
    }
    return nullptr;
}
```
