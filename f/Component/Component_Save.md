## Zapis komponentu

```cpp
void Component::Save(std::ofstream &s) {
    Write(s, &type);
    Write(s, &rect);
    Write(s, &text);
}
```