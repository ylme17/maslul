# מסלול (Maslul)

אפליקציית אנדרואיד לריצה, בעברית: מעקב GPS אמין, מאמן קולי ותוכנית אימונים אישית.

> המאגר הזה מכיל **רק גרסאות להורדה** (קובץ APK, הודעה ורישיונות). אין בו קוד מקור, והאפליקציה אינה זמינה ב-Google Play.

## מה יש בה

- **הקלטת ריצה** עם GPS מסונן ומרחק וקצב יציבים, שממשיכה לעבוד גם כשהמסך כבוי (שירות חזית עם התראה).
- **תוכנית אימונים אישית**: אתם מזינים יעד (מרחק, תאריך, כמה ימים בשבוע), והאפליקציה אומרת בכנות אם היעד ריאלי ובונה תוכנית שמכבדת עומס, התאוששות והפסקות.
- **מאמן קולי בעברית** שמנחה אימון שלב אחר שלב, בלי צורך להסתכל על המסך.
- **אימוני כוח** קצרים כחלק מהתוכנית, עם טיימר מנוחה והנחיה קולית.
- **היסטוריה**: כל ריצה עם מסלול על מפה ומדדים; ייבוא ריצה מקובץ GPX.
- **דופק** מרצועת חזה בלוטות' (אופציונלי).
- **סנכרון ליומן** של הטלפון ותזכורות לאימון (אופציונלי).
- **גיבוי ושחזור** לקובץ, ובדיקת עדכונים מתוך האפליקציה.

האפליקציה בעברית בלבד, וכל המסכים מימין לשמאל.

## דרישות

- אנדרואיד 12 ומעלה, מעבד 64 ביט (arm64-v8a).
- **Google Play services** (לשירותי מיקום). בטלפון בלעדיו האפליקציה מותקנת, אבל אי אפשר להקליט בה ריצה.
- הנחיות קוליות דורשות מנוע דיבור עם קול בעברית (בדרך כלל זה של Google).
- נבדקה על טלפוני שיאומי וסמסונג. טלפונים של יצרנים אחרים עלולים להגביל עבודה ברקע: בהגדרות האפליקציה יש מסך הכנת הטלפון לריצה.

## הורדה והתקנה

1. פתחו את [דף הגרסאות](https://github.com/ylme17/maslul/releases/latest) והורידו את קובץ ה-APK (`maslul-<גרסה>-arm64-v8a.apk`).
2. פתחו את הקובץ בטלפון. אנדרואיד יבקש לאפשר התקנה ממקורות לא ידועים לאפליקציה שפתחה אותו (הדפדפן או מנהל הקבצים): אשרו.
3. Play Protect עלול להזהיר שהאפליקציה לא מגיעה מ-Google Play. אפשר להמשיך ולהתקין.
4. בהפעלה הראשונה האפליקציה מלווה אתכם בהכנת הטלפון (הרשאות מיקום והתראות, חיסכון בסוללה).

**אימות הקובץ (אופציונלי):** בדף כל גרסה מופיעים SHA-256 של קובץ ה-APK ושל תעודת החתימה, וקובץ `.sha256` לצידו.

## עדכון

מורידים את הקובץ החדש ומתקינים אותו מעל הישן; הנתונים נשמרים. בתוך האפליקציה: פרופיל, מה חדש, **בדיקת עדכונים**. הכפתור קורא מ-GitHub את הגרסה האחרונה ומציע קישור לדף ההורדות. האפליקציה אינה בודקת עדכונים בעצמה ואינה מורידה או מתקינה כלום בעצמה.

**הסרת האפליקציה מוחקת את כל הנתונים שלה.** לפני הסרה, גבו מתוך האפליקציה (פרופיל, גיבוי).

## פרטיות

- הריצות, המסלולים, הדופק והתוכניות נשמרים **בטלפון שלכם בלבד**. אין שרת, אין חשבון, אין פרסומות ואין ניתוח שימוש.
- האפליקציה לא שולחת דבר למפתח מעצמה. יומן תקלות נשלח רק אם אתם לוחצים בעצמכם על כפתור שליחה.
- הנתונים היחידים שיוצאים מהטלפון בלי שליחה ידנית: אריחי המפה (כשצופים במסלול) מגיעים משרת מפות של צד שלישי, ובדיקת העדכונים פונה ל-GitHub אחרי לחיצה שלכם. בשני המקרים השרת רואה את כתובת ה-IP שלכם.
- הפירוט המלא בסעיף 6 של [ההודעה](NOTICE.md).

## תמיכה

דיווח על תקלה ושאלות: maslul.support@gmail.com. אין התחייבות לתגובה או לזמן תגובה.

## רישיון ואחריות

זו אינה תוכנה בקוד פתוח: כל הזכויות שמורות, והשימוש מותר לשימוש אישי ולא מסחרי בלבד. האפליקציה ניתנת "כמות שהיא", **אינה ייעוץ רפואי או כושר**, והשימוש בה על אחריותכם. הנוסח המחייב, בעברית ובאנגלית, ב-[NOTICE.md](NOTICE.md). רישיונות הרכיבים של צד שלישי ב-`THIRD_PARTY.txt` שבכל גרסה.

---

## English summary

**Maslul** is a Hebrew-only, right-to-left Android running app: reliable GPS tracking (also with the screen off), a personal training plan with an honest feasibility check, a Hebrew voice coach, short strength sessions, history with route maps, GPX import, optional Bluetooth heart-rate strap, calendar sync, and backup.

This repository holds **releases only** (an APK, the notice and the licenses); there is no source code and the app is not on Google Play.

- **Requires** Android 12+, a 64-bit ARM phone and Google Play services (location). Without Google Play services the app installs but cannot record a run.
- **Install:** download the APK from the [latest release](https://github.com/ylme17/maslul/releases/latest), allow installs from your browser or file manager when Android asks, and continue past Play Protect's notice. Each release lists the SHA-256 of the APK and of the signing certificate.
- **Updating:** install the new APK over the old one (your data stays). Uninstalling deletes the app's data, so back up first. Profile > What's new > Check for updates compares versions and links here; nothing is downloaded or installed by the app.
- **Privacy:** everything stays on your phone. There is no server, account, advertising or analytics. The only network use is map tiles when you view a route, and the update check after you tap the button.
- **Not open source.** All rights reserved; personal, non-commercial use only; provided "as is", not medical advice, use at your own risk. See [NOTICE.md](NOTICE.md) (Hebrew controls; English included) and `THIRD_PARTY.txt` in each release. Contact: maslul.support@gmail.com (no promise of a reply).
