# Figma Console MCP

**Связь Codex с Figma Desktop через Desktop Bridge: от поиска нужного фрейма до редактируемого макета.**

Codex · 2026.12.24 · [English](README.en.md)

[Возможности](#features) · [Установка](#install) · [Команды](#commands) · [FAQ](#faq)

<a name="features"></a>

## Что делает навык

```text
$figma-console-mcp Проверь, к какому файлу и листу подключён Bridge. Ничего не меняй.
```

Название файла, лист и состояние подключения.

## Зачем это нужно

Два макета могут называться одинаково. Проверка файла, листа и объекта до первой правки помогает не изменить оригинал вместо копии. А редактируемый текст останется текстом, а не частью картинки.

## Как это работает

1. Проверь соединение и открытый файл.
2. Найди фрейм и согласуй границы правки.
3. Сверь слои и результат на нужном листе.

<a name="install"></a>

## Установка

Скопируй в Codex:

```text
Установи в Codex навык из https://github.com/NGerasimoB/figma-console-mcp, ветка main.
Перенеси содержимое корня с ресурсами, без .git, в $CODEX_HOME/skills/figma-console-mcp/
(обычно ~/.codex/skills/figma-console-mcp/). Сохрани локальные правки.
Проверь зависимости и доступность навыка. Не запускай рабочие задачи.
```

<details>
<summary><strong>Системные требования</strong></summary>

Figma Desktop, Desktop Bridge, Node.js 20+ и локальный Southleft Figma Console MCP. Инструкции по подключению есть в SKILL.md.

</details>

<details>
<summary><strong>Ручная установка</strong></summary>

Скачай и распакуй [ZIP](https://github.com/NGerasimoB/figma-console-mcp/archive/refs/heads/main.zip) или выполни:

```sh
git clone --depth 1 https://github.com/NGerasimoB/figma-console-mcp.git
```

Скопируй содержимое распакованной папки без `.git` в `$CODEX_HOME/skills/figma-console-mcp/`. Обычный каталог Codex: `~/.codex`, на Windows `%USERPROFILE%\.codex`. Проверь путь: `skills/figma-console-mcp/SKILL.md`.

</details>

<details>
<summary><strong>Проверка, обновление и удаление</strong></summary>

В новом чате набери `$figma-console-mcp` и проверь, что навык появился в списке. Для обновления сохрани свои изменения и замени только папку навыка свежей копией. Для удаления убери эту папку и открой новый чат.

</details>

<a name="commands"></a>

## Готовые команды

| Запрос | Результат |
| :--- | :--- |
| `$figma-console-mcp Найди причину No files connected` | Проверка связи с Bridge |
| `$figma-console-mcp В копии фрейма замени только дату` | Редактируемая копия с новой датой |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Это сам MCP-сервер?</strong></summary>

Нет. Навык описывает работу с уже подключённым сервером Southleft.

</details>

<details>
<summary><strong>Что проверить, если нет файла?</strong></summary>

Открыт ли нужный файл в Desktop и подключён ли Bridge.

</details>

<details>
<summary><strong>История изменений</strong></summary>

2026.12.24 · Первая публикация этой сборки.

</details>

<details>
<summary><strong>Техническая документация</strong></summary>

- [SKILL.md](SKILL.md)

</details>

<details>
<summary><strong>Лицензия и источники</strong></summary>

Отдельная лицензия на этот комплект не указана.

</details>

---

Подготовка сборки: [NGerasimoB](https://github.com/NGerasimoB) · [Каталог навыков](https://github.com/NGerasimoB)
