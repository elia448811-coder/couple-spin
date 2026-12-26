# AGENTS.md — Couple Spin | ספין זוגי (`couple-spin`)

הנחיות קבועות לסוכני ענן (Antigravity Remote Agents) ולעבודה מקומית עבור **אליה נאמן**.

## 1. תקשורת וכללי ברזל
- **שפה וסגנון:** עברית טבעית, פשוטה, קצרה וישירה. הפרד בין **ממצא שאומת עכשיו**, **מידע היסטורי** ו**המלצה**.
- **תצוגה מקדימה בעיצוב:** בכל שינוי עיצוב או UI, הצג קודם תצוגה מקדימה לאישור אליה לפני שינוי בייצור.
- **אבטחה וסודות:** אין להדפיס או לשמור מפתחות API/סודות בקוד או בצ'אט. השירותים **Cloudflare**, **Sentry** ו־**Stripe** אינם בשימוש.

## 2. ארכיטקטורה ותלויות משותפות עם `double-game`
- **תפקיד המערכת:** לקוח המשחק הזוגי (`couple-spin`) המתארח ב־Firebase Hosting בכתובת `https://couple-spin-dd845.web.app`.
- **שרת החדרים:** פעולות החדרים המשותפים עוברות דרך השרת של **`double-game`** ב־Vercel (`https://double-game-black.vercel.app`, מאגר `elia448811-coder/double-game`), מול פרויקט Firebase המשותף `double-game-dd845`. בתקלות הצטרפות לחדר יש לבדוק את שני המאגרים יחד.

## 3. יעדי ענן ופריסה
- **GitHub:** מאגר `elia448811-coder/couple-spin`, ענף ייצור `main`.
- **Firebase Hosting:** פרויקט `double-game-dd845`, אתר `couple-spin-dd845` (`https://couple-spin-dd845.web.app`).
- **שרת חדרים משלים ב־Vercel:** פרויקט `double-game` בצוות `elia448811-coders-projects`.

## 4. נוהל תיקון ובדיקה בענן (כשהמחשב של אליה מכובה)
1. הרץ בדיקות ושערי איכות לפני כל דחיפה:
   ```bash
   npm run lint
   npm test
   npm run build
   node scripts/check-bundle-budget.mjs
   ```
2. דחוף לענף משימה + PR או ל־`main` בתיקון מאושר, וודא ש־`CI` ו־`Deploy` ב־GitHub Actions עברו בהצלחה.
