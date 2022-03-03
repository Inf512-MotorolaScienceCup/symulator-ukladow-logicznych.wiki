## Usunięcie połączenia

```cpp
void Symulator::DeleteConnection(Connector* conn) {
    std::vector<Connector *> nextList;
    std::list<int> idxToDelete;
    for (int i = 0; i < connections.size(); i++) {
        if (connections[i]->start == conn || connections[i]->end == conn) {
            printf("Connection Delete %d\n", i);
            if (conn->type == Connector::Type::OUT && nextList.size() == 0) {
                nextList = GetNextConnector(connections, conn);
            }

            idxToDelete.push_front(i);
        }
    }

    for (auto i : idxToDelete) {
        delete connections[i];
        connections.erase(connections.begin() + i);
    }

    for (auto next : nextList) {
        printf("next type:%d val:%d\n", next->type, next->value);
        next->value = false;
        UpdateConnections(connections, next);
    }
}
```
