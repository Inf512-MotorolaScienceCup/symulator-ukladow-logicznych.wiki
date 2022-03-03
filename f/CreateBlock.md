## Tworzenie bloku

```cpp
void Symulator::CreateBlock(const char* name, Color color) {
    compMenu.push_back(new Block(compMenuNextX, 5, name, color, comps, connections));
    compMenuNextX += Block::WIDTH + 20;
    comps.clear();
    connections.clear();
}
```
