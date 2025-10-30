# Project - Главная

![alt text](https://github.com/Nukiesto/Project/blob/main/wiki/icon.png?raw=true)

> **Примечание:** Данное изображение является логотипом Unity - программы используемой при разработке этого приложения.

---

## Описание

Данный проект отражает

### Цели вики
- Кратко описать проект и цель.
- Объяснить, как запустить тесты локально и в CI.
- Визуализировать архитектуру/поток через Graphviz-диаграмму.

---

## Используемые инструменты

- **Unity:** — *Игровой движок использовался для непосредственной разработки приложения*
- **JetBrains Rider** - **IDE - использовалась для написания кода на C#**
- **Тестовый фреймворк:** NUnit (`NUnit`).

---

## Ссылка на проект в Figma



```bash
cd Project/TestWorkFlow
```

3. Восстанови зависимости и запусти тесты:

```bash
dotnet restore
dotnet test
```

---

## Диаграмма

```mermaid
flowchart TD
    Start["Запуск Unity (Player или Editor)"] --> Init["Инициализация проекта"]
    Init --> LoadScene["Загрузка начальной сцены (Scene)"]
    LoadScene --> Awake["Вызов Awake() в скриптах"]
    Awake --> StartMethod["Вызов Start() в скриптах"]
    StartMethod --> UpdateLoop["Игровой цикл (Update, FixedUpdate, LateUpdate)"]
    UpdateLoop --> Render["Рендеринг кадров"]
    Render --> Input["Обработка ввода игрока"]
    Input --> UpdateLoop
    UpdateLoop --> Physics["Физика (FixedUpdate)"]
    Physics --> UpdateLoop
    UpdateLoop --> CheckExit["Проверка выхода / завершения приложения"]
    CheckExit --> End["Выход из приложения"]
