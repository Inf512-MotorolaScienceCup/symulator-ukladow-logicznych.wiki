## Usunięcie elementu

```cpp
void Symulator::DeleteComponent(Component* comp) {
    if (comp->type == Component::Type::BLOCK) {
        DeleteBlock(static_cast<Block *>(comp));
        return;
    }

    for (auto& in : comp->inConns)
        DeleteConnection(&in);
    for (auto& out : comp->outConns)
        DeleteConnection(&out);
    block->comps.erase(std::remove(block->comps.begin(), block->comps.end(), comp), block->comps.end());
}
```
