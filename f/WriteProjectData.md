## Zapis danych

Funkcja	przekształca zmienne odpowiadające za stan i położenie obiektów na tekst, który będzie zapisany przez funkcje [SaveProject](./SaveProject)

---

```cpp
void Symulator::WriteProjectData(std::ofstream& s) {
    size_t size = compMenu.size();
    // FIXME: It will change!!!
    Write(s, &size);
    for (size_t i = 8; i < size; i++)
        compMenu[i]->Save(s);

    size = comps.size();
    Write(s, &size);
    for (int i = 0; i < comps.size(); i++)
        comps[i]->Save(s);

    size = connections.size();
    Write(s, &size);
    for (auto& connection : connections) {
        CompIdx idxStart = GetComponentIdx(connections, comps, connection->start);
        Write(s, &idxStart);
        CompIdx idxEnd = GetComponentIdx(connections, comps, connection->end);
        Write(s, &idxEnd);
    }

    Write(s, &compMenuNextX);
    Write(s, &numBlocks);
}
```
