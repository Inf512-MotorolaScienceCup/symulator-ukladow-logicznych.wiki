## Ładowanie projektu

Funkcja `LoadProject` odpowiada za, jakżeby inaczej, ładowanie projektu z pliku z folderu projects. Aby to osiągnąć wykorzystuje funkcje [ReadProjectData](./ReadProjectData)


---

```cpp
void Symulator::LoadProject(const char* fileName) {
    if (!DirectoryExists("projects")) {
        printf("No projects");
    } else {
        std::ifstream loadFile(fileName, std::ios_base::binary);
        if (loadFile.is_open()) {
            ReadProjectData(loadFile);

            loadFile.close();
            printf("Load complete\n");
            state = State::ACTIVE;
        }
        else {
            printf("Unable to open file");
        }
    }
}
```
