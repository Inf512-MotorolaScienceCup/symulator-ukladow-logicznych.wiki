## Zapis

```cpp
void Write(std::ofstream &os, std::string *data) {
    size_t size = data->size();
    os.write((const char *)&size, sizeof(size_t));
    os.write(data->c_str(), data->size());
}
```

```cpp
void Write(std::ofstream &s, Connector *conn, std::vector<Line *> &connections,
           std::vector<Component *> &comps) {
    CompIdx idx = GetComponentIdx(connections, comps, conn);
    Write(s, &idx);
}
```