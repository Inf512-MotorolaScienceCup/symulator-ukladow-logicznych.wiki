## Zapis bramki

```cpp
void Gate::Save(std::ofstream& s) {
    Component::Save(s);
    Write(s, &gateType);

    size_t size = inConns.size();
    Write(s, &size);
    for (auto& inConn : inConns)
        inConn.Save(s);

    outConns[0].Save(s);
}
```