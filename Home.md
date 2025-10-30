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

## Используемая программа

- **Unity:** — *Игровой движок использовался для непосредственной разработки приложения*
- **JetBrains Rider** - **IDE - использовалась для написания кода на C#**
- **Тестовый фреймворк:** NUnit (`NUnit`).

---

## Быстрый старт

1. Убедись, что в системе установлен .NET SDK (рекомендуется 8.0).
2. Перейди в папку проекта:

```bash
cd Project/TestWorkFlow
```

3. Восстанови зависимости и запусти тесты:

```bash
dotnet restore
dotnet test
```

---

## Graphviz диаграмма (DOT)

```mermaid
flowchart LR
    Commit["Commit / Push"] --> Checkout["Checkout repository"]
    Checkout --> SetupDotnet["Setup .NET SDK"]
    SetupDotnet --> Restore["dotnet restore"]
    Restore --> Build["dotnet build"]
    Build --> Test["dotnet test (NUnit)"]
    Test --> Upload["Upload test artifacts"]
    Upload -.-> Badge["Status Badge"]
