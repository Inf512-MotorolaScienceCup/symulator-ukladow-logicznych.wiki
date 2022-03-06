## Dekonstruktor Symulatora

Funkcja która czyści wszystko.

---

```cpp
Symulator::~Symulator() {
    for (auto &menu : compMenu) {
        delete menu;
    }
    compMenu.clear();
    DeleteAll();
}
```
