# JavaScript: Functions

> **Note:** Is lecture mein hum **Function** ko bunyad se samjhenge: function kya hai, kyun use hota hai, **function call** ka matlab, parameters, arguments aur `return`. Beech mein hal shuda **Scenario Questions** hain, aur aakhir mein **Practice Questions**.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Function kya hai? | Concept samajhna |
| 2 | Function kyun use karte hain? | Zaroorat aur fawaid |
| 3 | Syntax | Function banana |
| 4 | Function Call | Function ko chalana aur execution flow |
| 5 | Parameters aur Arguments | Function ko data dena |
| 6 | `return` | Function se jawab wapas lena |
| 7 | Function ke sath `if`, Loop aur Array | Pichle topics ko jorna |
| 8 | Scope | Local aur Global variable |
| 9 | Function ki Qismein | Declaration, Expression, Arrow |
| 10 | Callback Function | `forEach` aur `sort` ki haqeeqat |
| 11 | Common Mistakes aur Revision | Aam ghaltiyan |
| 12 | Practice Questions | Khud karke seekhna |

## Diagram kaise parhein?

```
┌─────────────┐
│ condition?  │── true ──►  Yeh kaam hoga
└─────────────┘
   │
 false
   │
   ▼
 Agla step
```

**Asaan rule:** Box = sawal. **Right = Haan (true)**. **Neeche = Naa (false)**.

## Step 1: Function kya hai?

**Function** code ka ek **named block** hai jo **ek specific task** perform karne ke liye banaya jata hai. Isay ek baar **define** karte hain, aur jab zaroorat ho, **naam se call karke execute** karte hain.

### Real life example: Juicer Machine

> Juicer machine ko **fruits (input)** provide kiye jate hain aur button **press** kiya jata hai. Machine apna **process** complete karti hai, aur **juice (output)** hasil hota hai. Har baar nayi machine banane ki zaroorat nahi hoti.

```
    INPUT                  FUNCTION                  OUTPUT
 ┌──────────┐       ┌──────────────────────┐       ┌──────────────┐
 │  Mango   │ ────► │   Juicer Machine     │ ────► │ Mango Juice  │
 └──────────┘       │   (andar ka kaam)    │       └──────────────┘
                    └──────────────────────┘
```

| Juicer Machine | Programming mein |
| --- | --- |
| Machine | **Function** |
| Machine ka naam | **Function name** |
| Fruits provide karna | **Input** (argument) |
| Machine ka internal process | **Function body** |
| Button press karna | **Function call** |
| Juice hasil hona | **Output** (return value) |

Har function ko input ya output **zaroori nahi**. Kuch functions sirf ek kaam karte hain, jaise screen par message dikhana.

## Step 2: Function kyun use karte hain?

### Pehle masla dekhein (function ke baghair)

Teen students ke liye welcome message chahiye:

```javascript
console.log("Assalam o Alaikum!");
console.log("Welcome to the class.");

console.log("Assalam o Alaikum!");
console.log("Welcome to the class.");

console.log("Assalam o Alaikum!");
console.log("Welcome to the class.");
```

Code **bar bar** likha gaya hai. Agar message badalna ho to **har jagah** badalna parega.

### Function ka hal

```javascript
function welcome() {
  console.log("Assalam o Alaikum!");
  console.log("Welcome to the class.");
}

welcome();
welcome();
welcome();
```

Dono code ka output **bilkul same** hai, lekin ab message sirf **ek jagah** likha hai.

```
                      ┌───────────────────┐
  welcome();  ──────► │                   │
  welcome();  ──────► │  function welcome │   (code ek baar likha,
  welcome();  ──────► │                   │    teen baar use hua)
                      └───────────────────┘
```

### Function ke fawaid

| Fayda | Matlab |
| --- | --- |
| **Reusability** | Code ek baar likhein, bar bar use karein |
| **Easy Maintenance** | Tabdeeli sirf ek jagah karni parti hai |
| **Readability** | `calculateTotal()` naam se hi kaam samajh aata hai |
| **Modularity** | Bare program ko chhote hisson mein taqseem karna |
| **Aasan Debugging** | Ghalti ko ek makhsoos function mein dhoondna aasan |
| **Teamwork** | Har developer alag function par kaam kar sakta hai |

**Programming ka asool:** **DRY (Don't Repeat Yourself)**, yaani ek hi code ko bar bar na likhein.

## Ab se tamam kaam Functions mein

> **Important:** Is lecture ke baad hum apna **har task function ke andar** implement karenge. Har makhsoos kaam ke liye ek **alag function** banayenge aur zaroorat par usay **call** karenge.

Professional development mein code ko isi tarah **organized** aur **reusable** rakha jata hai.

### Hamara Working Process

```
 1. Task ko samjhein
        │
        ▼
 2. Function ko meaningful naam dein
        │
        ▼
 3. Required input define karein      (parameters)
        │
        ▼
 4. Logic implement karein            (function body)
        │
        ▼
 5. Result provide karein             (return)
        │
        ▼
 6. Function call karke test karein
```

### Pehle aur Ab

**Pehle (function ke baghair):**

```javascript
var price = 500;
var quantity = 3;
var total = price * quantity;
console.log(total);   // 1500
```

**Ab (function ke sath):**

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}

console.log(calculateTotal(500, 3));   // 1500
console.log(calculateTotal(200, 4));   // 800
```

Ab yahi logic **kisi bhi price aur quantity** ke liye dobara use ho sakti hai. Yeh syntax agle Steps mein detail se samjhaya gaya hai.

## Step 3: Function ka Syntax

```javascript
function functionName() {
  // function body
}
```

| Hissa | Matlab |
| --- | --- |
| `function` | Keyword: JavaScript ko batata hai ke function ban raha hai |
| `functionName` | Function ka naam (aap khud chunte hain) |
| `( )` | Parentheses: yahan parameters likhe jate hain |
| `{ }` | Curly braces: function ki body yahan hoti hai |

```
  function   greet   ( )   {
     │         │      │
  keyword    naam   parameters ki jagah

       console.log("Hello");      ◄── function body
  }
```

### Naam rakhne ke rules

- Naam **number se shuru nahi** ho sakta aur us mein **space nahi** hoti.
- **camelCase** use karein: `calculateTotal`, `showResult`.
- Naam **kaam bataye**, is liye aam taur par **verb** se shuru karein: `get`, `show`, `calculate`, `check`.
- Keywords (`var`, `function`, `return`) ko naam nahi bana sakte.

## Step 4: Function Call

### Function Call ka matlab

Function banane ko **function declaration** (ya definition) kehte hain. Function ko **execute karne ki instruction** dena **function call** kehlata hai. Isay **calling**, **invoking** ya **executing** bhi kehte hain.

**Sab se zaroori baat:** Sirf function banane se uska code **nahi chalta**. Code tab chalta hai jab function **call** hota hai.

### Real life example

> Phone mein kisi ka number **save** karna function declaration ki tarah hai. **Call button press** karna function call hai. Sirf number save karne se call connect nahi hoti.

```javascript
// 1. Declaration: function banaya (abhi kuch print nahi hoga)
function greet() {
  console.log("Hello Students!");
}

// 2. Call: ab function chalega
greet();
```

**Output:**

```text
Hello Students!
```

Call ke do hisse hain: **naam** (`greet`) aur **parentheses** `()`. Sirf `greet;` likhne se function **nahi chalta**.

### Execution Flow: Program kis tarteeb se chalta hai?

```javascript
console.log("Start");

function sayHi() {
  console.log("Hi!");
}

sayHi();
console.log("End");
```

**Output:**

```text
Start
Hi!
End
```

```
 console.log("Start")
        │
        ▼
 function sayHi  ── sirf yaad rakha, chalaya nahi
        │
        ▼
 sayHi();  ───────── jump ─────────►  ┌─────────────────────┐
                                      │ console.log("Hi!")  │
        ┌───────── wapas ───────────  └─────────────────────┘
        ▼
 console.log("End")
```

**Dry Run:**

| Step | Kaunsi line chali? | Kya hua? | Output |
| --- | --- | --- | --- |
| 1 | `console.log("Start")` | Message print hua | `Start` |
| 2 | `function sayHi() {...}` | Function yaad rakha gaya |  |
| 3 | `sayHi();` | Control function ke andar gaya |  |
| 4 | `console.log("Hi!")` | Body chali | `Hi!` |
| 5 | Body khatam | Control call wali jagah **wapas** aaya |  |
| 6 | `console.log("End")` | Agli line chali | `End` |

### Scenario Question 1: School Bell

- **Scenario:** School ki ghanti din mein 3 baar bajti hai.
- **Task:** `ringBell()` function banayein jo `Tring Tring!` print kare. Loop se usay 3 baar call karein.

**Solution:**

```javascript
function ringBell() {
  console.log("Tring Tring!");
}

for (var i = 1; i <= 3; i++) {
  ringBell();
}
```

**Dry Run:**

| Iteration | `i` | `i <= 3` | Action | Output |
| --- | --- | --- | --- | --- |
| 1 | 1 | true | `ringBell()` call | Tring Tring! |
| 2 | 2 | true | `ringBell()` call | Tring Tring! |
| 3 | 3 | true | `ringBell()` call | Tring Tring! |
| Exit | 4 | false | Loop khatam |  |

## Step 5: Parameters aur Arguments

Agar har student ko **uske naam** se welcome karna ho, to function ko **data dena** hoga.

| Term | Matlab | Kahan likhte hain? |
| --- | --- | --- |
| **Parameter** | Variable jo input **receive** karta hai | Function banate waqt |
| **Argument** | **Asal value** jo function ko di jati hai | Function call karte waqt |

```javascript
function greet(name) {          // name = parameter
  console.log("Hello " + name);
}

greet("Ayesha");                // "Ayesha" = argument
greet("Sana");
```

**Output:**

```text
Hello Ayesha
Hello Sana
```

```
  greet("Ayesha");          ◄── argument
          │
          │  value copy hoti hai
          ▼
  function greet(name)      ◄── parameter: name = "Ayesha"
          │
          ▼
  console.log("Hello " + name)   ──►  Hello Ayesha
```

**Real life:** Form mein **"Name: \_\_\_\_\_\_"** wali khali jagah **parameter** hai, aur us mein likha gaya naam **argument** hai.

### Ek se zyada Parameters

Arguments **tarteeb (order)** ke mutabiq parameters ko milte hain.

```javascript
function introduce(name, city) {
  console.log(name + " lives in " + city);
}

introduce("Hira", "Karachi");   // Hira lives in Karachi
introduce("Karachi", "Hira");   // Karachi lives in Hira (ghalat tarteeb)
```

### Argument kam ya zyada hon to?

| Situation | Nateeja |
| --- | --- |
| Argument **na diya** | Parameter ki value `undefined` hoti hai |
| Argument **zyada** diye | Extra argument ko koi parameter receive nahi karta |

### Default Parameter

Argument na milne par **pehle se tay value** use hoti hai.

```javascript
function welcome(name = "Guest") {
  console.log("Welcome " + name);
}

welcome("Noor");   // Welcome Noor
welcome();         // Welcome Guest
```

### Scenario Question 2: Table Generator

- **Scenario:** Teacher ko kisi bhi number ki table chahiye.
- **Task:** `printTable(number, limit)` function banayein aur `printTable(4, 5)` call karein.

**Solution:**

```javascript
function printTable(number, limit) {
  for (var i = 1; i <= limit; i++) {
    console.log(number + " x " + i + " = " + number * i);
  }
}

printTable(4, 5);
```

**Dry Run:** Call ke waqt `number = 4` aur `limit = 5`.

| Iteration | `i` | `i <= 5` | `4 * i` | Output |
| --- | --- | --- | --- | --- |
| 1 | 1 | true | 4 | 4 x 1 = 4 |
| 2 | 2 | true | 8 | 4 x 2 = 8 |
| 3 | 3 | true | 12 | 4 x 3 = 12 |
| 4 | 4 | true | 16 | 4 x 4 = 16 |
| 5 | 5 | true | 20 | 4 x 5 = 20 |
| Exit | 6 | false |  | Loop khatam |

## Step 6: `return` Statement

`return` function ka **jawab wapas** us jagah bhejta hai jahan se function call hua tha. Us jawab ko variable mein rakh sakte hain ya aage hisaab mein use kar sakte hain.

### Real life example

> **ATM** se aap cash ki **request** karte hain, aur ATM aap ko **cash provide** karta hai (`return`). Screen par sirf amount **display** karna (`console.log`) cash provide karna nahi hai.

```javascript
function add(a, b) {
  return a + b;
}

var result = add(5, 3);
console.log(result);       // 8
console.log(result * 2);   // 16
```

```
  var result = add(5, 3);
        ▲             │
        │             ▼   a = 5, b = 3
        │      ┌───────────────┐
        └───── │ return a + b; │
           8   └───────────────┘
```

### `console.log` aur `return` mein farq

|  | `console.log` | `return` |
| --- | --- | --- |
| Kaam | Value console mein **dikhata** hai | Value caller ko **wapas deta** hai |
| Value aage use ho sakti hai? | Nahi | **Haan** |
| Function rokta hai? | Nahi | **Haan** |

```javascript
function showSum(a, b) {
  console.log(a + b);
}

var x = showSum(2, 3);   // 5 print hoga
console.log(x);          // undefined
```

Jis function mein `return` ke zariye koi value wapas nahi hoti, woh **`undefined`** return karta hai.

### `return` ke baad code nahi chalta

```javascript
function test() {
  console.log("Pehli line");
  return;
  console.log("Yeh kabhi nahi chalegi");
}

test();   // sirf: Pehli line
```

### Scenario Question 3: Discount Calculator

- **Scenario:** Dukan har bill par 10% discount deti hai.
- **Task:** `getFinalBill(amount)` function banayein jo discount ke baad ki raqam **return** kare. `2000` se test karein.

**Solution:**

```javascript
function getFinalBill(amount) {
  var discount = amount * 10 / 100;
  return amount - discount;
}

var bill = getFinalBill(2000);
console.log("Final Bill = " + bill);
```

**Dry Run:**

| Step | Code | Value |
| --- | --- | --- |
| 1 | `getFinalBill(2000)` | `amount = 2000` |
| 2 | `amount * 10 / 100` | `discount = 200` |
| 3 | `return amount - discount` | `1800` wapas gaya |
| 4 | `var bill = ...` | `bill = 1800` |
| 5 | `console.log` | `Final Bill = 1800` |

## Step 7: Function ke sath `if`, Loop aur Array

### Function aur `if`

```javascript
function checkResult(marks) {
  if (marks >= 50) {
    return "Pass";
  }
  return "Fail";
}

console.log(checkResult(75));   // Pass
console.log(checkResult(32));   // Fail
```

```
 checkResult(marks)
        │
        ▼
┌──────────────┐
│ marks >= 50 ?│── true ──►  return "Pass"  (function khatam)
└──────────────┘
        │ false
        ▼
  return "Fail"
```

### Scenario Question 4: Cart Total

- **Scenario:** Online store ko kisi bhi cart ka total chahiye.
- **Task:** `getTotal(prices)` function banayein jo array ka total return kare.

**Solution:**

```javascript
function getTotal(prices) {
  var total = 0;
  for (var i = 0; i < prices.length; i++) {
    total = total + prices[i];
  }
  return total;
}

console.log(getTotal([250, 400, 150]));   // 800
```

**Dry Run:**

| Iteration | `i` | `i < 3` | `prices[i]` | `total` |
| --- | --- | --- | --- | --- |
| Shuru |  |  |  | 0 |
| 1 | 0 | true | 250 | 250 |
| 2 | 1 | true | 400 | 650 |
| 3 | 2 | true | 150 | 800 |
| Exit | 3 | false |  | `return 800` |

`return` loop ke **baad** hai. Loop ke andar likhein to function pehle hi round mein khatam ho jayega.

### Ek Function doosre Function ko call kar sakta hai

```javascript
function square(n) {
  return n * n;
}

function sumOfSquares(a, b) {
  return square(a) + square(b);
}

console.log(sumOfSquares(3, 4));   // 25
```

```
 sumOfSquares(3, 4)
      ├──► square(3) ──► 9
      ├──► square(4) ──► 16
      └──► return 9 + 16 = 25
```

## Step 8: Scope (Variable kahan tak nazar aata hai?)

**Scope** batata hai ke variable program ke **kis hisse mein** use ho sakta hai.

```javascript
var school = "City School";      // Global

function showInfo() {
  var room = "Room 5";           // Local
  console.log(school);           // City School
  console.log(room);             // Room 5
}

showInfo();
console.log(school);             // City School
console.log(room);               // ReferenceError
```

```
┌─ Global Scope ────────────────────────────┐
│  school                                   │
│                                           │
│   ┌─ showInfo() ka Local Scope ────────┐  │
│   │  room                              │  │
│   │  (andar se school bhi nazar aata)  │  │
│   └────────────────────────────────────┘  │
│  (bahar se room nazar NAHI aata)          │
└───────────────────────────────────────────┘
```

|  | Local Variable | Global Variable |
| --- | --- | --- |
| Kahan banta hai? | Function ke **andar** | Tamam functions aur blocks ke **bahar** |
| Kahan use hota hai? | Sirf usi function mein | Program mein har jagah |

**Real life:** School ka notice board **global** hai, sab dekh sakte hain. Class ka whiteboard **local** hai, sirf usi class mein nazar aata hai.

## Step 9: Function ki Qismein

### 1. Function Declaration

```javascript
function multiply(a, b) {
  return a * b;
}
```

### 2. Function Expression

Function ko **variable mein** rakha jata hai. Jis function ka apna naam nahi hota, usay **anonymous function** kehte hain.

```javascript
var multiply = function (a, b) {
  return a * b;
};
```

### 3. Arrow Function

Function likhne ka **chhota tareeqa**, jo `=>` se banta hai.

```javascript
var multiply = (a, b) => {
  return a * b;
};

// Ek hi expression ho to aur chhota:
var multiplyShort = (a, b) => a * b;
```

Teeno ko same tareeqe se call karte hain: `multiply(4, 5)` ka jawab `20` hai. Shuruat mein **Function Declaration** par achi grip banayein.

## Step 10: Callback Function

**Callback** woh function hai jo **doosre function ko argument ke taur par** diya jata hai, taake woh function usay call kare.

```javascript
function sayBye() {
  console.log("Allah Hafiz");
}

function endClass(callback) {
  console.log("Class khatam");
  callback();
}

endClass(sayBye);
```

**Output:**

```text
Class khatam
Allah Hafiz
```

```
 endClass(sayBye)
      │   callback = sayBye
      ▼
 console.log("Class khatam")
      │
      ▼
 callback()  ──►  sayBye() chala  ──►  "Allah Hafiz"
```

`endClass(sayBye)` mein `sayBye` ke baad `()` **nahi** lagaya. Hum function **de** rahe hain, usay foran chala nahi rahe.

### Array Methods mein Callback

Array lecture ke `forEach()` aur `sort()` ko hum ne jo function diya tha, woh **callback** hi tha.

```javascript
var nums = [10, 9, 100, 1];

nums.sort(function (a, b) {
  return a - b;
});

nums.forEach(function (num) {
  console.log(num);
});
```

**Output:** `1`, `9`, `10`, `100` (har ek alag line mein)

| Method | Callback ko kya milta hai? | Callback ke jawab ka kya hota hai? |
| --- | --- | --- |
| `forEach` | Har value (aur index) | Use nahi hota |
| `sort` | Do values `a` aur `b` | **Negative:** `a` pehle. **Positive:** `b` pehle. **0:** dono barabar |

## Step 11: Common Mistakes aur Revision

### Aam Ghaltiyan

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| Function bana kar call na karna | `greet();` | Call ke baghair body nahi chalti |
| `greet;` | `greet();` | Call ke liye parentheses zaroori hain |
| `Greet();` jab naam `greet` ho | `greet();` | JavaScript **case-sensitive** hai |
| `return` ki jagah sirf `console.log` | Value aage chahiye to `return` | `console.log` value wapas nahi deta |
| `return` ke baad code likhna | Code `return` se pehle likhein | `return` function khatam kar deta hai |
| `return` loop ke andar jab total chahiye | `return` loop ke baad | Pehle round mein function khatam ho jata hai |
| Local variable ko bahar use karna | Value `return` karein | Local variable sirf function ke andar hota hai |
| Arguments ki tarteeb badalna | Parameters wali tarteeb rakhein | Value position ke mutabiq milti hai |
| `endClass(sayBye())` | `endClass(sayBye)` | Callback mein function dete hain, foran call nahi karte |

## Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| Function | Ek makhsoos kaam ka naam wala, dobara use hone wala code block |
| Kyun? | Reusability, aasan maintenance, saaf code |
| Declaration | Function **banana** |
| Call | Function **chalana**: `name()` |
| Parameter | Input receive karne wala variable |
| Argument | Call ke waqt di gayi asal value |
| `return` | Jawab wapas dena aur function khatam karna |
| Return value na ho | `undefined` |
| Local / Global | Function ke andar / sab ke bahar |
| Expression / Arrow | Variable mein function / `=>` wala chhota tareeqa |
| Callback | Doosre function ko diya gaya function |

## Practice Questions (Students ke liye)

**Hidayat:** Output ke liye `console.log()` use karein. Jahan "return" likha ho, wahan function value return kare.

**Rule:** Har question ka solution **function ke andar** implement karein aur phir us function ko **call** karein.

### Section A: Declaration aur Call

**Question 1: Morning Greeting**

- **Scenario:** School app har subah ek message dikhati hai.
- **Task:** `goodMorning()` function banayein jo `Good Morning!` print kare, aur usay 2 baar call karein.
- **Expected Output:**

```text
Good Morning!
Good Morning!
```

**Question 2: Predict the Output**

```javascript
function hello() {
  console.log("B");
}

console.log("A");
hello();
console.log("C");
```

- **Task:** Output aur execution ki tarteeb likhein.

### Section B: Parameters aur Arguments

**Question 3: Personal Welcome**

- **Scenario:** Website user ko naam se welcome karti hai.
- **Task:** `welcomeUser(name)` banayein aur `"Maryam"` se call karein.
- **Expected Output:** `Welcome, Maryam`

**Question 4: Rectangle Area**

- **Scenario:** Carpet wale ko kamre ka area chahiye.
- **Task:** `getArea(length, width)` area return kare. `getArea(12, 10)` ka result print karein.
- **Expected Output:** `120`

**Question 5: Default Delivery City**

- **Scenario:** Agar customer city na bataye to delivery city `Karachi` maani jati hai.
- **Task:** `showCity(city)` mein default parameter lagayein. `showCity()` aur `showCity("Lahore")` call karein.
- **Expected Output:**

```text
Karachi
Lahore
```

### Section C: `return`

**Question 6: Even ya Odd**

- **Scenario:** Game app number ki qism batati hai.
- **Task:** `checkNumber(n)` `"Even"` ya `"Odd"` return kare. `7` aur `10` se test karein.
- **Expected Output:**

```text
Odd
Even
```

**Question 7: Marks Percentage**

- **Scenario:** Student ne 500 mein se 420 marks liye.
- **Task:** `getPercentage(obtained, total)` banayein.
- **Expected Output:** `84`

**Question 8: Predict the Output**

```javascript
function double(n) {
  console.log(n * 2);
}

var answer = double(4);
console.log(answer);
```

- **Task:** Dono outputs aur unki wajah likhein.

### Section D: Loop aur Array

**Question 9: Highest Marks**

- **Scenario:** School ko topper ke marks chahiye.
- **Task:** `getHighest(marks)` banayein. Test: `[45, 82, 67, 91, 58]`
- **Expected Output:** `91`

**Question 10: Prime Checker**

- **Task:** `isPrime(number)` banayein. Loop mein divisors ka `count` ginein aur `count === 2` ko return karein. `13` aur `9` se test karein.
- **Expected Output:**

```text
true
false
```

**Question 11: Palindrome Checker**

- **Scenario:** Word game mein check karna hai ke lafz ulta bhi same hai ya nahi.
- **Task:** `isPalindrome(word)` `true` ya `false` return kare. `"level"` aur `"school"` se test karein.
- **Expected Output:**

```text
true
false
```

### Section E: Scope, Arrow aur Callback

**Question 12: Arrow Function**

- **Task:** `cube` naam ka arrow function banayein aur `cube(3)` print karein.
- **Expected Output:** `27`

**Question 13: Order Complete**

- **Scenario:** Order mukammal hone ke baad thank you message dikhana hai.
- **Task:** `sayThanks()` aur `placeOrder(callback)` banayein. `placeOrder` pehle `Order placed` print kare, phir callback chalaye.
- **Expected Output:**

```text
Order placed
Thank you!
```

### Section F: Debugging

**Question 14: Total ghalat kyun?**

```javascript
function sum(arr) {
  var total = 0;
  for (var i = 0; i < arr.length; i++) {
    total = total + arr[i];
    return total;
  }
}

console.log(sum([10, 20, 30]));
```

- **Task:** Ghalti theek karein aur dry run se wajah samjhayein.
- **Expected Output:** `60`

### Mini Project: Result Card

- **Scenario:** School ko result card system chahiye.
- **Given:** `var marks = [80, 70, 90];` (har subject 100 marks ka)
- **Task:** Teen functions banayein: `getTotal(marks)`, `getPercentage(total, subjects)` aur `getGrade(percentage)`. Grade: 80 ya zyada `A`, 60 ya zyada `B`, warna `C`.
- **Expected Output:**

```text
Total = 240
Percentage = 80
Grade = A
```
