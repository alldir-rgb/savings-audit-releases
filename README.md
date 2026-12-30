# Savings Audit — installation and use

[English](#english) · [Русский](#русский) · [עברית](#עברית)

---

## English

### 1. Download

Open the [releases page](https://github.com/alldir-rgb/savings-audit-releases/releases/latest) and, under **Assets**,
download the file for your computer:

| Computer | File |
|---|---|
| Windows 10 or 11 | `SavingsAudit-<version>-windows.zip` |
| Mac with Apple chip (M1, M2, M3, M4) | `SavingsAudit-<version>-mac-arm64.zip` |
| Mac with Intel processor | `SavingsAudit-<version>-mac-x86_64.zip` |

Which Mac: Apple menu  → **About This Mac**. "Chip: Apple M…" means Apple chip; "Processor: Intel" means Intel.

### 2. Install on Windows

1. Right-click the downloaded zip → **Extract All** → **Extract**. Do not run anything from inside the zip.
2. In the extracted folder, open **SavingsAudit** and double-click **Install.exe**.
3. Choose the language (English, Русский or עברית) and click **Install the … version**.
4. Click **Open the app**. Shortcuts are on the desktop and in the Start menu.

No administrator rights are needed. The extracted folder can be deleted after installing.

*Without installing:* double-click **SavingsAudit.exe** in the extracted folder instead. The app then keeps its
data inside that folder, so the whole folder can be moved, for example to a USB stick.

### 3. Install on a Mac

1. Double-click the downloaded zip: **SavingsAudit** appears next to it.
2. Drag **SavingsAudit** into **Applications**.
3. The app is not distributed through the App Store, so macOS stops it the first time. Open **Terminal**
   (Applications → Utilities), paste this line and press Return:

       xattr -cr /Applications/SavingsAudit.app

4. Double-click **SavingsAudit** in Applications. If macOS still refuses: **System Settings → Privacy & Security**,
   scroll down and click **Open Anyway**.
5. Choose the language and click **Open the … version**.

### 4. License

On the first start the app shows a **computer code** like `ABCD-EFGH-IJKL`.

1. Click **Copy** and send the code to the app's developer.
2. You receive a **license key**: a long line that starts with `SA1.`.
3. Paste it into the **License key** field and click **Activate**.

The key works on that computer only. After moving to a new computer or reinstalling the system, ask for a new key.
To extend or replace the license later: **Settings → License → New license key**.

### 5. Updates

When a new version is out, a banner appears at the top a few seconds after the app starts.
**What's new** shows what changed. Your data is never touched by an update.

- **Windows:** click **Install**. The app closes, updates and opens again by itself.
- **Mac:** click **Download page**, download the new zip and replace the app in Applications (step 3).

Not waiting for the next start: **Settings → Updates → Check now**.

### 6. Uninstall

- **Windows:** Settings → Apps → Installed apps → **Savings Audit** → Uninstall. "Keep my data" is checked by
  default; the window then shows where the data stays.
- **Mac:** drag **SavingsAudit** from Applications to the Trash.

### 7. Where the data is

| | Folder |
|---|---|
| Windows, installed | `%LOCALAPPDATA%\SavingsAudit\data` |
| Windows, without installing | the `data` folder next to SavingsAudit.exe |
| Mac | `~/Library/Application Support/SavingsAudit/data` |

If something goes wrong, send the developer the file `logs\app.log` from that folder.

### 8. Backup

The data lives only on this computer. Keep a copy elsewhere: **Settings → Backup**.

1. Set the **backup password** (at least 8 characters) and keep it in a password manager. Without it nobody can open
   the copy, the developer included.
2. Click **Save a copy** and choose a place outside the computer: a USB stick or a cloud folder. Not the program's
   own folder: an update replaces it.
3. Once a month without a copy, a reminder appears at the top. **Later** hides it for a week; **Don't remind me**
   turns it off.

**Restore from a copy** (same block): choose the file and type its password if it differs from the saved one.
The current data is not deleted: it moves to a `before-restore-<date>` folder next to the data. A copy made by a
newer version of the program needs that version installed first. The license is not in the copy: on a new computer
ask for a new key (section 4).

### 9. AI analysis (optional)

The app can ask Claude about a finding or about a claim to an employer. This needs a Claude API key
(platform.claude.com → API Keys); the key's owner pays for the analyses.

1. **Settings → AI keys → Add key**: a name (for example "Family"), the key, the model and a PIN of 4–8 digits.
2. In each saver's card, **AI analysis**: choose the key and type its PIN. That saver's analyses are paid by this key.

The PIN is asked to choose a key for a saver or to change the key. Forgot the PIN: **Forgot the PIN?** and the whole
key reset it.

---

## Русский

### 1. Скачать

Откройте [страницу выпусков](https://github.com/alldir-rgb/savings-audit-releases/releases/latest) и в разделе
**Assets** скачайте файл для своего компьютера:

| Компьютер | Файл |
|---|---|
| Windows 10 или 11 | `SavingsAudit-<версия>-windows.zip` |
| Mac с чипом Apple (M1, M2, M3, M4) | `SavingsAudit-<версия>-mac-arm64.zip` |
| Mac с процессором Intel | `SavingsAudit-<версия>-mac-x86_64.zip` |

Какой у вас Mac: меню Apple  → **Об этом Mac**. «Чип: Apple M…» — чип Apple; «Процессор: Intel» — Intel.

### 2. Установка на Windows

1. Правой кнопкой по скачанному zip → **Извлечь все** → **Извлечь**. Ничего не запускайте прямо из zip.
2. В распакованной папке откройте **SavingsAudit** и дважды щёлкните **Install.exe**.
3. Выберите язык (English, Русский или עברית) и нажмите **Установить … версию**.
4. Нажмите **Открыть программу**. Ярлыки появятся на рабочем столе и в меню «Пуск».

Права администратора не нужны. Распакованную папку после установки можно удалить.

*Без установки:* вместо этого дважды щёлкните **SavingsAudit.exe** в распакованной папке. Тогда программа хранит
данные в этой же папке, и её целиком можно переносить, например на флешке.

### 3. Установка на Mac

1. Дважды щёлкните скачанный zip: рядом появится **SavingsAudit**.
2. Перетащите **SavingsAudit** в **Программы**.
3. Программа распространяется не через App Store, поэтому macOS в первый раз её не откроет. Откройте **Терминал**
   (Программы → Утилиты), вставьте строку и нажмите Return:

       xattr -cr /Applications/SavingsAudit.app

4. Дважды щёлкните **SavingsAudit** в «Программах». Если macOS всё равно отказывает: **Системные настройки →
   Конфиденциальность и безопасность**, внизу кнопка **Всё равно открыть**.
5. Выберите язык и нажмите **Открыть … версию**.

### 4. Лицензия

При первом запуске программа показывает **код компьютера** вида `ABCD-EFGH-IJKL`.

1. Нажмите **Скопировать** и отправьте код разработчику программы.
2. Вы получите **ключ лицензии** — длинную строку, начинающуюся с `SA1.`.
3. Вставьте его в поле **Ключ лицензии** и нажмите **Активировать**.

Ключ действует только на этом компьютере. После переезда на новый компьютер или переустановки системы попросите новый.
Продлить или заменить лицензию позже: **Настройки → Лицензия → Новый ключ лицензии**.

### 5. Обновления

Когда выходит новая версия, через несколько секунд после запуска сверху появляется плашка. **Что нового** покажет
изменения. Обновление никогда не затрагивает ваши данные.

- **Windows:** нажмите **Установить**. Программа закроется, обновится и сама откроется снова.
- **Mac:** нажмите **Страница загрузки**, скачайте новый zip и замените программу в «Программах» (шаг 3).

Не дожидаясь следующего запуска: **Настройки → Обновления → Проверить сейчас**.

### 6. Удаление

- **Windows:** Параметры → Приложения → Установленные приложения → **Аудит накоплений** → Удалить. Галочка
  «Сохранить мои данные» стоит по умолчанию; окно покажет, где остались данные.
- **Mac:** перетащите **SavingsAudit** из «Программ» в Корзину.

### 7. Где лежат данные

| | Папка |
|---|---|
| Windows, с установкой | `%LOCALAPPDATA%\SavingsAudit\data` |
| Windows, без установки | папка `data` рядом с SavingsAudit.exe |
| Mac | `~/Library/Application Support/SavingsAudit/data` |

Если что-то пошло не так, отправьте разработчику файл `logs\app.log` из этой папки.

### 8. Резервная копия

Данные хранятся только на этом компьютере. Держите копию в другом месте: **Настройки → Резервная копия**.

1. Задайте **пароль копии** (не короче 8 знаков) и сохраните его в менеджере паролей. Без него копию не откроет
   никто, в том числе разработчик.
2. Нажмите **Сохранить копию** и выберите место вне компьютера: флешку или папку облака. Не папку самой программы:
   её содержимое заменяется при обновлении.
3. Если копии не было месяц, сверху появится напоминание. **Позже** скроет его на неделю, **Не напоминать** —
   отключит.

**Восстановление из копии** (в том же блоке): выберите файл и введите пароль копии, если он отличается от
сохранённого. Текущие данные не удаляются: они переносятся в папку `before-restore-<дата>` рядом с данными. Для
копии, сделанной более новой версией программы, сначала установите эту версию. Лицензия в копию не входит: на новом
компьютере попросите новый ключ (раздел 4).

### 9. Разбор с ИИ (по желанию)

Программа умеет спрашивать Claude о замечании или о письме работодателю. Для этого нужен ключ Claude API
(platform.claude.com → API Keys); разборы оплачивает владелец ключа.

1. **Настройки → Ключи ИИ → Добавить ключ**: название (например, «Семья»), ключ, модель и ПИН-код из 4–8 цифр.
2. В карточке каждого вкладчика, блок **Разбор с ИИ**: выберите ключ и введите его ПИН-код. Разборы этого
   вкладчика оплачиваются этим ключом.

ПИН-код спрашивается, когда ключ выбирают вкладчику или меняют сам ключ. Забыли ПИН-код: **Забыли ПИН-код?** — его
сбрасывают, введя ключ целиком.

---

<div dir="rtl">

## עברית

### 1. הורדה

יש לפתוח את [דף הגרסאות](https://github.com/alldir-rgb/savings-audit-releases/releases/latest) ולהוריד מתוך
**Assets** את הקובץ המתאים למחשב:

| מחשב | קובץ |
|---|---|
| Windows 10 או 11 | `SavingsAudit-<גרסה>-windows.zip` |
| Mac עם שבב Apple ‏(M1, M2, M3, M4) | `SavingsAudit-<גרסה>-mac-arm64.zip` |
| Mac עם מעבד Intel | `SavingsAudit-<גרסה>-mac-x86_64.zip` |

איזה Mac יש לך: תפריט Apple  ← **אודות Mac זה**. "שבב: Apple M…" — שבב Apple; "מעבד: Intel" — ‏Intel.

### 2. התקנה ב-Windows

1. לחיצה ימנית על קובץ ה-zip שהורד ← **חלץ הכל** ← **חלץ**. אין להפעיל דבר מתוך ה-zip עצמו.
2. בתיקייה שחולצה יש לפתוח את **SavingsAudit** וללחוץ פעמיים על **Install.exe**.
3. יש לבחור שפה (English,‏ Русский או עברית) וללחוץ על **התקנת הגרסה ב…**.
4. יש ללחוץ על **פתיחת התוכנה**. קיצורי הדרך נמצאים בשולחן העבודה ובתפריט «התחל».

אין צורך בהרשאות מנהל. לאחר ההתקנה ניתן למחוק את התיקייה שחולצה.

*ללא התקנה:* במקום זאת ניתן ללחוץ פעמיים על **SavingsAudit.exe** בתיקייה שחולצה. במקרה זה התוכנה שומרת את
הנתונים באותה תיקייה, וניתן להעביר את התיקייה כולה, למשל בדיסק-און-קי.

### 3. התקנה ב-Mac

1. לחיצה כפולה על קובץ ה-zip שהורד: לצידו יופיע **SavingsAudit**.
2. יש לגרור את **SavingsAudit** אל **יישומים**.
3. התוכנה אינה מופצת דרך App Store, ולכן בפעם הראשונה macOS לא יפתח אותה. יש לפתוח את **Terminal**
   ‏(יישומים ← עזרים), להדביק את השורה וללחוץ Return:

       xattr -cr /Applications/SavingsAudit.app

4. לחיצה כפולה על **SavingsAudit** ב«יישומים». אם macOS עדיין מסרב: **הגדרות המערכת ← פרטיות ואבטחה**,
   בתחתית הדף **פתח בכל זאת**.
5. יש לבחור שפה וללחוץ על **פתיחת הגרסה ב…**.

### 4. רישיון

בהפעלה הראשונה התוכנה מציגה **קוד מחשב** בצורה `ABCD-EFGH-IJKL`.

1. יש ללחוץ על **העתקה** ולשלוח את הקוד למפתח התוכנה.
2. מתקבל **מפתח רישוי** — שורה ארוכה שמתחילה ב-`SA1.`.
3. יש להדביק אותו בשדה **מפתח רישוי** וללחוץ על **הפעלה**.

המפתח תקף במחשב זה בלבד. לאחר מעבר למחשב חדש או התקנה מחדש של המערכת יש לבקש מפתח חדש.
להארכה או להחלפה של הרישיון בהמשך: **הגדרות ← רישיון ← מפתח רישיון חדש**.

### 5. עדכונים

כשיוצאת גרסה חדשה, כמה שניות לאחר הפעלת התוכנה מופיע פס הודעה בראש המסך. **מה חדש** מציג את השינויים.
עדכון לעולם אינו פוגע בנתונים שלך.

- **Windows:** יש ללחוץ על **התקנה**. התוכנה תיסגר, תתעדכן ותיפתח מחדש מעצמה.
- **Mac:** יש ללחוץ על **לדף ההורדה**, להוריד את ה-zip החדש ולהחליף את התוכנה ב«יישומים» (שלב 3).

בלי לחכות להפעלה הבאה: **הגדרות ← עדכונים ← בדיקה עכשיו**.

### 6. הסרה

- **Windows:** הגדרות ← אפליקציות ← אפליקציות מותקנות ← **בדיקת חסכונות** ← הסרה. האפשרות «שמירת הנתונים שלי»
  מסומנת כברירת מחדל; החלון יציג היכן נשמרו הנתונים.
- **Mac:** יש לגרור את **SavingsAudit** מ«יישומים» אל הפח.

### 7. היכן נמצאים הנתונים

| | תיקייה |
|---|---|
| Windows, עם התקנה | `%LOCALAPPDATA%\SavingsAudit\data` |
| Windows, ללא התקנה | התיקייה `data` ליד SavingsAudit.exe |
| Mac | `~/Library/Application Support/SavingsAudit/data` |

אם משהו לא עובד, יש לשלוח למפתח את הקובץ `logs\app.log` מאותה תיקייה.

### 8. גיבוי

הנתונים נשמרים במחשב זה בלבד. כדאי לשמור עותק במקום אחר: **הגדרות ← גיבוי**.

1. יש להגדיר **סיסמת גיבוי** (לפחות 8 תווים) ולשמור אותה במנהל סיסמאות. בלעדיה אף אחד לא יוכל לפתוח את הגיבוי,
   גם לא המפתח.
2. יש ללחוץ על **שמירת גיבוי** ולבחור מקום מחוץ למחשב: דיסק-און-קי או תיקיית ענן. לא את תיקיית התוכנה עצמה:
   התוכן שלה מוחלף בעת עדכון.
3. אם לא נשמר גיבוי במשך חודש, מופיעה תזכורת בראש המסך. **מאוחר יותר** מסתיר אותה לשבוע, **לא להזכיר** מבטל
   אותה.

**שחזור מגיבוי** (באותו חלק): יש לבחור את הקובץ ולהזין את סיסמת הגיבוי, אם היא שונה מהשמורה. הנתונים הנוכחיים
אינם נמחקים: הם מועברים לתיקייה `before-restore-<תאריך>` ליד הנתונים. לגיבוי שנוצר בגרסה חדשה יותר של התוכנה
יש להתקין קודם את אותה גרסה. הרישיון אינו נכלל בגיבוי: במחשב חדש יש לבקש מפתח חדש (סעיף 4).

### 9. ניתוח בעזרת AI (לבחירה)

התוכנה יכולה לשאול את Claude על ממצא או על מכתב למעסיק. לשם כך נדרש מפתח Claude API
‏(platform.claude.com ← API Keys); את הניתוחים משלם בעל המפתח.

1. **הגדרות ← מפתחות AI ← הוספת מפתח**: שם (למשל «משפחה»), המפתח, המודל וקוד PIN בן 4–8 ספרות.
2. בכרטיס של כל חוסך, בחלק **ניתוח בעזרת AI**: יש לבחור את המפתח ולהזין את קוד ה-PIN שלו. הניתוחים של חוסך זה
   משולמים במפתח זה.

קוד ה-PIN נדרש כדי לבחור מפתח עבור חוסך או לשנות את המפתח. שכחת את קוד ה-PIN: **שכחת את קוד ה-PIN?** — מאפסים
אותו על ידי הזנת המפתח במלואו.

</div>
