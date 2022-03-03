## Zapisywanie projektu

Funkcja `SaveProject` odpowiada za zapisywanie aktualnego stanu symulatora z pliku w folderze projects. Aby to osiągnąć wykorzystuje funkcje [WriteProjectData](./WriteProjectData)

---

```cpp
void Symulator::SaveProject(const char* fileName) {
    if (!DirectoryExists("saves")) {
        std::system("mkdir projects");
    }
    std::ofstream saveFile(fileName, std::ios_base::binary);
    if (saveFile.is_open()) {
        WriteProjectData(saveFile);

        saveFile.close();

        printf("Save file created");
        return;
    } else {
        printf("Unable to open file");
        return;
    }
}
```
