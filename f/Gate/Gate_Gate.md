## Bramka

```cpp
Gate::Gate(std::ifstream& s, Component::Type type): Component(s, type) {
    Read(s, &gateType);

    size_t size;
    Read(s, &size);
    for (int i = 0; i < size; i++)
        inConns.emplace_back(s, this);

    outConns.emplace_back(s, this);
}
```