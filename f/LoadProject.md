## Ładowanie projektu

Funkcja `LoadProject` odpowiada za, jakżeby inaczej, ładowanie projektu z pliku z folderu projects. Aby to osiągnąć wykorzystuje funkcje [ReadProjectData](./ReadProjectData)


---

```cpp
void Symulator::LoadProject() {
    ClearProject();
    std::ifstream loadFile(name, std::ios_base::binary);
    if (loadFile.is_open()) {
        ReadProjectData(loadFile);

        loadFile.close();
        state = State::ACTIVE;
    }
}
```
