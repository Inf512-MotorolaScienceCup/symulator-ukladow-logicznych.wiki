## Wejście

```cpp
Input::Input(std::ifstream& s, Component::Type type): Component(s, type) {
    outConns.emplace_back(s, this);
}
```