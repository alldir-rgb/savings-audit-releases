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

### 4. Licence

On the first start the app shows a **computer code** like `ABCD-EFGH-IJKL`.

1. Click **Copy** and send the code to the app's developer.
2. You receive a **licence key**: a long line that starts with `SA1.`.
3. Paste it into the **License key** field and click **Activate**.

The key works on that computer only. After moving to a new computer or reinstalling the system, ask for a new key.

### 5. Updates

When a new version is out, a banner appears at the top a few seconds after the app starts.
**What's new** shows what changed. Your data is never touched by an update.

- **Windows:** click **Install**. The app closes, updates and opens again by itself.
- **Mac:** click **Download page**, download the new zip and replace the app in Applications (step 3).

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

### 5. Обновления

Когда выходит новая версия, через несколько секунд после запуска сверху появляется плашка. **Что нового** покажет
изменения. Обновление никогда не затрагивает ваши данные.

- **Windows:** нажмите **Установить**. Программа закроется, обновится и сама откроется снова.
- **Mac:** нажмите **Страница загрузки**, скачайте новый zip и замените программу в «Программах» (шаг 3).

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

### 5. עדכונים

כשיוצאת גרסה חדשה, כמה שניות לאחר הפעלת התוכנה מופיע פס הודעה בראש המסך. **מה חדש** מציג את השינויים.
עדכון לעולם אינו פוגע בנתונים שלך.

- **Windows:** יש ללחוץ על **התקנה**. התוכנה תיסגר, תתעדכן ותיפתח מחדש מעצמה.
- **Mac:** יש ללחוץ על **לדף ההורדה**, להוריד את ה-zip החדש ולהחליף את התוכנה ב«יישומים» (שלב 3).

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

</div>
