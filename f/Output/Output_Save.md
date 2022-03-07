## Zapis stanu wyjścia

```cpp
void Output::Save(std::ofstream& s) {
    Component::Save(s);

    size_t size = inConns.size();
    Write(s, &size);
    for (auto& inConn : inConns)
        inConn.Save(s);
}
```