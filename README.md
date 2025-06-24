

# חברי הקבוצה:
עדן לביא, אורי לוי, מאיה לוטואק

## הפונקציות של עדן:

- add(int a, int b)
- isPrime(int n)
- reverse(String s)

## הפונקציות של מאיה:

- fibonacciUpTo(int n)
- charFrequency(String input)
- filterEvens(List<Integer> list)

## הפונקציות של אורי :

- factorial(int n)
- isPalindrome(String s)
- average(int[] arr)

---

## שלבי הגישה לסקריפטים - מדריך למשתמש:

לאחר פתיחת הterminal יש לכתוב:

דבר ראשון יש להירשם אל המערכת באמצעות שם משתמש ומייל שרשומים בgitHub:  

`git config  -- global user.name “[your name]” `

`git config  -- global user.email “[your email]”`  

יש ליצור local repository:  
`git init`  

יש להוסיף remote origin חדש:  
`git remote add origin “https://github.com/shush4439/Gradle_Project.git” `  

לאחר מכן יש לעשות משיכה לקוד מהgithub. לאחר הפקודה המוצגת למטה תתבקשו להכניס שם משתמש וכתובת token במקום הסיסמה:  
`git pull origin master`  

לאחר מכן תופיע התיקייה Gradle_Project ויש להיכנס אליה באמצעות הפקודה הבאה:  
`cd Gradle_Project`  

לשלבי גישה לקובץ App.java מהנתיב Gradle_Project:  
`cd app/src/main/java/org/example`  

לשלבי גישה לקובץ AppTest.java מהנתיב Gradle_Project:  
`cd app/src/test/java/org/example`  

ניתן להסתכל על שמות הקבצים באמצעות הפקודה:  
`ls -l`  

ניתן להריץ כל קובץ על ידי הפקודה:  
`./[name of the file]`  

לכניסה לקוד הקובץ, יש לכתוב את הפקודה:  
`nano [name of the file]`  

להרצת קובץ AppTest.java לצורך בדיקת תקינות הפונקציות (שבתוך הקובץ), מתוך הנתיב Gradle_Project:  
`./gradlew test`  

---

## נקודות קצה עבור כל פונקציה:

### עבור פונקציית add:
- המתודה testAddPositiveNumbers בודקת תקינות של חיבור שני מספרים חיוביים (2+3=5).  
- המתודה testAddNegativeNumbers בודקת תקינות של חיבור שני מספרים שליליים (-2-3=-5).  
- המתודה testAddPositiveAndNegative בודקת תקינות של חיבור מספר חיובי ומספר שלילי (4-3=1).  
- המתודה testAddWithZero בודקת תקינות של חיבור מספר עם אפס (3+0=3).  
- המתודה testAddMaxInt בודקת תקינות של חיבור של מספר עם המספר המקסימלי ביותר (1+max.value = min.value).  
- המתודה testAddMinInt בודקת תקינות של חיבור של המספר הקטן ביותר עם עצמו (min.value+min.value =0).  

### עבור פונקציית isPrime:
- המתודה testIsPrimeWithPrimeNumber בודקת תקינות עבור קליטת מספר ראשוני (7).  
- המתודה testIsPrimeWithNonPrimeNumber בודקת תקינות עבור קליטת מספר לא ראשוני (8).  
- המתודה testIsPrimeWithNumberLessThan2 בודקת שהפונקציה מחזירה false עבור מספרים הקטנים מ-2 (1, 0, -5).  

### עבור פונקציית reverse:
- המתודה testReverseRegularString בודקת שהקלט "hello" מחזיר "olleh".  
- המתודה testReverseEmptyString בודקת תקינות עבור קלט ריק. ("" יחזיר "").  
- המתודה testReversePalindrome בודקת תקינות עבור פולינדרום ("madam" יחזיר "madam").  
- המתודה testReverseWithSpaces בודקת תקינות עבור קליטת מחרוזות עם רווחים ("hello world " יחזיר " dlrow olleh").  

### עבור פונקציית factorial:
- המתודה testFactorialOfZero בודקת שהפונקציה מחזירה 1 עבור הקלט 0.  
- המתודה testFactorialOfOne בודקת שהפונקציה מחזירה 1 עבור הקלט 1.  
- המתודה testFactorialOfSmallNumber בודקת את תקינות הפונקציה עבור מספרים קטנים: 2, 3, 4, ו־5.  
- המתודה testFactorialOfLargerNumber בודקת את הפלט עבור מספר גדול יותר – 10.  
- המתודה testFactorialNegativeThrowsException בודקת שהפונקציה זורקת חריגה עבור קלט שלילי.  
- המתודה testFactorialOfMaxSafeInput בודקת את הפלט עבור הקלט הגבוה ביותר שאינו גורם לחריגה (12).  

### עבור פונקציית isPalindrome:
- המתודה testSimplePalindrome בודקת מילים פשוטות שהן פלינדרום.  
- המתודה testPalindromeWithMixedCase בודקת פלינדרומים עם אותיות גדולות וקטנות מעורבות.  
- המתודה testPalindromeWithSpacesAndPunctuation בודקת פלינדרומים שכוללים רווחים וסימני פיסוק.  
- המתודה testNonPalindromeWords בודקת מילים שאינן פלינדרום.  
- המתודה testEmptyString בודקת שהמחרוזת הריקה נחשבת לפלינדרום.  
- המתודה testSingleCharacter בודקת תווים בודדים – אות אחת בלבד.  
- המתודה testOnlyNonAlphanumericCharacters בודקת תווים שאינם אותיות או ספרות בלבד.  

### עבור פונקציית average:
- המתודה testAverageOfPositiveNumbers בודקת חישוב ממוצע של מספרים חיוביים.  
- המתודה testAverageOfNegativeNumbers בודקת חישוב ממוצע של מספרים שליליים.  
- המתודה testAverageWithMixedNumbers בודקת חישוב ממוצע של מספרים חיוביים ושליליים יחד.  
- המתודה testAverageWithSingleElement בודקת חישוב ממוצע כאשר יש רק איבר אחד במערך.  
- המתודה testAverageThrowsOnEmptyArray בודקת שהפונקציה זורקת חריגה כאשר המערך ריק.  

### עבור פונקציית fibonacciUpTo:
- המתודה testNegativeInput בודקת שהפונקציה זורקת חריגה במקרה של מספר שלילי.  
- המתודה testZero בודקת תקינות הפונקציה עבור ערך הפרמטר n=0, כלומר שהפונקציה מחזירה את הרשימה (0)  
- המתודה testOne בודקת תקינות הפונקציה עבור ערך הפרמטר n=1, כלומר שהפונקציה מחזירה את הרשימה (0,1,1)  
- המתודה testTwo בודקת תקינות הפונקציה עבור ערך הפרמטר n=2, כלומר שהפונקציה מחזירה את הרשימה (0,1,1,2)  
- המתודה testMaxIntLimit בודקת תקינות הפונקציה עבור הקצה העליון של התחום החוקי של הקלט.  

### עבור פונקציית CharFrequency:
- המתודה testCharFrequencyEmptyString בודקת תקינות הפונקציה עבור ערך מחרוזת ריק.  
- המתודה testSingleCharForCharFreq בודקת תקינות פונקציה עבור קלט של תו יחיד.  
- המתודה testReaptedCharacters בודקת תקינות פונקציה עבור קלט של כמה תווים מאותו סוג.  
- המתודה testMultipleCharacters בודקת תקינות פונקציה עבור קלט של מחרוזת עם כמה תווים שונים שלא מאותו הסוג  
- המתודה testWithSpacesAndSpecialChars בודקת תקינות פונקציה עבור קלט של מחרוזת הכוללת בתוכה רווחים (" ") וסממנים מיוחדים (כגון !, # וכו.)  
- המתודה testCaseSensitivity בודקת תקינות פונקציה עבור קלט של מחרוזת הכוללת בתוכה אותיות גדולות וקטנות.  

### עבור פונקציית FilterEvens:
- המתודה testEmptyList בודקת תקינות פונקציה עבור קלט ריק.  
- המתודה testAllEvenNumbers בודקת תקינות פונקציה עבור קלט של רשימה בעלת מספרים זוגיים בלבד.  
- המתודה testAllOddNumbers בודקת תקינות פונקציה עבור קלט של רשימה בעלת מספרים אי-זוגיים בלבד.  
- המתודה testMixedNumbers בודקת תקינות פונקציה עבור קלט של רשימה בעלת גם מספרים זוגיים וגם בעלת מספרים אי-זוגיים.  
- המתודה testNegativeNumbers בודקת תקינות פונקציה עבור קלט של רשימה בעלת מספרים שליליים.

</div>
