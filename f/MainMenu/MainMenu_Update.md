## Odświeżanie głównego menu

```cpp
void MainMenu::Update() {
    short int i = -1;
    for (auto &button : buttons) {
        button.rec.y = GetScreenHeight() / 2 + i * 70 - 50;
        button.rec.x = GetScreenWidth() / 2 - button.rec.width / 2;
        i += 2;
    }
}
```