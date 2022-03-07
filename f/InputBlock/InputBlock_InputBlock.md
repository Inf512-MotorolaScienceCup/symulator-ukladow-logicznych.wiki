## Blok wejścia

```cpp
InputBlock::InputBlock(std::ifstream& s, Component::Type type) : Component(s, type) {
    size_t size;
    Read(s, &size);
    for (int i = 0; i < size; i++)
        outConns.emplace_back(s, this);

    Read(s, &isIcon);
    Read(s, &isSigned);
}
```