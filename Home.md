### Wstęp

Przedstawiamy dokumentacje techniczną Symulatora Układów Logicznych w implementacji zespołu inf512. Projekt ma na celu spełniać warunki wszystkich wymagań na pełną pule punktów. Jako wzór oraz główny zamysł kierowaliśmy się specyfikacją przedstawioną w poleceniu. Symulator umożliwia tworzenie zapisywanie i odtwarzanie nieskomplikowanych układów logicznych. Wizualnie każda bramka logiczna jest reprezentowana przez prostokątny blok z okrągłymi polami reprezentującymi pojedyncze piny wejścia i wyjścia.

### Środowisko

Wybraliśmy język programowania C++, gdyż był większości nam najlepiej znany oraz łatwo w nim znaleźć materiały edukacyjne w razie problemów w trakcie prac. Prace prowadziliśmy w Visual Studio 2022, a jako domyślną platformę naszej aplikacji wybraliśmy system Windows 10.

### Biblioteka

Zdecydowaliśmy się na zastosowanie biblioteki w języku C o nazwie „raylib” (oficjalna strona projektu-https://www.raylib.com/). Powodem, dla którego ją wybraliśmy jest jej prostota oraz liczne przykłady jej zastosowania, które dostępne na stronie w zakładce „example”. Pozwoliło nam to na możliwie szybkie nauczenie się korzystania z niej. Biblioteka jest bogata w funkcje, które pozwoliły zaoszczędzić wiele czasu, gdyż nie musieliśmy tworzyć wszystkiego w pełni od zera.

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

### Tutorial
Po wyborze nazwy tworzonego projektu użytkownik ma do dyspozycji jedynie bramkę AND oraz NOT (umożliwiają one utworzenie wszystkich pozostałych). Może on jednak dodawać bloki i korzystać z nich w dalszych działaniach. 
Oby dodać blok do obszaru roboczego należy najechać na niego kursorem i przeciągnąć na pożądane miejsce, w ten sam sposób można również przemieszczać bloki po obszarze roboczym. Do łączenia ze sobą wejść oraz wyjść konkretnych bloków należy najechać na pin reprezentujący wejście bądź wyjście, nacisnąć LPM i puścić na innym pinie, z którym chcemy stworzyć połączenie. Do wyboru wartości logicznej wejściowej oraz wyświetlenia wartości wyjściowej używane są obiekty koloru szarego. W przypadku tych, które posiadają więcej niż jedno wyjście należy nacisnąć PPM z myszką nakierowaną na konkretny pin w celu zmiany jego stanu logicznego, jeżeli jednak wybierzemy blok wejściowy pojedynczy możemy nacisnąć PPM na jego całej powierzchni. Dodawaniem obiektu odbywa się poprzez naciśniecie przycisku „Create”. Dla odróżnienia od siebie danych obiektów można każdemu nadać indywidualny kolor oraz nazwę. Tak utworzoną bramkę można wykorzystywać tak samo jak dane na początku AND oraz NOT. Po zakończonej pracy należy zapisać swój projekt przyciskiem „Save”. W przypadku gdy wykonamy niechciane połączenie należy należ zastosować kombinację ctrl+LPM w miejscu jednego z pinów połączonych niechcianym połączeniem. Tego samego skrótu można użyć w momencie pozbywania się niechcianego bloku z obszaru roboczego. Gdy chcemy wyczyścić obszar roboczy należy użyć przycisku „Clear”. Naciśnięcie Shift i najechanie na bloczek powoduje wyświetlenie jego zawartości.

![sul](https://user-images.githubusercontent.com/83342555/156941382-5fa91575-94ee-4ad6-89e5-f90737395b2e.gif)
<br><hr>

Naciśnięcie Shift i najechanie na bloczek powoduje wyświetlenie jego zawartości.

![sul2](https://user-images.githubusercontent.com/83342555/156943162-01bbc252-f5e6-4ad9-b630-f83ca029082d.gif)
<br><hr>

Aplikacja umożliwia zapisywanie i otwieranie projektów w podany poniżej sposób.
<br><br>
![sul3](https://user-images.githubusercontent.com/83342555/156943167-84bcf461-234f-42dc-99e1-07fddf804ce1.gif)

