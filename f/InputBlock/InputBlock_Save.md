## Zapis bloku wejścia

```cpp
void InputBlock::Save(std::ofstream& s) {
    Component::Save(s);

    size_t size = outConns.size();
    Write(s, &size);
    for (auto& outConn : outConns)
        outConn.Save(s);

    Write(s, &isIcon);
    Write(s, &isSigned);
}
```