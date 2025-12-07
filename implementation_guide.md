# Детальна інструкція по реалізації додатку в MIT App Inventor

## Покрокова інструкція для початківців

---

## Частина 1: Підготовка (5-10 хвилин)

### Крок 1.1: Реєстрація
1. Відкрийте браузер (Chrome рекомендується)
2. Перейдіть на https://appinventor.mit.edu/
3. Натисніть кнопку **"Create Apps!"** у правому верхньому куті
4. Виберіть **"Continue with Google"**
5. Увійдіть через свій Google акаунт
6. Погодьтеся з умовами використання

### Крок 1.2: Перший запуск
1. Ви побачите "My Projects" (Мої проекти)
2. Натисніть **"Start new project"** або **"Create new project"**
3. Введіть назву: `StudyDiary` (без пробілів!)
4. Натисніть **OK**

### Крок 1.3: Знайомство з інтерфейсом
Ви побачите два основні режими:

**Designer (Дизайнер)** - ліва панель:
- **Palette** - компоненти (кнопки, текст, списки)
- **Viewer** - екран телефону (робоча область)
- **Components** - список доданих компонентів
- **Properties** - властивості вибраного компонента

**Blocks (Блоки)** - вкладка вгорі:
- Програмування логіки додатку
- Блочне програмування (як Scratch)

---

## Частина 2: Створення головного екрану (20-30 хвилин)

### Крок 2.1: Налаштування екрану
1. В режимі **Designer**
2. Клікніть на **Screen1** в списку Components
3. В Properties (праворуч) змініть:
   - **Title**: `Щоденник Навчання`
   - **AlignHorizontal**: `Center: 3`
   - **BackgroundColor**: натисніть і виберіть світло-сірий `#F5F5F5`
   - **ScreenOrientation**: `Portrait`

### Крок 2.2: Додавання заголовку
1. З **Palette** → **Layout** перетягніть **VerticalArrangement** на екран
2. Налаштуйте VerticalArrangement1:
   - **Width**: `Fill parent...`
   - **Height**: `Fill parent...`
   - **AlignHorizontal**: `Center: 3`

3. З **Palette** → **User Interface** перетягніть **Label** в VerticalArrangement1
4. Налаштуйте Label1:
   - Перейменуйте на **Label_Title** (клікніть Rename)
   - **Text**: `Щоденник Навчання`
   - **FontSize**: `24`
   - **FontBold**: ✅ (поставте галочку)
   - **TextColor**: `#4A90E2` (синій)
   - **Width**: `Fill parent...`
   - **TextAlignment**: `center: 1`

### Крок 2.3: Додавання дати
1. Додайте ще один **Label** в VerticalArrangement1
2. Налаштуйте Label2:
   - Перейменуйте на **Label_Date**
   - **Text**: `Сьогодні: `
   - **FontSize**: `16`
   - **Width**: `Fill parent...`
   - **TextAlignment**: `center: 1`

3. Додайте компонент **Clock** (з Palette → Sensors)
   - Він з'явиться внизу екрану як невидимий компонент

### Крок 2.4: Секція розкладу
1. Додайте **Label** для заголовку:
   - Назва: **Label_ScheduleHeader**
   - **Text**: `📅 Сьогоднішній розклад`
   - **FontSize**: `18`
   - **FontBold**: ✅

2. Додайте **ListView** (з Palette → User Interface):
   - Назва: **ListView_TodaySchedule**
   - **Height**: `200 pixels`
   - **Width**: `Fill parent...`
   - **BackgroundColor**: білий `#FFFFFF`

### Крок 2.5: Секція завдань
1. Додайте **Label**:
   - Назва: **Label_TasksHeader**
   - **Text**: `✓ Найближчі завдання`
   - **FontSize**: `18`
   - **FontBold**: ✅

2. Додайте **ListView**:
   - Назва: **ListView_UpcomingTasks**
   - **Height**: `150 pixels`
   - **Width**: `Fill parent...`
   - **BackgroundColor**: білий `#FFFFFF`

### Крок 2.6: Кнопки навігації
1. Додайте **HorizontalArrangement** (з Layout):
   - **Width**: `Fill parent...`
   - **AlignHorizontal**: `Center: 3`

2. В HorizontalArrangement додайте 4 **Button**:

   **Button1** (Розклад):
   - Назва: **Button_Schedule**
   - **Text**: `📅 Розклад`
   - **Width**: `23 percent`
   - **BackgroundColor**: `#4A90E2`
   - **TextColor**: білий `#FFFFFF`
   - **FontSize**: `14`

   **Button2** (Завдання):
   - Назва: **Button_Tasks**
   - **Text**: `✓ Завдання`
   - **Width**: `23 percent`
   - **BackgroundColor**: `#4A90E2`
   - **TextColor**: білий
   
   **Button3** (Оцінки):
   - Назва: **Button_Grades**
   - **Text**: `⭐ Оцінки`
   - **Width**: `23 percent`
   - **BackgroundColor**: `#4A90E2`
   - **TextColor**: білий
   
   **Button4** (Нотатки):
   - Назва: **Button_Notes**
   - **Text**: `📝 Нотатки`
   - **Width**: `23 percent`
   - **BackgroundColor**: `#4A90E2`
   - **TextColor**: білий

### Крок 2.7: Додавання бази даних
1. З **Palette** → **Storage** перетягніть **TinyDB**
   - Це невидимий компонент для збереження даних

---

## Частина 3: Програмування логіки (30-40 хвилин)

### Крок 3.1: Перехід до режиму Blocks
1. Натисніть кнопку **Blocks** у верхній частині екрану
2. Ви побачите список компонентів ліворуч
3. Справа - робоча область для блоків

### Крок 3.2: Ініціалізація екрану
1. Клікніть на **Screen1** в списку блоків
2. Перетягніть блок `when Screen1.Initialize`
3. Тепер додамо відображення дати:

   a) Клікніть на **Label_Date**
   b) Перетягніть `set Label_Date.Text to`
   c) Клікніть на **Clock1**
   d) Перетягніть `Clock1.FormatDate`
   e) З'єднайте блоки
   f) В `Clock1.FormatDate` вставте:
      - `instant`: Clock1.Now (з блоків Clock1)
      - `pattern`: текстовий блок з Built-in → Text → `" "` і напишіть `dd.MM.yyyy`

Має вийти:
```
when Screen1.Initialize
  set Label_Date.Text to Clock1.FormatDate
    instant: Clock1.Now
    pattern: "dd.MM.yyyy"
```

### Крок 3.3: Створення тестових даних
Додамо приклади розкладу для демонстрації:

1. В блок `when Screen1.Initialize` додайте:
2. Клікніть **ListView_TodaySchedule**
3. Перетягніть `set ListView_TodaySchedule.Elements to`
4. Клікніть **Lists** (Built-in)
5. Перетягніть `make a list`
6. Додайте кілька текстових блоків:
   - `09:00 - Вища математика (ауд. 201)`
   - `10:45 - Веб-програмування (ауд. 305)`
   - `12:30 - Англійська мова (ауд. 115)`

Аналогічно для завдань:
```
set ListView_UpcomingTasks.Elements to make a list
  - "Здати лаб. роботу №2 (до 10.12)"
  - "Підготуватись до контрольної (до 12.12)"
  - "Прочитати главу 5 (до 15.12)"
```

### Крок 3.4: Навігація між екранами

**Важливо:** Спочатку треба створити інші екрани!

1. Поверніться до **Designer**
2. Натисніть **Add Screen...** (вгорі)
3. Створіть екрани:
   - `ScheduleScreen`
   - `TasksScreen`
   - `GradesScreen`
   - `NotesScreen`

4. Поверніться до **Screen1** → **Blocks**

5. Додайте обробники кнопок:

**Кнопка Розклад:**
```
when Button_Schedule.Click
  open another screen screenName: "ScheduleScreen"
```

Для цього:
- Клікніть на Button_Schedule
- Перетягніть `when Button_Schedule.Click`
- З Built-in → Control перетягніть `open another screen`
- Додайте текстовий блок з назвою `"ScheduleScreen"`

Повторіть для інших кнопок:
```
when Button_Tasks.Click
  open another screen screenName: "TasksScreen"

when Button_Grades.Click
  open another screen screenName: "GradesScreen"

when Button_Notes.Click
  open another screen screenName: "NotesScreen"
```

---

## Частина 4: Екран розкладу (20 хвилин)

### Крок 4.1: Дизайн ScheduleScreen
1. В Designer виберіть **ScheduleScreen** (з випадаючого списку вгорі)
2. Додайте компоненти:

```
VerticalArrangement1
├── Label_Header (Text: "📅 Розклад занять", FontSize: 20, Bold: true)
├── HorizontalArrangement1
│   ├── Label (Text: "Оберіть день:")
│   ├── Spinner_Day (Elements: Понеділок, Вівторок, ..., Неділя)
├── ListView_Schedule (Height: 300 pixels)
├── HorizontalArrangement2
│   ├── Button_Add (Text: "➕ Додати пару")
│   ├── Button_Back (Text: "◀ Назад")
├── TinyDB1
```

**Додавання Spinner (випадаючий список):**
- Palette → User Interface → **Spinner**
- **ElementsFromString**: `Понеділок,Вівторок,Середа,Четвер,П'ятниця,Субота,Неділя`

### Крок 4.2: Логіка ScheduleScreen (Blocks)
1. Перейдіть в Blocks для ScheduleScreen

2. Завантаження даних:
```
when ScheduleScreen.Initialize
  set ListView_Schedule.Elements to TinyDB1.GetValue
    tag: "schedule_monday"
    valueIfTagNotThere: make a list
```

3. Зміна дня:
```
when Spinner_Day.AfterSelecting
  set ListView_Schedule.Elements to TinyDB1.GetValue
    tag: join("schedule_", Spinner_Day.Selection)
    valueIfTagNotThere: make a list
```

4. Кнопка Назад:
```
when Button_Back.Click
  close screen
```

---

## Частина 5: Екран завдань (20 хвилин)

### Крок 5.1: Дизайн TasksScreen
```
VerticalArrangement1
├── Label_Header (Text: "✓ Мої завдання")
├── ListView_Tasks (Height: 350 pixels)
├── HorizontalArrangement1
│   ├── TextBox_NewTask (Hint: "Нове завдання...", Width: 70%)
│   ├── Button_AddTask (Text: "➕", Width: 30%)
├── DatePicker_Deadline (інвізибельний, показує календар)
├── Button_Back
├── TinyDB1
```

### Крок 5.2: Логіка TasksScreen
```
when TasksScreen.Initialize
  set global taskList to TinyDB1.GetValue
    tag: "tasks"
    valueIfTagNotThere: make a list
  set ListView_Tasks.Elements to global taskList

when Button_AddTask.Click
  if TextBox_NewTask.Text != ""
    add item to list: global taskList
      item: join(TextBox_NewTask.Text, " (", DatePicker_Deadline.Instant, ")")
    TinyDB1.StoreValue
      tag: "tasks"
      valueToStore: global taskList
    set ListView_Tasks.Elements to global taskList
    set TextBox_NewTask.Text to ""

when ListView_Tasks.AfterPicking
  remove list item: global taskList
    index: ListView_Tasks.SelectionIndex
  TinyDB1.StoreValue
    tag: "tasks"
    valueToStore: global taskList
  set ListView_Tasks.Elements to global taskList
```

---

## Частина 6: Тестування додатку

### Спосіб 1: MIT AI2 Companion (Найкращий)
1. Встановіть додаток **MIT AI2 Companion** на Android телефон:
   - Google Play Store → "MIT AI2 Companion"

2. В App Inventor натисніть **Connect** → **AI Companion**
3. Відскануйте QR код або введіть 6-значний код
4. Додаток завантажиться на телефон за кілька секунд
5. Можете тестувати в реальному часі!

### Спосіб 2: Емулятор (якщо немає Android)
1. **Connect** → **Emulator**
2. Зачекайте завантаження емулятора (перший раз довго)
3. Додаток відкриється в емуляторі

### Спосіб 3: Збірка APK
1. **Build** → **Android App (.apk)**
2. Зачекайте 1-2 хвилини
3. Завантажте APK файл
4. Перенесіть на Android телефон
5. Встановіть (дозвольте встановлення з невідомих джерел)

---

## Частина 7: Експорт та здача роботи

### Крок 7.1: Збереження проекту
1. **Projects** → **Export selected project (.aia) to my computer**
2. Збережіть файл `StudyDiary.aia`
3. Це backup вашого проекту

### Крок 7.2: Створення посилання для викладача
1. **Projects** → **My Projects**
2. Клікніть правою кнопкою на проект
3. **Publish to Gallery** (якщо доступно)

АБО:

1. Збережіть APK файл
2. Завантажте на Google Drive
3. Зробіть посилання публічним

### Крок 7.3: Скріншоти
1. Відкрийте додаток на телефоні або в емуляторі
2. Зробіть скріншоти кожного екрану
3. Збережіть у папку `screenshots/`

### Крок 7.4: Відео (опціонально, але дуже добре)
1. Запишіть екран телефону (Screen Recorder)
2. Покажіть всі функції додатку
3. 1-2 хвилини вистачить
4. Завантажте на YouTube або Google Drive

---

## Частина 8: Поради та типові помилки

### ✅ Поради
- Регулярно зберігайте проект (Projects → Save)
- Тестуйте часто через AI Companion
- Давайте зрозумілі назви компонентам
- Використовуйте коментарі в блоках (правий клік → Add Comment)
- Створюйте backup (.aia файл)

### ❌ Типові помилки
1. **Назви без пробілів:** `StudyDiary` ✅ `Study Diary` ❌
2. **Регістр важливий:** `ScheduleScreen` ≠ `schedulescreen`
3. **Закрити екран:** використовуйте `close screen`, а не `open another screen`
4. **TinyDB на кожному екрані:** додайте окремий TinyDB компонент
5. **Перевіряйте пусті TextBox:** `if TextBox.Text != ""`

### 🐛 Відлагодження (Debugging)
- Використовуйте блок **Label** для виведення значень змінних
- Перевіряйте що зберігається в TinyDB через блок GetValue
- Do It - клікніть правою кнопкою на блок → "Do It" для виконання

---

## Частина 9: Розширення функціоналу (Додатково)

### Ідеї для покращення:
1. **Нагадування:** додайте Notifier для push-повідомлень
2. **Пошук:** TextBox + фільтрація ListView
3. **Статистика:** Charts (якщо є extension)
4. **Експорт даних:** File компонент для збереження у файл
5. **Темна тема:** кнопка перемикання кольорів
6. **Мови:** перемикач української/англійської

### Extensions (Розширення):
1. Завантажте з [MIT App Inventor Extensions](http://ai2.appinventor.mit.edu/reference/other/extensions.html)
2. **Import extension** → вибрати .aix файл
3. Використовуйте як звичайний компонент

---

## Частина 10: Чеклист здачі роботи

### 📋 Перевірте перед здачею:

#### Документація:
- [ ] README.md заповнений
- [ ] Опис ідеї додатку
- [ ] Список функцій
- [ ] Посилання на додаток або APK

#### Додаток:
- [ ] Працює без помилок
- [ ] Всі кнопки функціональні
- [ ] Дані зберігаються
- [ ] Інтерфейс зрозумілий
- [ ] Мінімум 4 екрани

#### Медіа:
- [ ] Скріншоти всіх екранів (5-7 штук)
- [ ] APK файл або посилання
- [ ] Відео демонстрація (бажано)

#### Здача:
- [ ] .aia файл (backup проекту)
- [ ] Документація в PDF або DOCX
- [ ] Посилання на Google Drive з усіма файлами

---

## Корисні посилання

### Офіційна документація:
- [MIT App Inventor Getting Started](https://appinventor.mit.edu/explore/get-started)
- [Component Reference](https://ai2.appinventor.mit.edu/reference/components/)
- [Blocks Editor](https://appinventor.mit.edu/explore/ai2/support/blocks)

### Відео уроки (українською):
- Пошукайте на YouTube: "MIT App Inventor українською"
- Англійською: "MIT App Inventor tutorial for beginners"

### Приклади:
- [App Inventor Gallery](https://gallery.appinventor.mit.edu/)
- Готові проекти для натхнення

### Допомога:
- [MIT App Inventor Forum](https://community.appinventor.mit.edu/)
- Stack Overflow: тег [app-inventor]

---

**Час на виконання:** 2-3 години (для новачків)
**Складність:** Легко-Середньо
**Результат:** Повноцінний мобільний додаток на Android

**Успіхів! 🚀**

