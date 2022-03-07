## Główna funkcja każdego programu w C++ - int main()

Według standardu `int main` jest najlepszym sposobem na zdeklarowanie głównej funkcji programu, który jest też jego punktem startowym i tak też jest w naszym przypadku.

```cpp
int main() {
    sym::Symulator sym;
    return sym.MainLoop();
}
```

---

Pierwsza linijka funkcji odpowiada za ustawienie przestrzeni nazw, a druga za uruchomienie funkcji odpowiadającej za działanie programu, a o której możecie poczytać więcej [tutaj](./Symulator_MainLoop)
