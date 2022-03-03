## Rysowanie elementów

```cpp
void Symulator::DrawComponents() {
    for (auto &comp : comps) {
        comp->Draw();
    }
}
```
