## Przesunięcie elementów w menu

```cpp
void Symulator::MoveComponentMenu(float delta) {
    menuDelta += delta;

    float minX = 20;
    float maxX = GetScreenWidth();
    if (delta < 0) {
        if (compMenuNextX < maxX) {
            return;
        }
    } else {
        float newX = compMenu[0]->rect.x + delta;
        if (newX > minX) {
            return;
        }
    }
    compMenuNextX += delta;
    for (auto &comp : compMenu) {
        comp->Move({delta, 0});
    }
}
```
