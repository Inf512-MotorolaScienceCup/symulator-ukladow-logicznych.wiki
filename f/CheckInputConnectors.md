## Sprawdzenie inputów połączeń

```cpp
Connector *Symulator::CheckInputConnectors(const Vector2 &pos) {
    for (auto &comp : block->comps) {
        if (IsInputComponent(comp)) {
            for (auto& out : comp->outConns) {
                if (CheckCollisionPointRec(pos, {out.pos.x - 5, out.pos.y - 5, 10, 10}))
                    return &out;
            }
        }
    }
    return nullptr;
}
```
