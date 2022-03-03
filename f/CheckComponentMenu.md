## Sprawdzenie lokalizacji komponentów w menu

```cpp
Component* Symulator::CheckComponentMenu(const Vector2& pos) {
    if (state != State::GATE_MOVING) {
        for (auto& gate : compMenu) {
            if (pos.x >= gate->rect.x && pos.x < gate->rect.x + gate->rect.width &&
                pos.y >= gate->rect.y && pos.y < gate->rect.y + gate->rect.height) {

                return gate;
            }
        }
    }
    return nullptr;
}
```
