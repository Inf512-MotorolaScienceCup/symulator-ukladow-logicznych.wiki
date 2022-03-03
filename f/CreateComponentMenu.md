## Tworzenie menu z komponentami

```cpp
void Symulator::CreateComponentMenu() {
    float x = 20;
    compMenu.push_back(new Gate(x, 5, "AND", Gate::Type::AND));
    x += Gate::WIDTH + 20;
    compMenu.push_back(new Gate(x, 5, "OR", Gate::Type::OR));
    x += Gate::WIDTH + 20;
    compMenu.push_back(new Gate(x, 5, "XOR", Gate::Type::XOR));
    x += Gate::WIDTH + 20;
    compMenu.push_back(new Gate(x, 5, "NOT", Gate::Type::NOT, true));
    x += Gate::WIDTH + 20;
    compMenu.push_back(new Input(x, 5, "I1"));
    x += Input::WIDTH + 20;
    compMenu.push_back(new Output(x, 5, "O1"));

    x += Input::WIDTH + 20;
    compMenu.push_back(new InputBlock(x, 5, Component::Type::INPUT2, "I2"));
    x += Input::WIDTH + 20;
    compMenu.push_back(new InputBlock(x, 5, Component::Type::INPUT4, "I4"));
    x += Input::WIDTH + 20;
    compMenu.push_back(new InputBlock(x, 5, Component::Type::INPUT8, "I8"));
    x += Input::WIDTH + 20;
    compMenu.push_back(new OutputBlock(x, 5, Component::Type::OUTPUT2, "O2"));
    x += Input::WIDTH + 20;
    compMenu.push_back(new OutputBlock(x, 5, Component::Type::OUTPUT4, "O4"));
    x += Input::WIDTH + 20;
    compMenu.push_back(new OutputBlock(x, 5, Component::Type::OUTPUT8, "O8"));

    compMenuNextX = x + Output::WIDTH + 20;
}
```
