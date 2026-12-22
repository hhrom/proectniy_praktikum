# Задание 13. Сопровождаемость: NFR на код и quality gate

## NFR на сопровождаемость (NFR-08)

| ID | Атрибут | Условие | Метрика | Значение (порог) | Инструмент |
|---|---|---|---|---|---|
| **NFR-08** | Сопровождаемость (Maintainability / Analysability, Modifiability, Testability); для аудита зависимостей — Security / Integrity | Каждое изменение кода (commit / merge request) в CI; основной код — Rust workspace (ядро и Tauri), скрипты автоматизации — Python, при наличии JS-зависимостей — npm | Цикломатическая сложность функции | **≤ 10** | SonarQube (SonarCloud) для Rust; radon для Python-скриптов |
| | | | Дублирование кода | **≤ 3 %** | SonarQube / jscpd |
| | | | Покрытие тестами (строки основного кода Rust workspace) | **≥ 80 %** | cargo-llvm-cov (альтернатива cargo-tarpaulin); coverage.py для Python-скриптов |
| | | | Технический долг | **≤ 8 ч** (≈ 1 человеко-день) по SonarQube | SonarQube / SonarCloud |
| | | | Предупреждения компилятора и линтера | **clippy -D warnings — 0**, `rustfmt --check` — 0 | clippy, rustfmt |
| | | | Уязвимости зависимостей High/Critical | **0** на момент релизной сборки | cargo audit; npm audit — если есть JS-зависимости |

**Обоснование порогов:** сложность ≤ 10 — порог, выше которого функцию трудно понимать и тестировать; дублирование ≤ 3 % — распространённый порог SonarQube; покрытие ≥ 80 % строк основного кода — баланс стоимости тестов и уверенности в изменениях (UI-разметка и сгенерированный код в знаменатель не включаются); техдолг ≤ 8 ч — долг, который небольшая команда реально закрывает в ближайшей итерации; 0 High/Critical — условие допуска зависимостей к сборке. Сроки устранения CVE (Critical ≤ 7 дней, High ≤ 14 дней из `Security_OWASP.md`) — организационная цель сопровождения, а не автоматически измеряемый SonarQube показатель NFR-08.

## Метод проверки

| Что проверяем | Метод | Инструмент | Когда |
|---|---|---|---|
| Сложность Rust | Статический анализ | SonarQube / SonarCloud (Rust analyzer) | каждый MR |
| Сложность Python-скриптов | Статический анализ AST | radon (`radon cc scripts --total-average`) | каждый MR |
| Дублирование | Статический анализ токенов | jscpd (`--threshold 3`), SonarQube | каждый MR |
| Покрытие Rust | Инструментация тестов | cargo-llvm-cov (`--fail-under-lines 80`) или cargo-tarpaulin | каждый MR |
| Покрытие Python-скриптов | Инструментация | coverage.py | каждый MR |
| Техдолг | Модель SonarQube | SonarQube / SonarCloud | каждый MR, еженедельный отчёт |
| Стиль и предупреждения | Компилятор + линтер | `cargo clippy --workspace --all-targets -- -D warnings`, `cargo fmt --all -- --check` | каждый commit |
| Зависимости | Аудит известных уязвимостей | cargo audit, npm audit, Dependabot/Renovate | каждый MR и ежедневно |

## Quality gate в CI

**Статус выполнения.** Целевой репозиторий ВКР с Rust-кодом и настроенным GitLab Runner в рамках ЛР4 отсутствует: работа посвящена требованиям, а не реализации. Поэтому SonarQube/SonarCloud не разворачивался, реального отчёта quality gate нет, скриншот не приводится. Ниже — **проектная конфигурация** quality gate (8 условий) и фрагмент `.gitlab-ci.yml`, который её реализует после появления кода и подключения токенов CI. Числа в разделе «Шаблон протокола» — целевые пороги, а не измеренные значения.

### Условия quality gate (PASS только при выполнении всех)

| № | Условие | Порог | Инструмент | Блокирует merge / push | Связь |
|---|---|---|---|---|---|
| 1 | Покрытие строк основного кода Rust workspace | ≥ 80 % | cargo-llvm-cov (`--fail-under-lines 80`) | да | NFR-08 |
| 2 | Цикломатическая сложность функции | ≤ 10 | SonarQube (Rust); radon (Python-скрипты) | да | NFR-08, задание 3 № 6 |
| 3 | Дублирование | ≤ 3 % | jscpd / SonarQube | да | NFR-08 |
| 4 | Технический долг | ≤ 8 ч | SonarQube (Quality Gate) | да | NFR-08 |
| 5 | Предупреждения clippy | 0 (`-D warnings`) | clippy | да | NFR-08 |
| 6 | Форматирование | 0 расхождений (`cargo fmt --check`) | rustfmt | да | NFR-08 |
| 7 | Уязвимости High/Critical | 0 | cargo audit; npm audit (если есть JS-зависимости) | да | NFR-08, OWASP A06 |
| 8 | Проваленные тесты | 0 | cargo test / pytest | да | NFR-03, NFR-10 |

Условия 2–4 в части Rust и технического долга рассчитывает SonarQube/SonarCloud по встроенным правилам; пороги задаются в профиле Quality Gate проекта. Локальный GitLab CI передаёт покрытие и ждёт результат (`sonar.qualitygate.wait=true`). Без настроенного проекта Sonar условия 2–4 не подтверждены; clippy/rustfmt/тесты/покрытие/дублирование/аудит проверяются независимо в заданиях ниже.

### Целевой фрагмент `.gitlab-ci.yml` (для репозитория с `Cargo.toml` в корне)

```yaml
stages: [check, quality]

variables:
  CARGO_HOME: "$CI_PROJECT_DIR/.cargo"

default:
  interruptible: true

check:
  stage: check
  image: rust:1.85
  needs: []
  script:
    - rustup component add rustfmt clippy
    - cargo fmt --all -- --check
    - cargo clippy --workspace --all-targets -- -D warnings
    - cargo test --workspace --all-targets

coverage:
  stage: quality
  image: rust:1.85
  needs: [check]
  script:
    - rustup component add llvm-tools-preview
    - cargo install cargo-llvm-cov --locked
    - cargo llvm-cov --workspace --cobertura --output-path coverage.xml --fail-under-lines 80
  artifacts:
    when: always
    expire_in: 7 days
    paths: [coverage.xml]
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml

duplication:
  stage: quality
  image: node:20
  needs: []
  script:
    - npx --yes jscpd@4 --threshold 3 --gitignore --reporters console --ignore "**/target/**,**/dist/**,**/node_modules/**,**/coverage/**" .
  allow_failure: false

cargo-audit:
  stage: quality
  image: rust:1.85
  needs: []
  script:
    - cargo install cargo-audit --locked
    - cargo audit --deny warnings

npm-audit:
  stage: quality
  image: node:20
  needs: []
  rules:
    - exists:
        - package-lock.json
  script:
    - npm audit --audit-level=high --omit=dev

sonarqube-check:
  stage: quality
  image: sonarsource/sonar-scanner-cli:latest
  needs: [coverage]
  rules:
    - if: '$SONAR_TOKEN'
  script:
    - sonar-scanner -Dsonar.qualitygate.wait=true
  allow_failure: false
```

**Пояснения к конфигурации.** Параметр `--cobertura --output-path coverage.xml` создаёт файл в формате Cobertura, который GitLab принимает как `coverage_report`; `--fail-under-lines 80` делает job красным при покрытии ниже 80 %. `coverage.xml` объявлен в `artifacts.paths` и `reports.coverage_report`. Job `npm-audit` появляется только при наличии `package-lock.json` (в чистом Rust/Leptos без npm-зависимостей он не нужен). Для `sonarqube-check` в настройках GitLab CI/CD задаются защищённые переменные `SONAR_TOKEN` и `SONAR_HOST_URL`, а в `sonar-project.properties` — ключ проекта и организация; без токена job не запускается. Пути и версия образа `rust:1.85` уточняются под фактический репозиторий. Это **целевая конфигурация, не прошедшая прогон в GitLab**; синтаксис YAML проверен, поведение инструментов подлежит проверке при первом реальном запуске.

**Поведение при провале gate:** пайплайн красный, merge request заблокирован; исправление — в том же MR. Для унаследованного кода техдолг фиксируется в отчёте и закрывается по плану, но новый код обязан проходить условия с первого коммита.

### Шаблон протокола первого прогона (заполняется после запуска; фактические значения не измерялись)

| Метрика | Целевой порог | Факт первого прогона | Статус |
|---|---|---|---|
| Покрытие строк основного кода Rust | ≥ 80 % | — | не проводился |
| Макс. цикломатическая сложность функции | ≤ 10 | — | не проводился |
| Дублирование | ≤ 3 % | — | не проводился |
| Технический долг | ≤ 8 ч | — | не проводился |
| clippy -D warnings | 0 | — | не проводился |
| cargo fmt --check | 0 расхождений | — | не проводился |
| cargo / npm audit High+Critical | 0 | — | не проводился |
| Проваленные тесты | 0 | — | не проводился |
| **Quality gate** | PASS при всех условиях | — | **нет данных** |

В `LR4.ipynb` функция `check_gate` демонстрирует логику порогов на **условном учебном наборе** (82.4 %, 8, 2.1 %, 6.5 ч и т. д.) и контрольном провале по покрытию. Эти числа — не измерение кода ВКР и не отчёт SonarQube.

## Сводка соответствия заданию 13

| Требование | Где выполнено |
|---|---|
| NFR: сложность ≤ X, дублирование ≤ Y %, покрытие ≥ Z %, техдолг ≤ N часов | NFR-08: ≤ 10; ≤ 3 %; ≥ 80 %; ≤ 8 ч (+ clippy 0, rustfmt 0, audit High/Critical 0) |
| Метод проверки (SonarQube, CodeClimate, radon, JaCoCo) | Таблица методов и инструментов: SonarQube/SonarCloud, radon, jscpd, cargo-llvm-cov/cargo-tarpaulin, coverage.py, clippy, rustfmt, cargo audit, npm audit |
| Порог в CI (quality gate) | Таблица 8 условий gate + целевой фрагмент `.gitlab-ci.yml`; вместо скриншота — описание gate и пустой шаблон протокола, поскольку стенд не развёрнут |
