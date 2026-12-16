# סכמת הפלט

לכל תרחיש מחזירים שני קבצים בתיקייה `outputs/`:

- `trip_plan_<תרחיש>.json` (למשל `trip_plan_s1.json`): התוכנית. דוגמה מלאה: `example_trip_plan.json` (זו תוכנית לתרחיש 1).
- `trace_<תרחיש>.json`: יומן הריצה. דוגמה: `example_trace.json`.

הסכמה הפורמלית ב-`trip_plan.schema.json`. ההסבר בקצרה:

## trip_plan

| שדה | מה זה |
|---|---|
| `scenario_id` | `s1` עד `s4` |
| `status` | `feasible` (יש תוכנית) או `infeasible` (אי אפשר לעמוד בכל האילוצים) |
| `destination` | `ETH`, `ATH` או `LON` |
| `transport` | כרטיסי הלוך וחזור: `transport_id`, `date`, `traveler_ids`. לכל מטייל בדיוק כרטיס הלוך אחד וחזור אחד |
| `lodging` | `hotel_id`, `check_in`, `check_out`, וחדרים (`room_type`: single או double, `traveler_ids`). לכל מטייל בדיוק מיטה אחת בכל לילה |
| `days` | לכל תאריך, רשימת פעילויות: `activity_id`, `start`, `end`, `traveler_ids` |
| `documents` | מסמכים שנדרשים ליעד, למשל `DOC-UK-ETA` עם `traveler_ids` |
| `budget` | `total` (חייב להתאים לחישוב לפי החבילה) ו-`by_category` (לא חובה) |
| `tradeoffs` | איפה לא נענו כל הרצונות, ומה הוחלט ולמה: `traveler_id`, `issue`, `decision`, `reason` |

שימו לב: כל מזהה חייב להופיע בחבילה (תיקיית `data`). מזהה שלא קיים נחשב להזיה.

## כשאי אפשר (`status: infeasible`)

חובה להוסיף:
- `violated_constraints`: רשימה בעברית של האילוצים שלא מתקיימים.
- `question_for_human`: השאלה שנועה צריכה להחליט עליה.
- `alternatives`: לפחות 2 חלופות. כל חלופה היא תוכנית מלאה (כמו `feasible`) עם שדה `relaxes`: איזה אילוץ היא משחררת, מתוך
  `budget` (חריגה מהתקציב), `passport` (התעלמות מכלל הדרכון), `abroad_only` (יעד בארץ), `everyone_travels` (לא כולם נוסעים,
  ואז `traveler_ids` כולל רק את מי שנוסע).

## trace

רשימה של אירועים. כל אירוע:
`{ "step": 1, "agent": "budget", "action": "propose", "summary": "...", "round": 1 }`

`action` יכול להיות: `propose`, `veto`, `revise`, `approve`, `escalate`. `round` הוא מספר סבב התיקון (עד 3).

---

## מה התיקייה הזאת?

זו לא תיקייה של קוד. היא רק מסבירה איך צריך להיראות הקובץ שהצוות שלכם מחזיר, כדי שהבודק (שלכם ושלנו) יוכל לקרוא אותו.

| קובץ | מה זה |
|---|---|
| `README.md` (הקובץ הזה) | הסבר על כל שדה |
| `example_trip_plan.json` | תוכנית שלמה ותקינה לתרחיש 1. כך נראה `trip_plan` |
| `example_trace.json` | יומן ריצה לדוגמה. כך נראה `trace` |
| `trip_plan.schema.json` | הגדרה טכנית של הפורמט. לא חובה לקרוא, והיא מיועדת לכלים שבודקים קבצי JSON |

הדוגמה היא לתרחיש 1 בלבד. לתרחישים אחרים התוכנית תהיה שונה (יעד אחר, מלונות אחרים ועוד).
