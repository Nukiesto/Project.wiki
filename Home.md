# Project - Главная

![alt text](https://github.com/Nukiesto/Project/blob/main/wiki/icon.png?raw=true)

> **Примечание:** Данное изображение является логотипом Unity - программы используемой при разработке этого приложения.

---

## Описание

Данный проект является неким каталогом по авторам

---

## Используемые инструменты

- **Unity:** — *Игровой движок использовался для непосредственной разработки приложения*
- **JetBrains Rider** - **IDE - использовалась для написания кода на C#**
- **Тестовый фреймворк:** NUnit (`NUnit`).

---

## Ссылка на проект в Figma

https://www.figma.com/design/WxhXI3Q1tnykGGlsittudR/Project?node-id=0-1&p=f&t=V4uRWdDQug04ZzT5-0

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
