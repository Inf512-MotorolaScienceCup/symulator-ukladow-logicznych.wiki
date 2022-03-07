## Rysowanie dialogu

```cpp
void Dialog::Draw() {
    if (type == Type::NONE) return;
    if (cooldown) {
        cooldown = false;
        return;
    }

    DrawRectangle(0, 0, GetScreenWidth(), GetScreenHeight(), Fade(RAYWHITE, 0.8f));

    float width = 250;
    float height = 150;
    Vector2 pos = { (float)GetScreenWidth() / 2 - width / 2, (float)GetScreenHeight() / 2 - height / 2 };

    if (type == Type::CREATE_BLOCK) {
        result = GuiTextInputBox({ pos.x, pos.y, width, height }, "Create Block", "Select name for a block", "Ok;Cancel", blockName);
        color = GuiColorPicker({ pos.x + width, pos.y, 20, height }, color);

        if (result >= 0) {
            type = Type::NONE;
            if (result == 1)
                parent->CreateBlock(blockName, color);
        }
    } else if (type == Type::NEW) {
        result = GuiTextInputBox({ pos.x, pos.y, width, height }, "Create Project", "Give your project a name","Ok;Cancel", projectName);

        if (result >= 0) {
            type = Type::NONE;
            if (result == 1) {
                parent->name.clear();
                parent->name += GetWorkingDirectory();
                parent->name += "\\projects\\";
                parent->name += projectName;
                parent->name += ".psf";
                parent->state = Symulator::State::ACTIVE;
            }
        }
    } else {
        GuiFileDialogState fileDialogState = InitGuiFileDialog(GetScreenWidth() / 1.5, GetScreenHeight() / 1.7, "Select project", false);
        bool closeWindow = false;
        fileDialogState.fileDialogActive = true;
        char fileNameToLoad[50] = { 0 };

        while (!WindowShouldClose() && !closeWindow) {
            if (!fileDialogState.fileDialogActive)
                closeWindow = true;

            if (fileDialogState.SelectFilePressed) {
                if (IsFileExtension(fileDialogState.fileNameText, ".psf")) {
                    parent->name += fileDialogState.dirPathText;
                    parent->name += "\\";
                    parent->name += fileDialogState.fileNameText;
                    parent->LoadProject();
                    parent->state = Symulator::State::ACTIVE;
                }
                fileDialogState.SelectFilePressed = false;
            }

            BeginDrawing();
            ClearBackground(GetColor(GuiGetStyle(DEFAULT, BACKGROUND_COLOR)));

            DrawTextEx(font, fileNameToLoad, { 208.0f, GetScreenHeight() - 20.0f }, 10, 1, GRAY);

            if (fileDialogState.fileDialogActive) 
                GuiLock();

            GuiUnlock();
            GuiFileDialog(&fileDialogState);

            EndDrawing();
        }
        type = Type::NONE;
    }
}
```