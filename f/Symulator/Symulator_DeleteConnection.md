## Usunięcie połączenia

```cpp
void Symulator::DeleteConnection(Connector* conn) {
    std::vector<Connector *> nextList;
    std::list<int> idxToDelete;
    for (int i = 0; i < block->connections.size(); i++) {
        if (block->connections[i]->start == conn || block->connections[i]->end == conn) {
            if (conn->type == Connector::Type::OUT && nextList.size() == 0) {
                nextList = GetNextConnector(block->connections, conn);
            }

            idxToDelete.push_front(i);
        }
    }

    for (auto i : idxToDelete) {
        delete block->connections[i];
        block->connections.erase(block->connections.begin() + i);
    }

    for (auto next : nextList) {
        next->value = false;
        UpdateConnections(block->connections, next);
    }
}
```
