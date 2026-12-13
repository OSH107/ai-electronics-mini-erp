# מערכת Mini-ERP מבוססת AI — איי.איי אלקטרוניקה בע"מ

פרויקט גמר מלא לבניית מערכת ניהול עסק (Mini-ERP) חכמה לחברת **איי.איי אלקטרוניקה בע"מ** (ח.פ. `515-678-923`), המשלבת בסיס נתונים בענן (**Airtable**), מנוע אוטומציות (**n8n** — 15 תהליכים, **0 נודי Code**), מסד נתונים וקטורי (**Qdrant RAG**), 2 בוטי AI בטלגרם, משלוח מסמכים ב-WhatsApp (**WAHA**) וב-Gmail, ודף נחיתה + פאנל ניהול ו-BI ב-**Base44**.

🔗 **קישור חי לאפליקציה ולדף הנחיתה (Base44):** https://smart-electronics-hub.base44.app  
*(כניסת מנהל לצפייה בפאנל הניהול: קישור "כניסת מנהל" בתחתית הדף, קוד הדגמה: `1234`)*

---

## ארכיטקטורת המערכת
- **Airtable:** 15 טבלאות פעילות ומקושרות (`Invoices`, `Leads`, `Products`, `Tasks`, `Customers`, `Suppliers`, `Orders`, `Receipts`, `Expenses`, `Employees`, `Purchases`, `Sales`, `StockCounts`, `SupplierInvoices`, `SupplierPayments`, `GoodsReceipts`) עם מספור רץ (`Autonumber + Formula`), ברקודים (`Lookup`) ומלאי מחושב אוטומטית (`Rollup`).
- **n8n:** 14 אוטומציות מלאות (תיקיית [`workflows/`](./workflows/) נקייה מסודות וטוקנים).
- **Qdrant Vector Store:** אחסון קבוע של מדיניות העסק וקטלוג המוצרים לטובת RAG מהיר וחסכוני בטוקנים.
- **Base44:** דף נחיתה וחנות נגישה (WCAG 2, RTL) + פאנל ניהול ERP ו-BI מלא (מלאי, רכש, מכר, דוחות רווחיות דינמיים, סוכן שירות AI וסוכן מנהל AI).

![דף הנחיתה — Base44](./screenshots/landing.png)
![קטלוג מוצרים והתאמה חכמה — Base44](./screenshots/catalog.png)
![פאנל הניהול וה-BI — Base44](./screenshots/admin.png)

---

## פירוט האוטומציות (n8n Workflows)

### WF1 — אימות חשבוניות וחישוב מע"מ 18%
מאמת כל חשבונית חדשה ב-`Invoices`, מסנן כפילויות (Idempotency), מסמן `לא תקין` אם חסרים פרטים, מחשב 18% מע"מ וסה"כ ומעביר לסטטוס `מוכן להפקה`.
![WF1](./screenshots/wf1.png)

### WF3 — מניעת כפילויות לידים
מזהה אוטומטית לידים חדשים ב-`Leads` לפי כתובת אימייל ומסמן `חדש` או `כפול` כדי למנוע פניות כפולות.
![WF3](./screenshots/wf3.png)

### WF4a — סוכן מכירות (מיילים קרים)
שולף ליד חדש ב-`Leads`, כותב באמצעות OpenAI מייל מכירה אישי בעברית ושולח מייל HTML ממותג ב-Gmail עם הלוגו וקישור הסרה כחוק.
![WF4a](./screenshots/wf4a.png)

### WF4b — זיהוי תשובות מלידים ב-Gmail
מאזין למיילים נכנסים ב-Gmail, מזהה תגובה מליד קיים, מעדכן את הסטטוס ל-`הגיב למייל` ופותח משימת המשך ב-`Tasks`.
![WF4b](./screenshots/wf4b.png)

### WF5 — בוט טלגרם לשירות לקוחות (RAG)
סוכן AI בעברית עם זיכרון שיחה וגישה ל-Qdrant RAG, העונה ללקוחות 24/7 על מדיניות משלוחים, החזרות, אחריות ומוצרים.
![WF5](./screenshots/wf5.png)

### WF6 — הטמעת מדיניות העסק ב-Qdrant
טוען את מסמך המדיניות המלא (בטריגר ידני או דרך טופס `On form submission`), חותך למקטעים, ממיר לוקטורים ושומר קבוע ב-Qdrant.
![WF6](./screenshots/wf6.png)

### WF7 — הטמעת קטלוג המוצרים ב-Qdrant
מושך את כל המוצרים מטבלת `Products` ב-Airtable ומטמיע אותם ב-Qdrant לטובת חיפוש סמנטי של סוכני ה-AI.
![WF7](./screenshots/wf7.png)

### SUB — ניהול תיקיות שנה/חודש ב-Google Drive
Sub-workflow לשימוש חוזר הבודק ויוצר אוטומטית את תיקיית השנה והחודש (`2026/12`) ב-Google Drive ומחזיר את מזהה התיקייה.
![SUB](./screenshots/sub.png)

### WF8 — הפקת חשבונית מס / חשבונית מס קבלה + Drive + WhatsApp + Gmail
בונה חשבונית A4 ממותגת (רב-שורתית עם ברקודים, כמויות, הנחות ומע"מ 18%), שומר ב-Drive, פותח הרשאת צפייה, מעדכן `PdfUrl` וסטטוס (`שולם` / `הופק`), ושולח ללקוח בוואטסאפ (WAHA) וב-Gmail.
![WF8](./screenshots/wf8.png)

### WF9 — בוט טלגרם למנהל (אנליטיקה ופעולות)
מאמת הרשאות מנהל דינמית מול `Employees` (`TelegramChatId`), ומאפשר למנהל לתשאל את כל נתוני העסק, לפתוח משימות, להפיק חשבוניות ולתעד מכירות.
![WF9](./screenshots/wf9.png)

### WF10 — המרת הזמנה חדשה לחשבונית
מאזין להזמנות חדשות בטבלת `Orders` ויוצר עבורן רשומת חשבונית בטבלת `Invoices`.
![WF10](./screenshots/wf10.png)

### WF11 — הפקת קבלה ושמירה ב-Google Drive
מפיק קבלה ממותגת מרשומות `Receipts` (ללא מע"מ כפול), מעלה ל-Google Drive ומתעד בטבלת `Files`.
![WF11](./screenshots/wf11.png)

### WF12 — התראת מלאי נמוך וסגירה אוטומטית
סורק את `Products`: כאשר `InStock < 2` פותח משימת רכש ב-`Tasks` ומתריע בטלגרם; כאשר המלאי מתמלא (`InStock >= 2`) סוגר אוטומטית את המשימה ל-`הושלם`.
![WF12](./screenshots/wf12.png)

### WF13 — גשר חנות ולקוחות (Public Storefront API)
שער Webhook ציבורי (`POST /webhook/base44-bridge`) לפעולות החנות ודף הנחיתה בלבד (`get_table`, `new_lead`, `create_order` כולל `Upsert` ללקוח ופיצול פריטים ל-`Sales`, ו-`simulate_payment`).
![WF13](./screenshots/wf13.png)

### WF14 — גשר מנהל מאובטח (Protected Admin API)
שער Webhook נפרד ומאובטח (`POST /webhook/base44-admin-bridge`) המוגן באימות Header סודי (`X-Admin-Key`) — חוסם בקשות לא מורשות עם `401 Unauthorized`, ומטפל בפעולות ניהול בלבד (`mark_invoice_paid` + מייל קבלה, `add_purchase`, `save_record` ב-`Upsert`, `update_record`, `delete_record`).
![WF14](./screenshots/wf14.png)

---

## הנהלת חשבונות בישראל ומוכנות לייצור (Production Readiness)
- **מע"מ 18%** על חברה בע"מ והפרדה מלאה בין הזמנה (`Orders`), חשבונית מס / חשבונית מס קבלה (`Invoices`), וקבלה בתשלום מאוחר (`Receipts`).
- **אבטחת מידע:** כל הטוקנים, המפתחות ופרטי האשראי מופרדים מהקוד (בהדמיית הסליקה עוברות רק 4 ספרות אחרונות).
- **מעבר לייצור אמיתי:** בסביבת Production מחליפים את שלב ה-HTML ב-`WF8` בקריאת API לתוכנת חשבוניות מורשית ברשות המסים (כגון Morning / iCount / Invoice4U) הכוללת חתימה דיגיטלית ומספר הקצאה לעסקאות B2B מעל 5,000 ₪.

---

## מבנה התיקייה
```text
├── AGENTS.md          # הנחיות וארכיטקטורה לסוכני AI
├── README.md          # תיעוד הפרויקט + צילומי מסך
├── .gitignore         # חסימת סודות וקבצים מקומיים
├── screenshots/       # צילומי מסך של כל האוטומציות והאפליקציה
└── workflows/         # 14 אוטומציות n8n מיוצאות (ללא סודות)
```
