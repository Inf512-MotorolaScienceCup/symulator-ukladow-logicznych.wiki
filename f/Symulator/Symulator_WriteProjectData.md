## Zapis danych

Funkcja	przekształca zmienne odpowiadające za stan i położenie obiektów na tekst, który będzie zapisany przez funkcje [SaveProject](./SaveProject)

---

```cpp
void Symulator::WriteProjectData(std::ofstream& s) {
    Write(s, &compMenuNextX);
    size_t size = compMenu.size() - numStdMenuElems /* AND, NOT ... */;
    Write(s, &size);
    for (size_t i = 0; i < size; i++)
        compMenu[numStdMenuElems + i]->Save(s);

    size = block->comps.size();
    Write(s, &size);

    for (auto& comp : block->comps)
        comp->Save(s);

    size = block->connections.size();
    Write(s, &size);

    for (auto& connection : block->connections) {
        Write(s, connection->start, block->connections, block->comps);
        Write(s, connection->end, block->connections, block->comps);
    }
}
```
