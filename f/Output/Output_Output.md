## Wyjście

```cpp
Output::Output(std::ifstream& s, Component::Type type) : Component(s, type) {
    size_t size;
    Read(s, &size);
    for (int i = 0; i < size; i++)
        inConns.emplace_back(s, this);
}
```