---
name: cloud-remote-hotfix
description: נוהל תיקון, בדיקה ופריסה מרחוק בענן עבור Couple Spin בזמן שהמחשב המקומי של אליה מכובה.
---
# נוהל תיקון מרחוק בענן — `couple-spin`

1. **סנכרון והתקנה:**
   - `git fetch origin && git status -sb`
   - `npm ci`
2. **תלות קריטית:**
   - פעולות חדרים פונות לשרת `double-game` ב־Vercel (`https://double-game-black.vercel.app`) ולפרויקט Firebase ‏`double-game-dd845`.
3. **אימות חובה לפני דחיפה:**
   ```bash
   npm run lint
   npm test
   npm run build
   node scripts/check-bundle-budget.mjs
   ```
4. **דחיפה ובקרת CI:**
   - דחוף לענף משימה + PR או ל־`main` ואמת ש־`CI` ו־`Deploy` ב־GitHub Actions הסתיימו ב־`success`.
