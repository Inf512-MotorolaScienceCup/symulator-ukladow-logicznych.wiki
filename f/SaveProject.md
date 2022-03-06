## Zapisywanie projektu

Funkcja `SaveProject` odpowiada za zapisywanie aktualnego stanu symulatora z pliku w folderze projects. Aby to osiągnąć wykorzystuje funkcje [WriteProjectData](./WriteProjectData)

---

```cpp
void Symulator::SaveProject() {
    MoveComponentMenu(-menuDelta);

    if (!DirectoryExists("projects"))
        system("mkdir projects");
    std::ofstream saveFile(name, std::ios_base::binary);
    if (saveFile.is_open()) {
        WriteProjectData(saveFile);

        saveFile.close();
    }
}
```
