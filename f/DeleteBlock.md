## Usunięcie bloków

```cpp
void Symulator::DeleteBlock(Block* comp) {
    for (auto &in : comp->inputs)
        DeleteConnection(&in);
    for (auto &out : comp->outputs)
        DeleteConnection(&out);
    comps.erase(std::remove(comps.begin(), comps.end(), comp), comps.end());
}
```
