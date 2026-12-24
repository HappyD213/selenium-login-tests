# Selenium UI Tests

Учебный UI-автотест-проект на **Selenium 4 (Python) + pytest**. Те же песочницы
(`the-internet.herokuapp.com`, `demoqa.com`), что и в сопутствующем проекте
[playwright_ui_framework](https://github.com/HappyD213/playwright_ui_framework),
но на стеке Selenium: навигация через `driver.get()`, синхронизация через
`WebDriverWait`, работа с окнами/алертами/фреймами через WebDriver API и
`PyAutoGUI` для нативного ОС-диалога выбора файла.

Проект показывает «ручной» Selenium-подход к синхронизации: явные ожидания,
отдельные Page Objects, обёртки над WebDriver и проверочные `assert` в тестах.

Работа ведётся в ветке `steam_3`.

## Структура проекта

```
selenium-login-tests/
├── browser/
│   ├── browser.py          # Browser: обёртка над WebDriver с логированием
│   │                       #   get/quit/refresh/back, скриншоты, execute_script,
│   │                       #   окна (switch by title / по handles), алерты, фреймы
│   └── browser_factory.py  # BrowserFactory: Chrome + options (headless и др.)
│
├── config/
│   └── config.py           # URL-константы тестируемых страниц и credentials
│
├── elements/
│   ├── base_element.py     # BaseElement: локатор + description + явные wait'ы
│   │                       #   (presence/visible/clickable), click/js_click,
│   │                       #   get_text/get_attribute/get_css_property
│   ├── web_element.py      # WebElement = BaseElement (алиас для страниц)
│   ├── button.py / label.py  # алиасы-подсказки типов элемента
│   ├── input.py            # Input: clear/send_keys (+ js-варианты)
│   └── multi_web_element.py  # наборы элементов по formattable XPath с `{}`:
│                              #   доступ по индексу `[i]`, итерация, count()
│
├── logger/                 # единый логгер: консоль + rotating file
│
├── pages/                  # Page Object'ы: один класс = один файл
│   ├── base_page.py        # BasePage: wait_for_open() по уникальному элементу
│   ├── basic_authentication_page.py
│   ├── alerts_page.py / alerts_context_page.py
│   ├── hovers_page.py      # ActionChains.move_to_element
│   ├── handlers_page.py / handlers_new_window_page.py
│   ├── iframe_page.py / frames_page.py / nested_frames_page.py
│   ├── dynamic_content_page.py
│   ├── infinity_scroll_page.py
│   ├── slider_page.py
│   └── upload_img_page.py
│
├── tests/
│   ├── conftest.py         # фикстура browser: Chrome headless=new, 1920x1080
│   ├── test_alerts.py / test_alerts_javascript.py / test_alert_context.py
│   ├── test_basic_authentication.py
│   ├── test_hovers_page.py      # параметризованный (3 кейса)
│   ├── test_handlers_page.py
│   ├── test_iframe_page.py
│   ├── test_dynamic_content_page.py
│   ├── test_infinity_scroll_page.py
│   ├── test_slider.py
│   └── test_upload_page.py / test_upload_page_and_dialog_window.py
│
├── utils/
│   ├── url_builder.py      # встраивание login:password в URL для Basic-авторизации
│   └── pyautogui_utils.py  # ОС-диалог выбора файла при upload (только Windows)
│
├── test_data/test_images/anvil.png   # файл для upload-теста
├── docs/                   # гайды
│   ├── LOCATORS.md         # локаторы: правила XPath, частичное совпадение, советы
│   ├── PAGE_OBJECT.md      # Page Object: локаторы в классе, интерфейс страницы, BasePage
│   ├── PAGE_OPEN.md        # ожидание открытия страницы: URL, readyState, unique-элемент
│   └── WAITING.md          # ожидания: implicit/explicit, expected conditions, ошибки
├── Dockerfile              # python:3.14-slim + Chrome, CMD pytest
├── pytest.ini              # addopts = -v --strict-markers; testpaths = tests
└── requirements.txt        # selenium 4.40, pytest 9, PyAutoGUI, Faker и пр.
```

## Архитектура (снизу вверх)

```
tests/  ──используют──►  pages/  ──используют──►  elements/ + browser/  ──обёрнуты над──►  selenium
   │                        │                          │
   │                        │                          └── BrowserFactory создаёт driver,
   │                        │                              Browser логирует каждое действие
   │                        └── локаторы (XPath) как константы класса,
   │                            бизнес-методы, wait_for_open() по unique-элементу
   └── goto через browser.get + вызовы методов страницы + plain assert
```

1. **`browser/`** — `Browser` не заменяет WebDriver, а добавляет к нему логирование
   и готовые сценарии: переключение окон по title и по разнице window handles,
   ожидание новой вкладки (`EC.new_window_is_opened`), алерты
   (`wait_alert_present/accept/send_keys/get_alert_text`), фреймы, JS-скрипты.
2. **`elements/`** — каждый элемент несёт локатор и `description` (для логов),
   все действия идут через явные `WebDriverWait` (по умолчанию 10 секунд).
   `MultiWebElement` описывает набор элементов одним XPath с `{}` и даёт
   доступ по индексу, итерацию и `count()`.
3. **`pages/`** — Page Object'ы: константы-локаторы в классе, методы = действия
   страницы; `BasePage.wait_for_open()` ждёт появления уникального элемента страницы.
4. **`tests/`** — фикстура `browser` из `conftest.py` (headless Chrome),
   проверки — `assert` в самих тестах.

## Соглашения по коду

- **Локаторы — только XPath**; для наборов элементов — formattable XPath с `{}`,
  индекс подставляется через `MultiWebElement[i]`.
- **Явные ожидания** везде, где это требует Selenium API: `WebDriverWait` на
  presence/visibility/clickable; для «быстрых» состояний — poll_frequency 0.1.
  Не смешивать implicit и explicit waits: это предупреждает и
  [документация Selenium](https://www.selenium.dev/documentation/webdriver/waits/).
- **Алерты** обрабатываются обёртками `Browser`, а не «голым»
  `driver.switch_to.alert` — с ожиданием появления/исчезновения.
- **Новые окна**: снимок handles до действия + ожидание новой вкладки и
  переключение по разнице множеств handles.
- **Upload через ОС-диалог** — `PyAutoGUI` (импортируется только на Windows;
  вокруг `typewrite`/`hotkey` — фиксированные `sleep`).
- **Логирование** — через общий `Logger`: консоль + ротируемый файл.
- **Basic-авторизация** — credentials встраиваются в URL (`utils/url_builder.py`).

## Запуск

Локально (нужен установленный Chrome; Selenium 4 сам скачает драйвер):

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
pip install -r requirements.txt

python -m pytest                  # весь прогон
python -m pytest tests/test_alerts.py -v   # один файл
```

Docker (headless Chrome внутри образа, `CMD pytest`):

```bash
docker build -t selenium-tests .
docker run --rm selenium-tests
```

## Selenium vs Playwright

Оба проекта тестируют один и тот же набор песочниц, поэтому их удобно сравнивать
слой за слоем. Главное отличие не в Page Object: он применяется в обоих
проектах. Отличается уровень синхронизации и удобство работы с асинхронным UI.

| Задача | Selenium в этом проекте | Playwright в сопутствующем проекте |
|---|---|---|
| Готовность элемента | Явные `WebDriverWait` + `ExpectedConditions` | Встроенные [actionability checks](https://playwright.dev/docs/actionability) перед действием |
| Открытие страницы | `driver.get()` + page load strategy + ожидание unique-элемента | `goto()` / `wait_until()` + ожидания состояния UI |
| Проверки | Обычные Python `assert` | `expect(...)` с автоматическим retry |
| Новые вкладки | Работа с `window_handles` и явным переключением контекста | `expect_page()` / event-based API |
| JavaScript alerts | `switch_to.alert` после `alert_is_present()` | Событие `page.on("dialog")` до действия |
| Upload | `send_keys()`; для нативного ОС-диалога — `PyAutoGUI` | `set_input_files()` для file input |
| Повторный рендер DOM | Риск `StaleElementReferenceException`; локатор нужно искать заново | `Locator` переиспользуется и повторяет поиск автоматически |

Selenium сам по себе не обещает auto-waiting для произвольного UI-состояния.
Поэтому в этом проекте синхронизация перенесена в три слоя: `Browser` для
окон/алертов/фреймов, `BaseElement` для element conditions и Page Objects для
ожидания конкретной страницы.

Полезные первоисточники:

- [Selenium: Waiting Strategies](https://www.selenium.dev/documentation/webdriver/waits/)
- [Selenium: Expected Conditions](https://www.selenium.dev/documentation/webdriver/support_features/expected_conditions/)
- [Selenium: Dialogs and alerts](https://www.selenium.dev/documentation/guides/dialogs/)
- [Selenium: Common errors](https://www.selenium.dev/documentation/webdriver/troubleshooting/errors/)
- [Selenium: Page Object Models](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/)
- [Playwright: Auto-waiting](https://playwright.dev/docs/actionability)
- [Playwright: Assertions](https://playwright.dev/docs/test-assertions)
- [Playwright: Page object models](https://playwright.dev/docs/pom)

## Гайды

- [Локаторы](docs/LOCATORS.md) — правила составления локаторов, XPath (`//` vs `/`, частичное совпадение), автогенерируемые атрибуты, советы.
- [Page Object](docs/PAGE_OBJECT.md) — паттерн, хранение локаторов, интерфейс страницы, одна страница — один класс, BasePage.
- [Открытие страницы](docs/PAGE_OPEN.md) — почему URL не гарантия готовности, `document.readyState` и стратегии загрузки, выбор "уникального" элемента.
- [Ожидания](docs/WAITING.md) — implicit vs explicit wait, expected conditions, кастомные условия, ожидание завершения действия, частые ошибки.

## Troubleshooting

- **`TimeoutException`** — условие не наступило за timeout: проверить locator,
  ожидаемое состояние и не заблокирован ли UI loader'ом/overlay.
- **`NoSuchElementException`** — элемента нет в DOM, он найден не в том frame
  или window context, либо locator устарел.
- **`StaleElementReferenceException`** — DOM перерисован; нужно найти элемент
  заново сразу перед действием, а не переиспользовать старую ссылку.
- **`ElementClickInterceptedException`** — клик перехватывает другой элемент:
  overlay, popup, анимация или нефиксированный loader.
- **`UnexpectedAlertPresentException`** — JavaScript alert открыт, а тест к нему
  не обработан; для unexpected dialogs можно настроить `unhandledPromptBehavior`.
- **`NoSuchWindowException` / `NoSuchFrameException`** — изменился context:
  окно закрыто или переключение frame выполнено неверно.

Полный справочник: [Selenium Understanding Common Errors](https://www.selenium.dev/documentation/webdriver/troubleshooting/errors/).

## Заметки

- Тесты ходят в живые песочницы, поэтому время прогона сетевое.
- `test_upload_page_and_dialog_window.py` зависит от ОС-диалога и `PyAutoGUI`,
  то есть запускается только на Windows и в окружении с активным desktop.
- Проект сознательно «ручной» по синхронизации (явные wait'ы, handles, sleep
  вокруг ОС-диалога) — это контрастный спарринг к Playwright-версии с
  auto-waiting, `expect_page()` и событиями `dialog`.