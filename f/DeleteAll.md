## Usunięcie wszystkiego

```cpp
void Symulator::DeleteAll() {
    for (auto &comp : comps) {
        delete comp;
    }
    comps.clear();
    for (auto &line : connections) {
        delete line;
    }
    connections.clear();
}
```
