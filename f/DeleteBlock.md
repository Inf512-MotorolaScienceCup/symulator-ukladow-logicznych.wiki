## Usunięcie bloków

```cpp
void Symulator::DeleteBlock(Block* comp) {
    for (auto &in : comp->inConns)
        DeleteConnection(&in);
    for (auto &out : comp->outConns)
        DeleteConnection(&out);
    block->comps.erase(std::remove(block->comps.begin(), block->comps.end(), comp), block->comps.end());
}
```
