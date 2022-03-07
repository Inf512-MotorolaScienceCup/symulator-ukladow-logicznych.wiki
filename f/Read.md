## Odczyt

```cpp
void Read(std::ifstream &is, std::string *data) {
    size_t size;
    is.read((char *)&size, sizeof(size_t));
    char buffer[255] = {};
    is.read(buffer, size);
    data->append(buffer);
}
```

```cpp
Connector* Read(std::ifstream &s, std::vector<Line *> &connections, std::vector<Component *> &comps) {
    CompIdx idx;
    Read(s, &idx);

    Connector* result = nullptr;
    if (idx.type == Connector::Type::OUT) {
        result = &comps[idx.compIdx]->outConns[idx.connIdx];
    } else {
        result = &comps[idx.compIdx]->inConns[idx.connIdx];
    }
    return result;
}
```