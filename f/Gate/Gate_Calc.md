## Obliczanie położenia bramki

```cpp
void Gate::Calc(std::vector<Connector*>& _outConns) {
    switch (gateType) {
    case Type::NOT:
        outConns[0].value = !inConns[0].value;
        break;
    case Type::AND:
        outConns[0].value = inConns[0].value & inConns[1].value;
        break;
    }
    return _outConns.push_back(&outConns[0]);
}
```