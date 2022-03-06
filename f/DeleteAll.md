## Usunięcie wszystkiego

```cpp
void Symulator::DeleteAll() {
    for (auto &line : block->connections) {
        delete line;
    }
    block->connections.clear();
    for (auto &comp : block->comps) {
        delete comp;
    }
    block->comps.clear();
}
```
