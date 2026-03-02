# SupplierFinder 📋

מערכת לחיפוש והשוואת הצעות מחיר מספקים לאירועי גיבוש בישראל.

## תכונות

- 🔍 **חיפוש חכם** — לפי שם ספק, סוג אירוע, מיקום או פעילות
- 📊 **10 הצעות מחיר מובנות** — חולצו מ-PDF, Word, Email
- 📄 **צפייה בהצעה המקורית** — צרף PDF וצפה ישירות באפליקציה
- 📤 **העלאת קבצים** — העלה הצעות חדשות ו-AI יחלץ את הנתונים
- ✨ **חיפוש AI** — מצא ספקים חדשים עם Claude API
- ⭐ **דירוג ומיון** — דרג ספקים ומיין לפי מחיר, משתתפים ועוד
- 📱 **רספונסיבי** — עובד על מובייל ודסקטופ

## שימוש

### GitHub Pages (הכי פשוט)

1. צור ריפו חדש ב-GitHub
2. העלה את `index.html`
3. הפעל GitHub Pages ב-Settings → Pages → Source: main branch
4. האתר זמין ב: `https://YOUR-USERNAME.github.io/REPO-NAME/`

### לוקלית

פתח את `index.html` בדפדפן — זה הכל, אין צורך בשרת.

## טכנולוגיות

- React 18 (CDN)
- Babel Standalone (transpilation בדפדפן)
- Anthropic Claude API (חיפוש AI + חילוץ מסמכים)
- CSS Variables + Dark Theme
- קובץ HTML יחיד — Zero dependencies

## מבנה

```
index.html          ← כל האפליקציה בקובץ אחד
supplier-finder.jsx ← גרסת React (לפיתוח עם bundler)
README.md           ← הקובץ הזה
```

## רישיון

MIT
