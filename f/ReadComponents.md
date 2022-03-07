## Odczyt komponentów

```cpp
void ReadComponents(std::ifstream& s, std::vector<Component*>& comps) {
    size_t size;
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
        case Component::Type::OUTPUT2:
        case Component::Type::OUTPUT4:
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
            comps.push_back(new Block(s, type));
            break;
        default:
            break;
        }
    }
}
```