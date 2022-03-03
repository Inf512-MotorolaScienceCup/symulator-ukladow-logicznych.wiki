## Podstawy do zrozumienia działanie aplikacji

Podstawą działania programu jest funkcja o bardzo kreatywnej nazwie `MainLoop`.

```cpp
int Symulator::MainLoop()
{
    InitWindow(800, 600, "Symulator");
    SetWindowState(FLAG_WINDOW_RESIZABLE);
    SetTargetFPS(60);

    CreateComponentMenu();

    // Main game loop
    while (!WindowShouldClose()) {    // Detect window close button or ESC key
        Update();
        Draw();
    }

    CloseWindow();
    return 0;
}
```

---

Składa się na nią pare elementów:
  - tworzenie i ustalanie rozmiaru okna
  - ustawienie celu odnośnie ilości wyświetlanych ramek na sekunde
  - [funkcji](./f/CreateComponentMenu.md) odpowiadającej za tworzenie menu z bramkami i blokami
  - nieskończonej pętli (dopuki nie zostanie zamknięte okno), w której zawierają się:
    - [funkcja Update](./f/Update.md), odpowiadająca za logike i działanie programu,
    - [funkcja Draw](./f/Draw.md), odpowiadająca za rysowanie obrazu i wszelką oprawę wizualną,
  - zamykania okna i programu
