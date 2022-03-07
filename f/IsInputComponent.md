## Czy coś jest komponentem typu input?

```cpp
bool IsInputComponent(Component *comp) {
    return (comp->type == Component::Type::INPUT1 || comp->type == Component::Type::INPUT2 ||
            comp->type == Component::Type::INPUT4 || comp->type == Component::Type::INPUT8);
}
```