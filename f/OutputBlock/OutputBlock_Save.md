## Zapis

```cpp
void OutputBlock::Save(std::ofstream& s) {
    Component::Save(s);

    size_t size = inConns.size();
    Write(s, &size);
    for (auto& inConn : inConns)
        inConn.Save(s);

    Write(s, &isIcon);
    Write(s, &isSigned);
}
```
