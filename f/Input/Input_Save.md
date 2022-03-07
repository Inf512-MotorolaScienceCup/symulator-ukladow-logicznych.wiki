## Zapis wejścia

```cpp
void Input::Save(std::ofstream& s) {
    Component::Save(s);
    outConns[0].Save(s);
}
```