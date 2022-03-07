## Zapisywanie bloku

```cpp
void Block::Save(std::ofstream& s) {
    Component::Save(s);

    size_t size = comps.size();
    Write(s, &size);
    for (auto& comp: comps)
        comp->Save(s);

    size = connections.size();
    Write(s, &size);
    for (auto& connection : connections) {
        Write(s, connection->start, connections, comps);
        Write(s, connection->end, connections, comps);
    }

    size = inConns.size();
    Write(s, &size);
    for (auto& input : inConns)
        input.Save(s);

    size = outConns.size();
    Write(s, &size);
    for (auto& output : outConns)
        output.Save(s);

    Write(s, &color);
    Write(s, &isIcon);
}
```