## Czy coś jest komponentem typu output?

```cpp
bool IsOutputComponent(Component *comp) {
    return (comp->type == Component::Type::OUTPUT1 || comp->type == Component::Type::OUTPUT2 ||
            comp->type == Component::Type::OUTPUT4 || comp->type == Component::Type::OUTPUT8);
}
```