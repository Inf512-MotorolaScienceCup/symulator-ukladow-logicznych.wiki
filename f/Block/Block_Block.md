## Blok??? a nawet 3 :)

```cpp
Block::Block(float x, float y, const char *text, Color color, std::vector<Component *> comps,
      std::vector<Line *> connections)
    : Component(x, y, WIDTH, HEIGHT, text, Component::Type::BLOCK), color(color), refCounter(0) {

    for (auto& comp : comps) {
        this->comps.push_back(comp);
    }
    for (auto& line : connections) {
        this->connections.push_back(line);
    }
}
```

```cpp
Block::Block(const Block *block)
    : Component(block), color(block->color), isIcon(false) {
    numInputs = 0;
    numOutputs = 0;
    refCounter += 1;

    for (auto &comp : block->comps) {
        switch (comp->type) {
        case Type::INPUT1:
            numInputs += 1;
            break;
        case Type::INPUT2:
            numInputs += 2;
            break;
        case Type::INPUT4:
            numInputs += 4;
            break;
        case Type::INPUT8:
            numInputs += 8;
            break;
        case Type::OUTPUT1:
            numOutputs += 1;
            break;
        case Type::OUTPUT2:
            numOutputs += 1;
            break;
        case Type::OUTPUT4:
            numOutputs += 1;
            break;
        case Type::OUTPUT8:
            numOutputs += 1;
            break;
        }
        comps.push_back(comp);
    }
    for (auto &line : block->connections) {
        connections.push_back(line);
    }

    rect.width += 20;

    int inIdx = 0;
    int outIdx = 0;
    for (auto& comp : comps) {
        if (IsInputComponent(comp)) {
            for (auto& out : comp->outConns) {
                inConns.push_back({this, {rect.x + 5, 10 + rect.y + 15 * inIdx++}, Connector::Type::IN, &out});
            }
        } else if (IsOutputComponent(comp)) {
            for (auto& in : comp->inConns) {
                outConns.push_back({this, {rect.x + rect.width - 5, 10 + rect.y + 15 * outIdx++}, Connector::Type::OUT, &in});
            }
        }
    }

    rect.height = std::max<float>(HEIGHT, std::max(inConns.size(), outConns.size()) * 15.0 + 10);
}
```

```cpp
Block::Block(std::ifstream& s, Component::Type type) : Component(s, type), refCounter(0) {
    ReadComponents(s, comps);

    size_t size;
    Read(s, &size);
    for (int i = 0; i < size; i++) {
        Connector* start = Read(s, connections, comps);
        Connector* end = Read(s, connections, comps);
        connections.push_back(new Line(start, end));
    }

    Read(s, &size);
    for (int i = 0; i < size; i++)
        inConns.push_back(Connector(s, this));

    Read(s, &size);
    for (int i = 0; i < size; i++)
        outConns.push_back(Connector(s, this));

    Read(s, &color);
    Read(s, &isIcon);
}
```