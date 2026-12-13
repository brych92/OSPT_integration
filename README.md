# OSPT Integration для QGIS

**Українська** · [English](README.en.md) · [Завантажити реліз](https://github.com/brych92/OSPT_integration/releases/latest)

Модуль об’єднує команди кількох Python-плагінів QGIS в одному меню **Плагіни OSPT** і на одній **Панелі OSPT**. Кожен плагін постачає власну копію модуля. Користувач може приховати будь-яку кнопку й надалі запускати команду з меню.

## 1. Додайте модуль до плагіна

Завантажте `OSPT_integration_1.0.0.zip` зі [сторінки v1.0.0](https://github.com/brych92/OSPT_integration/releases/tag/v1.0.0). Це архів для розробників. У менеджері плагінів QGIS його встановлювати не потрібно.

Скопіюйте **файл `OSPT_integration.py` і всю папку `OSPT_integration/`** поруч із модулем вашого плагіна. Включіть обидва до збірки плагіна. Збережіть регістр назв. Папка містить лише іконки, без `__init__.py`.

```text
my_plugin/
├── __init__.py
├── metadata.txt
├── plugin.py
├── OSPT_integration.py
└── OSPT_integration/
    ├── OSPT_icon.png
    ├── ospt_about.svg
    ├── ospt_heart.svg
    └── ospt_settings.svg
```

## 2. Зареєструйте команду

У прикладі використано готову дію QGIS «Показати повний екстент». У своєму класі плагіна підставте власну `QAction` з уже підключеним обробником. Якщо методи `initGui()` і `unload()` уже є, додайте виклики до них.

```python
from .OSPT_integration import uaSPT


class MyPlugin:
    def __init__(self, iface):
        self.iface = iface
        self.ospt = None

    def initGui(self):
        self.ospt = uaSPT(
            iface=self.iface,
            plugin_id="my_plugin",
            plugin_menu_name="My Plugin",
        )
        self.ospt.add_action("zoom_full", self.iface.actionZoomFullExtent(), toolbar=True)

    def unload(self):
        if self.ospt is not None:
            self.ospt.unload()
            self.ospt = None
```

Виберіть унікальний `plugin_id` для плагіна й окремий `item_id` для кожного елемента, включно з вкладеними. Зберігайте ці ідентифікатори між версіями й перекладами. За ними модуль відновлює видимість кнопок. Під час вивантаження спочатку викличте `self.ospt.unload()`, потім звільніть власні дії та меню. Дії QGIS залиште у власності QGIS.

## 3. Перевірте результат у QGIS

1. Увімкніть плагін. Перевірте команду в **Плагіни → Плагіни OSPT** і на панелі OSPT. Якщо панель вимкнена, увімкніть її в переліку панелей QGIS.
2. У меню OSPT виберіть **Налаштувати панель…** і зніміть прапорець команди. Кнопка зникне, а команда залишиться в меню.
3. Перезавантажте плагін. Перевірте, що вибір зберігся, а команда в меню одна. Натисніть **Відновити стандартну видимість**, щоб повернути початкові налаштування кнопок.

## Меню й кнопки

Одна команда відображається безпосередньо в меню OSPT. Кілька команд верхнього рівня автоматично групуються під назвою `plugin_menu_name`. За замовчуванням `toolbar=False` додає команду лише в меню. Щоб згрупувати кілька команд під однією кнопкою, створіть підменю.

```python
# У initGui() після створення self.ospt
tools = self.ospt.add_submenu("tools", "My tools", toolbar=True)
tools.add_action("run", self.run_action)
tools.add_separator()
tools.add_action("settings", self.settings_action)
```

| Завдання | Як реалізувати |
| --- | --- |
| Показати готове меню `QMenu` | `self.ospt.add_menu("sources", self.sources_menu, toolbar=True)` |
| Наповнювати меню під час відкриття | Підключіть обробник `aboutToShow` і передайте `lazy=True` в `add_menu()`. Порожнє статичне меню вимкнене. |
| Залишити основну команду й додати стрілку меню | Викличте `action.setMenu(menu)` перед `add_action()`. Натискання кнопки виконує команду, стрілка відкриває меню. |
| Додати спочатку приховану кнопку | Передайте `toolbar=True, default_visible=False`. Збережений вибір користувача має пріоритет. |
| Зняти кнопку з панелі й залишити команду в меню | `self.ospt.update_item("zoom_full", toolbar=False)` |
| Вилучити команду або ціле підменю | `self.ospt.remove_item("tools")` вилучає також дочірні елементи. |

Змінюйте текст, іконку, стан і доступність у вихідній `QAction`. Метод `update_item()` приймає лише `toolbar`, `default_visible`, `lazy` та `parent_id`. Для переміщення використайте ID підменю, створеного через `add_submenu()`, або `None` для повернення в корінь. Щоб замінити об’єкт зі збереженням ID, спершу викличте `remove_item()`.

### Віджети на панелі

Для `QWidgetAction` з `defaultWidget()` укажіть окрему дію для меню. Наприклад, кнопка в меню може відкрити діалог вибору режиму.

```python
self.ospt.add_widget_action(
    "mode", self.mode_widget_action, menu_action=self.open_mode_action
)
```

Один віджет може належати лише одній панелі. Для віджета, який створюється заново, використайте `add_widget_adapter("mode", adapter, menu_action=self.open_mode_action)`. Адаптер реалізує `create(parent)`, `save(widget)`, `restore(widget, state)` та `release(widget)`.

## Оновлення й сумісність

- **Реліз 1.0.0 · API 1 · реалізація 14.** Оновлюйте файл і ресурси разом. Сумісні копії в одному вікні QGIS використовують спільний контролер. Новіша реалізація може прийняти реєстрації старішої без дублювання меню й панелі.
- Під час переходу з `ua_SPT.py` замініть стару реєстрацію викликами `uaSPT`. Команди інших плагінів із `ua_spt_menu` та `ua_spt_panel` відображаються автоматично. Для старих команд без стабільних ID видимість зберігається лише на час сеансу.
- Модуль використовує `qgis.PyQt`. Службові написи українські для локалі QGIS `uk`, англійські для решти. Переклад команд забезпечує плагін. Налаштування профілю зберігаються під ключем `OSPT/toolbar/v1/`.
- Ізольовані тести PyQGIS і Qt пройдено у Windows з QGIS 3.28.15, 3.44.11, 4.0.3 і 4.4.0. Перевірте готовий плагін у своєму середовищі QGIS Desktop.

[OSPT в Україні](https://ospt.in.ua/?utm_source=qgis_ospt_plugin) · © 2026 Stepan Brych · [GPL-3.0-or-later](LICENSE)
