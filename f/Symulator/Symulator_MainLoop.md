## Podstawy do zrozumienia działanie aplikacji

Podstawą działania programu jest funkcja o bardzo kreatywnej nazwie `MainLoop`.

```cpp
int Symulator::MainLoop()
{
    SetTraceLogLevel(LOG_NONE);
    InitWindow(800, 600, "Symulator");
    SetWindowState(FLAG_WINDOW_RESIZABLE);
    SetTargetFPS(60);

    font = LoadFontEx("res/Fredoka-SemiBold.ttf", 40, 0, 0);
    SetTextureFilter(font.texture, TEXTURE_FILTER_BILINEAR);

    CreateComponentMenu();

    // Main game loop
    while (!WindowShouldClose()) {    // Detect window close button or ESC key
        Update();
        Draw();
    }

    UnloadFont(font);
    CloseWindow();
    return 0;
}
```

---

Składa się na nią pare elementów:
  - tworzenie i ustalanie rozmiaru okna
  - ustawienie celu odnośnie ilości wyświetlanych ramek na sekunde
  - [funkcji](./Symulator_CreateComponentMenu) odpowiadającej za tworzenie menu z bramkami i blokami
  - nieskończonej pętli (dopuki nie zostanie zamknięte okno), w której zawierają się:
    - [funkcja Update](./Symulator_Update), odpowiadająca za logike i działanie programu,
    - [funkcja Draw](./Symulator_Draw), odpowiadająca za rysowanie obrazu i wszelką oprawę wizualną,
  - zamykania okna i programu
