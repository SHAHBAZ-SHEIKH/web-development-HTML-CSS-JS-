# JavaScript: DOM (Document Object Model)

> **Note:** Ab tak hamara JavaScript code zyada tar **console** tak mehdood tha. Is lecture mein JavaScript **web page** ke sath kaam karegi: elements **select** karna, content aur style **update** karna, aur user ke actions (click, typing) par **response** dena. Aakhir mein ek **To-Do List** project aur **Practice Questions** hain. Har task hum **function** ke andar implement karenge.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | DOM kya hai? | Concept aur DOM tree |
| 2 | DOM kyun use karte hain? | Zaroorat samajhna |
| 3 | Elements Select karna | Sahi element tak pohanchna |
| 4 | Content aur Attributes | Page ka data update karna |
| 5 | Styles aur Classes | Design update karna |
| 6 | Elements Create aur Remove | Naye elements banana |
| 7 | Events aur Event Listeners | User actions par response |
| 8 | Event Bubbling aur Delegation | Events ka flow |
| 9 | Interactive Behavior | Real-world features |
| 10 | To-Do List Project | Sab concepts ko jorna |
| 11 | Common Mistakes aur Revision | Aam ghaltiyan |
| 12 | Practice Questions | Khud practice karna |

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

## Step 1: DOM kya hai?

**DOM** ka matlab hai **Document Object Model**. Jab browser aap ka HTML load karta hai, to woh page ki ek **live representation** banata hai, jo **objects ke tree** ki shakal mein hoti hai. JavaScript is tree ko **read** aur **modify** kar sakti hai.

### Real life example

> **Family tree** mein parents, children aur siblings hote hain. DOM tree mein bhi elements ka aapas mein yahi relationship hota hai.

### HTML se DOM Tree

```html
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Welcome</h1>
    <ul>
      <li>HTML</li>
      <li>CSS</li>
    </ul>
  </body>
</html>
```

```
 document
    │
   html
    ├── head
    │     └── title
    └── body
          ├── h1
          └── ul
               ├── li   (HTML)
               └── li   (CSS)
```

| Term | Matlab | Is tree mein misaal |
| --- | --- | --- |
| **document** | Poore page tak pohanchne ka entry point (tree ki **root**) | `document` |
| **Node** | Tree ka har hissa (element, text waghera) | `ul` |
| **Parent** | Jis ke andar doosre elements hon | `ul`, dono `li` ka parent hai |
| **Child** | Parent ke seedha andar wala element | `li` |
| **Sibling** | Same parent wale elements | `h1` aur `ul` |

## Step 2: DOM kyun use karte hain?

HTML page ka **structure** banata hai aur CSS **design** deti hai. DOM ke zariye JavaScript page ko **interactive** banati hai.

| Feature | DOM ka kaam |
| --- | --- |
| Mobile menu | Tap par menu show ya hide karna |
| Shopping cart | Quantity aur total update karna |
| Search box | Typing ke sath results filter karna |
| Signup form | Errors foran dikhana |
| To-Do app | Tasks add aur delete karna |

**React** jaisi libraries DOM updates ko khud handle karti hain, lekin DOM ki samajh aap ko behtar developer banati hai. **Vanilla JavaScript** ka matlab hai baghair kisi library ke plain JavaScript.

### Script kahan lagayein?

JavaScript tab element select kar sakti hai jab woh HTML mein **ban chuka ho**.

```html
<!-- Tareeqa 1: body ke aakhir mein -->
<script src="app.js"></script>
</body>

<!-- Tareeqa 2: defer attribute -->
<script src="app.js" defer></script>
```

`defer` ka matlab: script HTML **parse hone ke baad** chalegi.

## Step 3: Elements Select karna

Kisi element ko update karne se pehle usay **select** karna zaroori hai.

### Real life example

> Teacher class mein kisi student ko **roll number** se (ek makhsoos student) ya **group ke naam** se (kayi students) bulati hain.

| Method | Kya return karta hai? |
| --- | --- |
| `document.getElementById("title")` | Us **id** wala element, ya `null` |
| `document.querySelector(".card")` | CSS selector se match hone wala **pehla** element, ya `null` |
| `document.querySelectorAll("li")` | **Tamam** matching elements ki **NodeList** |

### CSS Selectors

| Selector | Matlab | Misaal |
| --- | --- | --- |
| `"#title"` | id | `querySelector("#title")` |
| `".card"` | class | `querySelector(".card")` |
| `"li"` | tag | `querySelector("li")` |
| `"ul li"` | `ul` ke andar `li` | `querySelectorAll("ul li")` |

`getElementById` mein `#` **nahi** lagta, lekin `querySelector` mein id ke liye `#` **lagta** hai.

```html
<h1 id="title">My Courses</h1>
<ul>
  <li class="course">HTML</li>
  <li class="course">CSS</li>
  <li class="course">JavaScript</li>
</ul>
```

```javascript
function showCourses() {
  var title = document.getElementById("title");
  var courses = document.querySelectorAll(".course");

  console.log(title.textContent);

  courses.forEach(function (course) {
    console.log(course.textContent);
  });
}

showCourses();
```

**Output:**

```text
My Courses
HTML
CSS
JavaScript
```

**Dry Run (`forEach`):**

| Iteration | `course` | Output |
| --- | --- | --- |
| 1 | Pehla `li` | HTML |
| 2 | Doosra `li` | CSS |
| 3 | Teesra `li` | JavaScript |

**Note:** NodeList **array nahi** hai. `forEach` aur `for...of` chalte hain, lekin `map` ya `filter` ke liye `Array.from(courses)` use karein.

### Element na mile to?

```javascript
function updateBanner() {
  var banner = document.querySelector("#banner");

  if (banner === null) {
    console.log("Banner nahi mila");
    return;
  }

  banner.textContent = "Sale!";
}
```

### DOM Navigation

Ek element se uske rishtedar elements tak pohanch sakte hain.

| Property / Method | Kya deta hai? |
| --- | --- |
| `element.parentElement` | Parent element |
| `element.children` | Tamam child elements |
| `element.nextElementSibling` | Agla sibling |
| `element.closest(".card")` | Khud ya sab se qareebi upar wala match |

```
          ul          ◄── parentElement
    ┌─────┼─────┐
   li    li    li
         ▲     ▲
   element     nextElementSibling
```

## Step 4: Content aur Attributes Update karna

| Property | Kaam |
| --- | --- |
| `textContent` | Sirf **plain text** read ya set karta hai |
| `innerHTML` | **HTML markup** read ya set karta hai |
| `value` | Input field ki value read ya set karta hai |

```html
<p id="message">Old text</p>
<input id="username" value="Ayesha">
```

```javascript
function updateMessage() {
  var message = document.querySelector("#message");
  var username = document.querySelector("#username");

  message.textContent = "Welcome, " + username.value;
}

updateMessage();   // Page par: Welcome, Ayesha
```

### Security: `textContent` vs `innerHTML`

User ka likha hua text `innerHTML` mein insert karne se **XSS (Cross-Site Scripting)** attack ka khatra hota hai, yaani attacker apna code aap ke page par chala sakta hai.

```
 User input
     │
     ├──► textContent  ──►  sirf text dikhta hai          ✅ Safe
     │
     └──► innerHTML    ──►  HTML ki tarah parha jata hai  ⚠️ Risk
```

**Rule:** User input ke liye hamesha `textContent` use karein.

### Attributes

| Method | Kaam |
| --- | --- |
| `getAttribute("href")` | Attribute ki value read karna |
| `setAttribute("src", "a.png")` | Attribute set karna |
| `removeAttribute("disabled")` | Attribute remove karna |

```javascript
function updateLink() {
  var link = document.querySelector("a");
  link.setAttribute("href", "https://example.com");
  console.log(link.getAttribute("href"));   // https://example.com
}
```

Kai attributes direct property se bhi set hote hain, jaise `img.src = "photo.png";`.

## Step 5: Styles aur Classes

### Inline Style

```javascript
function highlightTitle() {
  var title = document.querySelector("#title");
  title.style.color = "red";
  title.style.backgroundColor = "yellow";
}
```

CSS ka `background-color` JavaScript mein **camelCase** `backgroundColor` likha jata hai.

### `classList` (Professional tareeqa)

Bohat si inline styles ke bajaye **CSS class** banayein aur JavaScript se usay manage karein.

| Method | Kaam |
| --- | --- |
| `classList.add("active")` | Class add karna |
| `classList.remove("active")` | Class remove karna |
| `classList.toggle("hidden")` | Class ho to remove, na ho to add |
| `classList.contains("active")` | `true` ya `false` return karna |

```css
.hidden { display: none; }
```

```javascript
function toggleMenu() {
  var menu = document.querySelector("#menu");
  menu.classList.toggle("hidden");
}
```

```
 toggleMenu() call
       │
       ▼
┌────────────────────────┐
│ "hidden" class hai ?   │── true ──►  class remove (menu show)
└────────────────────────┘
       │ false
       ▼
 class add (menu hide)
```

## Step 6: Elements Create aur Remove karna

### Real life example

> Notice board ke liye pehle **parchi banate** hain, us par **text likhte** hain, phir usay board par **lagate** hain.

```
 createElement("li")  ──►  textContent set  ──►  appendChild  ──►  page par nazar aata hai
```

| Method | Kaam |
| --- | --- |
| `document.createElement("li")` | Naya element create karna |
| `list.appendChild(li)` | Aakhir mein add karna |
| `list.prepend(li)` | Shuru mein add karna |
| `element.append(a, b)` | Aakhir mein ek se zyada items add karna |
| `element.insertAdjacentHTML("beforeend", html)` | Makhsoos jagah HTML insert karna (sirf trusted HTML) |
| `li.remove()` | Element remove karna |

**Zaroori:** `createElement` se element sirf **memory** mein banta hai. Page par tab nazar aata hai jab usay kisi element mein **add** karein.

```html
<ul id="shopping-list"></ul>
```

```javascript
function addItem(name) {
  var list = document.querySelector("#shopping-list");
  var li = document.createElement("li");
  li.textContent = name;
  list.appendChild(li);
}

addItem("Rice");
addItem("Sugar");
```

### Scenario Question 1: Student List

- **Scenario:** Teacher ke paas student names ka array hai aur usay page par list chahiye.
- **Given:** `<ul id="students"></ul>` aur `["Ayesha", "Sana", "Hira"]`
- **Task:** `showStudents(names)` function banayein.

**Solution:**

```javascript
function showStudents(names) {
  var list = document.querySelector("#students");

  for (var i = 0; i < names.length; i++) {
    var li = document.createElement("li");
    li.textContent = names[i];
    list.appendChild(li);
  }
}

showStudents(["Ayesha", "Sana", "Hira"]);
```

**Dry Run:**

| Iteration | `i` | `i < 3` | `names[i]` | Page ki list |
| --- | --- | --- | --- | --- |
| 1 | 0 | true | Ayesha | Ayesha |
| 2 | 1 | true | Sana | Ayesha, Sana |
| 3 | 2 | true | Hira | Ayesha, Sana, Hira |
| Exit | 3 | false |  | Loop khatam |

## Step 7: Events aur Event Listeners

**Event** page par hone wala koi **action** ya waqia hai, jaise click, key press, form submit ya page load. **Event listener** event ka **wait** karta hai aur event hone par ek **function** chalata hai.

### Real life example

> **Doorbell:** Bell press hona **event** hai. Ghar wale aawaz ka intezar karte hain (**listener**), aur darwaza kholna **function** hai.

### Syntax

```javascript
element.addEventListener("eventName", functionName);
```

```html
<button id="btn">Click Me</button>
```

```javascript
function handleClick() {
  console.log("Clicked!");
}

var button = document.querySelector("#btn");
button.addEventListener("click", handleClick);
```

`handleClick` ek **callback** hai, is liye uske aage `()` **nahi** lagta. `()` lagane se function foran chal jata.

```
 User click karta hai
        │
        ▼
 Browser "click" event banata hai
        │
        ▼
 Listener callback ko call karta hai
        │
        ▼
 handleClick() chalta hai  ──►  Clicked!
```

### Common Events

| Event | Kab hota hai? |
| --- | --- |
| `click` / `dblclick` | Click / double click par |
| `input` | Field ki value har badalne par (jaise har keystroke) |
| `change` | Value ki tabdeeli confirm hone par |
| `submit` | Form submit hone par |
| `keydown` / `keyup` | Key press hone / chhorne par |
| `mouseover` / `mouseout` | Mouse element par aane / hatne par |
| `focus` / `blur` | Field active / inactive hone par |
| `DOMContentLoaded` | HTML parse mukammal hone par |

### Event Object

Browser listener function ko **event object** deta hai, jis mein event ki details hoti hain.

| Property / Method | Kaam |
| --- | --- |
| `event.target` | Woh element jahan se event shuru hua |
| `event.key` | Keyboard event mein press hui key |
| `event.preventDefault()` | Browser ka **default action** rokna |

```javascript
function handleKey(event) {
  if (event.key === "Enter") {
    console.log("Search: " + event.target.value);
  }
}

document.querySelector("#search").addEventListener("keydown", handleKey);
```

### Form aur `preventDefault()`

Form submit par browser by default page **reload** ya navigate karta hai. `preventDefault()` isay rokta hai.

```javascript
function handleSubmit(event) {
  event.preventDefault();
  console.log("Form submit hua, page reload nahi hua");
}

document.querySelector("#signup-form").addEventListener("submit", handleSubmit);
```

### Listener remove karna

```javascript
button.removeEventListener("click", handleClick);
```

Remove karne ke liye **wohi same function** dena hota hai, is liye named function use karein. HTML mein `onclick="..."` likhne ke bajaye `addEventListener` use karein, taake HTML aur JavaScript alag rahein.

### Scenario Question 2: Click Counter

- **Scenario:** Ek app button ke har click ko count karti hai.
- **Given:** `<p id="count">0</p>` aur `<button id="add">+1</button>`
- **Task:** Har click par number 1 barhayein.

**Solution:**

```javascript
var clicks = 0;

function increaseCount() {
  clicks++;
  document.querySelector("#count").textContent = clicks;
}

document.querySelector("#add").addEventListener("click", increaseCount);
```

**Dry Run:**

| User ka action | `clicks` pehle | `clicks` baad mein | Page par |
| --- | --- | --- | --- |
| Page load |  | 0 | 0 |
| Click 1 | 0 | 1 | 1 |
| Click 2 | 1 | 2 | 2 |
| Click 3 | 2 | 3 | 3 |

`clicks` function ke **bahar** hai. Andar hota to har click par dobara `0` se shuru hota.

## Step 8: Event Bubbling aur Delegation

### Event Bubbling

Click event pehle **target element** par chalta hai, phir **upar parents** ki taraf jata hai. Isay **bubbling** kehte hain.

```
  ul          ▲  3. phir ul (aur us se upar)
   └── li     │  2. phir li
        └── button   1. pehle button (yahan click hua)
```

Zyada tar events bubble karte hain, lekin sab nahi. Maslan `focus` aur `blur` bubble **nahi** karte.

### Event Delegation

Har child par alag listener ke bajaye **parent par ek listener** lagate hain aur `event.target` check karte hain.

**Real life:** Har flat ke bahar alag guard rakhne ke bajaye building ke **main gate par ek guard** hota hai.

```html
<ul id="cart">
  <li>Rice <button class="delete-btn">Delete</button></li>
  <li>Sugar <button class="delete-btn">Delete</button></li>
</ul>
```

```javascript
function handleCartClick(event) {
  if (event.target.matches(".delete-btn")) {
    event.target.closest("li").remove();
  }
}

document.querySelector("#cart").addEventListener("click", handleCartClick);
```

```
 ul ke andar click
        │
        ▼  (event bubble ho kar ul tak aaya)
┌──────────────────────────────┐
│ target ".delete-btn" hai ?   │── true ──►  qareebi li remove
└──────────────────────────────┘
        │ false
        ▼
   Kuch nahi
```

**Fawaid:** Listeners kam hote hain, aur **baad mein add hone wale** items par bhi yahi listener kaam karta hai.

## Step 9: Interactive Behavior

Zyada tar interactive features ek hi **pattern** follow karte hain.

```
 1. SELECT   ──►  zaroori elements select karein
      │
      ▼
 2. LISTEN   ──►  event ka wait karein
      │
      ▼
 3. READ     ──►  input ya current data read karein
      │
      ▼
 4. UPDATE   ──►  data aur DOM update karein
```

### Example 1: Quantity Selector (Online Cart)

- **Scenario:** Cart mein plus aur minus buttons se quantity aur total badalta hai. Quantity **1 se kam nahi** ho sakti.

```html
<button id="minus">-</button>
<span id="qty">1</span>
<button id="plus">+</button>
<p>Total: Rs. <span id="total">500</span></p>
```

```javascript
var price = 500;
var quantity = 1;

function updateCart() {
  document.querySelector("#qty").textContent = quantity;
  document.querySelector("#total").textContent = price * quantity;
}

function increase() {
  quantity++;
  updateCart();
}

function decrease() {
  if (quantity > 1) {
    quantity--;
    updateCart();
  }
}

document.querySelector("#plus").addEventListener("click", increase);
document.querySelector("#minus").addEventListener("click", decrease);
```

**Dry Run:**

| Action | `quantity` | Total |
| --- | --- | --- |
| Page load | 1 | 500 |
| Plus click | 2 | 1000 |
| Plus click | 3 | 1500 |
| Minus click | 2 | 1000 |
| Minus click | 1 | 500 |
| Minus click | 1 (guard ne roka) | 500 |

### Example 2: Live Search (Restaurant Menu)

- **Scenario:** Customer type karta jata hai aur matching dishes hi nazar aati hain.

```html
<input id="search" placeholder="Search dish...">
<ul>
  <li class="dish">Chicken Biryani</li>
  <li class="dish">Beef Karahi</li>
  <li class="dish">Veg Biryani</li>
</ul>
```

```css
.hidden { display: none; }
```

```javascript
function filterMenu(event) {
  var text = event.target.value.toLowerCase();
  var dishes = document.querySelectorAll(".dish");

  dishes.forEach(function (dish) {
    var name = dish.textContent.toLowerCase();

    if (name.includes(text)) {
      dish.classList.remove("hidden");
    } else {
      dish.classList.add("hidden");
    }
  });
}

document.querySelector("#search").addEventListener("input", filterMenu);
```

**Dry Run (user ne `biryani` likha):**

| Iteration | Dish | `includes("biryani")` | Nateeja |
| --- | --- | --- | --- |
| 1 | chicken biryani | true | Show |
| 2 | beef karahi | false | Hide |
| 3 | veg biryani | true | Show |

### Example 3: Form Validation (Signup Page)

- **Scenario:** Email mein `@` hona chahiye aur password kam az kam 8 characters ka ho. Ghalat field ke neeche error dikhana hai.

```html
<form id="signup-form" novalidate>
  <input type="email" id="email" placeholder="Email">
  <p id="email-error" class="error"></p>
  <input type="password" id="password" placeholder="Password">
  <p id="password-error" class="error"></p>
  <button type="submit">Sign Up</button>
</form>
```

```css
.error { color: red; }
.invalid { border: 2px solid red; }
```

```javascript
function showError(inputId, message) {
  var input = document.querySelector("#" + inputId);
  var error = document.querySelector("#" + inputId + "-error");

  error.textContent = message;
  input.classList.toggle("invalid", message !== "");
}

function validateForm(event) {
  event.preventDefault();

  var email = document.querySelector("#email").value.trim();
  var password = document.querySelector("#password").value;

  showError("email", email.includes("@") ? "" : "Valid email likhein");
  showError("password", password.length >= 8 ? "" : "Kam az kam 8 characters");
}

document.querySelector("#signup-form").addEventListener("submit", validateForm);
```

`novalidate` browser ki built-in validation band karta hai, taake hamare messages nazar aayein. `toggle` ka doosra argument `true` ho to class add hoti hai, `false` ho to remove. Browser ki validation sirf user ki madad ke liye hai. Real project mein **server par bhi** validation zaroori hai.

### Data aur `render()` Function

**Best practice:** Data ek **array ya object** mein rakhein, aur ek `render()` function us data se page update kare.

```
 User action ──► Data update ──► render() ──► Page update
```

### `localStorage`

`localStorage` browser ki chhoti storage hai jis mein data **page refresh ke baad bhi** mehfooz rehta hai. User browser data clear kare to yeh remove ho jata hai. Passwords jaisi sensitive information is mein store na karein.

| Kaam | Code |
| --- | --- |
| Save | `localStorage.setItem("key", JSON.stringify(data));` |
| Read | `JSON.parse(localStorage.getItem("key"));` |
| Remove | `localStorage.removeItem("key");` |

Values **string** ki shakal mein save hoti hain. `JSON.stringify` object ya array ko string banata hai, aur `JSON.parse` usay wapas convert karta hai.

## Step 10: To-Do List Project (Step by Step)

**Features:** Task add karna, task ko done mark karna, delete karna, remaining tasks count karna aur data save rakhna.

Teen files banayein: `index.html`, `style.css` aur `app.js`.

```
 Form submit ─────────► addTodo() ───────────────┐
 List click                                           ├──► todos array ──► saveTodos() ──► render()
    ├── Delete button ──► deleteTodo() ──────────────┤
    └── Task text ──────► toggleTodo() ──────────────┘
```

### File 1: `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>To-Do List</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="app">
    <h1>My To-Do List</h1>
    <form id="todo-form">
      <label for="todo-input" class="visually-hidden">New task</label>
      <input type="text" id="todo-input" placeholder="Add a new task..." required>
      <button type="submit">Add</button>
    </form>
    <p id="counter">0 tasks left</p>
    <ul id="todo-list"></ul>
  </main>
  <script src="app.js" defer></script>
</body>
</html>
```

### File 2: `style.css`

```css
*, *::before, *::after { box-sizing: border-box; }
body { font-family: Arial, sans-serif; background: #f0f4f3; margin: 0; padding: 1rem; }
.app { max-width: 480px; margin: 2rem auto; background: #fff; padding: 1.5rem; border-radius: 12px; box-shadow: 0 2px 10px rgba(0,0,0,.1); }
form { display: flex; gap: .5rem; }
input[type="text"] { flex: 1; padding: .6rem; border: 1px solid #bbb; border-radius: 8px; }
button { padding: .6rem 1rem; background: #0a7d4b; color: #fff; border: 0; border-radius: 8px; cursor: pointer; }
ul { list-style: none; padding: 0; }
li { display: flex; justify-content: space-between; align-items: center; padding: .6rem 0; border-bottom: 1px solid #eee; }
li span { cursor: pointer; flex: 1; }
li.done span { text-decoration: line-through; color: #888; }
.delete-btn { background: #c0392b; padding: .3rem .6rem; }
.visually-hidden { position: absolute; left: -9999px; }
```

### File 3: `app.js`

```javascript
// 1. Elements select karein
var form = document.querySelector("#todo-form");
var input = document.querySelector("#todo-input");
var list = document.querySelector("#todo-list");
var counter = document.querySelector("#counter");

// 2. Saved tasks load karein, warna empty array
var todos = JSON.parse(localStorage.getItem("todos")) || [];

function saveTodos() {
  localStorage.setItem("todos", JSON.stringify(todos));
}

function createTodoItem(todo) {
  var li = document.createElement("li");
  li.dataset.id = todo.id;

  if (todo.done) {
    li.classList.add("done");
  }

  var text = document.createElement("span");
  text.textContent = todo.text;

  var deleteBtn = document.createElement("button");
  deleteBtn.textContent = "Delete";
  deleteBtn.classList.add("delete-btn");

  li.append(text, deleteBtn);
  return li;
}

function updateCounter() {
  var remaining = 0;

  for (var i = 0; i < todos.length; i++) {
    if (!todos[i].done) {
      remaining++;
    }
  }

  counter.textContent = remaining + (remaining === 1 ? " task left" : " tasks left");
}

function render() {
  list.innerHTML = "";

  todos.forEach(function (todo) {
    list.appendChild(createTodoItem(todo));
  });

  updateCounter();
}

function addTodo(event) {
  event.preventDefault();
  var text = input.value.trim();

  if (text === "") {
    return;
  }

  todos.push({ id: Date.now(), text: text, done: false });
  saveTodos();
  render();
  input.value = "";
  input.focus();
}

function deleteTodo(id) {
  var remainingTodos = [];

  for (var i = 0; i < todos.length; i++) {
    if (todos[i].id !== id) {
      remainingTodos.push(todos[i]);
    }
  }

  todos = remainingTodos;
}

function toggleTodo(id) {
  for (var i = 0; i < todos.length; i++) {
    if (todos[i].id === id) {
      todos[i].done = !todos[i].done;
      break;
    }
  }
}

function handleListClick(event) {
  var li = event.target.closest("li");

  if (!li) {
    return;
  }

  var id = Number(li.dataset.id);

  if (event.target.matches(".delete-btn")) {
    deleteTodo(id);
  } else {
    toggleTodo(id);
  }

  saveTodos();
  render();
}

// 3. Event listeners
form.addEventListener("submit", addTodo);
list.addEventListener("click", handleListClick);

// 4. Pehli baar page render karein
render();
```

### Code ki Wazahat

| Function | Kaam |
| --- | --- |
| `saveTodos` | Array ko `localStorage` mein save karta hai |
| `createTodoItem` | Ek task ka `li` banata hai (`textContent` se, jo safe hai) |
| `updateCounter` | Pending tasks count karta hai |
| `render` | List clear karke data se dobara banata hai |
| `addTodo` | Reload rokta hai, empty input ignore karta hai, task add karta hai |
| `deleteTodo` | Matching id wale task ke baghair naya array banata hai |
| `toggleTodo` | `done` ko `true` / `false` switch karta hai |
| `handleListClick` | Delegation se faisla karta hai ke delete karna hai ya toggle |

`render` mein `innerHTML = ""` sirf list **clear** karta hai, is mein user input shamil nahi. `data-id` attribute ko JavaScript mein `dataset.id` se read karte hain. Woh **string** hoti hai, is liye `Number()` lagaya hai. `Date.now()` is chhoti app ke liye har task ko id deta hai.

### Dry Run

| Action | `todos` (text: done) | Counter |
| --- | --- | --- |
| Shuru | `[]` | 0 tasks left |
| "HTML" add | HTML: false | 1 task left |
| "CSS" add | HTML: false, CSS: false | 2 tasks left |
| "HTML" par click | HTML: true, CSS: false | 1 task left |
| "CSS" delete | HTML: true | 0 tasks left |
| Page refresh | HTML: true (saved) | 0 tasks left |

**Extension Ideas:** "Clear completed" button aur task edit karne ka option.

## Step 11: Common Mistakes aur Revision

### Aam Ghaltiyan

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| HTML banne se pehle script chalana | `defer` ya body ke aakhir mein script | Warna selection `null` de sakti hai |
| `getElementById("#title")` | `getElementById("title")` | Is method mein `#` nahi lagta |
| `querySelector("card")` class ke liye | `querySelector(".card")` | Class ke liye `.` zaroori hai |
| `querySelectorAll` par direct `classList` | `forEach` se har element par | Yeh NodeList deta hai |
| NodeList par `filter` | `Array.from(list).filter(...)` | NodeList array nahi hai |
| `classList.add(".active")` | `classList.add("active")` | `classList` mein `.` nahi lagta |
| `addEventListener("click", save())` | `addEventListener("click", save)` | Function pass karna hai, foran call nahi karna |
| `addEventListener("onclick", ...)` | `addEventListener("click", ...)` | Event name mein `on` nahi lagta |
| Form mein `preventDefault()` bhoolna | Handler mein `event.preventDefault()` | Page reload ho jata hai |
| User input `innerHTML` mein | `textContent` | XSS ka khatra |
| Har item par alag listener | Event delegation | Naye items par bhi kaam karta hai |
| Object direct `localStorage` mein | `JSON.stringify` | Warna `[object Object]` save hota hai |

**Tip:** DevTools ke **Elements** aur **Console** tabs se DOM inspect karein aur selectors test karein.

## Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| DOM | Page ki tree ki shakal mein live representation |
| Select | `querySelector`, `querySelectorAll`, `getElementById` |
| Content | `textContent` (safe), `innerHTML`, `value` |
| Classes | `add`, `remove`, `toggle`, `contains` |
| Create / Remove | `createElement`, `appendChild`, `remove` |
| Event | `addEventListener("click", functionName)` |
| Event object | `target`, `key`, `preventDefault()` |
| Bubbling | Event target se upar parents tak jata hai |
| Delegation | Parent par ek listener |
| UI Pattern | Select, Listen, Read, Update |
| Storage | `localStorage` ke sath `JSON.stringify` aur `JSON.parse` |

## Step 12: Practice Questions (Students ke liye)

**Hidayat:** Har solution **function ke andar** implement karein. Har question ke liye diya gaya HTML apni file mein banayein.

### Section A: Selection aur Content

**Question 1: Heading Update**

- **Scenario:** School website par heading badalni hai.
- **Given:** `<h1 id="heading">Old Heading</h1>`
- **Task:** `updateHeading()` se text `Welcome to Our School` karein.
- **Expected Result:** Page par `Welcome to Our School`

**Question 2: Total Items**

- **Scenario:** Menu mein items count karne hain.
- **Given:** 4 elements, har ek par class `item`.
- **Task:** `querySelectorAll` se count console mein print karein.
- **Expected Output:** `4`

**Question 3: Live Greeting**

- **Scenario:** User naam type kare to greeting foran update ho.
- **Given:** `<input id="name">` aur `<p id="greet"></p>`
- **Task:** `input` event use karein.
- **Expected Result:** `Ali` likhne par `Hello, Ali`

### Section B: Classes aur Elements

**Question 4: Dark Mode**

- **Scenario:** Button se page ka theme switch karna hai.
- **Task:** `body` par `dark` class `toggle` karein.
- **Expected Result:** Har click par dark aur light mode switch ho.

**Question 5: Notice Board**

- **Scenario:** Admin naya notice add karta hai.
- **Task:** Input se text lein aur `prepend` se list ke **shuru** mein add karein. Empty input ignore karein.
- **Expected Result:** Naya notice sab se upar nazar aaye.

**Question 6: Remove Last Item**

- **Task:** Button click par list ka aakhri item remove karein. List empty ho to error na aaye.
- **Hint:** `list.lastElementChild`

### Section C: Events aur Delegation

**Question 7: Character Counter**

- **Scenario:** Message box mein 100 characters ki limit hai.
- **Task:** Baqi characters dikhayein. Limit cross ho to text red karein.
- **Expected Result:** 10 characters par `90 characters left`

**Question 8: Selected Student**

- **Scenario:** Teacher list mein jis student par click kare, woh highlight ho.
- **Task:** `ul` par **ek** listener lagayein aur clicked `li` par `selected` class toggle karein.

**Question 9: Light Switch**

- **Task:** Button click par text `ON` aur `OFF` ke darmiyan badle, aur shuru mein `OFF` ho.

### Section D: Storage aur Validation

**Question 10: Saved Name**

- **Task:** User ka naam `localStorage` mein save karein aur page refresh ke baad dobara dikhayein.

**Question 11: Login Validation**

- **Task:** Empty username par `Username required` aur 8 se chhote password par `Password too short` dikhayein. Page reload nahi hona chahiye.

### Section E: Predict the Output aur Debugging

**Question 12: Predict the Output**

- **Given:** Page par `#xyz` id wala koi element nahi hai.

```javascript
function test() {
  var box = document.querySelector("#xyz");
  console.log(box);
}

test();
```

- **Task:** Output aur wajah likhein.

**Question 13: Button kaam nahi karta**

```javascript
function sayHello() {
  console.log("Hello");
}

document.querySelector("#btn").addEventListener("click", sayHello());
```

- **Task:** Ghalti theek karein aur batayein ke `Hello` click ke baghair kyun print hua.

**Question 14: Page reload ho raha hai**

```javascript
function saveData() {
  console.log("Saved");
}

document.querySelector("form").addEventListener("submit", saveData);
```

- **Task:** Page reload rokein.

### Mini Project: Shopping List App

- **Scenario:** Family ko ek shopping list app chahiye.
- **Task:** Item add karna, delete karna (delegation se), total items dikhana aur `localStorage` mein save karna.
- **Expected Result:** Page refresh ke baad bhi list mehfooz rahe.
