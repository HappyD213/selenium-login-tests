# Page object

Page Object (Page Object Pattern / Page Object Model) — это архитектурный паттерн в автоматизации тестирования, при котором каждая страница (или ее логическая часть: форма, модальное окно, таблица и т.д.) представляется в виде отдельного класса.

Все локаторы и действия инкапсулируются внутри класса, поэтому при изменении верстки или поведения интерфейса изменения вносятся в одном месте, без необходимости корректировать тесты.

## Хранение локаторов

В проектах можно иногда встретить два подхода:

- отдельные классы, предназначенные исключительно для хранения локаторов
- "служебные" локаторы прямо внутри методов страницы

Оба подхода имеют недостатки.

Создание отдельного класса только для локаторов усложняет структуру проекта и не имеет практической пользы.

Встраивание локаторов внутрь методов делает их недоступными для повторного использования в других методах страницы. Из-за этого невозможно переиспользовать один и тот же локатор в разных методах страницы, что приводит либо к дублированию дополнительных свойств, либо к дублированию кода. Кроме того, это усложняет поиск и изменение нужных локаторов при необходимости внесения корректных изменений.

Рекомендуемый подход — хранить локаторы в том же классе, с которым они связаны. Это:

- сохраняет логическую связность
- обеспечивает единое место изменения
- позволяет переиспользовать локаторы внутри класса
- делает структуру кода предсказуемой

Локатор является частью страницы, а не самостоятельной сущностью.

```python
class LoginPage:
    # Локаторы
    LOGIN_INPUT = (By.ID, "login")
    PASSWORD_INPUT = (By.ID, "password")
    SUBMIT_BUTTON = (By.XPATH, "//button[@type='submit']")
    ERROR_MESSAGE = (By.XPATH, "//div[contains(@class, 'error')]")

    # Методы страницы
```

## Интерфейс страницы

Интерфейс Page Object должен описывать действия, характерные для конкретной страницы, а не универсальные операции над элементами.

Пример некорректной реализации:

```python
class LoginPage:
    def __init__(self, driver, timeout=10):
        self.driver = driver
        self.wait = WebDriverWait(driver, TIMEOUT)

    def click(self, locator):
        self.wait.until(
            EC.element_to_be_clickable(locator)
        ).click()

    def send_keys(self, locator, value):
        self.wait.until(
            EC.visibility_of_element_located(locator)
        ).send_keys(value)

    def get_text(self, locator):
        return self.wait.until(
            EC.presence_of_element_located(locator)
        ).text
```

Такая реализация превращает `LoginPage` в универсальную обертку над низкоуровневым API Selenium / WebDriver. Методы перестают быть методами страницы и становятся универсальными операциями над элементами.

В результате объект `LoginPage` больше не описывает поведение страницы логина. Его можно использовать для взаимодействия с любым элементом, передав локатор извне, что нарушает границы ответственности Page Object.

```python
# Локатор из PaymentPage
PAY_BUTTON = (By.ID, "pay")

login_page = LoginPage(driver)
# Взаимодействие с элементом страницы оплаты через LoginPage
login_page.click(PAY_BUTTON)
```

## Правильный подход

Методы Page Object должны отражать бизнес-смысл взаимодействия с конкретной страницей:

```python
class LoginPage:
    LOGIN_INPUT = (By.ID, "login")
    PASSWORD_INPUT = (By.ID, "password")
    SUBMIT_BUTTON = (By.ID, "submit")
    ERROR_MESSAGE = (By.ID, "error")

    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, TIMEOUT)

    def login(self, username: str, password: str):
        self.wait.until(
            EC.visibility_of_element_located(self.LOGIN_INPUT)
        ).send_keys(username)

        self.wait.until(
            EC.visibility_of_element_located(self.PASSWORD_INPUT)
        ).send_keys(password)

        self.wait.until(
            EC.element_to_be_clickable(self.SUBMIT_BUTTON)
        ).click()

    def get_error_text(self) -> str:
        return self.wait.until(
            EC.visibility_of_element_located(self.ERROR_MESSAGE)
        ).text

    def is_submit_enabled(self) -> bool:
        return self.wait.until(
            EC.presence_of_element_located(self.SUBMIT_BUTTON)
        ).is_enabled()
```

## Страница не должна открывать сама себя

Page Object не должен содержать логику навигации, например вызов `driver.get(url)`. Страница описывает только контент и поведение элементов, находящихся на ней, а не способ перехода к ней.

Навигация не входит в ответственность Page Object по следующим причинам:

- один и тот же URL может приводить к разным страницам
- одна и та же страница может быть доступна по нескольким URL
- класс может представлять не полноценную страницу, а её часть (модальное окно, sidebar, header, таблица и т.д.)

Таким образом, Page Object должен инкапсулировать взаимодействие с интерфейсом, но не управлять навигацией. Навигация должна находиться на уровне теста или в рамках отдельных методов/классов.

## Одна страница - один класс

Каждая страница должна быть представлена отдельным классом. Page Object описывает конкретное состояние интерфейса, поэтому один класс соответствует одной странице (или её логически завершённой части).

Если в результате выполнения метода происходит переход на другую страницу, это означает смену контекста. В таком случае дальнейшее взаимодействие должно выполняться уже через новый Page Object.

```python
class LoginPage:
    def submit(self):
        self.wait.until(
            EC.element_to_be_clickable(self.SUBMIT_BUTTON)
        ).click()

        dashboard_page = DashboardPage(self.driver)
        dashboard_page.wait_for_open()
        return dashboard_page
```

Метод `submit()` возвращает объект новой страницы, поскольку после нажатия кнопки контекст изменился.

Однако возврат нового Page Object не является обязательным требованием. Альтернативный подход — создать объект следующей страницы непосредственно в тесте:

```python
login_page.submit()
dashboard_page = DashboardPage(driver)
dashboard_page.wait_for_open()
```

Оба варианта допустимы. Главное — после перехода на новую страницу дальнейшее взаимодействие должно выполняться через соответствующий Page Object, а не через класс предыдущей страницы.

## BasePage

Класс базовой страницы может содержать логику, общую для **всех** страниц. Однако размещение универсальных методов вида:

- `click(locator)`
- `send_keys(locator, value)`
- `get_text(locator)`

в `BasePage` недопустимо, поскольку эти методы будут унаследованы всеми страницами и снова превратят Page Object в универсальную обертку над низкоуровневым API Selenium. Подробнее об этом - выше.

Ниже приведен минимальный пример базового класса, который решает одну задачу - предоставляет единый механизм ожидания открытия страницы через уникальный элемент:

🕥 [Ожидание открытия страницы](PAGE_OPEN.md)

```python
class BasePage:
    UNIQUE_ELEMENT = None  # должен быть переопределен в дочерних классах

    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, TIMEOUT)

    def wait_for_open(self):
        self.wait.until(
            EC.presence_of_element_located(self.UNIQUE_ELEMENT)
        )
```