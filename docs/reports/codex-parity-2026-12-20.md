# Паритет Codex с Claude Code: чего не хватает фреймворку

**Дата:** 2026-12-20
**Объект:** фреймворк `Agentic-development` (ветка `fix/positional-refs-worktree-scope`, HEAD `a045292`)
и проект `C:\Users\John\vibe_tree` (только чтение).
**Рантайм Codex:** `codex-cli 0.171.0-alpha.13.2` (расширение VS Code `openai.chatgpt-26.1120.50957`,
`~/.vscode/extensions/.../bin/windows-x86_64/codex.exe`; в `PATH` Git Bash отсутствует).
**Статус:** разбор. Код, workflow, навыки, `AGENTS.md`, `vendors.yaml` не менялись. Записи в
реестры созданы 2026-12-20 по решению оператора (раздел 12), не закоммичены.

Пометки у доказательств:

- **[Ф]** — по файлу, `путь:строка`;
- **[Р]** — проверено на рантайме Codex локальной командой (модель не вызывалась);
- **[Д]** — по официальной документации (developers.openai.com/codex → 308 → learn.chatgpt.com/docs);
  часть разделов получена пересказом, такие места помечены **[Д-пересказ]**;
- **[НП]** — не проверено.

---

## 0. Итог

1. Задачу плана в Codex выполнить можно уже сейчас, но только в одном контексте: сборщик и
   ревьюер — один агент. Это не дефект одного Codex: `vdd-03-develop` и на Claude Code
   описывает ревью как смену персоны в той же сессии и этим противоречит правилу
   `vdd-adversarial` о свежем контексте (F-02).
2. Отдельного ревьюера в Codex сам workflow не запустит. Codex порождает субагентов, только когда
   этого явно просит пользователь, `AGENTS.md` или навык [Р]. По умолчанию дочерний агент видит
   весь разговор родителя (`fork_turns="all"`) [Р]. Во фреймворке нет ни такой просьбы, ни слова
   `fork_turns`.
3. Профиль `codex` в инсталляторе ставит только ссылку на навыки. Ролей нет. Блок `AGENTS.md` —
   единственный bootstrap Codex — не обновляется командой `update`. В vibe_tree Codex сейчас
   читает блок версии v3.50.1 [Р].
4. Гарантия read-only у критиков Codex держится на `sandbox_mode` в TOML агента. По текущей
   документации это поле в файле агента не переопределяется [Д-пересказ]. На рантайме не проверено.
5. Отпечаток дерева задан однострочником для POSIX sh. Codex в vibe_tree работает в PowerShell [Р].
   Значения, посчитанные Claude и Codex, сравнимы только при одном алгоритме.
6. Операционные знания vibe_tree по Windows лежат только в личной памяти Claude Code. Фреймворк сам
   отводит «долгосрочные знания проекта» памяти платформы и не называет общего места (F-11).

---

## 1. Метод и источники

- Прочитаны: `AGENTS.md`, `CLAUDE.md`, `System/scripts/vendors.yaml`, `System/scripts/installer/*.py`,
  `System/scripts/doctor.py`, `System/scripts/smoke_workflows.py`,
  `.agent/skills/skill-parallel-orchestration/` (SKILL.md, references, manifest), `.codex/agents/*.toml`,
  `.claude/agents/*.md`, `.agent/workflows/*.md`, `System/Docs/SESSION_CONTEXT_GUIDE.md`, реестры
  `docs/KNOWN_ISSUES.md`, `docs/BACKLOG.md`.
- vibe_tree: `.agentic-installer-state.json`, `.gitignore`, `AGENTS.md`, листинги `.codex`, `.agents`,
  `.claude`, `.cursor`, `.agent/sessions/dev-conventions.md`, `git log`/`git ls-files`.
- Память вне репозиториев (только чтение, наружу не передавалась):
  `~/.claude/projects/c--Users-John-vibe-tree/memory/`, `~/.codex/memories/MEMORY.md`,
  ключи без секретов из `~/.codex/config.toml`.
- Рантайм Codex (локально, без вызова модели):
  `codex --version`, `codex --help`, `codex features list`, `codex debug models` (каталог моделей),
  `codex debug prompt-input` в vibe_tree и во фреймворке (собранный контекст, который видит модель),
  поиск строк в `codex.exe`.
- Документация: страницы models, subagents, custom-prompts, skills, memories. Все пять адресов
  developers.openai.com/codex отдают 308 на learn.chatgpt.com/docs. Даты обновления на страницах нет.
  Разделы со списком полей субагента, таблицей моделей и навыками получены пересказом, не цитатой.
- Не запускалось: `codex exec` и любая сессия с моделью. Причина: это отправило бы данные проекта
  в OpenAI без отдельного согласия оператора.
- Инсталлятор (`install.py doctor`) на vibe_tree не запустился: ни в системном Python 3.13, ни в
  `.venv` фреймворка нет PyYAML (`ModuleNotFoundError: No module named 'yaml'`, импорт в
  `System/scripts/installer/vendors.py:11`).

---

## 2. Проверка исходных наблюдений

### 2.1 Роли для Codex — подтверждено, с тремя уточнениями

- Профиль `codex`: только `.agents/skills -> .agent/skills` и `mkdir .codex` [Ф]
  `System/scripts/vendors.yaml:71-80`.
- В `.codex/agents/` фреймворка три критика [Ф]. Ни один профиль их не ставит. В vibe_tree `.codex/`
  содержит только `.gitkeep` [Ф].
- В `.claude/agents/` 16 ролей [Ф]. У Codex аналогов нет, кроме трёх критиков.
- `codex-cli.md` помечен SCAFFOLD (источники от 2026-06-10), в примере `gpt-5.4` [Ф]
  `references/codex-cli.md:3,22`.

**Уточнение 1.** `vdd-03-develop` не требует свежего ревьюера. Шаг 3 говорит «You must adopt the
**Sarcasmotron** persona» [Ф] `.agent/workflows/vdd-03-develop.md:28-29`, то есть смену персоны в той
же сессии. Требование свежего контекста стоит в навыке: «Each adversarial review MUST use a fresh
context window» [Ф] `.agent/skills/vdd-adversarial/SKILL.md:25`. Отпечаток дерева и бриф
`vdd-03-develop` требует [Ф] `:40-52`. Это противоречие двух ключевых компонентов (F-02), а не
только пробел Codex.

**Уточнение 2. Откуда `.claude/*` в `managed_paths` при `vendor: codex`.** Реконструкция по коду и
меткам времени (журнала установки нет):

- `.agentic-development`, `.agent`, `System`, `.cursor` созданы 2026-10-06 00:15 (+08:00);
  `.claude/agents`, `.claude/commands`, `.claude/skills`, `CLAUDE.*.md` — 00:22; `.agents`, `.codex` —
  00:25 [Ф] (листинг vibe_tree). `installed_at` = `2026-10-05T16:15:46+00:00` = 00:15 +08:00.
- Значит, `install` выполнили трижды подряд: cursor → claude → codex, без `switch`.
- `install` берёт существующее состояние, а не создаёт новое [Ф] `installer/cli.py:213-214`,
  перезаписывает `vendor` [Ф] `:235` и пишет в `managed_paths` результат сканирования диска [Ф] `:239`.
  Сканирование не зависит от вендора и обходит `.claude/*` и `.cursor/skills` [Ф]
  `installer/state.py:36-40,109-123`. `update` делает то же [Ф] `cli.py:526`.
- Итог: состояние описывает одного вендора, а на диске установлены три. Следствия для `switch` и
  `update` — в F-06.

**Уточнение 3.** Субагенты в Codex есть и включены, но интерфейс отличается от описанного в
`codex-cli.md` (F-04).

### 2.2 Операционные знания вне репозитория — подтверждено

- Все шесть примеров лежат только в `~/.claude/projects/c--Users-John-vibe-tree/memory/vibe-tree-project.md`:
  PYTHONUTF8 — `:20`; Vitest и `C:/` — `:22`, `:43`; `python3` — `:23`; порт 4174 — `:27`; `npm ci` при
  работающем vite — `:29`; `taskkill /T /F` — `:13` [Ф].
- В `.agent/sessions/dev-conventions.md` этих пунктов нет. Файл описывает правила задач FKG-001 [Ф].
  Каталог `.agent/sessions` игнорируется git [Ф] vibe_tree `.gitignore:13` и по правилу фреймворка
  не коммитится [Ф] `.agent/skills/skill-session-state/SKILL.md:17`.
- У Codex своя память: `features.memories = true` [Ф] `~/.codex/config.toml`, файлы
  `~/.codex/memories/` [Ф]. В ней уже есть свои, другие заметки о vibe_tree, например о `spawn EPERM`
  при загрузке конфигурации Vitest [Ф] (`~/.codex/memories/MEMORY.md`, строка 65; вне репозитория). Память Codex привязана к
  Codex home и машине, не к репозиторию [Д].
- Общего для вендоров места и правила во фреймворке нет (F-11).

### 2.3 Смена вендора посреди задачи — частично

- На границе задачи (на одной машине) вендорно-нейтральных артефактов хватает:
  `.agent/sessions/latest.yaml` пишет скрипт, формат не зависит от вендора; статус и чек-лист задачи
  лежат в `docs/PLAN.md`; retro-claim повторно входим для того же `run-id` [Ф]
  `.agent/skills/run-feedback/scripts/feedback_lib/claims.py` (`claim`: свежий claim с тем же
  `run_id` возвращает `True`).
- Внутри задачи не хватает трёх вещей:
  1. счётчик раундов VDD не хранится, возобновление начинается с шага A (F-12);
  2. отпечаток последнего раунда живёт только в брифе и отчёте (F-12);
  3. отпечаток считается однострочником POSIX, Codex работает в PowerShell (F-08).
- Между машинами `latest.yaml` не переносится by design (gitignored, SS-2).

---

## 3. Находки

### F-01. Профиль Codex не ставит ни одной роли

- **Суть.** Codex получает только навыки. Нет ни ревьюера, ни разработчика, ни ревьюеров фаз 1–3.
  Три TOML-критика есть во фреймворке, но не устанавливаются.
- **Доказательство.** [Ф] `System/scripts/vendors.yaml:71-80`; [Ф] `.codex/agents/` (3 файла) против
  `.claude/agents/` (16); [Ф] vibe_tree `.codex/` = `.gitkeep`;
  [Ф] `.agent/skills/skill-parallel-orchestration/scripts/wrappers_manifest.json` (только три критика,
  vendors gemini/codex/cursor/antigravity).
  Codex загружает роли из `.codex/agents` и требует `name` и `developer_instructions` [Р]: строки
  `codex.exe` «agent role file at … must define a non-empty `name`», «… must define
  `developer_instructions`», путь `.codex/agents`.
- **Последствие для проекта на Codex.** Нет именованного ревьюера для `vdd-03-develop` и
  `03-develop-single-task`, нет ревьюеров для гейтов `01/02` и `vdd-01/02`, `vdd-multi` в vibe_tree
  не найдёт критиков.
- **Исправление.** Расширить манифест до ролей `code-reviewer`, `developer`, `task-reviewer`,
  `architecture-reviewer`, `plan-reviewer`, `security-auditor` (тонкие обёртки на
  `System/Agents/0X_*.md`, как у Claude). Генерировать TOML через `generate_wrappers.py`. Добавить в
  профиль `codex` компонент `{ path: ".codex/agents", action: link_per_item, source: ".codex/agents" }`.
  Проверить на рантайме, что Codex читает TOML через symlink на Windows **[НП]**.
- **Трудозатраты.** M. **Серьёзность.** SEV-2.

### F-02. `vdd-03-develop` проводит ревью сменой персоны, вопреки правилу свежего контекста; в Codex субагент не будет запущен

- **Суть.** Workflow велит сборщику «принять персону» Sarcasmotron. Навык `vdd-adversarial` требует
  свежего окна контекста для каждого состязательного ревью. В Codex к этому добавляются два
  свойства рантайма:
  - Codex не порождает субагентов без явной просьбы;
  - дочерний агент по умолчанию получает разговор родителя.
- **Доказательство.**
  - [Ф] `.agent/workflows/vdd-03-develop.md:28-29` (adopt persona); `:40-52` (бриф и отпечаток).
  - [Ф] `.agent/skills/vdd-adversarial/SKILL.md:25` (MUST fresh context).
  - [Ф] `.agent/workflows/vdd-05-run-full-task.md:35` (шаг C делегирует шагу 3 `vdd-03`); `:86`
    (отдельный агент «may» только на Claude Code, Gemini/Cursor — смена ролей, Codex не упомянут).
  - [Р] `codex debug prompt-input`, блок `<multi_agent_mode>`: «Do not spawn sub-agents unless the user
    or applicable AGENTS.md/skill instructions explicitly ask for sub-agents».
  - [Р] блок `<multi_agent_role>`: «With `fork_turns="all"` (the default), the child can see the
    parent's conversation up to the fork. With `"none"`, it starts without that conversation».
  - Во фреймворке нет слова `fork_turns` [Ф] (поиск по репозиторию).
- **Последствие.** Задача `vdd-03-develop` в Codex идёт в одном контексте. Даже если оператор
  попросит субагента, без `fork_turns="none"` ревьюер унаследует разговор сборщика. Та же
  слабость есть и на Claude Code: отдельный агент там разрешён, но не обязателен.
- **Исправление.** В шаге 3 `vdd-03-develop`: где у рантайма есть примитив порождения, ревьюер
  запускается отдельным агентом с пустым контекстом (Claude Code — `Agent`; Codex — `spawn_agent` с
  `fork_turns="none"`), бриф несёт задачу, evidence, отпечаток, версии рантайма. Смена персоны
  остаётся только для `sequential-fallback`, и отчёт это называет. Явное разрешение на субагентов —
  в `AGENTS.md`. Ключевой компонент → `/framework-upgrade` с мета-аудитом.
- **Трудозатраты.** S (текст) + прогон. **Серьёзность.** SEV-2.

### F-03. Read-only критиков Codex держится на `sandbox_mode`, который файл агента, по документации, не переопределяет

- **Суть.** Фреймворк объявляет, что Codex физически ограничивает критиков полем `sandbox_mode`.
  Документация субагентов перечисляет `sandbox_mode` среди ключей, которые файл агента
  не переопределяет; субагенты наследуют sandbox и approval родителя [Д-пересказ].
  Рантайм говорит, что у всех агентов один набор инструментов и одна рабочая папка [Р].
- **Доказательство.** [Ф] `.agent/skills/skill-parallel-orchestration/SKILL.md:93` («Codex by
  `sandbox_mode="read-only"`»); [Ф] `references/codex-cli.md:22,33,41`; [Ф]
  `.codex/agents/critic-*.toml:4,9`; [Р] `<multi_agent_role>`: «All agents in the team have access to
  the same set of tools», «edits made by one agent are immediately visible to all other agents»;
  [Ф] vibe_tree помечен `trust_level = "trusted"` в `~/.codex/config.toml`.
- **Последствие.** Критик или ревьюер в Codex может изменить проверяемое дерево. Целостность
  держится только на проверке отпечатка (`vdd-03-develop.md:55-60`), а она в Codex сама зависит от F-08.
- **Исправление.** Проверить на рантайме: породить критика из TOML с `sandbox_mode = "read-only"` и
  попросить записать файл в scratch-каталог **[НП]**. Если запись проходит: перенести Codex в список
  «не принуждает» в §2.4, поправить `codex-cli.md` и текст обёрток. Слова «enforced by the runtime»
  до проверки не писать.
- **Трудозатраты.** S. **Серьёзность.** SEV-2.

### F-04. `codex-cli.md` описывает Codex по состоянию на 2026-06

- **Суть.** Справка не знает нынешних примитивов Codex и приводит выведенную модель.
- **Доказательство.**
  - [Ф] `references/codex-cli.md:3` (SCAFFOLD, 2026-06-10); `:17` (Layer B «not documented as peer
    messaging»); `:22` (`model` «e.g. `"gpt-5.4"`»).
  - [Р] инструменты `spawn_agent`, `send_message`, `followup_task`, `wait_agent`, `interrupt_agent`,
    `list_agents`; «There are 4 available concurrency slots … including you»; переопределять `model`
    и `reasoning_effort` можно только по явной просьбе (пользователь, `AGENTS.md`, навык) и при
    `fork_turns="none"`.
  - [Р] `codex features list`: `multi_agent` — deprecated, включён; `multi_agent_v2` — stable,
    выключен. В каталоге моделей поле `multi_agent_version` = v2 у большинства моделей.
  - [Д] `gpt-5.4` выведена из Codex для входа через ChatGPT 2026-08-31; в локальном каталоге её нет
    [Р]; `spawn_agent` с неизвестной моделью падает: строка `codex.exe` «Unknown model `…` for
    spawn_agent. Available models: …» [Р].
- **Последствие.** Агент, читающий справку, считает Layer B недоступным, не знает про
  `fork_turns` и лимит слотов. Копия примера с `gpt-5.4` сломает порождение.
- **Исправление.** Переписать справку по рантайму 0.171 (таблица примитивов, `fork_turns`,
  4 слота: `vdd-multi` с тремя критиками помещается впритык, наследование sandbox из F-03). Убрать
  пример модели или заменить ссылкой на `codex debug models`. Пройти гейт справки (один прогон).
- **Трудозатраты.** S–M. **Серьёзность.** SEV-3.

### F-05. `update` не обновляет блок `AGENTS.md` / `GEMINI.md`

- **Суть.** У Claude bootstrap — symlink на `CLAUDE.md` фреймворка, он всегда актуален. У Codex,
  Cursor, Gemini CLI и Antigravity bootstrap — копия блока, которую пишет только `install`.
- **Доказательство.** [Ф] `installer/cli.py:475-529` (`_cmd_update`: только `link_per_item` и
  `.gitignore`, `apply_bootstrap` не вызывается); [Ф] `installer/bootstrap.py:65-66` (Claude: symlink
  `CLAUDE.agentic.md`); блок в vibe_tree отличается от текущего `AGENTS.md` фреймворка в 28 строках
  (`diff`); vibe_tree `73d7670` «framework block refreshed … via the installer's inject_block»
  (ручной обход); [Р] Codex в vibe_tree загружает устаревший блок (`## CRITICAL INSTRUCTION`,
  `(MANDATORY)` — формулировки до TASK 146); [Ф] `doctor` сверяет блок с хешем из состояния
  (`cli.py:596-599`): устаревший, но нетронутый блок проходит.
- **Последствие.** После каждого обновления фреймворка Codex работает по старым правилам
  оркестрации, и `doctor` этого не видит.
- **Исправление.** `update` повторно применяет bootstrap для `marker_block`-вендоров с той же защитой
  по хешу. `doctor` получает код `BOOTSTRAP_STALE` (хеш блока против хеша источника).
- **Трудозатраты.** S–M. **Серьёзность.** SEV-2.

### F-06. Состояние инсталлятора описывает одного вендора; несколько `install` дают смешанную установку

- **Суть.** Фреймворк не поддерживает режим «Claude и Codex вместе», а именно так ведётся vibe_tree.
- **Доказательство.** Раздел 2.1, уточнение 2. Дополнительно [Ф]:
  - `update` перелинковывает только `link_per_item` текущего профиля (`cli.py:491-492`): новые элементы
    `.claude/agents`, `.claude/commands`, `.claude/skills`, `.cursor/skills` в vibe_tree не появятся,
    `--prune` их не чистит. Сегодня списки совпадают с фреймворком (сверка `diff`), расхождения ещё нет.
  - `switch --vendor claude` удаляет все symlink фреймворка, включая `.agents/skills` и
    `.cursor/skills` (`cli.py:276-282`), снимает блоки с `AGENTS.md`/`GEMINI.md` (`:321-323`), затем
    ставит claude. Codex теряет bootstrap и навыки. `switch --vendor codex` — no-op (`:366-368`).
  - `uninstall` удаляет `.agent/sessions` (`:328-332`), где лежит `dev-conventions.md`.
- **Последствие.** `switch` неприменим для проекта, который хочет оба вендора. Для Claude-артефактов
  обновление не работает, пока `vendor: codex`.
- **Исправление.** Состояние v2 со списком вендоров; `install --add-vendor`; `update` проходит по
  всем установленным; `switch` = убрать одного и добавить другого, не трогая общие компоненты.
- **Трудозатраты.** L (отдельная TASK). **Серьёзность.** SEV-2.

### F-07. `doctor` и smoke не проверяют паритет вендоров

- **Суть.** Ни одна проверка не скажет, что Codex-проекту не хватает ролей, свежего bootstrap
  или существующих моделей.
- **Доказательство.** [Ф] `installer/cli.py:601-603` — единственная проверка Codex: git root;
  [Ф] `System/scripts/doctor.py:31-41` — только Python, модули, три файла;
  [Ф] `System/scripts/smoke_workflows.py:30-35,38` — четыре workflow и ссылки `Call /x`;
  инсталлятор не запускается без PyYAML (раздел 1).
- **Последствие.** Пробелы F-01, F-05, F-10 обнаруживаются только на живой задаче.
- **Исправление.** Проверки по профилю: наличие ролей вендора, `BOOTSTRAP_STALE`, модели из TOML
  против `codex debug models` (опционально, флаг `--runtime`).
- **Трудозатраты.** M. **Серьёзность.** SEV-3.

### F-08. Команды фреймворка рассчитаны на POSIX sh; Codex на Windows работает в PowerShell

- **Суть.** Отпечаток дерева, `python3`, `VAR=1 cmd` — синтаксис bash. Codex в vibe_tree запускает
  команды в PowerShell.
- **Доказательство.** [Р] `<environment_context>`: `<shell>powershell</shell>`, `cwd C:\Users\John\vibe_tree`; [Ф]
  `skill-parallel-orchestration/SKILL.md:146` (`{ …; } | shasum -a 256`, `xargs -0 -r`);
  [Ф] `AGENTS.md:47,64`, `vdd-03-develop.md:17,72`, `03-develop-single-task.md:14` (`python3`).
- **Последствие.** Codex перепишет команды по-своему, или они упадут. Отпечаток, посчитанный в
  PowerShell другим способом, не совпадёт со значением Claude из Git Bash. Ломается и сравнение
  в раунде, если вызывающий и проверяющий считают по-разному, и передача задачи между вендорами.
- **Исправление.** `.agent/tools/tree_fingerprint.py`: одна кроссплатформенная реализация формулы
  §2.4.1 с одинаковым результатом в любом shell. Ссылка на неё из §2.4.1 и workflow. В `AGENTS.md` —
  указание запускать Python-скрипты фреймворка так, чтобы команда работала и в PowerShell.
- **Трудозатраты.** M. **Серьёзность.** SEV-2.

### F-09. `AGENTS.md` написан для Cursor, а для Codex это единственный bootstrap

- **Суть.** Формулировки и пути относятся к Cursor; правило выбора справки расходится с `vdd-multi`.
- **Доказательство.** [Ф] `AGENTS.md:7` («Composer (Cmd+I)»), `:11` (Active Skills `.cursor/skills/`;
  Codex читает `.agents/skills`, в vibe_tree корень навыков r4 =
  `C:/Users/John/Agentic-development/.agent/skills` [Р]); `:77-79` (Codex грузит `codex-cli.md`
  напрямую, детектор §1.1 не запускать) против `.agent/workflows/vdd-multi.md:20` («resolve the runtime (parent §1)»).
  В vibe_tree есть `CLAUDE.md`, `.claude/agents/`, `.cursor/` и нет `.codex/agents/`: детектор
  выберет `claude-code.md`, либо по §1.2 уйдёт в `sequential-fallback`.
- **Последствие.** Мелкие ложные указания; в `vdd-multi` Codex может выбрать не ту справку.
- **Исправление.** Нейтральные формулировки. В §1.1 — правило «явная ссылка bootstrap важнее
  детектора». **Трудозатраты.** S. **Серьёзность.** SEV-4.

### F-10. Нет соответствия моделей для ролей вне Claude; в справке выведенная модель

- **Суть.** У ролей Claude задан класс модели, у ролей Codex — ничего; единственный пример — `gpt-5.4`.
- **Доказательство.** [Ф] `.claude/agents/*.md:5|7` (`model: sonnet` у analyst, architect, developer,
  product-analyst, solution-architect, strategic-analyst; `model: opus` у остальных 10);
  [Ф] `.codex/agents/*.toml` без `model`; [Ф] `codex-cli.md:22`. Каталог и уровни — раздел 6.
- **Последствие.** Все роли Codex работают на модели сессии. Ревьюер не получает более сильную
  модель, сборщик — более дешёвую. Жёстко прописанная модель упадёт на тарифе без неё.
- **Исправление.** Таблица соответствия в манифесте и выбор профиля при установке; по умолчанию
  `model` не прописывать. Проверка моделей в `doctor` (F-07).
- **Трудозатраты.** S–M. **Серьёзность.** SEV-3.

### F-11. Нет общего для вендоров места для операционных знаний проекта и правила о нём

- **Суть.** Фреймворк поручает «долгосрочные знания проекта» памяти платформы. Закоммиченного
  места для особенностей окружения нет.
- **Доказательство.**
  - [Ф] `System/Docs/SESSION_CONTEXT_GUIDE.md:90-92`: «Platform Memory | Claude Code:
    `~/.claude/projects/*/memory/` … | Project patterns, preferences, long-term knowledge».
  - [Ф] `System/Docs/SESSION_CONTEXT_GUIDE.md:95` — Codex в списке платформ нет.
  - [Ф] `.agent/skills/artifact-management/SKILL.md:9-25`: `.AGENTS.md` — карта кода каталога,
    пишет только Developer.
  - [Ф] `skill-session-state/SKILL.md:17`: `.agent/sessions/` не коммитится.
  - [Ф] `installer/cli.py:328-332`: `uninstall` удаляет `.agent/sessions/`.
  - [Д] страница memories: память Codex — «helpful recall layer, not … the only source for rules that
    must always apply»; командные правила держать в `AGENTS.md` или закоммиченных документах.
- **Последствие.** Codex не видит ни одного из шести знаний vibe_tree. Память Claude и память Codex
  расходятся (раздел 2.2).
- **Исправление.** Артефакт фреймворка (например `docs/DEV_ENVIRONMENT.md`), на который ссылаются
  проектные части `AGENTS.md` и `CLAUDE.md`. Правило в `artifact-management`: знание, нужное второму
  вендору или коллеге, пишется в этот файл; память вендора — кэш. Retro: трение окружения обновляет
  файл. Исправить строку гайда.
- **Трудозатраты.** S–M. **Серьёзность.** SEV-2 для проекта с двумя вендорами.

### F-12. Счётчик раундов VDD и отпечаток последнего раунда не сохраняются

- **Суть.** Предел «3 раунда» и последний отпечаток живут только в контексте сессии.
- **Доказательство.** [Ф] `vdd-03-develop.md:62-64` (предел 3); [Ф]
  `.agent/skills/skill-session-state/scripts/update_state.py:409-417` (полей раунда и отпечатка нет);
  [Ф] `vdd-05-run-full-task.md:81` (возобновление «from Step 2 (Step A)»).
- **Последствие.** После смены вендора — или любого перезапуска сессии — посреди цикла счётчик
  начинается заново; предел обходится, отпечаток предыдущего раунда неизвестен.
- **Исправление.** Поля `--round` и `--fingerprint` в `update_state.py` (или запись раунда в
  `docs/reviews/`), правило возобновления «с номера раунда, а не с шага A».
- **Трудозатраты.** S. **Серьёзность.** SEV-3.

---

## 4. A. Паритет по workflow

Список — `AGENTS.md:70`. «Субагент» = отдельный агент; «инлайн» = смена роли в той же сессии.
Во всех строках действуют общие пробелы F-05 (устаревший блок), F-08 (shell) и F-11 (знания).

| Workflow | Что нужно | Claude Code | Codex | Разрыв |
|---|---|---|---|---|
| `01-start-feature` | ревьюеры task / architecture (read-only), evidence, отпечаток | роли `task-reviewer`, `architecture-reviewer`; `/start-feature` | ролей нет; `spawn_agent` есть, workflow о нём молчит | F-01, F-02-класс, F-08 |
| `02-plan-implementation` | `plan-reviewer` | роль; `/plan` | ролей нет | F-01, F-08 |
| `03-develop-single-task` | разработчик + code review (`09_*` читается инлайн) | роли есть, workflow их не требует; `/develop` | инлайн | F-01 (опционально) |
| `04-update-docs` | без ролей | `/update-docs` | Dynamic Dispatch | нет |
| `05-run-full-task` | цепочка `03` + автокоммит | `/develop-all` | инлайн | как `03` |
| `light-01` + `light-02` | без ролей | `/light` | Dynamic Dispatch | нет |
| `base-stub-first` | без ролей | `/base-stub-first` | Dynamic Dispatch | нет |
| `vdd-01-start-feature` | как `01` | роли; `/vdd-start-feature` | ролей нет | как `01` |
| `vdd-02-plan` | как `02` | роль; `/vdd-plan` | ролей нет | как `02` |
| `vdd-03-develop` | состязательный ревьюер со свежим контекстом, evidence, отпечаток, предел 3 | `Agent` можно, не обязательно; `/vdd-develop` | один контекст; субагент не запускается | F-02, F-08, F-03, F-12, F-01 |
| `vdd-05-run-full-task` | как `vdd-03` + HITL + возобновление | `/vdd-develop-all` | один контекст | + F-12 |
| `vdd-adversarial` | противник со свежим контекстом | `Agent` или инлайн | инлайн | F-02-класс |
| `vdd-enhanced` | analyst / planner субагенты на Claude, инлайн у других | роли | инлайн | F-01 |
| `vdd-multi` | 3 критика параллельно, read-only | проверено (smoke), `/vdd-multi` | TOML во фреймворке, в проекты не ставятся; 4 слота хватает | F-01, F-03, F-04, F-09 |
| `full-robust` | цепочка фаз, ревьюеры | роли; `/full` | инлайн | F-01 |
| `security-audit` | `security-auditor` + сканер | роль; `/security-audit` | ролей нет, сканер — Python | F-01 |
| `framework-upgrade` | хук валидации навыков, правила `~/.claude/settings.json` | хук PostToolUse в `.claude/settings.json` | хуков Codex нет (функция `hooks` у Codex stable [Р]) | порт хука; для vibe_tree неактуально |
| `iterative-design` | без ролей | `/iterative-design` | Dynamic Dispatch | нет |
| `product-*` (3) | шаги-агенты `p01..p04` инлайн | роли product-* и команды | инлайн | нет для текста workflow |
| `heal-issues` | `RUN_FEEDBACK_HOOKS=0` | `/heal-issues` | хуков нет — переменная не нужна | нет |
| `run-feedback` (навык) | capture: хук и майнер транскриптов | майнер только по `~/.claude/projects` | `collect/triage/file` вручную; майнера сессий Codex нет | малый |

---

## 5. B. Инсталлятор

| Команда / проверка | Что делает для `codex` | Чего нет |
|---|---|---|
| `install --vendor codex` | общие компоненты; `.agents/skills` (folder link); `mkdir .codex`; блок `AGENTS.md`; `.gitignore`; проверка git root (`cli.py:183-191`) | ролей `.codex/agents`; хуков; соответствия моделей; учёта уже установленных вендоров (F-06) |
| `update` | перелинковка `link_per_item` профиля (`.agent/skills`, `.agent/workflows`), `.gitignore`, пересчёт `managed_paths` | обновления блока `AGENTS.md` (F-05); компонентов других установленных вендоров (F-06) |
| `switch` | снимок; удаление всех symlink фреймворка и блоков; установка нового вендора с `--force` | режима «добавить вендора»; при `codex → claude` Codex теряет bootstrap (F-06) |
| `uninstall` | удаление ссылок, блоков, `.agent/sessions` | сохранения проектных знаний из `.agent/sessions` (F-11) |
| `install.py doctor` | состояние, ссылки, хеши блоков, `GIT_ROOT_MISSING` для codex | ролей, свежести блока, моделей (F-07) |
| `System/scripts/doctor.py` | Python ≥ 3.11, pytest, PyYAML, три файла | вендорных проверок |
| `smoke_workflows.py` | 4 ключевых workflow, ссылки `Call /x` | вендорных проверок |

---

## 6. C. Модели

### 6.1 Каталог Codex на 2026-12-20

Источник — [Р] `codex debug models`, сверено с [Д-пересказ] страницей models.

| Модель (`model`) | Видимость | Уровни (`model_reasoning_effort`) | Уровень по умолчанию | Примечание |
|---|---|---|---|---|
| `gpt-6.3-astra` | list | low · medium · high · xhigh · max · ultra | low | [Д] для самой сложной работы |
| `gpt-6.2-sol` | list | low … ultra | low | [Д] повседневный код |
| `gpt-6.2-astra` | list | low … ultra | low | |
| `gpt-6.1-terra` | list | low … ultra | low | [Д] быстрая; требует CLI ≥ 0.159.0 |
| `gpt-6.1-sol` | list | low … ultra | low | |
| `gpt-6-astra` | list | low … ultra | low | |
| `gpt-6-sol` | list | low … ultra | medium | на странице не упомянута [Д-пересказ] |
| `gpt-6-luna` | list | low … max (без ultra) | medium | [Д] имя на странице — «6 Luna» |
| `gpt-5.6-luna` | list | low … max | medium | на странице не упомянута |
| `gpt-5.6-sol` | hide | low … ultra | low | `upgrade` → `gpt-6.2-sol`; [Д] убрана из выбора 2026-12-02, авто-переключение с 2026-12-23 |
| `gpt-5.6-terra` | hide | low … ultra | medium | `upgrade` → `gpt-6.1-terra` |
| `gpt-reserve`, `codex-auto-review` | hide | low … max | medium | служебные |

- Названия уровней в интерфейсе и значения конфигурации: Light = `low` («Low» в CLI), Medium =
  `medium`, High = `high`, Extra High = `xhigh`, Max = `max`, Ultra = `ultra`. Значения — [Р] из
  каталога; соответствие названиям — [Д-пересказ].
- По документации Ultra — режим с параллельными субагентами, а не уровень рассуждения одной задачи
  [Д-пересказ]. Набор уровней зависит от тарифа и модели [Д-пересказ].
- Исходные данные оператора подтверждены, с одной поправкой: на странице «6 Luna», а не «GPT-6 Luna»
  [Д-пересказ]. Каталог содержит больше моделей, чем четыре названные.
- В `~/.codex/config.toml` оператора: `model = "gpt-6.3-astra"`, `model_reasoning_effort = "high"` [Ф].

### 6.2 Предлагаемое соответствие ролей

Предложение для обсуждения, не проверено прогоном.

| Класс у Claude | Роли | Codex `model` | `model_reasoning_effort` |
|---|---|---|---|
| `opus`, ревью и критика | `code-reviewer`, `task-/plan-/architecture-reviewer`, `critic-*`, `security-auditor` | `gpt-6.3-astra` | `high` (`xhigh` для `security-auditor`) |
| `opus`, планирование | `planner`, `product-director` | `gpt-6.3-astra` | `high` |
| `sonnet`, написание | `developer`, `analyst`, `architect`, `product-analyst`, `solution-architect`, `strategic-analyst` | `gpt-6.2-sol` | `medium` |

Правила переноса:

1. По умолчанию `model` в TOML не прописывать (наследование). Выбор профиля моделей — при установке.
2. `ultra` в роли не ставить: это режим параллельной работы, и у `gpt-6-luna` его нет.
3. Модель роли действует, только если порождение идёт с `fork_turns="none"` [Р]. Это совпадает с
   требованием свежего контекста (F-02).
4. Алиасы Claude (`opus`, `sonnet`) переезжают на новые версии сами. У Codex такого алиаса не
   найдено [НП]; выведенная модель с `upgrade` в каталоге переключается сама, удалённая из
   каталога — даёт ошибку порождения [Р].

### 6.3 Упоминания выведенных моделей во фреймворке

| Место | Текст | Статус модели | Действие |
|---|---|---|---|
| `.agent/skills/skill-parallel-orchestration/references/codex-cli.md:22` | `model` (e.g. `"gpt-5.4"`) | [Д] выведена из Codex 2026-08-31 (вход через ChatGPT); [Р] нет в каталоге | заменить (F-04) |
| `examples/skill-testing/n8n_skill_eval_workflow.json:45` | `"model": "gpt-4-turbo"` | модель OpenAI API, не Codex; статус в API [НП] | пометить пример устаревшим или обновить |
| `examples/skill-testing/test_skill.py:70` | `model: str = "gpt-4o"` | модель OpenAI API, не Codex; статус [НП] | то же |
| `CHANGELOG.md:3903,3920,3924`, `CHANGELOG.ru.md:3944,3961,3965`, `docs/archives/verification_roadmap.md:65,230`, `docs/reviews/verification-stack-currency-audit-067.md:33,152`, `docs/tasks/task-071-…md:13`, `docs/tasks/task-015-…md:23`, `Backlog/archive/*.md`, `tests/fixtures/ab-corpus/README.md:54`, `tests/fixtures/ab-corpus/README.ru.md:54` | GPT-4, GPT-4o, GPT-5 как ссылки на источники и system cards | исторические цитаты, не конфигурация | не трогать |
| `docs/tasks/task-080-vendor-adapter-scaffolds.md:16` | список полей TOML с `sandbox_mode` | архив задачи | не трогать; актуальность — в F-03 |

Модели Claude вне темы Codex не проверялись: `artifact-formalizer/evals/run_authoring.py:40`
(`claude-opus-5`), `mermaid-authoring-guidelines/evals/run_evals.py:149` (`claude-opus-5-5`) **[НП]**.

---

## 7. D. Вызов workflow в Codex

| Способ | Работает в Codex | Плюсы | Минусы |
|---|---|---|---|
| Dynamic Dispatch через `AGENTS.md` | да: Codex загружает `AGENTS.md` vibe_tree целиком [Р] | уже есть, вендорно-нейтрален | имена расходятся: команды Claude — `/vdd-develop`, в `AGENTS.md` — `vdd-03-develop`; выбор workflow зависит от модели; аргументы — свободный текст |
| Custom prompts (`/prompts:<name>`) | устарели [Д] | подстановки `$ARGUMENTS`, `$1..$9` | только `~/.codex/prompts/`, через репозиторий не распространяются [Д] — фреймворку не подходят |
| Навыки Codex (`$name`, `/skills`) | да: Codex сканирует `.agents/skills` [Д], во vibe_tree это корень r4 [Р] | явный и детерминированный вызов | `.agents/skills` — ссылка на весь `.agent/skills`; «командные» навыки там появятся и у Claude и Cursor. Нужен отдельный источник и ссылки по элементам |

Вывод. Для выполнения задачи плана хватает Dynamic Dispatch с явной фразой («выполни workflow
`vdd-03-develop` для задачи `docs/tasks/…`»). Аналог `.claude/commands` нужен для удобства и
детерминизма, не для работоспособности. Дешёвый шаг — таблица «алиас → файл» в `AGENTS.md` (S).
Командные навыки из `.claude/commands` — следующий шаг (M).

---

## 8. E. Тот же класс разрывов у других вендоров

| Вендор | Bootstrap | Роли, которые ставятся | Обёртки критиков во фреймворке | Команды | Хуки | Модели | Статус справки |
|---|---|---|---|---|---|---|---|
| Codex | блок `AGENTS.md`, не обновляется `update` | нет | `.codex/agents/*.toml`, не ставятся | нет (custom prompts устарели) | нет | не заданы | SCAFFOLD, устарела (F-04) |
| Cursor | тот же блок `AGENTS.md`, не обновляется | нет | `.cursor/agents/*.md` (`model: inherit`, `readonly: true`), не ставятся | нет `.cursor/commands` | нет | `inherit` | SCAFFOLD 2026-06-10 |
| Gemini CLI | блок `GEMINI.md`, не обновляется | нет | `.gemini/agents/*.md` (`model: inherit`, белый список инструментов не сверен), не ставятся | нет `.gemini/commands` | `.gemini/hooks` + `settings.json` (валидатор навыков) | `inherit` | SCAFFOLD; параллельный запуск не подтверждён |
| Antigravity | блок `GEMINI.md`, не обновляется | `.agent/agents` ← 16 ролей Claude в формате Claude, совместимость [НП] | `.antigravity/agents/*/agent.json`, не ставятся; поля read-only нет | нет | нет | — | SCAFFOLD; эвристикой состояния не определяется (`System/scripts/installer/state.py:23-24`) |

Для всех четырёх работает F-05, для смешанных установок — F-06.

---

## 9. F. Что проверено на рантайме Codex

| Утверждение | Результат | Как |
|---|---|---|
| Codex читает `AGENTS.md` проекта | подтверждено; блок устаревший | `codex debug prompt-input` в vibe_tree |
| Навыки фреймворка видны Codex | подтверждено: корень r4 = `Agentic-development/.agent/skills` (symlink разрешён) | там же, `<skills_instructions>` |
| Shell Codex на Windows | PowerShell | `<environment_context>` |
| Есть субагенты, их инструменты | `spawn_agent`, `send_message`, `followup_task`, `wait_agent`, `interrupt_agent`, `list_agents`; 4 слота | `<multi_agent_role>` |
| Контекст ребёнка по умолчанию | весь разговор родителя (`fork_turns="all"`) | там же |
| Субагент без явной просьбы | не порождается | `<multi_agent_mode>` |
| Формат TOML-ролей, `.codex/agents` | обязательны `name`, `developer_instructions` | строки `codex.exe` |
| Неизвестная модель в `spawn_agent` | ошибка «Unknown model» | строки `codex.exe` |
| Каталог моделей и уровни | раздел 6.1 | `codex debug models` |
| Codex загружает роли из `.codex/agents` через symlink на Windows | **[НП]** | нужен прогон |
| `sandbox_mode` в TOML роли действует | **[НП]**; документация говорит «нет» | нужен прогон (F-03) |
| Видны ли роли из `.codex/agents` в схеме `spawn_agent` | **[НП]**: `prompt-input` не показывает схемы инструментов | нужен прогон |
| `update_state.py` и скрипты фреймворка из PowerShell Codex | **[НП]** | нужен прогон |

Побочное наблюдение (строки `codex.exe`, поведение [НП]): в Codex есть модуль
`external-agent-migration/src/subagents.rs` с сообщениями о YAML-frontmatter и `developer_instructions`.
Возможно, это импорт субагентов Claude Code. Флаг `external_agent_memory_import` — under development.

---

## 10. Что не является дефектом фреймворка

### Практика проекта vibe_tree

- Windows-знания хранятся только в личной памяти Claude. В самой памяти противоречие: `:22` требует
  `C:/` с заглавной буквы, `:43` советует `cd c:/Users/John/vibe_tree` со строчной [Ф].
- Три вендора поставлены тремя `install` подряд, а не одной поддерживаемой операцией. Фреймворк
  такой операции не предлагает (F-06), но и запуск трёх установок — выбор проекта.
- Ссылки `.claude/agents/*` и `.claude/commands/*` закоммичены как symlink (режим `120000`) при
  `core.symlinks=false` [Ф]. Клон на Windows без поддержки symlink получит текстовые файлы.
- Блок `AGENTS.md` обновлялся вручную через `inject_block` (`73d7670`).
- В окружении нет PyYAML: инсталлятор и `doctor` не запускаются (раздел 1).

### Ограничения и устройство самого Codex

- Custom prompts устарели и живут только в `~/.codex/prompts/`: проектных команд нет.
- 4 слота на сессию, включая корневой агент.
- Субагент наследует sandbox и approval родителя [Д-пересказ].
- Доступные модели и уровни зависят от тарифа; Ultra — режим, а не уровень.
- Память Codex привязана к Codex home и машине, по умолчанию выключена.
- Shell по умолчанию на Windows — PowerShell.
- `multi_agent` помечен deprecated, `multi_agent_v2` выключен по умолчанию.

---

## 11. Минимальный порядок: одна задача `vdd-03-develop` в Codex с отдельным ревьюером

Обязательно:

1. **Проект, без изменений фреймворка.** Вынести шесть Windows-знаний vibe_tree в закоммиченный
   файл и сослаться на него из проектной части `AGENTS.md` (вне маркеров). Codex читает этот файл [Р].
2. **Проект, операция инсталлятора.** Обновить блок `AGENTS.md` vibe_tree до текущей версии
   (сейчас — повторный `install --vendor codex` или `inject_block`; после F-05 — `update`).
3. **Фреймворк, F-08.** `tree_fingerprint.py`: одинаковый отпечаток в PowerShell и Git Bash.
4. **Фреймворк, F-02.** Шаг 3 `vdd-03-develop`: отдельный ревьюер с пустым контекстом
   (Codex: `spawn_agent`, `fork_turns="none"`), бриф с задачей, evidence, отпечатком и версиями
   рантайма; явное разрешение субагентов в `AGENTS.md`. Через `/framework-upgrade` с мета-аудитом.
5. **Прогон.** Одна задача `vdd-03-develop` в Codex. Проверить:
   - ребёнок не видит разговора родителя;
   - отпечаток совпадает до раунда и после;
   - пишет ли ревьюер в дерево (F-03).
   Итог записать в `codex-cli.md`.

Желательно сразу после:

6. F-01: TOML-роль `code-reviewer` (или `vdd-reviewer`) и компонент `.codex/agents` в профиле. Без
   неё отдельный ревьюер работает на стандартной роли с персоной из брифа.
7. F-03 и F-04: поправить утверждения о read-only и справку по результату прогона.
8. F-12: сохранять номер раунда и отпечаток, чтобы смена вендора внутри цикла не сбрасывала предел.

Остальное (F-05 в коде, F-06, F-07, F-10, F-11, раздел 7) не нужно для одной задачи. Оно нужно для
устойчивой работы проекта на двух вендорах.

---

## 12. Записи в реестрах (созданы 2026-12-20, не закоммичены)

Язык записей — английский, как у существующих. Новые префиксы: `INS` (installer) и `VND`
(vendor adapters). При создании им нужны строки в таблице префиксов `docs/KNOWN_ISSUES.md`.

### Дефекты — `docs/KNOWN_ISSUES.md` + `docs/issues/`

| ID | Заголовок | Severity | Находка |
|---|---|---|---|
| INS-1 | `update` leaves the framework block of `AGENTS.md` and `GEMINI.md` at the version of the last `install` | SEV-2 | F-05 |
| INS-2 | The installer state records one vendor: a second `install` merges vendors, and `switch` removes the other vendor's bootstrap and links | SEV-2 | F-06 |
| VND-1 | Codex critics rely on `sandbox_mode`, which an agent file does not override per the current Codex docs | SEV-2 | F-03 |
| VND-2 | `codex-cli.md` describes Codex as of 2026-06: no `fork_turns`, no peer messaging, a retired model as the example | SEV-3 | F-04 |
| WIR-12 | `vdd-03-develop` runs the adversarial review as an in-session persona, against the fresh-context rule of `vdd-adversarial` | SEV-2 | F-02 |
| WIR-13 | `AGENTS.md` addresses Cursor, and its direct reference rule for Codex contradicts the runtime detector that `vdd-multi` runs | SEV-4 | F-09 |
| PT-2 | The tree-fingerprint formula and the documented commands are POSIX-only, and Codex on Windows runs PowerShell | SEV-2 | F-08 |
| SS-7 | Session state keeps no VDD round number and no last fingerprint: a resumed task restarts the round bound | SEV-3 | F-12 |

### Работы — `docs/BACKLOG.md` + `docs/backlog/`

| ID | Заголовок | Effort | Находка |
|---|---|---|---|
| WI-65 | A Codex role set beyond the three critics, generated from the manifest and installed into `.codex/agents` | M | F-01 |
| WI-66 | A committed vendor-neutral home for project operational knowledge, and a rule that no vendor's memory is its only copy | M | F-11 |
| WI-67 | Doctor checks per vendor: role files, bootstrap freshness, model IDs against the vendor catalog | M | F-07 |
| WI-68 | A model map for non-Claude roles (Claude class to Codex model and reasoning effort), chosen at install time | M | F-10 |
| WI-69 | Workflow invocation in Codex: an alias table in `AGENTS.md`, then command skills under `.agents/skills` | S | раздел 7 |
| WI-70 | Cursor, Gemini CLI and Antigravity: install the generated critic wrappers and give each vendor's adapter a parity check | M | раздел 8 |
