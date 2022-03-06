## Rysowanie elementów

```cpp
void Symulator::DrawComponents() {
    for (auto &comp : block->comps) {
        comp->Draw();
    }
}
```
