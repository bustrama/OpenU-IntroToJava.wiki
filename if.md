<div dir="rtl">

# הסברים כללים בנוגע לתנאים

## if
   נשתמש בif כאשר אנו רוצים לבצע פעולה מסויימת במידה ותנאי מסויים מתקיים

<div dir="ltr">

```Java
if (condition) { 
   // קטע קוד אשר יקרה במידה והתנאי מעל מתקיים
}
```
</div>

לדוגמה: <br>
במקרה הנ"ל אנו מבצעים בדיקה אם 20 גדול יותר מ18, במידה וכן <br>
קטע הקוד בפנים ידפיס ש20 גדול יותר מ18
 
<div dir="ltr">

```Java
if (20 > 18) {
  System.out.println("20 is greater than 18");
} 
```
</div>

<br><br><br>
## else
   בelse נוכל להשתמש רק במידה והתנאי שלנו בif יתקבל כשגוי

<div dir="ltr">

```Java
if (condition) {
   // קטע קוד אשר יקרה במידה והתנאי מעל מתקיים
} else {
  // קטע קוד אשר יקרה במידה והתנאי מעל לא מתקיים
}
```
</div>

לדוגמה: <br>
המשתנה time (20) גדול יותר מ18, אז התנאי הראשון לא מתקיים, <br>
וניתן לעבור אל הelse והתכנית תדפיס לנו <br>
"Good evening". <br>
אם time היה פחות מ18 התכנית הייתה מדפיסה <br>
"Good day".

<div dir="ltr">

```Java
int time = 20;
if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
// Outputs "Good evening." 
```
</div>

<br><br><br>
## else if
   בelse if נשתמש כאשר התנאי הראשון שלנו לא מתקיים ולאחר מכן נרצה לבדוק עוד תנאי

<div dir="ltr">

```Java
if (condition1) {
   // קטע קוד אשר יקרה במידה והתנאי מעל מתקיים
} else if (condition2) {
  // קטע קוד אשר יקרה במידה והתנאי הראשון לא מתקיים אך התנאי השני מתקיים
} else {
  // קטע קוד אשר יקרה במידה ושני התנאים מעל לא מתקיימים
}
```
</div>

לדוגמה: <br>
המשתנה time (22) גדול יותר מ10, אז התנאי הראשון לא מתקיים, <br>
התנאי הבא שלנו גם לא מתקיים כי 22 גדול מ20 <br>
ולכן ניתן לעבור אל הelse והתכנית תדפיס לנו <br>
"Good evening". <br>
אם time היה 14 התכנית הייתה מדפיסה <br>
"Good day".

<div dir="ltr">

```Java
int time = 22;
if (time < 10) {
  System.out.println("Good morning.");
} else if (time < 20) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
// Outputs "Good evening."
```
</div>