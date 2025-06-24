# קבוצת הפיתוח

**חברי הקבוצה:**  
עדן לביא, אורי לוי, מאיה לוטואק

---

## הפונקציות של כל חבר בקבוצה

### עדן לביא
- add(int a, int b)
- isPrime(int n)
- reverse(String s)

### מאיה לוטואק
- fibonacciUpTo(int n)
- charFrequency(String input)
- filterEvens(List<Integer> list)

### אורי לוי
- factorial(int n)
- isPalindrome(String s)
- average(int[] arr)

---

## מדריך למשתמש – שלבי גישה לסקריפטים

1. לאחר פתיחת ה-terminal יש להירשם למערכת באמצעות שם משתמש ומייל שרשומים ב-GitHub:  
   **git config --global user.name “[your name]”**  
   **git config --global user.email “[your email]”**

2. יש ליצור local repository על ידי הפקודה:  
   **git init**

3. יש להוסיף remote origin חדש:  
   **git remote add origin “https://github.com/shush4439/Gradle_Project.git”**

4. לאחר מכן יש למשוך את הקוד מה-GitHub. לאחר הפקודה תתבקשו להכניס שם משתמש ו-token במקום סיסמה:  
   **git pull origin master**

5. תופיע תיקיית Gradle_Project, יש להיכנס אליה:  
   **cd Gradle_Project**

6. כדי לגשת לקובץ App.java מהנתיב Gradle_Project:  
   **cd app/src/main/java/org/example**

7. כדי לגשת לקובץ AppTest.java מהנתיב Gradle_Project:  
   **cd app/src/test/java/org/example**

8. ניתן להציג את שמות הקבצים בתיקייה באמצעות הפקודה:  
   **ls -l**

9. ניתן להריץ כל קובץ באמצעות:  
   **./[name of the file]**

10. כדי לערוך את הקוד של קובץ מסוים, יש להקליד:  
    **nano [name of the file]**

11. להריץ את קובץ AppTest.java לצורך בדיקת תקינות הפונקציות (שבתוך הקובץ), מתוך תיקיית Gradle_Project:  
    **./gradlew test**

---

## נקודות קצה (Test Cases) עבור כל פונקציה

### add
- testAddPositiveNumbers — חיבור שני מספרים חיוביים (2+3=5).  
- testAddNegativeNumbers — חיבור שני מספרים שליליים (-2-3=-5).  
- testAddPositiveAndNegative — חיבור מספר חיובי ומספר שלילי (4-3=1).  
- testAddWithZero — חיבור מספר עם אפס (3+0=3).  
- testAddMaxInt — חיבור של מספר עם המספר המקסימלי (1 + max.value = min.value).  
- testAddMinInt — חיבור של המספר הקטן ביותר עם עצמו (min.value + min.value = 0).

---

### isPrime
- testIsPrimeWithPrimeNumber — בדיקת מספר ראשוני (7).  
- testIsPrimeWithNonPrimeNumber — בדיקת מספר לא ראשוני (8).  
- testIsPrimeWithNumberLessThan2 — החזרת false עבור מספרים קטנים מ-2 (1, 0, -5).

---

### reverse
- testReverseRegularString — הפיכת מחרוזת רגילה ("hello" → "olleh").  
- testReverseEmptyString — הפיכת מחרוזת ריקה ("" → "").  
- testReversePalindrome — הפיכת פולינדרום ("madam" → "madam").  
- testReverseWithSpaces — הפיכת מחרוזות עם רווחים ("hello world " → " dlrow olleh").

---

### factorial
- testFactorialOfZero — מחזירה 1 עבור קלט 0.  
- testFactorialOfOne — מחזירה 1 עבור קלט 1.  
- testFactorialOfSmallNumber — בדיקות עבור 2, 3, 4, 5.  
- testFactorialOfLargerNumber — בדיקה עבור 10.  
- testFactorialNegativeThrowsException — זורקת חריגה עבור קלט שלילי.  
- testFactorialOfMaxSafeInput — בדיקה עבור הקלט הגבוה ביותר שאינו גורם לחריגה (12).

---

### isPalindrome
- testSimplePalindrome — מילים פשוטות שהן פלינדרום.  
- testPalindromeWithMixedCase — פלינדרומים עם אותיות גדולות וקטנות מעורבות.  
- testPalindromeWithSpacesAndPunctuation — פלינדרומים עם רווחים וסימני פיסוק.  
- testNonPalindromeWords — מילים שאינן פלינדרום.  
- testEmptyString — מחרוזת ריקה נחשבת לפלינדרום.  
- testSingleCharacter — תווים בודדים.  
- testOnlyNonAlphanumericCharacters — תווים שאינם אותיות או ספרות.

---

### average
- testAverageOfPositiveNumbers — ממוצע של מספרים חיוביים.  
- testAverageOfNegativeNumbers — ממוצע של מספרים שליליים.  
- testAverageWithMixedNumbers — ממוצע של מספרים חיוביים ושליליים יחד.  
- testAverageWithSingleElement — ממוצע עם איבר אחד במערך.  
- testAverageThrowsOnEmptyArray — זורקת חריגה כאשר המערך ריק.

---

### fibonacciUpTo
- testNegativeInput — זורקת חריגה במקרה של מספר שלילי.  
- testZero — מחזירה רשימה (0).  
- testOne — מחזירה רשימה (0, 1, 1).  
- testTwo — מחזירה רשימה (0, 1, 1, 2).  
- testMaxIntLimit — בדיקה עבור הקצה העליון של התחום החוקי.

---

### charFrequency
- testCharFrequencyEmptyString — בדיקה עבור מחרוזת ריקה.  
- testSingleCharForCharFreq — בדיקה עבור תו יחיד.  
- testReaptedCharacters — בדיקה עבור כמה תווים מאותו סוג.  
- testMultipleCharacters — בדיקה עבור מחרוזת עם תווים שונים.  
- testWithSpacesAndSpecialChars — בדיקה עבור מחרוזת עם רווחים וסימנים מיוחדים.  
- testCaseSensitivity — בדיקה עבור מחרוזת עם אותיות גדולות וקטנות.

---

### filterEvens
- testEmptyList — בדיקה עבור רשימה ריקה.  
- testAllEvenNumbers — בדיקה עבור רשימה עם מספרים זוגיים בלבד.  
- testAllOddNumbers — בדיקה עבור רשימה עם מספרים אי-זוגיים בלבד.  
- testMixedNumbers — בדיקה עבור רשימה עם מספרים זוגיים ואי-זוגיים.  
- testNegativeNumbers — בדיקה עבור רשימה עם מספרים שליליים.

---
