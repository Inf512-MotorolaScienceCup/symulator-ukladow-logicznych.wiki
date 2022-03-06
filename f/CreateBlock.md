## Tworzenie bloku

```cpp
void Symulator::CreateBlock(const char* name, Color color) {
    compMenu.push_back(new Block(compMenuNextX, 5, name, color, block->comps, block->connections));
    compMenuNextX += Block::WIDTH + 20;
    block->comps.clear();
    block->connections.clear();
}
```
