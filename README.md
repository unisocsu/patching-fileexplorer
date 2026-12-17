# File Explorer – פרויקט מתוקן לאחר דה-קומפילציה

תיקון של אפליקציית **File Explorer** (`com.fileexplorer`) שפורקה באמצעות jadx וקרסה בעלייה במכשירי Android ישנים (לפני API 23).

## הבעיה

```
java.lang.NoSuchMethodError: com.fileexplorer.ui.MainActivity.checkSelfPermission
    at com.fileexplorer.ui.MainActivity.hasPerms(MainActivity.kt:475)
    at com.fileexplorer.ui.MainActivity.onCreate(MainActivity.kt:124)
```

`checkSelfPermission()` ו-`requestPermissions()` (ללא `ContextCompat`) קיימות רק מ-API 23 (Android 6.0) ומעלה. במכשיר עם גרסה ישנה יותר השיטות אינן קיימות כלל ברמת ה-runtime, מה שגורם ל-`NoSuchMethodError` מיד עם עליית האפליקציה.

## התיקון

בקובץ `app/src/main/java/com/fileexplorer/ui/MainActivity.java`, בפונקציות `hasPerms()` ו-`requestPerms()`, נוספה בדיקת `Build.VERSION.SDK_INT >= 23` לפני הקריאה לשיטות האלה. מתחת ל-API 23 ההרשאות ניתנות אוטומטית בזמן ההתקנה (דרך ה-Manifest), ולכן `hasPerms()` פשוט מחזיר `true` ו-`requestPerms()` קורא ישירות ל-`initNav()`.

## מה יש בריפו

הריפו מכיל קובץ ZIP אחד – `fileexplorer_fixed_project.zip` – שבתוכו פרויקט Android מלא (`output_project1/`):

- `app/src/main/java/com/fileexplorer/ui/MainActivity.java` – ה-Activity המתוקן
- `build.gradle` – הוגדר בערכי בסיס: `compileSdk 34`, `minSdk 16`, `targetSdk 34`, ותלות ב-`kotlin-stdlib`
- `FIX_README.md` – ההסבר המלא על הבעיה והתיקון

## אזהרות לפני בנייה (מתוך `FIX_README.md`)

1. הקוד יצא מדה-קומפילציה (jadx) ולא מקוד מקור מקורי, והוא ממיר קבצי Kotlin ל-Java אך עדיין קורא למחלקות ה-runtime של Kotlin (`Intrinsics`, `Function0/1/2`, `Unit`, `Pair` וכו') – ייתכן שיהיה צורך לכוונן גרסאות.
2. קבצים נוספים (`FileAdapter`, `FileExplorerViewModel`, `FileRepository` וכו') לא נבדקו/תוקנו – ייתכנו קריסות דומות באחרים במכשירים ישנים.
3. קבצי המשאבים (`res/`) מ-jadx לעיתים חלקיים – כדאי לוודא שכל ה-drawables/layouts/strings קיימים לפני build.
4. אם ה-build נכשל בשגיאות רבות, לרוב יעיל יותר לתקן ישירות את ה-`.smali` בתוך ה-APK המקורי.

## בנייה

חלצו את `fileexplorer_fixed_project.zip`, פתחו את תיקיית `output_project1` ב-Android Studio (או הריצו Gradle) ובנו APK.
