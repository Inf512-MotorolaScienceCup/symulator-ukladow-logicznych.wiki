## Sprawdzenie położenia komponentów

```cpp
Component* Symulator::CheckComponents(const Vector2& pos) {
    if (state != State::GATE_MOVING) {
        for (auto &comp : comps) {
            if (pos.x >= comp->rect.x && pos.x < comp->rect.x + comp->rect.width &&
                pos.y >= comp->rect.y && pos.y < comp->rect.y + comp->rect.height) {

                return comp;
            }
        }
    }
    return nullptr;
}
```
