## Rysowanie panelu i ramek

```cpp
void Symulator::DrawPanel() {
    DrawRectangleLines(0, 0, GetScreenWidth(), 40, YELLOW);
    DrawRectangleLines(0, GetScreenHeight() - 40, GetScreenWidth(), 40, YELLOW);
    DrawRectangleLines(0, 0, GetScreenWidth(), GetScreenHeight(), YELLOW);

    DrawComponentMenu();
    menu.Draw();
}
```
