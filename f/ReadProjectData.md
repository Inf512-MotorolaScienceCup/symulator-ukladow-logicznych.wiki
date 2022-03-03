## Odczyt danych

Funkcja przekształca zapisane dane otrzymane z funkcji [LoadProject](./LoadProject) na zmiennei w ten sposób odtwarza stan projektu.

---

```cpp
void Symulator::ReadProjectData(std::ifstream& s) {
    size_t size;
    Read(s, &size);
    for (int i = 8; i < size; i++) {
        Component::Type type;
        Read(s, &type);
        if (type == Component::Type::BLOCK) {
            //compMenu.push_back(new Block(s));
        } else
            printf("Warning! Incorrect componet type: %d", type);
    }

    Read(s, &size);
    comps.reserve(size);
    for (int i = 0; i < size; i++) {
        Component::Type type;
        Read(s, &type);
        switch (type) {
        case Component::Type::INPUT1:
            comps.push_back(new Input(s, type));
            break;
        case Component::Type::OUTPUT1:
            comps.push_back(new Output(s, type));
            break;
        case Component::Type::OUTPUT8:
            comps.push_back(new OutputBlock(s, type));
            break;
        case Component::Type::GATE:
            comps.push_back(new Gate(s, type));
            break;
        case Component::Type::INPUT2:
        case Component::Type::INPUT4:
        case Component::Type::INPUT8:
            comps.push_back(new InputBlock(s, type));
            break;
        case Component::Type::BLOCK:
            //comps.push_back(new Block(s));
            break;
        default:
            break;
        }
    }
    Read(s, &size);
    connections.reserve(size);
    for (int i = 0; i < size; i++) {
        CompIdx idxStart;
        Read(s, &idxStart);
        CompIdx idxEnd;
        Read(s, &idxEnd);

        Connector* start = nullptr;
        Connector* end = nullptr;
        if (idxStart.type == Connector::Type::OUT) {
            start = &comps[idxStart.compIdx]->outConns[0];
        } else {
            start = &comps[idxStart.compIdx]->inConns[idxStart.connIdx];
        }
        if (idxEnd.type == Connector::Type::OUT) {
            end = &comps[idxEnd.compIdx]->outConns[0];
        } else {
            end = &comps[idxEnd.compIdx]->inConns[idxEnd.connIdx];
        }
        connections.push_back(new Line(start, end));
    }
}
``` 
