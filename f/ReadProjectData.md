## Odczyt danych

Funkcja przekształca zapisane dane otrzymane z funkcji [LoadProject](./LoadProject) na zmiennei w ten sposób odtwarza stan projektu.

---

```cpp
void Symulator::ReadProjectData(std::ifstream& s) {
    Read(s, &compMenuNextX);
    size_t size;
    Read(s, &size);
    for (size_t i = 0; i < size; i++) {
        Component::Type type;
        Read(s, &type);
        if (type == Component::Type::BLOCK) {
            compMenu.push_back(new Block(s, type));
        }
    }

    ReadComponents(s, block->comps);

    Read(s, &size);

    block->connections.reserve(size);
    for (int i = 0; i < size; i++) {
        Connector *start = Read(s, block->connections, block->comps);
        Connector *end = Read(s, block->connections, block->comps);

        block->connections.push_back(new Line(start, end));
    }
}
``` 
