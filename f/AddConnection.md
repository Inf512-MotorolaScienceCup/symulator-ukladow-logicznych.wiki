## Dodanie połączenia

```cpp
void AddConnection(std::vector<Line *> &connections, Connector *conn1, Connector *conn2) {
    if (conn1 == conn2) return;
    if (conn1->type == conn2->type) {
        return;
    }
    Connector* in = conn1->type == Connector::Type::IN ? conn1 : conn2;
    // Check if out connection is already connected
    for (auto& conn : connections) {
        if (in == conn->end) {
            return;
        }
    }
    if (conn1->type == Connector::Type::OUT)
        connections.push_back(new Line(conn1, conn2));
    else
        connections.push_back(new Line(conn2, conn1));
}
```