## Następne połączenie

```cpp
std::vector<Connector*> GetNextConnector(std::vector<Line*>& connections, Connector* conn) {
    if (!conn) return {};

    std::vector<Connector*> nextList;
    for (auto& line : connections) {
        if (conn->type == Connector::Type::IN) {
            if (line->end == conn) {
                nextList.push_back(line->start);
                // Only one connection to input allowed
                break;
            }
        } else {
            if (line->start == conn)
                nextList.push_back(line->end);
        }
    }
    return nextList;
}
```