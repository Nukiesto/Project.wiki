# Project - Главная

![alt text](https://github.com/Nukiesto/Project/blob/main/wiki/icon.png?raw=true)

> **Примечание:** помести файл `logo.png` в корень репозитория рядом с этой вики, или замени путь на нужный (`docs/logo.png`, `assets/logo.png` и т.п.).

---

## Описание

Данный проект отражает

### Цели вики
- Кратко описать проект и цель.
- Объяснить, как запустить тесты локально и в CI.
- Визуализировать архитектуру/поток через Graphviz-диаграмму.

---

## Используемая программа

- **Unity:** — *не используется для запуска тестов в этом проекте; проект тестируется с помощью .NET SDK / NUnit.*
- **.NET SDK:** рекомендуется `net8.0` (в `TestWorkFlow.csproj` указан `TargetFramework` = `net8.0`).
- **Тестовый фреймворк:** NUnit (`NUnit`, `NUnit3TestAdapter`, `Microsoft.NET.Test.Sdk`).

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

Ниже — простая диаграмма, иллюстрирующая поток CI: от коммита до артефактов тестов.

Сохраните блок в файл `ci_flow.dot` и сгенерируйте изображение командой `dot -Tpng ci_flow.dot -o ci_flow.png`.

```dot
digraph CI_Flow {
  rankdir=LR;
  node [shape=box, style=rounded];

  Commit [label="Commit / Push"];
  Checkout [label="Checkout repository"];
  SetupDotnet [label="Setup .NET SDK"];
  Restore [label="dotnet restore"];
  Build [label="dotnet build"];
  Test [label="dotnet test (NUnit)"];
  Upload [label="Upload test artifacts"];
  Badge [label="Status Badge"];

  Commit -> Checkout -> SetupDotnet -> Restore -> Build -> Test -> Upload;
  Upload -> Badge [style=dashed];
}
```

---

## Файлы в репозитории (рекомендации)

- `Project/TestWorkFlow/TestWorkFlow.csproj` — csproj проекта с тестами.
- `Project/TestWorkFlow/MySpecificTest.cs` — тестовый файл (NUnit).
- `ci/` — (опционально) дополнительные CI-скрипты.
- `logo.png` — логотип проекта (отображается в вики).
- `docs/ci_flow.dot` — файл с Graphviz-диаграммой (опционально).

---

## Дополнительно

Если хочешь, могу:
- Вставить реальный логотип (скинь файл или путь).
- Сгенерировать PNG/SVG из Graphviz и положить в `docs/`.
- Добавить бейджи статуса (GitHub Actions) и ссылку на артефакты.

---

*Сделано автоматически — редактируй вики по своему вкусу.*