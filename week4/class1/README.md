# JavaScript: Objects aur Array of Objects

Dec 3, 2026 · @Shahbaz Ahmed

> **Note:** Is lecture mein hum JavaScript ke Objects ko bilkul shuru se seekhenge: object kya hai, kyun use karte hain, kaise banate hain aur us mein kaun kaun si values aa sakti hain. Phir Array aur Object ka farq samjhenge aur dono ko mila kar Array of Objects seekhenge. Har step mein pehle masla, phir hal, phir code, Output aur Dry Run hoga.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Object kya hai | Alag alag variables ka masla aur object ka hal |
| 2 | Object kyun use karte hain | Object ke faide samajhna |
| 3 | Object kaise banate hain | Syntax, key aur value |
| 4 | Object mein kaun si values | Har data type ki value rakhna |
| 5 | Properties ke sath kaam | Parhna, badalna, jorna, hatana, check karna |
| 6 | Methods aur this | Object ke andar function rakhna |
| 7 | Object par loop | Saari properties par chalna |
| 8 | Array aur Object ka farq | Dono ka concept aur kab kya use karna hai |
| 9 | Array of Objects | Bohat saari cheezon ka record |
| 10 | Nested data | Object ke andar array aur object |
| 11 | Solved Problems | Real masail dry run ke sath |
| 12 | Common Mistakes aur Revision | Aam ghaltiyan aur mukhtasar dohrai |
| 13 | Practice Questions | Khud mashq karna |

## Step 1: Object kya hai?

**Masla:** Ek student ki maloomat (name, age, city) program mein rakhni hain. Ab tak hum alag alag variables banate the.

```javascript
let studentName = "Ayesha";
let studentAge = 20;
let studentCity = "Lahore";

console.log(studentName, studentAge, studentCity);
```

**Output:**

```
Ayesha 20 Lahore
```

Ek student ke liye 3 variables ban gaye. Ab sochiye 2 students hon to 6 variables, aur 50 students hon to 150 variables. In sab ke naam yaad rakhna aur yeh pehchanna ke kaun sa variable kis student ka hai bohat mushkil ho jata hai.

**Hal:** Ek student ki saari maloomat ko ek hi jagah **object** mein rakh dein.

```javascript
let student = {
  name: "Ayesha",
  age: 20,
  city: "Lahore"
};

console.log(student);
```

**Output:**

```
{ name: 'Ayesha', age: 20, city: 'Lahore' }
```

Ab ek student ki saari maloomat ek hi variable `student` mein hain, aur har cheez ka apna naam bhi hai.

> **Real-life example:** Student ka ID card ya admission form dekhein. Us mein har khane ka ek naam hota hai (Name, Age, City) aur us ke samne us ki value likhi hoti hai. Object bilkul isi form ki tarah hai.

&#91;embedded content: object · key aur value ke jode\]

Object ki har row ek property hai: baen taraf key (naam) aur daen taraf us ki value.

### Object ki tareef

**Object** ek aisi cheez hai jis mein kisi ek chiz (jaise student, gaari ya product) ki maloomat **key aur value ke jodon** ki shakal mein rakhi jati hai.

### Zaroori alfaaz

| Lafz | Matlab | Misal |
| --- | --- | --- |
| Object | Poora collection | `student` |
| Property | Ek key aur us ki value ka jora | `name: "Ayesha"` |
| Key | Property ka naam (label) | `name` |
| Value | Property ki value | `"Ayesha"` |

## Step 2: Object kyun use karte hain?

**Masla:** Ek student ki maloomat array mein bhi rakhi ja sakti hai. Phir object ki zaroorat kyun parhi? Dono ko ek misal mein dekhte hain.

```javascript
let studentArray = ["Ayesha", 20, "Lahore"];
let studentObject = { name: "Ayesha", age: 20, city: "Lahore" };

console.log(studentArray[1]);
console.log(studentObject.age);
```

**Output:**

```
20
20
```

Natija dono ka ek hi hai, lekin farq samjhein:

- `studentArray[1]` parh kar yeh pata nahi chalta ke `1` number position par kya rakha hai. Yeh yaad rakhna parta hai ke index 1 umar hai.
- `studentObject.age` khud batata hai ke hum umar mang rahe hain.

### Object ke faide

| Faida | Wazahat |
| --- | --- |
| Related data ek jagah | Ek cheez ki saari maloomat ek hi variable mein |
| Samajhne mein aasan | Har value ka naam (key) hota hai, index yaad nahi rakhna parta |
| Function ko ek hi cheez dena | Poora object ek parameter ki tarah bhej sakte hain |
| Asal duniya ka data | Database aur API ka data (JSON) bhi objects ki shakal mein hota hai |

### Function ko object dena

Object ka sab se bara faida yeh hai ke function ko poori maloomat ek hi parameter mein de sakte hain.

```javascript
function showStudent(student) {
  console.log(student.name + " ka shehar: " + student.city);
}

let s1 = { name: "Ayesha", age: 20, city: "Lahore" };
let s2 = { name: "Bilal", age: 22, city: "Multan" };

showStudent(s1);
showStudent(s2);
```

**Output:**

```
Ayesha ka shehar: Lahore
Bilal ka shehar: Multan
```

Function ko 3 alag alag parameters (naam, umar, shehar) dene ke bajaye sirf ek parameter `student` diya gaya. Yeh `student` parameter ek object hai, jis ke andar se function apni zaroorat ki cheez nikal leta hai.

> **Real-life example:** Courier company ko 3 alag alag parchiyan dene ke bajaye ek hi file mein sab kaghaz de dein to kaam aasan hota hai. Object woh file hai jis mein ek cheez ka saara data rehta hai.

> **MERN developer ke liye:** MongoDB ka document, API ka JSON response aur React ka `props` sab objects hi hain. Is liye object samajhna JavaScript ka sab se zaroori hissa hai.

## Step 3: Object kaise banate hain?

**Masla:** Object ko program mein likhne ka sahi tareeqa kya hai? Is ke liye curly brackets `{ }` use hote hain. Is tareeqe ko **object literal** kehte hain.

### Syntax

```
let objectName = {
  key1: value1,
  key2: value2,
  key3: value3
};
```

### Misal

```javascript
let book = {
  title: "JavaScript Basics",
  pages: 250,
  price: 1200
};

console.log(book);
console.log(typeof book);
```

**Output:**

```
{ title: 'JavaScript Basics', pages: 250, price: 1200 }
object
```

### Syntax Breakdown

| Hissa | Matlab |
| --- | --- |
| `let book` | Variable ka naam, jis mein object rakha jayega |
| `{ }` | Curly brackets, object yahin shuru aur khatam hota hai |
| `title` | Key (property ka naam) |
| `:` | Colon, key aur value ke darmiyan |
| `"JavaScript Basics"` | Value |
| `,` | Comma, ek property ko doosri se alag karta hai |
| `;` | Poora statement khatam |
| `typeof book` | Batata hai ke `book` ki qism `object` hai |

**Dry Run:**

| Property | Key | Value | Value ki qism |
| --- | --- | --- | --- |
| 1 | `title` | `"JavaScript Basics"` | string |
| 2 | `pages` | `250` | number |
| 3 | `price` | `1200` | number |

### Object banane ke Rules

1. Object `{ }` ke andar likha jata hai.
2. Har property `key: value` ki shakal mein hoti hai.
3. Do properties ke darmiyan **comma** lagta hai.
4. Aakhri property ke baad comma lagana zaroori nahi.
5. Key aam tor par bina quotes ke likhte hain, jaise `title`.
6. Agar key mein space ho to us ko quotes mein likhna parta hai, jaise `"full name"`.
7. Ek object mein ek key sirf ek baar likhni chahiye.

### Empty object

Object pehle khali bana kar baad mein us mein properties jor sakte hain (Step 5 mein).

```javascript
let car = {};
console.log(car);
```

**Output:**

```
{}
```

### Space wali key

```javascript
let person = { "full name": "Ayesha Khan", age: 20 };
console.log(person);
```

**Output:**

```
{ 'full name': 'Ayesha Khan', age: 20 }
```

> **Real-life example:** Object banana aisa hai jaise naya form chhapna. Form ke khane (keys) pehle likhe hote hain aur un mein jawab (values) likhe jate hain.

## Step 4: Object mein kaun kaun si values aa sakti hain?

**Masla:** Ab tak humne object mein text aur number rakhe. Kya object mein sirf yehi do qism ki values ho sakti hain?

**Jawab:** Nahi. Object ki value **kisi bhi data type ki** ho sakti hai. Key hamesha text (naam) hoti hai, lekin value kuch bhi ho sakti hai.

```javascript
let student = {
  name: "Ayesha",
  age: 20,
  isPassed: true,
  address: null,
  phone: undefined,
  subjects: ["Math", "English"],
  contact: { city: "Lahore", email: "ayesha@mail.com" },
  greet: function () {
    return "Assalam o Alaikum";
  }
};
```

### Aath qism ki values

| Key | Value | Qism | Matlab |
| --- | --- | --- | --- |
| `name` | `"Ayesha"` | string | Text |
| `age` | `20` | number | Number |
| `isPassed` | `true` | boolean | `true` ya `false` |
| `address` | `null` | null | Jaan boojh kar khali value |
| `phone` | `undefined` | undefined | Value abhi di nahi gayi |
| `subjects` | `["Math", "English"]` | array | Values ki list |
| `contact` | `{ city: ..., email: ... }` | object | Object ke andar object |
| `greet` | `function () { ... }` | function | Object ke andar function (method) |

### typeof se qism check karna

`typeof` batata hai ke kisi value ki qism kya hai.

```javascript
console.log(typeof student.name);
console.log(typeof student.age);
console.log(typeof student.isPassed);
console.log(typeof student.address);
console.log(typeof student.phone);
console.log(typeof student.subjects);
console.log(Array.isArray(student.subjects));
console.log(typeof student.contact);
console.log(typeof student.greet);
```

**Output:**

```
string
number
boolean
object
undefined
object
true
object
function
```

**Dhyan dein:**

- `typeof null` ka jawab `object` aata hai. Yeh JavaScript ki purani aur mashhoor ghalti hai, null asal mein object nahi hai.
- `typeof` array ke liye bhi `object` deta hai. Array ko pehchanne ke liye `Array.isArray()` use hota hai, jo `true` ya `false` deta hai.

### Array, object aur function ki values nikalna

```javascript
console.log(student.subjects[0]);
console.log(student.contact.city);
console.log(student.greet());
console.log(student.address, student.phone);
```

**Output:**

```
Math
Lahore
Assalam o Alaikum
null undefined
```

| Code | Kya hota hai |
| --- | --- |
| `student.subjects[0]` | `subjects` array ki pehli value |
| `student.contact.city` | `contact` object ke andar `city` |
| `student.greet()` | `greet` function ko call karna |

### null aur undefined mein farq

|  | `null` | `undefined` |
| --- | --- | --- |
| Matlab | Hum ne khud khali rakha | Value di hi nahi gayi |
| Misal | `address: null` (abhi address nahi hai) | `phone: undefined` (phone ki value set nahi hui) |

> **Real-life example:** Form mein "Address" ka khana jaan boojh kar khali chhor dena `null` hai. Form ke us khane ko dekhna hi bhool jana `undefined` hai.

## Step 5: Properties ke sath kaam

**Masla:** Object ban gaya. Ab us ki value parhni hai, badalni hai, naya data jorna hai ya kuch hatana hai. Yeh sab kaam properties ke zariye hote hain.

### 1. Value parhna (access)

Object ki value nikalne ke do tareeqe hain.

```javascript
let student = { name: "Ayesha", age: 20, city: "Lahore" };

console.log(student.name);
console.log(student["age"]);

let key = "city";
console.log(student[key]);

console.log(student.phone);
```

**Output:**

```
Ayesha
20
Lahore
undefined
```

| Tareeqa | Syntax | Kab use karein |
| --- | --- | --- |
| Dot notation | `student.name` | Aam tor par, jab key ka naam pata ho |
| Bracket notation | `student["age"]` | Jab key mein space ho, ya key kisi variable mein ho |

Bracket mein key ko quotes ke sath likhte hain. Agar key variable mein ho (jaise `key`) to bina quotes ke likhte hain.

Jo property maujood hi nahi, us ka jawab error nahi, balke `undefined` aata hai (upar `student.phone`).

### 2. Value badalna (update)

Maujood key par nayi value assign karne se purani value badal jati hai.

```javascript
student.age = 21;
student["city"] = "Karachi";
console.log(student);
```

**Output:**

```
{ name: 'Ayesha', age: 21, city: 'Karachi' }
```

### 3. Nayi property jorna (add)

Jo key maujood nahi, us par value assign karein to nayi property ban jati hai.

```javascript
student.phone = "0300-1234567";
console.log(student);
```

**Output:**

```
{ name: 'Ayesha', age: 21, city: 'Karachi', phone: '0300-1234567' }
```

### 4. Property hatana (delete)

```javascript
delete student.phone;
console.log(student);
```

**Output:**

```
{ name: 'Ayesha', age: 21, city: 'Karachi' }
```

### 5. Property maujood hai ya nahi (in)

```javascript
console.log("name" in student);
console.log("phone" in student);
```

**Output:**

```
true
false
```

`in` ke baad key ka naam quotes mein likhte hain aur jawab `true` ya `false` milta hai.

### Khulasa

| Kaam | Code | Natija |
| --- | --- | --- |
| Parhna | `student.name` | Value milti hai |
| Badalna | `student.age = 21` | Purani value badal jati hai |
| Jorna | `student.phone = "..."` | Nayi property ban jati hai |
| Hatana | `delete student.phone` | Property khatam |
| Check karna | `"phone" in student` | `true` ya `false` |

### const aur object

`const` se banaye hue object ki properties badal sakte hain, lekin poore variable ko dobara assign nahi kar sakte.

```javascript
const car = { brand: "Honda", year: 2020 };
car.year = 2024;
console.log(car);

try {
  car = {};
} catch (e) {
  console.log(e.name + ": " + e.message);
}
```

**Output:**

```
{ brand: 'Honda', year: 2024 }
TypeError: Assignment to constant variable.
```

Is liye object ke liye aam tor par `const` use karte hain.

### Space wali key ki value

```javascript
const p = { "full name": "Ayesha Khan" };
console.log(p["full name"]);
```

**Output:**

```
Ayesha Khan
```

> **Real-life example:** Student ke form mein umar badalna (update), naya khana jorna (add), purana khana kaat dena (delete) aur dekhna ke koi khana maujood hai ya nahi (in), sab kaam isi tarah hote hain.

## Step 6: Methods aur this

**Masla:** Object sirf maloomat (data) hi nahi rakhta, woh kaam bhi kar sakta hai. Jaise student apna taaruf (introduction) khud de. Is ke liye object ke andar function rakhte hain.

### Method kya hai?

Jab kisi object ke andar function rakha jaye to us function ko **method** kehte hain. Method ko call karne ke liye `objectName.methodName()` likhte hain.

```javascript
let student = {
  name: "Ayesha",
  marks: 85,
  introduce: function () {
    console.log("Mera naam " + this.name + " hai");
  }
};

student.introduce();
```

**Output:**

```
Mera naam Ayesha hai
```

| Hissa | Matlab |
| --- | --- |
| `introduce` | Method ka naam (key) |
| `function () { ... }` | Method ki value, yaani function |
| `this.name` | Isi object ki `name` property |
| `student.introduce()` | Method ko call karna |

### this kya hai?

`this` ka matlab hai "yeh object khud". Method ke andar `this.name` likhne ka matlab hai: jis object ka yeh method hai, us ki `name` property.

> **Real-life example:** Student khud kahe "mera naam Ayesha hai" to "mera" ka matlab wohi student hai. `this` bhi is "mera" ki tarah kaam karta hai.

### this se object ka data istemal karna

```javascript
let student = {
  name: "Ayesha",
  marks: 85,
  result() {
    if (this.marks >= 50) {
      return this.name + ": Pass";
    } else {
      return this.name + ": Fail";
    }
  }
};

console.log(student.result());
student.marks = 40;
console.log(student.result());
```

**Output:**

```
Ayesha: Pass
Ayesha: Fail
```

**Dry Run:**

| Call | `this.marks` | `this.marks >= 50` | Natija |
| --- | --- | --- | --- |
| Pehli `student.result()` | 85 | `true` | `"Ayesha: Pass"` |
| `student.marks = 40` | marks badal kar 40 hue |  |  |
| Doosri `student.result()` | 40 | `false` | `"Ayesha: Fail"` |

Dhyan dein ke `result() { ... }` bhi method likhne ka chhota tareeqa hai, aur yeh `result: function () { ... }` ke barabar hai.

### Parameter wala method

Method ko bhi aam function ki tarah parameters de sakte hain.

```javascript
let calculator = {
  add: function (a, b) {
    return a + b;
  }
};

console.log(calculator.add(5, 3));
```

**Output:**

```
8
```

| Cheez | Matlab |
| --- | --- |
| Property | Object ka data, jaise `name`, `marks` |
| Method | Object ka kaam, yaani function, jaise `introduce()`, `result()` |

## Step 7: Object par loop

**Masla:** Object ki saari properties ek ek kar ke dekhni hon (jaise form ke har khane ko parhna) to kya karein? Array ki tarah `for` loop index se nahi chalta, kyun ke object mein index nahi hota, keys hoti hain. Is ke liye `for...in` loop hai.

### for...in loop

```javascript
let student = { name: "Ayesha", age: 20, city: "Lahore" };

for (let key in student) {
  console.log(key + ": " + student[key]);
}
```

**Output:**

```
name: Ayesha
age: 20
city: Lahore
```

| Hissa | Matlab |
| --- | --- |
| `for` | Loop shuru |
| `let key` | Har chakkar mein agli key is variable mein aati hai |
| `in student` | Kis object ki keys par chalna hai |
| `student[key]` | Us key ki value (yahan bracket notation zaroori hai, kyun ke key variable mein hai) |

**Dry Run:**

| Chakkar | `key` | `student[key]` | print |
| --- | --- | --- | --- |
| 1 | `"name"` | `"Ayesha"` | name: Ayesha |
| 2 | `"age"` | `20` | age: 20 |
| 3 | `"city"` | `"Lahore"` | city: Lahore |

Teesre chakkar ke baad koi key bachti nahi, is liye loop khatam ho jata hai.

### Object.keys(), Object.values(), Object.entries()

JavaScript object ki keys, values ya dono ko **array** ki shakal mein nikalne ke liye teen ready functions deta hai. Teeno ko **1 parameter** diya jata hai: woh object.

```javascript
let student = { name: "Ayesha", age: 20, city: "Lahore" };

console.log(Object.keys(student));
console.log(Object.values(student));
console.log(Object.entries(student));
console.log(Object.keys(student).length);
```

**Output:**

```
[ 'name', 'age', 'city' ]
[ 'Ayesha', 20, 'Lahore' ]
[ [ 'name', 'Ayesha' ], [ 'age', 20 ], [ 'city', 'Lahore' ] ]
3
```

| Function | Kya deta hai |
| --- | --- |
| `Object.keys(obj)` | Saari keys ka array |
| `Object.values(obj)` | Saari values ka array |
| `Object.entries(obj)` | Har `[key, value]` jode ka array |
| `Object.keys(obj).length` | Properties ki tadaad |

Keys ka array ban jaye to us par aam `for` loop bhi chal sakta hai.

```javascript
let student = { name: "Ayesha", age: 20, city: "Lahore" };
let keys = Object.keys(student);

for (let i = 0; i < keys.length; i++) {
  console.log(keys[i]);
}
```

**Output:**

```
name
age
city
```

### Chhota masla: marks ka total

**Masla:** Ek student ke 3 subjects ke marks object mein hain. Total nikalna hai.

```javascript
let marks = { math: 80, english: 70, urdu: 90 };
let total = 0;

for (let subject in marks) {
  total = total + marks[subject];
}

console.log("Total:", total);
```

**Output:**

```
Total: 240
```

**Dry Run:**

| Chakkar | `subject` | `marks[subject]` | total (pehle) | total (baad) |
| --- | --- | --- | --- | --- |
| 1 | `"math"` | 80 | 0 | 80 |
| 2 | `"english"` | 70 | 80 | 150 |
| 3 | `"urdu"` | 90 | 150 | 240 |

## Step 8: Array aur Object ka concept

**Masla:** Array bhi data rakhta hai aur object bhi. Students aksar confuse hote hain ke kab array use karna hai aur kab object. Is step mein dono ka farq bilkul saaf samjhenge.

### Array kya hai?

**Array** ek jaisi cheezon ki **list** hai. Is mein har value ki ek **position (index)** hoti hai jo 0 se shuru hoti hai. Array se hum yeh poochte hain: "is list mein kaun si cheez kis number par hai?"

> **Real-life example:** Bazaar ki shopping list ya qatar mein khare hue log. Sab cheezein ek jaisi hain (sab sabziyan ya sab log) aur unki tarteeb (pehli, doosri, teesri) ahem hai.

### Object kya hai?

**Object** ek **single cheez** ki alag alag **khasiyaton** ka collection hai. Is mein har value ka ek **naam (key)** hota hai. Object se hum yeh poochte hain: "is cheez ki yeh khasiyat kya hai?"

> **Real-life example:** Ek insaan ka ID card. Is mein naam, umar, shehar jaise alag alag khane hote hain aur sab ek hi insaan ki maloomat hain.

### Dono ko ek sath dekhein

```javascript
let fruits = ["Apple", "Mango", "Banana"];
let fruit = { name: "Apple", color: "Red", price: 300 };

console.log(fruits[1]);
console.log(fruit.color);
```

**Output:**

```
Mango
Red
```

- `fruits` array hai: 3 alag alag phal ki **list**. `fruits[1]` ka matlab hai "position 1 ka phal".
- `fruit` object hai: ek hi phal (Apple) ki **khasiyatein** (naam, rang, qeemat). `fruit.color` ka matlab hai "is phal ka rang".

### Array aur Object ka farq

|  | Array | Object |
| --- | --- | --- |
| Brackets | `[ ]` | `{ }` |
| Kya rakhta hai | Ek jaisi kai cheezein | Ek cheez ki kai khasiyatein |
| Value ka pata | Index (0, 1, 2) | Key (`name`, `color`) |
| Tarteeb | Index ki tarteeb ahem hai | Tarteeb ahem nahi, key ahem hai |
| Value nikalna | `fruits[1]` | `fruit.color` |
| Tadaad | `fruits.length` | `Object.keys(fruit).length` |
| Loop | `for` loop (index se) | `for...in` loop (key se) |
| Sawal | "Kitni cheezein hain?" | "Is cheez ki details kya hain?" |

&#91;embedded content: array vs object · index aur key\]

Array mein value tak index se, aur object mein key se pohanchte hain.

Tadaad ka farq dekhein:

```javascript
console.log(fruits.length);
console.log(fruit.length);
console.log(Object.keys(fruit).length);
```

**Output:**

```
3
undefined
3
```

Array ke paas `length` hoti hai, object ke paas nahi (`undefined` aya). Object ki properties ginne ke liye `Object.keys(fruit).length` use hota hai.

### typeof aur Array.isArray()

```javascript
console.log(typeof fruits, typeof fruit);
console.log(Array.isArray(fruits), Array.isArray(fruit));
```

**Output:**

```
object object
true false
```

`typeof` dono ke liye `object` batata hai, is liye farq karne ke liye `Array.isArray()` use karte hain.

### Kab kya use karein?

| Aap ke paas kya hai | Kya use karein | Misal |
| --- | --- | --- |
| Ek jaisi kai values | Array | Class ke students ke naam: `["Ayesha", "Bilal", "Noor"]` |
| Ek cheez ki details | Object | Ek student: `{ name: "Ayesha", age: 20 }` |
| Kai cheezein aur har ek ki details | Array of Objects | Class ke saare students ka record (agla step) |

Yaad rakhne ka asaan tareeqa: **"Kitni?" ka jawab array hai, "Kaisi?" ka jawab object hai.** Aur jab dono sawal ek sath hon to dono ko mila dein.

## Step 9: Array of Objects

**Masla:** Ek student ki maloomat object mein aa gayi. Lekin class mein to bohat saare students hote hain. Har student ka alag object banayein to naam yaad rakhne parenge (`student1`, `student2` ...). Kai objects ko ek jagah kaise rakhein?

**Hal:** Objects ko ek **array** ke andar rakh dein. Is ko **Array of Objects** kehte hain. Array kai students ko sambhalta hai aur har student ek object hai.

> **Real-life example:** School ka admission register. Register ek array hai (bohat saare safhe, tarteeb se) aur har safha ek student ka object hai (naam, marks).

### Array of Objects banana

```javascript
let students = [
  { name: "Ayesha", marks: 85 },
  { name: "Bilal", marks: 40 },
  { name: "Noor", marks: 72 }
];

console.log(students.length);
console.log(students[0]);
console.log(students[1].name);
console.log(students[2].marks);
```

**Output:**

```
3
{ name: 'Ayesha', marks: 85 }
Bilal
72
```

| Code | Matlab | Natija |
| --- | --- | --- |
| `students.length` | Array mein kitne objects hain | 3 |
| `students[0]` | Position 0 ka poora object | `{ name: 'Ayesha', marks: 85 }` |
| `students[1].name` | Position 1 ke object ki `name` | `Bilal` |
| `students[2].marks` | Position 2 ke object ke `marks` | 72 |

Yaad rakhein: pehle **array ka index** (`[1]`), phir **object ki key** (`.name`). Do qadam mein value tak pohanchte hain.

### for loop se saare objects parhna

```javascript
for (let i = 0; i < students.length; i++) {
  console.log(students[i].name + ": " + students[i].marks);
}
```

**Output:**

```
Ayesha: 85
Bilal: 40
Noor: 72
```

**Dry Run:**

| Chakkar | `i` | `students[i]` | `students[i].name` | `students[i].marks` | print |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | `{ name: "Ayesha", marks: 85 }` | Ayesha | 85 | Ayesha: 85 |
| 2 | 1 | `{ name: "Bilal", marks: 40 }` | Bilal | 40 | Bilal: 40 |
| 3 | 2 | `{ name: "Noor", marks: 72 }` | Noor | 72 | Noor: 72 |

### for...of loop (aasan tareeqa)

`for...of` mein index ki zaroorat nahi hoti. Har chakkar mein agla **object** seedha mil jata hai.

```javascript
for (let student of students) {
  console.log(student.name);
}
```

**Output:**

```
Ayesha
Bilal
Noor
```

Yahan `student` har chakkar mein ek poora object hota hai, is liye `student.name` seedha likh sakte hain.

### Total aur average

```javascript
let total = 0;

for (let student of students) {
  total = total + student.marks;
}

console.log("Total:", total);
console.log("Average:", (total / students.length).toFixed(2));
```

**Output:**

```
Total: 197
Average: 65.67
```

**Dry Run:**

| Chakkar | `student.name` | `student.marks` | total (pehle) | total (baad) |
| --- | --- | --- | --- | --- |
| 1 | Ayesha | 85 | 0 | 85 |
| 2 | Bilal | 40 | 85 | 125 |
| 3 | Noor | 72 | 125 | 197 |

Average = 197 / 3 = 65.666..., aur `toFixed(2)` ne is ko 2 decimal tak round kar ke 65.67 bana diya.

### Pass students ginna

```javascript
let passCount = 0;

for (let student of students) {
  if (student.marks >= 50) {
    passCount = passCount + 1;
  }
}

console.log("Pass:", passCount);
```

**Output:**

```
Pass: 2
```

**Dry Run:**

| Chakkar | `student.name` | `student.marks >= 50` | passCount |
| --- | --- | --- | --- |
| 1 | Ayesha | `true` | 1 |
| 2 | Bilal | `false` | 1 |
| 3 | Noor | `true` | 2 |

### Kisi student ko dhoondna

Pehle `found` ko `null` rakhte hain. Jis chakkar mein naam mil jaye, us object ko `found` mein rakh dete hain.

```javascript
let found = null;

for (let student of students) {
  if (student.name === "Noor") {
    found = student;
  }
}

console.log(found);
```

**Output:**

```
{ name: 'Noor', marks: 72 }
```

### Topper dhoondna

```javascript
let top = students[0];

for (let student of students) {
  if (student.marks > top.marks) {
    top = student;
  }
}

console.log("Topper:", top.name, top.marks);
```

**Output:**

```
Topper: Ayesha 85
```

**Dry Run:**

| Chakkar | `student` | `student.marks > top.marks` | `top` |
| --- | --- | --- | --- |
| Shuru |  |  | Ayesha (85) |
| 1 | Ayesha (85) | 85 > 85 `false` | Ayesha |
| 2 | Bilal (40) | 40 > 85 `false` | Ayesha |
| 3 | Noor (72) | 72 > 85 `false` | Ayesha |

### Function ko array of objects dena

Baar baar dohrane ke bajaye is kaam ko function mein rakh sakte hain. Function ko **1 parameter** diya jata hai: students ka array.

```javascript
function countPass(list) {
  let count = 0;

  for (let item of list) {
    if (item.marks >= 50) {
      count = count + 1;
    }
  }

  return count;
}

console.log(countPass(students));
```

**Output:**

```
2
```

### Naya object jorna aur badalna

```javascript
students.push({ name: "Hina", marks: 90 });
console.log(students.length);

students[1].marks = 55;
console.log(students[1]);
```

**Output:**

```
4
{ name: 'Bilal', marks: 55 }
```

`push()` array ke aakhir mein naya object jorta hai. `students[1].marks = 55` Bilal ke marks badal deta hai.

## Step 10: Nested data: object ke andar array aur object

**Masla:** Ek student ke paas kai subjects hain (yeh ek list hai) aur ek pata hai jis mein shehar aur ilaqa hai (yeh khud ek chhota object hai). In sab ko ek hi object mein kaise rakhein?

**Hal:** Step 4 mein humne dekha tha ke object ki value array ya object bhi ho sakti hai. Is ko **nested** (ek ke andar ek) data kehte hain.

```javascript
let student = {
  name: "Ayesha",
  subjects: ["Math", "English", "Urdu"],
  address: { city: "Lahore", area: "Gulberg" }
};

console.log(student.subjects[1]);
console.log(student.address.city);
console.log(student.subjects.length);
```

**Output:**

```
English
Lahore
3
```

| Code | Raasta | Natija |
| --- | --- | --- |
| `student.subjects[1]` | `student` mein `subjects` array, us ka index 1 | `English` |
| `student.address.city` | `student` mein `address` object, us ki `city` | `Lahore` |
| `student.subjects.length` | `subjects` array ki lambai | 3 |

&#91;embedded content: nested object · andar tak ka rasta\]

Nested data mein dot aur bracket se andar tak pohanchte hain.

Value tak pohanchne ke liye ek ek qadam chalte hain, aur har qadam par dekhte hain ke abhi hum array mein hain (`[ ]`) ya object mein (`.`).

> **Real-life example:** Ek almari mein kai darazein hain (object ke keys). Ek daraz mein kitabein rakhi hain (array) aur doosri daraz mein ek chhota dabba hai jis mein pata likha hai (object). Cheez tak pohanchne ke liye pehle daraz kholte hain, phir dabba ya kitab.

### Nested data badalna

```javascript
student.subjects.push("Science");
student.address.city = "Karachi";

console.log(student.subjects);
console.log(student.address);
```

**Output:**

```
[ 'Math', 'English', 'Urdu', 'Science' ]
{ city: 'Karachi', area: 'Gulberg' }
```

### Nested array par loop

```javascript
for (let subject of student.subjects) {
  console.log(subject);
}
```

**Output:**

```
Math
English
Urdu
Science
```

### Array of Objects jis ke andar array ho

**Masla:** Har student ke 3 test ke marks hain. Har student ka total nikalna hai.

```javascript
let classRoom = [
  { name: "Ayesha", marks: [80, 90, 70] },
  { name: "Bilal", marks: [60, 50, 40] }
];

for (let s of classRoom) {
  let total = 0;

  for (let m of s.marks) {
    total = total + m;
  }

  console.log(s.name + ": " + total);
}

console.log(classRoom[1].marks[2]);
```

**Output:**

```
Ayesha: 240
Bilal: 150
40
```

**Dry Run:**

| Bahar ka chakkar (`s`) | Andar ka chakkar (`m`) | total |
| --- | --- | --- |
| 1: Ayesha | 80 | 80 |
|  | 90 | 170 |
|  | 70 | 240, print: Ayesha: 240 |
| 2: Bilal | 60 | 60 |
|  | 50 | 110 |
|  | 40 | 150, print: Bilal: 150 |

Bahar ke har chakkar mein `total` dobara 0 se shuru hota hai, kyun ke `let total = 0;` bahar wale loop ke andar likha hai. Aakhri line `classRoom[1].marks[2]` ka raasta hai: array ki position 1 (Bilal), uski `marks` array, us ki position 2 (40).

### Aam ghalti: maujood na hone wali cheez ke andar jana

Jo property maujood hi nahi, us ke andar kuch parhne ki koshish karein to error aata hai.

```javascript
try {
  console.log(student.phone.number);
} catch (e) {
  console.log(e.name + ": " + e.message);
}
```

**Output:**

```
TypeError: Cannot read properties of undefined (reading 'number')
```

`student.phone` `undefined` hai, aur `undefined` ke andar `number` nahi mil sakta. Bachne ke liye `?.` (optional chaining) lagate hain. Agar pehli cheez maujood na ho to error ke bajaye `undefined` mil jata hai.

```javascript
console.log(student.phone?.number);
```

**Output:**

```
undefined
```

## Step 11: Solved Problems

### Problem 1: Product ki final qeemat

**Scenario:** Ek product ke object mein naam, qeemat aur discount ka percentage hai. Discount ke baad final qeemat nikalni hai.

```javascript
let product = { name: "Laptop", price: 80000, discount: 10 };

let discountAmount = product.price * product.discount / 100;
let finalPrice = product.price - discountAmount;

console.log(product.name + " ki final qeemat: " + finalPrice);
```

**Output:**

```
Laptop ki final qeemat: 72000
```

**Dry Run:**

| Qadam | Hisab | Natija |
| --- | --- | --- |
| 1 | `discountAmount = 80000 * 10 / 100` | 8000 |
| 2 | `finalPrice = 80000 - 8000` | 72000 |
| 3 | Message banana | `Laptop ki final qeemat: 72000` |

### Problem 2: Student ka result card (object ke andar object)

**Scenario:** Student ke 3 subjects ke marks `marks` object mein hain. Total, percentage (300 mein se) aur grade nikalna hai. 80 ya zyada par `A`, 60 ya zyada par `B`, warna `C`.

```javascript
let report = {
  name: "Ayesha",
  marks: { math: 80, english: 70, urdu: 90 }
};

let total = 0;

for (let subject in report.marks) {
  total = total + report.marks[subject];
}

let percentage = total / 300 * 100;
let grade;

if (percentage >= 80) {
  grade = "A";
} else if (percentage >= 60) {
  grade = "B";
} else {
  grade = "C";
}

console.log("Total:", total);
console.log("Percentage:", percentage);
console.log("Grade:", grade);
```

**Output:**

```
Total: 240
Percentage: 80
Grade: A
```

**Dry Run:**

| Chakkar | `subject` | `report.marks[subject]` | total (baad) |
| --- | --- | --- | --- |
| 1 | `"math"` | 80 | 80 |
| 2 | `"english"` | 70 | 150 |
| 3 | `"urdu"` | 90 | 240 |

| Qadam | Hisab | Natija |
| --- | --- | --- |
| Percentage | 240 / 300 x 100 | 80 |
| Grade | `80 >= 80` sach hai | `A` |

### Problem 3: Shopping Cart ka bill (Array of Objects)

**Scenario:** Cart mein 3 cheezein hain (naam, qeemat, tadaad). Har cheez ka total, poora bill aur 1000 se zyada bill par 10% discount lagana hai.

```javascript
let cart = [
  { item: "Pen", price: 20, qty: 5 },
  { item: "Notebook", price: 150, qty: 2 },
  { item: "Bag", price: 1200, qty: 1 }
];

let bill = 0;

for (let c of cart) {
  let lineTotal = c.price * c.qty;
  console.log(c.item + ": " + lineTotal);
  bill = bill + lineTotal;
}

console.log("Bill:", bill);

if (bill > 1000) {
  bill = bill - bill * 10 / 100;
}

console.log("Payable:", bill);
```

**Output:**

```
Pen: 100
Notebook: 300
Bag: 1200
Bill: 1600
Payable: 1440
```

**Dry Run:**

| Chakkar | `c.item` | `c.price * c.qty` | `lineTotal` | bill (baad) |
| --- | --- | --- | --- | --- |
| 1 | Pen | 20 x 5 | 100 | 100 |
| 2 | Notebook | 150 x 2 | 300 | 400 |
| 3 | Bag | 1200 x 1 | 1200 | 1600 |

Bill 1600 hai jo 1000 se zyada hai, is liye discount laga: 1600 - (1600 x 10 / 100) = 1600 - 160 = 1440.

### Problem 4: Contact dhoondna (function ke sath)

**Scenario:** Contacts ke array mein se kisi ka phone number dhoondna hai. Naam na mile to `Nahi mila` batana hai.

```javascript
let contacts = [
  { name: "Ayesha", phone: "0300-1111111" },
  { name: "Bilal", phone: "0321-2222222" },
  { name: "Noor", phone: "0333-3333333" }
];

function findPhone(list, name) {
  for (let c of list) {
    if (c.name === name) {
      return c.phone;
    }
  }
  return "Nahi mila";
}

console.log(findPhone(contacts, "Bilal"));
console.log(findPhone(contacts, "Hina"));
```

**Output:**

```
0321-2222222
Nahi mila
```

**Dry Run (naam = "Bilal"):**

| Chakkar | `c.name` | `c.name === "Bilal"` | Natija |
| --- | --- | --- | --- |
| 1 | Ayesha | `false` | Aage chalo |
| 2 | Bilal | `true` | `return "0321-2222222"`, function yahin khatam |

**Dry Run (naam = "Hina"):** Teeno chakkar mein `c.name === "Hina"` `false` raha, loop khatam hua, aur aakhri line `return "Nahi mila"` chali.

Function ko 2 parameters diye gaye: contacts ka array (`list`) aur woh naam jo dhoondna hai (`name`).

### Problem 5: Phal ginna (object se counter)

**Scenario:** Ek array mein phalon ke naam kai baar aaye hain. Har phal kitni baar aaya, yeh ginna hai.

```javascript
let fruits = ["apple", "mango", "apple", "banana", "mango", "apple"];
let count = {};

for (let f of fruits) {
  if (f in count) {
    count[f] = count[f] + 1;
  } else {
    count[f] = 1;
  }
}

console.log(count);
```

**Output:**

```
{ apple: 3, mango: 2, banana: 1 }
```

**Dry Run:**

| Chakkar | `f` | `f in count`? | Kya hua | `count` |
| --- | --- | --- | --- | --- |
| 1 | apple | Nahi | `count["apple"] = 1` | `{ apple: 1 }` |
| 2 | mango | Nahi | `count["mango"] = 1` | `{ apple: 1, mango: 1 }` |
| 3 | apple | Haan | `count["apple"] = 1 + 1` | `{ apple: 2, mango: 1 }` |
| 4 | banana | Nahi | `count["banana"] = 1` | `{ apple: 2, mango: 1, banana: 1 }` |
| 5 | mango | Haan | `count["mango"] = 1 + 1` | `{ apple: 2, mango: 2, banana: 1 }` |
| 6 | apple | Haan | `count["apple"] = 2 + 1` | `{ apple: 3, mango: 2, banana: 1 }` |

Yahan khali object `{}` se shuru kiya aur har naye phal ke liye nayi property ban gayi. Object yahan ginti rakhne wali register ka kaam karta hai.

## Step 12: Common Mistakes aur Final Revision

### Common Mistakes

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `student = { name = "Ayesha" }` | `student = { name: "Ayesha" }` | Object mein key aur value ke darmiyan `:` aata hai, `=` nahi |
| Properties ke darmiyan comma bhool jana | `{ a: 1, b: 2 }` | Comma ke baghair syntax error aata hai |
| `student[name]` (quotes ke baghair, jab key text ho) | `student["name"]` ya `student.name` | Bracket mein quotes na hon to JavaScript use variable ka naam samajhta hai |
| `student.full name` | `student["full name"]` | Space wali key ke liye bracket notation chahiye |
| `student.length` se properties ginna | `Object.keys(student).length` | Object ke paas `length` nahi hoti |
| `for (let i in students)` se student seedha lena | `for (let s of students)` | `for...in` index (key) deta hai, object nahi |
| `students.name` jab `students` array ho | `students[0].name` | Pehle index lagana parta hai |
| `for...of` ko object par chalana | `for...in` ya `Object.keys()` | Object par `for...of` seedha nahi chalta |
| Nested object mein na maujood cheez ke andar jana (`student.phone.number`) | `student.phone?.number` | `undefined` ke andar kuch parhne se error aata hai |
| `const student = {}` ko dobara assign karna | Sirf properties badlein | `const` variable ko dobara assign nahi kar sakte |
| Bahar wale loop ke bahar `total = 0` rakhna (har student ka alag total chahiye ho) | `total = 0` bahar wale loop ke andar | Warna pichle student ka total chala aata hai |

### Final Revision

| Topic | Yaad rakhne ki baat |
| --- | --- |
| Object | Key-value jodon ka collection, ek cheez ki details, `{ }` mein |
| Banana | `let obj = { key: value, key2: value2 };` |
| Value ki qism | Kuch bhi: string, number, boolean, null, undefined, array, object, function |
| Parhna | `obj.key` ya `obj["key"]` |
| Badalna aur jorna | `obj.key = value` (maujood ho to badle, warna naya ban jaye) |
| Hatana | `delete obj.key` |
| Check karna | `"key" in obj` |
| Method aur this | Object ke andar function, `this` ka matlab "yeh object khud" |
| Loop | `for (let key in obj)`, `Object.keys()`, `Object.values()`, `Object.entries()` |
| Array | Ek jaisi cheezon ki list, index se, `[ ]`, "Kitni?" |
| Object (muqabla) | Ek cheez ki khasiyatein, key se, `{ }`, "Kaisi?" |
| Array of Objects | `[ { ... }, { ... } ]`, `arr[0].key`, `for (let item of arr)` |
| Nested | Raasta qadam ba qadam: `student.address.city`, `student.subjects[1]` |

### Is lecture ka khulasa

1. Object ek cheez ki maloomat key aur value ki shakal mein ek jagah rakhta hai.
2. Object ki value kisi bhi qism ki ho sakti hai, array, object aur function bhi.
3. Array kai ek jaisi cheezon ki list hai, object ek cheez ki details. Dono ko mila kar Array of Objects banta hai.
4. Asal projects, database aur API ka data isi shakal mein hota hai.

## Step 13: Practice Questions

**Hidayat:** Jahan data function ko dena ho wahan parameter ke zariye dein. Pehle simple array ya object par kaam karein, phir Array of Objects par.

**Question 1: Kitab ka Object**

- **Scenario:** Library mein ek kitab ki maloomat rakhni hai.
- **Task:** `book` object banayein jis mein `title: "JavaScript"`, `author: "Ali"`, `pages: 300` ho. Phir `title` aur `pages` print karein.
- **Expected Output:**

```
JavaScript
300
```

**Question 2: Object badalna**

- **Scenario:** Mobile ka object hai aur us ki qeemat badalni hai.
- **Given:** `{ brand: "Samsung", price: 50000 }`
- **Task:** `price` ko 45000 karein, nayi property `color: "Black"` jorein, aur poora object print karein.
- **Expected Output:**

```
{ brand: 'Samsung', price: 45000, color: 'Black' }
```

**Question 3: Properties ki ginti**

- **Scenario:** Ek object ki saari keys aur kitni properties hain yeh dekhna hai.
- **Given:** `{ name: "Noor", age: 19, city: "Multan" }`
- **Task:** `for...in` se har key aur value print karein, phir properties ki tadaad print karein.
- **Expected Output:**

```
name: Noor
age: 19
city: Multan
3
```

**Question 4: Rectangle ka Method**

- **Scenario:** Rectangle ka object khud apna area nikale.
- **Given:** `{ length: 12, width: 5 }`
- **Task:** Object mein `area` method banayein jo `this` use kar ke area return kare, aur `rect.area()` print karein.
- **Expected Output:**

```
60
```

**Question 5: Students ke naam**

- **Scenario:** Students ka array of objects hai aur sirf naam chahiye.
- **Given:** `[{ name: "Ayesha", marks: 85 }, { name: "Bilal", marks: 40 }, { name: "Noor", marks: 72 }]`
- **Task:** Loop se sirf naam print karein.
- **Expected Output:**

```
Ayesha
Bilal
Noor
```

**Question 6: Class ka Average**

- **Scenario:** Question 5 wale students ka average marks nikalna hai.
- **Task:** Total aur average print karein (average 2 decimal tak).
- **Expected Output:**

```
Total: 197
Average: 65.67
```

**Question 7: Mehngi cheezein**

- **Scenario:** Dukaan mein 500 se zyada qeemat wali cheezon ke naam chahiye.
- **Given:** `[{ item: "Pen", price: 20 }, { item: "Bag", price: 1200 }, { item: "Shoes", price: 2500 }, { item: "Book", price: 300 }]`
- **Task:** Aisi cheezon ke naam print karein.
- **Expected Output:**

```
Bag
Shoes
```

**Question 8: Student ka pata**

- **Scenario:** Student ke object mein pata ek chhota object hai.
- **Given:** `{ name: "Hina", subjects: ["Math", "Urdu"], address: { city: "Karachi", area: "Saddar" } }`
- **Task:** Student ka shehar, ilaqa aur doosra subject print karein.
- **Expected Output:**

```
Karachi
Saddar
Urdu
```

**Question 9: Har student ke subject**

- **Scenario:** Har student ke subjects ki list hai. Har student ke subjects ki tadaad chahiye.
- **Given:** `[{ name: "Ayesha", subjects: ["Math", "English"] }, { name: "Bilal", subjects: ["Urdu"] }]`
- **Task:** Har student ka naam aur subjects ki tadaad print karein.
- **Expected Output:**

```
Ayesha: 2
Bilal: 1
```

**Question 10: Gender ginna**

- **Scenario:** Ek array mein students ki jins likhi hai. Har jins ke kitne students hain.
- **Given:** `["girl", "boy", "girl", "girl", "boy"]`
- **Task:** Object se ginti karein (Problem 5 wali tarah).
- **Expected Output:**

```
{ girl: 3, boy: 2 }
```
