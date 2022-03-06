## Koliduje czy nie koliduje

Funkcja `ComponentCollide` zwraca **true** jeżeli obiekty ze sobą kolidują

---

```cpp
bool Symulator::ComponentCollide(Component* comp) {
    // With Gate Menu
    if (CheckCollisionRecs(comp->rect, {0, 0, (float)GetScreenWidth(), 40}))
        return true;
    // With Menu
    if (CheckCollisionRecs(comp->rect, {40, (float)GetScreenHeight() - 40, (float)GetScreenWidth() - 2 * 40, 40}))
        return true;

    for (auto& g : block->comps) {
        if (g != comp) {
            if (CheckCollisionRecs(g->rect, comp->rect))
                return true;
        }
    }
    return false;
}
```
