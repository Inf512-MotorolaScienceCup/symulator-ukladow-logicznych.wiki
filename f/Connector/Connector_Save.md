## Zapis połączenia

```cpp
void Connector::Save(std::ofstream &s) {
    Write(s, &type);
    Write(s, &pos);
    Write(s, &value);
    int isBypass = conn != nullptr;
    Write(s, &isBypass);

    if (isBypass) {
        // Only blocks can have bypass connector
        Block* block = static_cast<Block*>(parent);
        CompIdx idx = GetComponentIdx(block->connections, block->comps, conn);
        Write(s, &idx);
    }
}
```