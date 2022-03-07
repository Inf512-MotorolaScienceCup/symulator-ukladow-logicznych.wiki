## Dekonstruktor bloków

```cpp
Block::~Block() {
    if (refCounter == 0) {
        for (auto &comp : comps) {
            delete comp;
        }
        comps.clear();
        for (auto &line : connections) {
            delete line;
        }
        connections.clear();
    }
}
```