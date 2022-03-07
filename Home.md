### Wstęp

Przedstawiamy dokumentacje techniczną Symulatora Układów Logicznych w implementacji zespołu inf512. Projekt ma na celu spełniać warunki wszystkich wymagań na pełną pule punktów. Jako wzór oraz główny zamysł kierowaliśmy się specyfikacją przedstawioną w poleceniu. Symulator umożliwia tworzenie zapisywanie i odtwarzanie nieskomplikowanych układów logicznych. Wizualnie każda bramka logiczna jest reprezentowana przez prostokątny blok z okrągłymi polami reprezentującymi pojedyncze piny wejścia i wyjścia.

### Środowisko

Wybraliśmy język programowania C++, gdyż był większości nam najlepiej znany oraz łatwo w nim znaleźć materiały edukacyjne w razie problemów w trakcie prac. Prace prowadziliśmy w Visual Studio 2022, a jako domyślną platformę naszej aplikacji wybraliśmy system Windows 10.

### Biblioteka

Zdecydowaliśmy się na zastosowanie biblioteki w języku C o nazwie „raylib” (oficjalna strona projektu-https://www.raylib.com/). Powodem, dla którego ją wybraliśmy jest jej prostota oraz liczne przykłady jej zastosowania, które dostępne na stronie w zakładce „example”. Pozwoliło nam to na możliwie szybkie nauczenie się korzystania z niej. Biblioteka jest bogata w funkcje, które pozwoliły zaoszczędzić wiele czasu, gdyż nie musieliśmy tworzyć wszystkiego w pełni od zera.

---

### Zawartość katalogów gry

W głównym katalogu gry znajdują się:

```sh
symulator-ukladow-logicznych
├── CMakeLists.txt
├── LICENSE
├── README.md
├── Symulator.cpp
├── Symulator.h
├── build.bat
├── raylib
│   ├── LICENSE
│   ├── include
│   └── lib
└── res
    └── Fredoka-SemiBold.ttf
```

---

#### Warte przejrzenia:
- [Wprowadzenie](./Wprowadzenie)
- [Tutorial](./Tutorial)
- [Funkcja *main*](./main)