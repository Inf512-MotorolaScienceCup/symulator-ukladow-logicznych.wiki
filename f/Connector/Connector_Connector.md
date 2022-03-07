## Połączenie

```cpp
Connector::Connector(std::ifstream &s, Component *parent) : parent(parent) {
    Read(s, &type);
    Read(s, &pos);
    Read(s, &value);

    int isBypass;
    Read(s, &isBypass);

    if (isBypass) {
        // Only blocks can have bypass connector
        Block* block = static_cast<Block*>(parent);
        conn = Read(s, block->connections, block->comps);
    }
    else {
        conn = nullptr;
    }
}
```