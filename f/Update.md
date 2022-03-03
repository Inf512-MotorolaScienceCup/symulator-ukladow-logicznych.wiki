## Symulator pod maską...

Funkcja Update odpowiada za właściwe działanie programu. 
W niej są sprawdzane:
  - co jest wyświetlane na ekranie
  - czy jest klikany jakiś przycisk
    ![sprawdzanie przycisku](./img/buttons.gif)
  - czy bramki są dodawane (klonowane), usuwane, przesuwane
    ![dodawanie usuwanie przesuwanie bramek](./img/gates.gif)
  - czy bramki ze sobą kolidują
    ![sprawdzanie kolizji dla bramek](./img/colision.gif)
  - czy są tworzone albo niszczone połączenia
    ![tworzenie i niszczenie połączeń](./img/connections.gif)

---

```cpp
void Symulator::Update() {
    if (state == State::ACTIVE) {
        Vector2 pos = GetMousePosition();

        if (CheckCollisionPointRec(pos, {0, 0, 20, 40})) {
            MoveComponentMenu(5.0);
        }
        if (CheckCollisionPointRec(pos, {(float)GetScreenWidth() - 20, 0, 20, 40})) {
            MoveComponentMenu(-5.0);
        }

        if (IsMouseButtonPressed(MOUSE_LEFT_BUTTON)) {
            if (IsKeyDown(KEY_LEFT_CONTROL)) {
                Connector *conn = CheckComponentEndpoints(pos);
                if (conn) {
                    DeleteConnection(conn);
                } else {
                    Component *comp = CheckComponents(pos);
                    if (comp) {
                        DeleteComponent(comp);
                    }
                }
                return;
            }

            MenuButton *menu = CheckMenu(pos);
            if (menu) {
                switch (menu->option) {
                case MenuOption::CREATE:
                    printf("Create selected\n");
                    blockDialog.Show(Dialog::Type::CREATE_BLOCK);
                    break;
                case MenuOption::SAVE:
                    printf("Save selected\n");
                    SaveProject(name);
                    break;
                case MenuOption::CLEAR:
                    printf("Clear selected\n");
                    DeleteAll();
                    break;
                case MenuOption::OPTIONS:
                    printf("Options selected\n");
                    break;
                }
            }
        }

        if (IsMouseButtonPressed(MOUSE_RIGHT_BUTTON)) {
            Component *in = CheckInputs(pos);
            if (in && in->type == Component::Type::INPUT1) {
                in->outConns[0].value = !in->outConns[0].value;
            } else {
                Connector *conn = CheckInputConnectors(pos);
                if (conn)
                    conn->value = !conn->value;
            }
        }

        if (IsMouseButtonDown(MOUSE_LEFT_BUTTON)) {
            Log(TextFormat("x:%.0f y:%.0f", pos.x, pos.y));

            Component *comp = CheckComponentMenu(pos);
            if (comp) {
                movingComp = Component::Clone(comp);
                comps.push_back(movingComp);
                state = State::GATE_MOVING;

                printf("%s\n", movingComp->text.c_str());
            } else if ((comp = CheckComponents(pos)) != nullptr) {
                lineStart = comp->CheckEndpoints(pos);
                if (lineStart) {
                    state = State::LINE_DRAWING;

                    printf("Line start\n");
                } else {
                    movingComp = comp;
                    state = State::GATE_MOVING;

                    printf("%s\n", movingComp->text.c_str());
                }
            }
        }
    } else if (state == State::GATE_MOVING) {
        if (IsMouseButtonDown(MOUSE_LEFT_BUTTON)) {
            movingComp->Move(GetMouseDelta());
            movingComp->collide = ComponentCollide(movingComp);
        } else {
            if (movingComp->collide) {
                if (movingComp->prevPos.x >= 0 && movingComp->prevPos.y >= 0) {
                    Vector2 delta = {movingComp->prevPos.x - movingComp->rect.x,
                                     movingComp->prevPos.y - movingComp->rect.y};
                    movingComp->Move(delta);
                    movingComp->collide = false;
                } else {
                    comps.erase(std::remove(comps.begin(), comps.end(), movingComp), comps.end());
                    delete movingComp;
                }
            }
            state = State::ACTIVE;
            movingComp->prevPos.x = movingComp->rect.x;
            movingComp->prevPos.y = movingComp->rect.y;
            movingComp = nullptr;

            printf("Gate DROPPED\n");
        }
    } else if (state == State::LINE_DRAWING) {
        Vector2 pos = GetMousePosition();
        if (IsMouseButtonDown(MOUSE_LEFT_BUTTON)) {
            DrawLineEx(lineStart->pos, pos, 3.0, RAYWHITE);
        } else {
            Connector* conn = CheckComponentEndpoints(pos);
            if (conn) {
                AddConnection(connections, lineStart, conn);
            }
            state = State::ACTIVE;
            printf("Line finished\n");
        }
    } else if (state == State::MENU && blockDialog.type == Dialog::Type::NONE) {
        if (IsMouseButtonReleased(MOUSE_LEFT_BUTTON)) {
            Vector2 pos = GetMousePosition();
            MenuButton *menu = CheckMenu(pos);
            if (menu) {
                switch (menu->option) {
                case MenuOption::NEW:
                    printf("New selected\n");
                    blockDialog.Show(Dialog::Type::NEW);
                    break;
                case MenuOption::LOAD:
                    printf("Load selected\n");
                    blockDialog.Show(Dialog::Type::LOAD);
                    break;
                }
            }
        }
        mainMenu.Update();
        
    }
    UpdateConnections(comps, connections);
    menu.Update();
}
``` 
