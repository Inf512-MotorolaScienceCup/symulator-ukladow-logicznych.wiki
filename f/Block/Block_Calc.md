## Kalkulowanie położenia

```cpp
void Block::Calc(std::vector<Connector*>& _outConns) {
    for (auto& in : inConns) {
        if (in.conn)
            in.conn->value = in.value;
    }
    UpdateConnections(comps, connections);
    Connector* result = nullptr;
    for (auto& out : outConns) {
        if (out.conn) {
            out.value = out.conn->value;
            result = &out;
        }
        _outConns.push_back(&out);
    }
}
```