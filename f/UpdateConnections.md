## Odświeżenie połączeń

```cpp
void UpdateConnections(std::vector<Line *> &connections, Connector *conn) {
    if (!conn) return;

    bool value = conn->value;
    std::vector<Connector*> nextList = GetNextConnector(connections, conn);
    for (auto next : nextList) {
        if (next && next->type == Connector::Type::IN) {
            next->value = value;
            if (next->parent) {
                std::vector<Connector *> outConns;
                next->parent->Calc(outConns);
                for (auto& out : outConns) {
                    UpdateConnections(connections, out);
                }
            }
        }
    }
}
```

```cpp
void UpdateConnections(std::vector<Component*> comps, std::vector<Line *> &connections) {
    for (auto& comp : comps) {
        if (IsInputComponent(comp)) {
            for (auto& out : comp->outConns)
                UpdateConnections(connections, &out);
        }

    }
}
```