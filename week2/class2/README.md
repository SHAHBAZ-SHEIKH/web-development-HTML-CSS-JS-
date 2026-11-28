# JavaScript: Loops (for, Array, Flag, while)

Is lecture mein hum **loops** shuru se seekhenge: `for`, array ke sath loop, `break`, `continue`, **flag**, `while` aur **palindrome checker**. Beech beech mein **Scenario Questions** hain. Unhein pehle khud solve karein, phir neeche diya gaya solution aur dry run dekhein.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Loop aur `for` loop | Syntax, teen hisse, dry run |
| 2 | Table, Sum, Factorial | Reassignment samajhna |
| 3 | Array ke sath `for` loop | Total, highest, counting, search |
| 4 | `break` aur `continue` | Loop rokna ya round skip karna |
| 5 | Flag | Yaad rakhna ke kuch mila ya nahi |
| 6 | `while` aur `do...while` | Jab rounds pehle se pata na hon |
| 7 | String aur Palindrome Checker | Reverse, palindrome, counting |
| 8 | Common Mistakes aur Revision | Aam ghaltiyan |
| 9 | Practice Questions | Khud karke seekhna |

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

## Step 1: Loop aur `for` Loop

Agar `"Hello"` 1000 baar print karna ho to 1000 lines likhna mumkin nahi. **Loop** ek kaam ko **bar bar (repeat)** karwata hai, jab tak condition sahi rehti hai.

### Real life: Bucket aur Mug

Balti A mein 10 mug paani hai aur Balti B khali hai. Banda kehta hai: **"Mug bhar kar A se B mein daalo, 4 baar!"**

| Round | Balti A | Balti B |
| --- | --- | --- |
| Shuru | 10 | 0 |
| 1 | 9 | 1 |
| 2 | 8 | 2 |
| 3 | 7 | 3 |
| 4 | 6 | 4 |

### Syntax

```javascript
for (initialization; condition; update) {
  // Yeh code bar bar chalega
}
```

| Hissa | Kaam | Example | Kab chalta hai? |
| --- | --- | --- | --- |
| Initialization | Gintee shuru karna | `var i = 1` | Sirf ek baar |
| Condition | Check karna ke loop chale ya nahi | `i <= 5` | Har round se pehle |
| Update | Gintee badhana ya ghatana | `i++` | Har round ke baad |

`i++` yaani `i = i + 1`, `i--` yaani `i = i - 1`, aur `i += 2` yaani `i = i + 2`.

### Diagram

```
 var i = 1            (sirf ek baar)
     │
     ▼
┌──────────┐
│ i <= 5 ? │── false ──►  Loop khatam
└──────────┘
     │ true
     ▼
 console.log(i)
     │
     ▼
 i++  ──────────►  wapas condition par
```

### Pehla Example

```javascript
for (var i = 1; i <= 5; i++) {
  console.log(i);
}
```

**Output:** `1 2 3 4 5` (har number alag line mein)

### Dry Run

| Round | `i` | `i <= 5` | Action | Update ke baad `i` |
| --- | --- | --- | --- | --- |
| 1 | 1 | true | `1` print | 2 |
| 2 | 2 | true | `2` print | 3 |
| 3 | 3 | true | `3` print | 4 |
| 4 | 4 | true | `4` print | 5 |
| 5 | 5 | true | `5` print | 6 |
| 6 | 6 | false | Loop ruk gaya |  |

### Bucket ka Code

```javascript
var baltiA = 10;
var baltiB = 0;

for (var round = 1; round <= 4; round++) {
  baltiA = baltiA - 1;
  baltiB = baltiB + 1;
  console.log("Round " + round + ": A = " + baltiA + ", B = " + baltiB);
}
```

**Output:**

```text
Round 1: A = 9, B = 1
Round 2: A = 8, B = 2
Round 3: A = 7, B = 3
Round 4: A = 6, B = 4
```

### Countdown aur Even Numbers

```javascript
// Ulti ginti: 5 4 3 2 1
for (var i = 5; i >= 1; i--) {
  console.log(i);
}

// Even numbers: 2 4 6 8 10
for (var i = 2; i <= 10; i += 2) {
  console.log(i);
}
```

### Scenario Question 1: Gym Counter

- **Scenario:** Sana ko 5 push-ups karne hain aur app har push-up ginti hai.
- **Task:** `for` loop se `Push-up 1` se `Push-up 5` tak print karein, phir loop ke baad `Done!` print karein.
- **Expected Output:**

```text
Push-up 1
Push-up 2
Push-up 3
Push-up 4
Push-up 5
Done!
```

**Solution 1:**

```javascript
for (var i = 1; i <= 5; i++) {
  console.log("Push-up " + i);
}

console.log("Done!");
```

**Dry Run:**

| Iteration | `i` | `i <= 5` | Output | `i++` ke baad |
| --- | --- | --- | --- | --- |
| 1 | 1 | true | Push-up 1 | 2 |
| 2 | 2 | true | Push-up 2 | 3 |
| 3 | 3 | true | Push-up 3 | 4 |
| 4 | 4 | true | Push-up 4 | 5 |
| 5 | 5 | true | Push-up 5 | 6 |
| Exit | 6 | false | Loop khatam, phir `Done!` |  |

## Step 2: Table, Reassignment, Sum aur Factorial

### Table: Constant aur Variable

5 ki table mein `5` har line mein wohi rehta hai (**constant**), aur `1` se `10` badalta hai (**variable** `i`).

```javascript
const TABLE_NUMBER = 5; // constant: dobara badal nahi sakte

for (var i = 1; i <= 10; i++) {
  console.log(TABLE_NUMBER + " x " + i + " = " + TABLE_NUMBER * i);
}
```

**Output (shuru ki lines):**

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
```

JavaScript mein `const` wali value ko dobara badlein to **TypeError** aata hai.

### Reassignment

Kisi maujooda variable mein **nayi value daalna** reassignment hai. Purani value replace ho jati hai.

```javascript
var a = 0;
a = a + 1; // 1
a = a + 1; // 2
a = a + 1; // 3
console.log(a); // 3
```

`=` ka matlab "barabar" nahi, balke **"value daal do"** hai. Pehle right side calculate hoti hai, phir natija left side mein jata hai.

| Lamba | Chhota |
| --- | --- |
| `a = a + 1` | `a++` ya `a += 1` |
| `a = a - 1` | `a--` ya `a -= 1` |
| `a = a + i` | `a += i` |
| `a = a * i` | `a *= i` |

### Natural Numbers ka Sum

```javascript
var n = 5;
var total = 0; // loop se PEHLE

for (var i = 1; i <= n; i++) {
  total = total + i;
}

console.log(total); // 15
```

| `i` | `total = total + i` | Nayi value |
| --- | --- | --- |
| 1 | `0 + 1` | 1 |
| 2 | `1 + 2` | 3 |
| 3 | `3 + 3` | 6 |
| 4 | `6 + 4` | 10 |
| 5 | `10 + 5` | 15 |

### Factorial

`5! = 5 x 4 x 3 x 2 x 1 = 120`. Yahan jama ki jagah **guna** hota hai, is liye shuruaat `1` se hoti hai. `0` se shuru karein to jawab hamesha `0` aayega.

```javascript
var n = 5;
var fact = 1;

for (var i = 1; i <= n; i++) {
  fact = fact * i;
}

console.log(fact); // 120
```

| `i` | `fact = fact * i` | Nayi value |
| --- | --- | --- |
| 1 | `1 x 1` | 1 |
| 2 | `1 x 2` | 2 |
| 3 | `2 x 3` | 6 |
| 4 | `6 x 4` | 24 |
| 5 | `24 x 5` | 120 |

### Scenario Question 2: Piggy Bank

- **Scenario:** Maryam pehle din 10 rupay, doosre din 20, teesre din 30 jama karti hai, aur isi tarah 7 din tak.
- **Task:** Loop se total savings nikalein.
- **Expected Output:**

```text
Total savings = 280
```

**Solution 2:** Din number `day` ho to us din ki raqam `day * 10` hai.

```javascript
var total = 0;

for (var day = 1; day <= 7; day++) {
  total = total + day * 10;
}

console.log("Total savings = " + total);
```

**Dry Run:**

| Iteration | `day` | `day <= 7` | Aaj ki raqam | `total` (purana + aaj) |
| --- | --- | --- | --- | --- |
| Shuru |  |  |  | 0 |
| 1 | 1 | true | 10 | 0 + 10 = 10 |
| 2 | 2 | true | 20 | 10 + 20 = 30 |
| 3 | 3 | true | 30 | 30 + 30 = 60 |
| 4 | 4 | true | 40 | 60 + 40 = 100 |
| 5 | 5 | true | 50 | 100 + 50 = 150 |
| 6 | 6 | true | 60 | 150 + 60 = 210 |
| 7 | 7 | true | 70 | 210 + 70 = 280 |
| Exit | 8 | false |  | 280 |

## Step 3: Array ke sath `for` Loop

Loop ki gintee `i` ko array ka **index** bana dein, to loop array ki har value tak pohanch jata hai.

### Array ka Recap

| Baat | Matlab | Example |
| --- | --- | --- |
| Array | Ek variable mein kayi values | `var fruits = ["Apple", "Banana", "Mango"];` |
| Index | Position, **0 se shuru** | `fruits[0]` yaani `"Apple"` |
| `length` | Values ki tadaad | `fruits.length` yaani `3` |

```
 index:      0          1          2
         ┌─────────┬──────────┬─────────┐
 fruits  │ "Apple" │ "Banana" │ "Mango" │     length = 3
         └─────────┴──────────┴─────────┘
```

### Syntax

```javascript
for (var i = 0; i < arrayName.length; i++) {
  console.log(arrayName[i]);
}
```

`<` is liye use hota hai kyun ke aakhri index `length - 1` hota hai.

### Example 1: Saari values print karna

```javascript
var fruits = ["Apple", "Banana", "Mango"];

for (var i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

**Output:** `Apple`, `Banana`, `Mango`

| `i` | `i < 3` | `fruits[i]` |
| --- | --- | --- |
| 0 | true | Apple |
| 1 | true | Banana |
| 2 | true | Mango |
| 3 | false | Loop ruk gaya |

### Example 2: Total aur Average

```javascript
var marks = [78, 85, 62, 90, 55];
var total = 0;

for (var i = 0; i < marks.length; i++) {
  total = total + marks[i];
}

console.log("Total = " + total);
console.log("Average = " + total / marks.length);
```

**Output:**

```text
Total = 370
Average = 74
```

### Example 3: Highest aur Lowest

Pehli value ko sab se bari aur sab se chhoti maan lein, phir baqi values se muqabla karein.

```javascript
var marks = [45, 82, 67, 91, 58];
var highest = marks[0];
var lowest = marks[0];

for (var i = 1; i < marks.length; i++) {
  if (marks[i] > highest) {
    highest = marks[i];
  }
  if (marks[i] < lowest) {
    lowest = marks[i];
  }
}

console.log("Highest = " + highest);
console.log("Lowest = " + lowest);
```

**Output:**

```text
Highest = 91
Lowest = 45
```

### Example 4: Counting

```javascript
var marks = [45, 72, 38, 66, 90, 49];
var passed = 0;

for (var i = 0; i < marks.length; i++) {
  if (marks[i] >= 50) {
    passed++;
  }
}

console.log("Passed = " + passed); // Passed = 3
```

### Example 5: Naya Array banana

`push()` array ke aakhir mein nayi value daalta hai.

```javascript
var numbers = [3, 8, 5, 12, 7, 10];
var evens = [];

for (var i = 0; i < numbers.length; i++) {
  if (numbers[i] % 2 === 0) {
    evens.push(numbers[i]);
  }
}

console.log(evens.join(", ")); // 8, 12, 10
```

### Example 6: Array ulta print karna

```javascript
var days = ["Mon", "Tue", "Wed", "Thu"];

for (var i = days.length - 1; i >= 0; i--) {
  console.log(days[i]);
}
```

**Output:** `Thu`, `Wed`, `Tue`, `Mon`

### Example 7: Do Arrays ek sath

Dono arrays mein ek hi index ki values ka jora banta hai.

```javascript
var students = ["Ayesha", "Sana", "Hira"];
var scores = [88, 74, 95];

for (var i = 0; i < students.length; i++) {
  console.log(students[i] + ": " + scores[i]);
}
```

**Output:**

```text
Ayesha: 88
Sana: 74
Hira: 95
```

### Scenario Question 3: Shopping Bill

- **Scenario:** Hira ke cart mein 4 cheezein hain. Bill 1000 se zyada ho to 100 rupay discount milta hai.
- **Given:** `var prices = [250, 400, 150, 300];`
- **Task:** Loop se bill banayein, phir `if` se discount lagayein.
- **Expected Output:**

```text
Bill = 1100
Final Bill = 1000
```

**Solution 3:**

```javascript
var prices = [250, 400, 150, 300];
var bill = 0;

for (var i = 0; i < prices.length; i++) {
  bill = bill + prices[i];
}

console.log("Bill = " + bill);

if (bill > 1000) {
  bill = bill - 100;
}

console.log("Final Bill = " + bill);
```

**Dry Run:**

| Iteration | `i` | `i < 4` | `prices[i]` | `bill` |
| --- | --- | --- | --- | --- |
| Shuru |  |  |  | 0 |
| 1 | 0 | true | 250 | 0 + 250 = 250 |
| 2 | 1 | true | 400 | 250 + 400 = 650 |
| 3 | 2 | true | 150 | 650 + 150 = 800 |
| 4 | 3 | true | 300 | 800 + 300 = 1100 |
| Exit | 4 | false |  | 1100 |

Loop ke baad: `1100 > 1000` true, is liye `1100 - 100 = 1000`.

### Scenario Question 4: Garam Din

- **Scenario:** Weather app ko batana hai ke haftay mein kitne din temperature 35 se **zyada** tha.
- **Given:** `var temps = [32, 36, 38, 35, 31, 40, 34];`
- **Task:** Loop aur counter use karein.
- **Expected Output:**

```text
Hot days = 3
```

**Solution 4:**

```javascript
var temps = [32, 36, 38, 35, 31, 40, 34];
var hotDays = 0;

for (var i = 0; i < temps.length; i++) {
  if (temps[i] > 35) {
    hotDays++;
  }
}

console.log("Hot days = " + hotDays);
```

**Dry Run:**

| Iteration | `i` | `i < 7` | `temps[i]` | `> 35` ? | `hotDays` |
| --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  | 0 |
| 1 | 0 | true | 32 | Nahi | 0 |
| 2 | 1 | true | 36 | Haan | 1 |
| 3 | 2 | true | 38 | Haan | 2 |
| 4 | 3 | true | 35 | Nahi (35, 35 se bara nahi) | 2 |
| 5 | 4 | true | 31 | Nahi | 2 |
| 6 | 5 | true | 40 | Haan | 3 |
| 7 | 6 | true | 34 | Nahi | 3 |
| Exit | 7 | false |  | Loop khatam | 3 |

## Step 4: `break` aur `continue`

`break` **poora loop** khatam karta hai. `continue` sirf **ek round** skip karta hai.

|  | `break` | `continue` |
| --- | --- | --- |
| Kaam | Loop foran band | Is round ka baqi code skip |
| Loop aage chalta hai? | Nahi | Haan |
| Real life | Fire alarm: sab bahar | Gaana skip: playlist jaari |

### `break`

```
┌──────────┐
│ i === 6 ?│── true ──►  break ──►  Loop se bahar
└──────────┘
     │ false
     ▼
 console.log(i)
```

```javascript
for (var i = 1; i <= 10; i++) {
  if (i === 6) {
    break;
  }
  console.log(i);
}
```

**Output:** `1 2 3 4 5` (har ek alag line mein)

### `continue`

```javascript
for (var i = 1; i <= 6; i++) {
  if (i === 3) {
    continue;
  }
  console.log(i);
}
```

**Output:** `1 2 4 5 6`

`for` loop mein `continue` ke baad bhi **update (`i++`) chalta hai**.

### Array ke sath dono

```javascript
var items = ["Milk", "Bread", "Expired", "Eggs", "STOP", "Juice"];

for (var i = 0; i < items.length; i++) {
  if (items[i] === "Expired") {
    continue;
  }
  if (items[i] === "STOP") {
    break;
  }
  console.log(items[i]);
}
```

**Output:**

```text
Milk
Bread
Eggs
```

| `i` | `items[i]` | Kya hua? |
| --- | --- | --- |
| 0 | Milk | Print |
| 1 | Bread | Print |
| 2 | Expired | `continue` |
| 3 | Eggs | Print |
| 4 | STOP | `break`, Juice tak pohanche hi nahi |

### Scenario Question 5: ATM Withdrawals

- **Scenario:** Account mein 5000 rupay hain. Requests ek ek kar ke aati hain. Jo request balance se bari ho, usay **skip** karein aur agli dekhein.
- **Given:** `var balance = 5000;` aur `var requests = [1500, 4000, 2000, 1000];`
- **Task:** `continue` use karein aur aakhir mein balance print karein.
- **Expected Output:**

```text
Paid: 1500
Skipped: 4000
Paid: 2000
Paid: 1000
Balance = 500
```

**Solution 5:**

```javascript
var balance = 5000;
var requests = [1500, 4000, 2000, 1000];

for (var i = 0; i < requests.length; i++) {
  if (requests[i] > balance) {
    console.log("Skipped: " + requests[i]);
    continue;
  }
  balance = balance - requests[i];
  console.log("Paid: " + requests[i]);
}

console.log("Balance = " + balance);
```

**Dry Run:**

| Iteration | `i` | `i < 4` | `requests[i]` | Pehle `balance` | Request > balance ? | Output | Baad mein `balance` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | true | 1500 | 5000 | Nahi | Paid: 1500 | 3500 |
| 2 | 1 | true | 4000 | 3500 | Haan, `continue` | Skipped: 4000 | 3500 |
| 3 | 2 | true | 2000 | 3500 | Nahi | Paid: 2000 | 1500 |
| 4 | 3 | true | 1000 | 1500 | Nahi | Paid: 1000 | 500 |
| Exit | 4 | false |  | 500 |  | Balance = 500 | 500 |

## Step 5: Flag ka Concept

**Flag** ek variable hai (aam taur par `true` ya `false`) jo yaad rakhta hai ke loop ke dauran **koi khaas baat hui ya nahi**.

### Real life: Jhandi (Flag)

Teacher bags check kar rahi hain ke kisi ke paas mobile hai ya nahi. Shuru mein jhandi **neeche** hai (`false`). Mobile mil jaye to jhandi **upar** (`true`). Saari checking ke baad teacher sirf jhandi dekh kar jawab deti hain.

### Flag ke 3 Steps

1. **Set:** Loop se **pehle** flag banayein: `var found = false;`
2. **Badlein:** Loop ke **andar** cheez mil jaye to `found = true;`
3. **Check:** Loop ke **baad** `if (found)` se faisla karein.

```
 found = false
      │
      ▼
 loop: har value check karo
      │
      ▼
┌────────────────────┐
│ value mil gayi ?   │── true ──►  found = true ──► break
└────────────────────┘
      │ false ──► agli value
      ▼ (loop ke baad)
┌────────────────────┐
│ found === true ?   │── true ──►  "Mil gaya"
└────────────────────┘
      │ false
      ▼
 "Nahi mila"
```

### Example 1: Array mein naam dhoondhna

```javascript
var students = ["Ayesha", "Sana", "Hira", "Noor"];
var searchName = "Hira";
var found = false;

for (var i = 0; i < students.length; i++) {
  if (students[i] === searchName) {
    found = true;
    break;
  }
}

if (found) {
  console.log(searchName + " list mein hai");
} else {
  console.log(searchName + " list mein nahi hai");
}
```

**Output:** `Hira list mein hai`

| `i` | `students[i]` | Match? | `found` |
| --- | --- | --- | --- |
| Shuru |  |  | false |
| 0 | Ayesha | Nahi | false |
| 1 | Sana | Nahi | false |
| 2 | Hira | Haan | **true**, phir `break` |

### Flag ke baghair ghalti

`else` ko loop ke **andar** rakhne se har naam par message print hota hai:

```javascript
// Ghalat tareeqa
for (var i = 0; i < students.length; i++) {
  if (students[i] === searchName) {
    console.log("Mil gaya");
  } else {
    console.log("Nahi mila");
  }
}
```

**Output:** `Nahi mila`, `Nahi mila`, `Mil gaya`, `Nahi mila`. Faisla **poori list dekhne ke baad** hona chahiye, aur yahi kaam flag karta hai.

### Example 2: Prime Number Check (Count wala tareeqa)

**Prime number** woh hai jo sirf **2 numbers** se poora taqseem ho: `1` se aur khud se. Jaise `11`, `13`, `17`.

**Logic:**

1. Loop se pehle `count = 0` banayein.
2. Loop `1` se `number` tak chalayein (`number` khud bhi shamil).
3. Jab bhi `number % i === 0` ho, `count++` karein.
4. Loop ke **baad** check karein: `count === 2` ho to **Prime**, warna **Prime nahi**.

Yahan `break` nahi lagate, kyun ke saare divisors ginne hain.

```javascript
var number = 13;
var count = 0;

for (var i = 1; i <= number; i++) {
  if (number % i === 0) {
    count++;
  }
}

if (count === 2) {
  console.log(number + " is Prime ✅");
} else {
  console.log(number + " is NOT Prime ❌");
}
```

**Output:** `13 is Prime ✅`

**Diagram:**

```
 count = 0
     │
     ▼
 loop: i = 1 se number tak
     │
     ▼
┌────────────────────┐
│ number % i === 0 ? │── true ──►  count++
└────────────────────┘
     │ false ──► agla i
     ▼ (loop ke baad)
┌────────────────────┐
│ count === 2 ?      │── true ──►  Prime ✅
└────────────────────┘
     │ false
     ▼
 NOT Prime ❌
```

**Dry Run (`number = 13`):**

| Iteration | `i` | `i <= 13` | `13 % i` | `=== 0` ? | `count` |
| --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  | 0 |
| 1 | 1 | true | 0 | Haan | **1** |
| 2 | 2 | true | 1 | Nahi | 1 |
| 3 | 3 | true | 1 | Nahi | 1 |
| 4 | 4 | true | 1 | Nahi | 1 |
| 5 | 5 | true | 3 | Nahi | 1 |
| 6 | 6 | true | 1 | Nahi | 1 |
| 7 | 7 | true | 6 | Nahi | 1 |
| 8 | 8 | true | 5 | Nahi | 1 |
| 9 | 9 | true | 4 | Nahi | 1 |
| 10 | 10 | true | 3 | Nahi | 1 |
| 11 | 11 | true | 2 | Nahi | 1 |
| 12 | 12 | true | 1 | Nahi | 1 |
| 13 | 13 | true | 0 | Haan | **2** |
| Exit | 14 | false |  | Loop khatam | 2 |

Loop ke baad: `2 === 2` **true**, is liye **13 Prime hai ✅**.

**Dry Run (`number = 9`):**

| Iteration | `i` | `i <= 9` | `9 % i` | `=== 0` ? | `count` |
| --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  | 0 |
| 1 | 1 | true | 0 | Haan | **1** |
| 2 | 2 | true | 1 | Nahi | 1 |
| 3 | 3 | true | 0 | Haan | **2** |
| 4 | 4 | true | 1 | Nahi | 2 |
| 5 | 5 | true | 4 | Nahi | 2 |
| 6 | 6 | true | 3 | Nahi | 2 |
| 7 | 7 | true | 2 | Nahi | 2 |
| 8 | 8 | true | 1 | Nahi | 2 |
| 9 | 9 | true | 0 | Haan | **3** |
| Exit | 10 | false |  | Loop khatam | 3 |

Loop ke baad: `3 === 2` **false**, is liye **9 Prime nahi ❌**. Dhyan dein ke beech mein `count` 2 tha, is liye faisla hamesha loop ke **baad** karein.

**Aur numbers:**

| `number` | Divisors | `count` | Natija |
| --- | --- | --- | --- |
| 11 | 1, 11 | 2 | Prime ✅ |
| 17 | 1, 17 | 2 | Prime ✅ |
| 12 | 1, 2, 3, 4, 6, 12 | 6 | Prime nahi ❌ |
| 1 | 1 | 1 | Prime nahi ❌ |

### Example 3: Kya sab students pass hain?

```javascript
var marks = [65, 72, 48, 90];
var allPassed = true;

for (var i = 0; i < marks.length; i++) {
  if (marks[i] < 50) {
    allPassed = false;
    break;
  }
}

console.log(allPassed ? "Sab pass hain" : "Sab pass nahi hain");
```

**Output:** `Sab pass nahi hain`

`condition ? a : b` chhota `if / else` hai: condition true ho to `a`, warna `b`.

### Flag ki shuruaat kya rakhein?

| Sawal | Shuru ki value | Kab badlein? |
| --- | --- | --- |
| Kya **koi ek** mojood hai? | `false` | Mil jaye to `true` |
| Kya **sab** sahi hain? | `true` | Ek bhi ghalat ho to `false` |

### Scenario Question 6: Login Check

- **Scenario:** App check karti hai ke username registered hai ya nahi.
- **Given:** `var users = ["ali", "sara", "hina"];` aur `var username = "sara";`
- **Task:** Flag aur `break` use karein. Phir `username = "bilal"` se dobara test karein.
- **Expected Output (dono tests):**

```text
Welcome sara
User not found
```

**Solution 6:**

```javascript
var users = ["ali", "sara", "hina"];
var username = "sara";
var found = false;

for (var i = 0; i < users.length; i++) {
  if (users[i] === username) {
    found = true;
    break;
  }
}

if (found) {
  console.log("Welcome " + username);
} else {
  console.log("User not found");
}
```

**Dry Run (`username = "sara"`):**

| Iteration | `i` | `i < 3` | `users[i]` | Match? | `found` |
| --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  | false |
| 1 | 0 | true | ali | Nahi | false |
| 2 | 1 | true | sara | Haan, `break` | **true** |

`hina` check hi nahi hua. Output: `Welcome sara`.

**Dry Run (`username = "bilal"`):**

| Iteration | `i` | `i < 3` | `users[i]` | Match? | `found` |
| --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  | false |
| 1 | 0 | true | ali | Nahi | false |
| 2 | 1 | true | sara | Nahi | false |
| 3 | 2 | true | hina | Nahi | false |
| Exit | 3 | false |  | Loop khatam | false |

Output: `User not found`.

### Scenario Question 7: Stock Check

- **Scenario:** Dukandar ko pata karna hai ke koi item out of stock (quantity `0`) hai ya nahi.
- **Given:** `var stock = [12, 5, 0, 8];`
- **Task:** `hasEmpty` flag use karein.
- **Expected Output:**

```text
Restock needed
```

**Solution 7:**

```javascript
var stock = [12, 5, 0, 8];
var hasEmpty = false;

for (var i = 0; i < stock.length; i++) {
  if (stock[i] === 0) {
    hasEmpty = true;
    break;
  }
}

if (hasEmpty) {
  console.log("Restock needed");
} else {
  console.log("Stock is OK");
}
```

**Dry Run:**

| Iteration | `i` | `i < 4` | `stock[i]` | `=== 0` ? | `hasEmpty` |
| --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  | false |
| 1 | 0 | true | 12 | Nahi | false |
| 2 | 1 | true | 5 | Nahi | false |
| 3 | 2 | true | 0 | Haan, `break` | **true** |

Chauthi value `8` check nahi hui. Output: `Restock needed`.

## Step 6: `while` Loop

`while` loop tab tak chalta hai **jab tak condition true** hai. Yeh tab kaam aata hai jab **pehle se pata na ho** ke kitne rounds honge.

### Real life

> "Jab tak balti bhar na jaye, paani daalte raho." Mug kitni baar daalna parega, yeh balti aur mug ke size par depend karta hai.

### Syntax

```javascript
// initialization
while (condition) {
  // code
  // update
}
```

```
 var i = 1
     │
     ▼
┌──────────┐
│ i <= 5 ? │── false ──►  Loop khatam
└──────────┘
     │ true
     ▼
 console.log(i), phir i++ ──►  wapas condition par
```

### Example 1: 1 se 5 tak

```javascript
var i = 1;

while (i <= 5) {
  console.log(i);
  i++;
}
```

**Output:** `1 2 3 4 5` (har ek alag line mein). Agar `i++` bhool jayein to `i` hamesha `1` rahega aur **infinite loop** ban jayega.

### Example 2: Balti bharna

```javascript
var water = 0;
var mugs = 0;

while (water < 10) {
  water = water + 3;
  mugs++;
  console.log("Mug " + mugs + ": paani = " + water + " litre");
}
```

**Output:**

```text
Mug 1: paani = 3 litre
Mug 2: paani = 6 litre
Mug 3: paani = 9 litre
Mug 4: paani = 12 litre
```

(Maan lein balti ko kam az kam 10 litre chahiye. Condition sirf round ke **shuru** mein check hoti hai, is liye paani 12 tak gaya.)

### Example 3: Digits ginna aur unka Sum

`number % 10` aakhri digit deta hai. `Math.floor(number / 10)` aakhri digit hata deta hai.

```javascript
var number = 4725;
var count = 0;
var sum = 0;

while (number > 0) {
  var digit = number % 10;
  sum = sum + digit;
  count++;
  number = Math.floor(number / 10);
}

console.log("Digits = " + count + ", Sum = " + sum);
```

**Output:** `Digits = 4, Sum = 18`

| `number` (shuru) | `digit` | `sum` | `count` | `number` (baad) |
| --- | --- | --- | --- | --- |
| 4725 | 5 | 5 | 1 | 472 |
| 472 | 2 | 7 | 2 | 47 |
| 47 | 7 | 14 | 3 | 4 |
| 4 | 4 | 18 | 4 | 0 |

### Example 4: Array ke sath `while`

```javascript
var colors = ["Red", "Green", "Blue"];
var i = 0;

while (i < colors.length) {
  console.log(colors[i]);
  i++;
}
```

### Example 5: `while` aur Flag (Sahi PIN)

`prompt()` browser mein user se input leta hai, is liye yeh code **browser** mein chalayein.

```javascript
var correctPin = "1234";
var isCorrect = false;
var attempts = 0;

while (!isCorrect && attempts < 3) {
  var pin = prompt("PIN likhein:");
  attempts++;
  if (pin === correctPin) {
    isCorrect = true;
  }
}

console.log(isCorrect ? "Login ho gaya ✅" : "Card block ❌");
```

`!isCorrect` ka matlab hai "abhi sahi nahi hua". `&&` ka matlab hai dono conditions true hon.

### `do...while` Loop

`do...while` pehle code chalata hai aur **baad mein** condition check karta hai, is liye body **kam az kam ek baar** zaroor chalti hai.

```javascript
var i = 10;

do {
  console.log(i);
  i++;
} while (i <= 5);
```

**Output:** `10`. Condition false thi, phir bhi ek baar chala.

### `for`, `while` aur `do...while` mein farq

| Loop | Kab use karein? | Condition check | Kam az kam rounds |
| --- | --- | --- | --- |
| `for` | Rounds ya array length pata ho | Pehle | 0 |
| `while` | Rounds pata na hon | Pehle | 0 |
| `do...while` | Ek baar to chalana hi ho | Baad mein | 1 |

### Scenario Question 8: Mobile Charging

- **Scenario:** Battery 40% hai aur har 10 minute mein 15% charge hoti hai.
- **Given:** `var battery = 40;` aur `var minutes = 0;`
- **Task:** `while` loop se pata karein ke 100% tak pohanchne mein kitne minute lagenge.
- **Expected Output:**

```text
Battery full in 40 minutes
```

**Solution 8:**

```javascript
var battery = 40;
var minutes = 0;

while (battery < 100) {
  battery = battery + 15;
  minutes = minutes + 10;
}

console.log("Battery full in " + minutes + " minutes");
```

**Dry Run:**

| Iteration | Shuru mein `battery` | `battery < 100` | Naya `battery` | `minutes` |
| --- | --- | --- | --- | --- |
| Shuru | 40 |  |  | 0 |
| 1 | 40 | true | 55 | 10 |
| 2 | 55 | true | 70 | 20 |
| 3 | 70 | true | 85 | 30 |
| 4 | 85 | true | 100 | 40 |
| Exit | 100 | false |  | 40 |

### Scenario Question 9: Savings Goal

- **Scenario:** Noor har haftay 750 rupay bachati hai. Usay 5000 ki cheez khareedni hai.
- **Task:** `while` loop se haftay ginein.
- **Expected Output:**

```text
Weeks = 7, Savings = 5250
```

**Solution 9:**

```javascript
var savings = 0;
var weeks = 0;

while (savings < 5000) {
  savings = savings + 750;
  weeks++;
}

console.log("Weeks = " + weeks + ", Savings = " + savings);
```

**Dry Run:**

| Iteration | Shuru mein `savings` | `savings < 5000` | Naya `savings` | `weeks` |
| --- | --- | --- | --- | --- |
| Shuru | 0 |  |  | 0 |
| 1 | 0 | true | 750 | 1 |
| 2 | 750 | true | 1500 | 2 |
| 3 | 1500 | true | 2250 | 3 |
| 4 | 2250 | true | 3000 | 4 |
| 5 | 3000 | true | 3750 | 5 |
| 6 | 3750 | true | 4500 | 6 |
| 7 | 4500 | true | 5250 | 7 |
| Exit | 5250 | false |  | 7 |

## Step 7: String Loop aur Palindrome Checker

String par bhi array ki tarah loop chalta hai: `text[i]` ek character deta hai aur `text.length` characters ki tadaad.

```javascript
var text = "Cat";

for (var i = 0; i < text.length; i++) {
  console.log(text[i]);
}
```

**Output:** `C`, `a`, `t`

### String Reverse (bina `reverse()` ke)

Aakhri index se shuru karein aur `0` tak ulta chalein.

```javascript
var text = "School";
var reversed = "";

for (var i = text.length - 1; i >= 0; i--) {
  reversed = reversed + text[i];
}

console.log(reversed); // loohcS
```

### Palindrome kya hai?

Woh text jo **seedha aur ulta ek jaisa** parha jaye, jaise `madam`, `level`, `racecar`.

### Tareeqa 1: Reverse karke Compare

```javascript
var text = "racecar";
var reversed = "";

for (var i = text.length - 1; i >= 0; i--) {
  reversed = reversed + text[i];
}

if (text === reversed) {
  console.log("Palindrome ✅");
} else {
  console.log("Not a palindrome ❌");
}
```

**Output:** `Palindrome ✅`

### Tareeqa 2: Flag wala Palindrome Checker

Pehle character ko aakhri se milayein, doosre ko doosre aakhri se. Ek bhi jora na mile to flag `false` aur `break`.

```
   m    a    d    a    m
   0    1    2    3    4
   ▲                   ▲     i = 0: text[0] aur text[4]
        ▲         ▲          i = 1: text[1] aur text[3]
```

Aakhri taraf ka index `text.length - 1 - i` hota hai. Sirf **aadhi string** tak check karna kafi hai.

```javascript
var text = "madam";
var isPalindrome = true;

for (var i = 0; i < Math.floor(text.length / 2); i++) {
  if (text[i] !== text[text.length - 1 - i]) {
    isPalindrome = false;
    break;
  }
}

console.log(isPalindrome ? "Palindrome ✅" : "Not a palindrome ❌");
```

**Dry Run (`"madam"`):**

| `i` | `text[i]` | Aakhri taraf | Match? | `isPalindrome` |
| --- | --- | --- | --- | --- |
| 0 | m | m | Haan | true |
| 1 | a | a | Haan | true |

**Dry Run (`"hello"`):** `i = 0` par `h` aur `o` alag hain, is liye `isPalindrome = false` aur `break`.

### Smart Checker: Capital letters, spaces aur While

`"Never Odd Or Even"` bhi palindrome hai, agar spaces aur capital letters ko nazar andaz karein. Pehle text saaf karein, phir `while` se dono taraf se check karein.

```javascript
var text = "Never Odd Or Even";
var lower = text.toLowerCase();
var clean = "";

for (var i = 0; i < lower.length; i++) {
  if (lower[i] !== " ") {
    clean = clean + lower[i];
  }
}

var left = 0;
var right = clean.length - 1;
var isPalindrome = true;

while (left < right) {
  if (clean[left] !== clean[right]) {
    isPalindrome = false;
    break;
  }
  left++;
  right--;
}

console.log(isPalindrome ? "Palindrome ✅" : "Not a palindrome ❌");
```

**Output:** `Palindrome ✅`. Yeh checker sirf spaces hatata hai, comma jaise symbols nahi.

### Array mein Palindrome words dhoondhna (Nested Loop)

Bahar wala loop har word leta hai, aur andar wala loop us word ko check karta hai. Flag har naye word ke liye **dobara `true`** hota hai.

```javascript
var words = ["level", "book", "noon", "pen"];

for (var w = 0; w < words.length; w++) {
  var word = words[w];
  var isPalindrome = true;

  for (var i = 0; i < Math.floor(word.length / 2); i++) {
    if (word[i] !== word[word.length - 1 - i]) {
      isPalindrome = false;
      break;
    }
  }

  if (isPalindrome) {
    console.log(word);
  }
}
```

**Output:** `level`, `noon`

Andar wala `break` sirf **andar wale loop** ko rokta hai.

### Letters, Digits aur Symbols ginna

```javascript
var text = "P@#yn26at^&i5ve";
var letters = 0;
var digits = 0;
var symbols = 0;

for (var i = 0; i < text.length; i++) {
  var ch = text[i].toLowerCase();

  if (ch >= "a" && ch <= "z") {
    letters++;
  } else if (ch >= "0" && ch <= "9") {
    digits++;
  } else {
    symbols++;
  }
}

console.log("Letters=" + letters + ", Digits=" + digits + ", Symbols=" + symbols);
```

**Output:** `Letters=8, Digits=3, Symbols=4`

### Scenario Question 10: Word Game

- **Scenario:** Game mein player lafz likhta hai. Palindrome ho to 10 points milte hain, warna 0.
- **Given:** `var word = "Madam";`
- **Task:** Capital letters ka farq khatam karein, flag se check karein aur points print karein.
- **Expected Output:**

```text
Points = 10
```

**Solution 10:**

```javascript
var word = "Madam";
var text = word.toLowerCase();
var isPalindrome = true;

for (var i = 0; i < Math.floor(text.length / 2); i++) {
  if (text[i] !== text[text.length - 1 - i]) {
    isPalindrome = false;
    break;
  }
}

var points = 0;
if (isPalindrome) {
  points = 10;
}

console.log("Points = " + points);
```

**Dry Run:** `text = "madam"`, `length = 5`, aur `Math.floor(5 / 2) = 2`.

| Iteration | `i` | `i < 2` | `text[i]` | `text[4 - i]` | Alag hain? | `isPalindrome` |
| --- | --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  |  | true |
| 1 | 0 | true | m | m | Nahi | true |
| 2 | 1 | true | a | a | Nahi | true |
| Exit | 2 | false |  |  | Loop khatam | true |

Beech wala `d` check karne ki zaroorat nahi. Flag `true` hai, is liye `Points = 10`.

### Scenario Question 11: Vowel Counter

- **Scenario:** English teacher ko ek lafz ke vowels (a, e, i, o, u) ginne hain.
- **Given:** `var word = "education";`
- **Task:** String par loop chalayein aur vowels ginein.
- **Expected Output:**

```text
Vowels = 5
```

**Solution 11:**

```javascript
var word = "education";
var vowels = 0;

for (var i = 0; i < word.length; i++) {
  var ch = word[i];
  if (ch === "a" || ch === "e" || ch === "i" || ch === "o" || ch === "u") {
    vowels++;
  }
}

console.log("Vowels = " + vowels);
```

`||` ka matlab **"ya"** hai: koi ek condition bhi true ho to `if` chalega.

**Dry Run:**

| Iteration | `i` | `i < 9` | `ch` | Vowel? | `vowels` |
| --- | --- | --- | --- | --- | --- |
| Shuru |  |  |  |  | 0 |
| 1 | 0 | true | e | Haan | 1 |
| 2 | 1 | true | d | Nahi | 1 |
| 3 | 2 | true | u | Haan | 2 |
| 4 | 3 | true | c | Nahi | 2 |
| 5 | 4 | true | a | Haan | 3 |
| 6 | 5 | true | t | Nahi | 3 |
| 7 | 6 | true | i | Haan | 4 |
| 8 | 7 | true | o | Haan | 5 |
| 9 | 8 | true | n | Nahi | 5 |
| Exit | 9 | false |  | Loop khatam | 5 |

## Step 8: Common Mistakes aur Revision

### Aam Ghaltiyan

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `i <= arr.length` | `i < arr.length` | Extra round mein `undefined` aata hai |
| `arr.length()` | `arr.length` | `length` ke baad brackets nahi lagte |
| `for (var i = 1, i <= 5, i++)` | `for (var i = 1; i <= 5; i++)` | Teen hisse `;` se alag hote hain |
| `while` mein `i++` bhool jana | Body mein `i++` likhein | Warna infinite loop |
| `while` mein `continue` se pehle update na karna | Pehle update, phir `continue` | Update skip hua to infinite loop |
| `total = 0` loop ke andar | Loop se pehle | Har round mein total reset ho jata hai |
| Factorial mein `fact = 0` | `fact = 1` | Jawab hamesha `0` aata hai |
| `if (x = 5)` | `if (x === 5)` | `=` value deta hai, `===` muqabla karta hai |
| Search mein `else` se "Nahi mila" loop ke andar | Flag banayein, loop ke baad check karein | Faisla poori list ke baad hota hai |
| `else` mein `found = false` likhna | Sirf match par `found = true` | Agli value pichla jawab mita deti hai |
| Nested loop mein flag bahar set karna | Har word ke liye andar reset karein | Pichle word ka jawab agle par lag jata hai |

### Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| `for` | Initialization; Condition; Update |
| Array loop | `for (var i = 0; i < a.length; i++)` |
| Ulta loop | `for (var i = a.length - 1; i >= 0; i--)` |
| Sum / Factorial | `total = 0` / `fact = 1` |
| `break` / `continue` | Loop band / round skip |
| Flag | Pehle set, andar badlein, baad mein check |
| `while` | Jab tak condition true |
| `do...while` | Kam az kam ek baar |
| Palindrome | `text[i]` aur `text[text.length - 1 - i]` milayein |

## Step 9: Practice Questions

Output dikhane ke liye `console.log()` use karein.

### Section A: `for` aur Array

**Question 1: Table of 7**

- **Scenario:** Teacher ko 7 ki table (1 se 5 tak) board par chahiye.
- **Task:** `for` loop use karein.
- **Expected Output:**

```text
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
```

**Question 2: Cricket Score**

- **Scenario:** Coach ko 6 balls ka total score aur chakkon (6) ki tadaad chahiye.
- **Given:** `var balls = [4, 6, 1, 0, 6, 2];`
- **Expected Output:**

```text
Total = 19, Sixes = 2
```

**Question 3: Sab se sasti cheez**

- **Scenario:** Customer ko sab se kam qeemat dekhni hai.
- **Given:** `var prices = [450, 220, 800, 180, 390];`
- **Expected Output:**

```text
Cheapest = 180
```

### Section B: Flag aur `break`

**Question 4: Roll Number Search**

- **Scenario:** Exam hall mein check karna hai ke roll number 105 list mein hai ya nahi.
- **Given:** `var rolls = [101, 103, 105, 107];`
- **Expected Output:**

```text
Roll number 105 found
```

**Question 5: Duplicate Check**

- **Scenario:** Registration form mein dekhna hai ke koi email do baar to nahi aayi.
- **Given:** `var emails = ["a@x.com", "b@x.com", "a@x.com"];`
- **Hint:** Nested loop aur flag. Andar wala loop `j = i + 1` se shuru karein.
- **Expected Output:**

```text
Duplicate found
```

**Question 6: Pehla Fail Student**

- **Scenario:** Teacher ko pehle fail student (marks 50 se kam) ki position chahiye.
- **Given:** `var marks = [77, 64, 41, 90, 35];`
- **Expected Output:**

```text
First fail at index 2
```

### Section C: `while`

**Question 7: Number Reverse**

- **Scenario:** Ek puzzle app number ke digits ulte karti hai.
- **Given:** `var number = 1234;`
- **Hint:** `reversed = reversed * 10 + digit`
- **Expected Output:**

```text
4321
```

**Question 8: Number Palindrome**

- **Scenario:** Car ki number plate `1221` ulti bhi wohi hai ya nahi?
- **Given:** `var number = 1221;`
- **Hint:** Asal number ki copy pehle sambhal lein.
- **Expected Output:**

```text
Palindrome ✅
```

**Question 9: Half karte raho**

- **Scenario:** 100 ko bar bar aadha (poora hissa) karein jab tak woh 1 na ho jaye.
- **Given:** `var n = 100;` aur `var steps = 0;`
- **Expected Output:**

```text
Steps = 6
```

### Section D: Predict the Output

**Question 10:** Bina run kiye output aur dry run likhein.

```javascript
var nums = [3, 7, 2, 9];
var found = false;

for (var i = 0; i < nums.length; i++) {
  if (nums[i] > 5) {
    found = true;
    break;
  }
  console.log(nums[i]);
}

console.log(found);
```

**Question 11:** Output kya hoga?

```javascript
var i = 0;

while (i < 5) {
  i++;
  if (i === 3) {
    continue;
  }
  console.log(i);
}
```

### Section E: Debugging Challenge

**Question 12: Search hamesha `false`**

`"Sana"` list mein hai, phir bhi `false` aata hai. Ghalti theek karein.

```javascript
var list = ["Ali", "Sana", "Hira"];
var found = false;

for (var i = 0; i < list.length; i++) {
  if (list[i] === "Sana") {
    found = true;
  } else {
    found = false;
  }
}

console.log(found);
```

- **Expected Output:** `true`

**Question 13: Loop rukta hi nahi**

Yeh code browser ko atka dega, is liye pehle parh kar ghalti dhundein.

```javascript
var i = 1;

while (i <= 5) {
  console.log(i);
}
```

- **Expected Output (theek code ke baad):** `1 2 3 4 5`, har number alag line mein.

### Mini Project: Class Result System

- **Scenario:** School ko ek chhota result system chahiye.
- **Given:**

```javascript
var students = ["Ayesha", "Sana", "Hira", "Noor"];
var marks = [82, 45, 91, 67];
```

- **Task:** Har student ka Pass/Fail (pass: 50 ya zyada), class average, topper ka naam, aur flag se batayein ke sab pass hain ya nahi. Aakhir mein un students ke naam print karein jin ka naam palindrome hai (capital letters ka farq khatam karke).
- **Expected Output:**

```text
Ayesha: Pass
Sana: Fail
Hira: Pass
Noor: Pass
Average = 71.25
Topper = Hira
Sab pass nahi hain
Koi palindrome naam nahi
```

- **Hint:** Aakhri line ke liye bhi ek flag chahiye.
