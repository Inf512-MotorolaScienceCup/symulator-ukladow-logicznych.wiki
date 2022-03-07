## Sprawdzenie wejść

```cpp
Component* Symulator::CheckInputs(const Vector2& pos) {
    for (auto& comp : block->comps) {
        if (IsInputComponent(comp) && CheckCollisionPointRec(pos, comp->rect))
            return comp;
    }
    return nullptr;
}
```
