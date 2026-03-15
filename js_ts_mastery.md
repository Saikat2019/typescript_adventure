# JavaScript & TypeScript Mastery: From Zero to Production
### A Complete 24-Hour Guide for Developers with Python/C Background

---

> **How to use this guide**: Open VS Code, create a new folder `js-ts-learning/`, and follow along. Every example can be run directly. For JS files, use `node filename.js`. For TS files, install `ts-node` first (`npm install -g ts-node typescript`) and run `ts-node filename.ts`.

---

## TABLE OF CONTENTS

**PART 1 — JAVASCRIPT FOUNDATIONS**
1. The JavaScript Runtime Environment
2. Variables, Types, and the Type System
3. Operators and Expressions
4. Control Flow
5. Functions — The Heart of JavaScript
6. Arrays — In Depth
7. Objects — In Depth
8. Destructuring and Spread
9. The Module System
10. Error Handling

**PART 2 — JAVASCRIPT ADVANCED**
11. Prototypes and the Object Model
12. Classes
13. Asynchronous JavaScript — Callbacks, Promises, Async/Await
14. The Event Loop Explained
15. Closures and Scope
16. Higher-Order Functions and Functional Patterns
17. Iterators and Generators
18. Symbols, WeakMap, WeakSet
19. Proxy and Reflect
20. Regular Expressions

**PART 3 — TYPESCRIPT**
21. TypeScript Setup and Configuration
22. Basic Types and Type Annotations
23. Interfaces and Type Aliases
24. Generics
25. Advanced Types — Union, Intersection, Conditional, Mapped
26. Enums
27. Classes in TypeScript
28. Modules and Namespaces in TypeScript
29. Decorators
30. TypeScript with Real-World Patterns

---

# PART 1: JAVASCRIPT FOUNDATIONS

---

## Chapter 1: The JavaScript Runtime Environment

### What is JavaScript?

JavaScript (JS) was created in 1995 for web browsers. Unlike C (which compiles to machine code) or Python (which has a well-defined standard runtime), JavaScript's execution environment varies — it runs in browsers (Chrome's V8, Firefox's SpiderMonkey) and on servers via Node.js (also V8).

**Key differences from C/Python you need to internalize:**

| Concept | C | Python | JavaScript |
|---|---|---|---|
| Typing | Static, strict | Dynamic, strong | Dynamic, weak (coercion happens) |
| Memory | Manual | GC (reference counting) | GC (mark-and-sweep) |
| Compilation | AOT to machine code | Interpreted / bytecode | JIT compiled |
| Concurrency | Threads | Threads + GIL | Single-threaded + Event Loop |
| Entry point | `main()` | Top-level script | Top-level script |

### Setting Up Your Environment

```bash
# Install Node.js from https://nodejs.org (LTS version)
# Verify installation
node --version    # Should show v18.x or v20.x
npm --version     # Node Package Manager

# Install TypeScript and ts-node globally
npm install -g typescript ts-node

# Verify
tsc --version
ts-node --version
```

Create your project folder:

```bash
mkdir js-ts-learning
cd js-ts-learning
npm init -y        # Creates package.json
```

### How JavaScript Executes

When Node.js runs your file, it:
1. Parses the source code into an AST (Abstract Syntax Tree)
2. Compiles it to bytecode (V8's Ignition interpreter)
3. Optimizes hot paths to machine code (V8's TurboFan JIT compiler)
4. Executes within a single thread, using the **Event Loop** to handle async work

We'll cover the Event Loop in depth in Chapter 14. For now, just know: **JavaScript is single-threaded**. There's no `pthread_create`, no `threading.Thread`. Concurrency is achieved through asynchronous I/O and callbacks.

---

## Chapter 2: Variables, Types, and the Type System

### Declaring Variables

JavaScript has three ways to declare variables. This is one of the most important things to understand correctly.

```javascript
// var — OLD, function-scoped, hoisted. Avoid in modern code.
var x = 10;

// let — block-scoped, can be reassigned. Use for mutable values.
let counter = 0;
counter = 1; // OK

// const — block-scoped, cannot be reassigned. Use by default.
const MAX_RETRIES = 3;
// MAX_RETRIES = 4; // TypeError: Assignment to constant variable
```

**"Block-scoped" means the variable only exists within the `{}` block it was declared in.** This is the same as C's local variable scope. `var` ignores blocks (except function bodies) — this caused many bugs in old JS code.

```javascript
// Real-world example: API retry configuration
const BASE_URL = "https://api.example.com";
const MAX_RETRIES = 3;
let currentRetry = 0;

if (currentRetry < MAX_RETRIES) {
    let message = `Retry attempt ${currentRetry + 1}`;  // message only exists here
    console.log(message);
}
// console.log(message); // ReferenceError: message is not defined
```

### The 8 Primitive Types

JavaScript has 7 primitive types plus `object`. Primitives are **immutable** and stored **by value** (like C scalars).

```javascript
// 1. number — ALL numbers are 64-bit IEEE 754 floating point
//    Unlike C, there is no int, float, double distinction
let age = 25;           // integer-looking
let price = 19.99;      // float
let bigNum = 1e6;       // 1,000,000
let hex = 0xFF;         // 255
let binary = 0b1010;    // 10
let octal = 0o17;       // 15

// Special number values
let inf = Infinity;
let negInf = -Infinity;
let notANumber = NaN;   // Result of invalid math operations

console.log(0.1 + 0.2);        // 0.30000000000000004 — floating point!
console.log(Number.MAX_SAFE_INTEGER);  // 9007199254740991

// 2. bigint — for integers larger than MAX_SAFE_INTEGER
let hugeId = 9007199254740992n;  // Note the 'n' suffix
let sum = hugeId + 1n;           // Must operate with other bigints

// 3. string — immutable sequence of UTF-16 code units
let name = "Alice";
let greeting = 'Hello';           // Single quotes, same thing
let template = `Hello, ${name}!`; // Template literal — like Python's f-strings
let multiLine = `
  Line 1
  Line 2
`;  // Template literals preserve newlines

// 4. boolean
let isActive = true;
let isDeleted = false;

// 5. undefined — a variable declared but not assigned
let score;
console.log(score);  // undefined
// In C, this would be garbage. In JS, it's always undefined.

// 6. null — intentional absence of value (must be explicitly assigned)
let user = null;  // "There is no user here, by design"

// 7. symbol — unique identifier (covered in Chapter 18)
const id = Symbol("userId");

// 8. object — everything else (arrays, functions, dates, etc.)
let config = { host: "localhost", port: 3000 };
```

### Type Coercion — JavaScript's Most Confusing Feature

Unlike C (which requires explicit casts) and Python (which raises TypeErrors), JavaScript **silently converts types**. This is called **type coercion** and it's the source of many bugs.

```javascript
// Implicit coercion examples
console.log("5" + 3);      // "53" — number 3 is coerced to string!
console.log("5" - 3);      // 2   — string "5" is coerced to number!
console.log("5" * "3");    // 15
console.log(true + 1);     // 2   — true becomes 1
console.log(false + 1);    // 1   — false becomes 0
console.log(null + 1);     // 1   — null becomes 0
console.log(undefined + 1);// NaN — undefined becomes NaN
console.log("" == false);  // true — both coerce to 0

// This is why we almost ALWAYS use === (strict equality) not == (loose equality)
console.log(5 == "5");     // true  (loose: coerces before comparing)
console.log(5 === "5");    // false (strict: different types, always false)
console.log(null == undefined);   // true  (special case)
console.log(null === undefined);  // false
```

### Explicit Type Conversion

```javascript
// To number
Number("42")       // 42
Number("3.14")     // 3.14
Number("")         // 0
Number("abc")      // NaN
Number(true)       // 1
Number(null)       // 0
Number(undefined)  // NaN
parseInt("42px")   // 42 — parses until non-numeric
parseFloat("3.14abc") // 3.14

// To string
String(42)         // "42"
String(true)       // "true"
String(null)       // "null"
(42).toString()    // "42"
(255).toString(16) // "ff" — hex representation

// To boolean
Boolean(0)         // false
Boolean("")        // false
Boolean(null)      // false
Boolean(undefined) // false
Boolean(NaN)       // false
// EVERYTHING ELSE is true — these 5 (plus false itself) are "falsy"
Boolean(1)         // true
Boolean("0")       // true — non-empty string!
Boolean([])        // true — empty array!
Boolean({})        // true — empty object!
```

**Real-world example — validating user input:**

```javascript
// File: input-validation.js

function processUserAge(rawInput) {
    // Raw input from a web form is always a string
    const age = Number(rawInput);

    if (isNaN(age)) {
        return { error: "Age must be a number" };
    }

    if (!Number.isInteger(age)) {
        return { error: "Age must be a whole number" };
    }

    if (age < 0 || age > 150) {
        return { error: "Age must be between 0 and 150" };
    }

    return { value: age };
}

console.log(processUserAge("25"));      // { value: 25 }
console.log(processUserAge("25.5"));    // { error: 'Age must be a whole number' }
console.log(processUserAge("abc"));     // { error: 'Age must be a number' }
console.log(processUserAge("-5"));      // { error: 'Age must be between 0 and 150' }
console.log(processUserAge("200"));     // { error: 'Age must be between 0 and 150' }
```

### The `typeof` Operator

```javascript
typeof 42          // "number"
typeof "hello"     // "string"
typeof true        // "boolean"
typeof undefined   // "undefined"
typeof null        // "object"  ← famous bug in JS, null is NOT an object
typeof {}          // "object"
typeof []          // "object"  ← arrays are objects!
typeof function(){} // "function"
typeof Symbol()    // "symbol"

// Better checks for null and arrays:
const val = null;
val === null                  // true — check null explicitly
Array.isArray([1, 2, 3])     // true — check arrays
```

---

## Chapter 3: Operators and Expressions

Most operators are identical to C. I'll focus on what's different.

### Arithmetic Operators

```javascript
let a = 10, b = 3;

console.log(a + b);   // 13
console.log(a - b);   // 7
console.log(a * b);   // 30
console.log(a / b);   // 3.3333... (no integer division! unlike C's int / int)
console.log(a % b);   // 1 (modulo)
console.log(a ** b);  // 1000 (exponentiation — Python's ** equivalent, no pow())

// Integer division in JS
Math.floor(a / b);   // 3 — floor division
Math.trunc(a / b);   // 3 — truncate toward zero

// Increment/Decrement (same as C)
let x = 5;
x++;   // post-increment
++x;   // pre-increment
x--;   // post-decrement
```

### Comparison Operators

```javascript
// Always use === and !== in your code
5 === 5      // true
5 === "5"    // false
5 !== "5"    // true

// < > <= >= work the same as C
// But they also coerce types:
"10" > "9"   // FALSE — string comparison: "1" < "9" lexicographically!
10 > 9       // true  — numeric comparison
```

### Logical Operators — Short-Circuit Evaluation

This is a KEY pattern in JavaScript that you'll see everywhere.

```javascript
// && returns the first falsy value, or the last value if all truthy
console.log(true && "hello");   // "hello"
console.log(false && "hello");  // false
console.log(null && "hello");   // null
console.log(1 && 2 && 3);      // 3

// || returns the first truthy value, or the last value if all falsy
console.log(false || "default"); // "default"
console.log(null || undefined || "fallback"); // "fallback"
console.log("value" || "default");            // "value"

// ?? (Nullish Coalescing) — returns right side only if left is null/undefined
// Unlike ||, it does NOT trigger on 0, false, or ""
console.log(0 || "default");    // "default" (0 is falsy)
console.log(0 ?? "default");    // 0         (0 is not null/undefined)
console.log(null ?? "default"); // "default"
console.log(undefined ?? "default"); // "default"

// Real-world usage:
function createServer(options) {
    const port = options.port ?? 3000;           // default to 3000 if not provided
    const host = options.host ?? "localhost";
    const timeout = options.timeout ?? 5000;
    const debug = options.debug ?? false;

    console.log(`Starting server on ${host}:${port} (timeout: ${timeout}ms)`);
}

createServer({ port: 8080 });           // port=8080, rest are defaults
createServer({ port: 0 });             // port=0 (not overridden by ??)
createServer({});                       // all defaults
```

### Optional Chaining `?.`

This is one of the most useful modern JS operators, equivalent to safe navigation in other languages.

```javascript
// Problem: accessing nested properties when intermediate objects might be null/undefined
const user = {
    profile: {
        address: {
            city: "Mumbai"
        }
    }
};

// Old way — verbose and error-prone
const city1 = user && user.profile && user.profile.address && user.profile.address.city;

// New way — optional chaining
const city2 = user?.profile?.address?.city;   // "Mumbai"
const zip = user?.profile?.address?.zip;       // undefined (no error!)

// Works with method calls
const upper = user?.profile?.getName?.();      // undefined if getName doesn't exist

// Works with array access
const users = [{ name: "Alice" }];
const firstName = users?.[0]?.name;           // "Alice"
const missing = users?.[5]?.name;             // undefined

// Real-world: Processing API responses
function displayUserProfile(apiResponse) {
    const name = apiResponse?.data?.user?.name ?? "Anonymous";
    const email = apiResponse?.data?.user?.email ?? "No email provided";
    const city = apiResponse?.data?.user?.address?.city ?? "Location unknown";

    console.log(`Name: ${name}`);
    console.log(`Email: ${email}`);
    console.log(`City: ${city}`);
}

displayUserProfile(null);                                    // all defaults
displayUserProfile({ data: { user: { name: "Rahul" } } }); // name from data
```

### Ternary and Assignment Operators

```javascript
// Ternary (same as C)
const status = age >= 18 ? "adult" : "minor";

// Compound assignment
let count = 10;
count += 5;    // 15
count -= 3;    // 12
count *= 2;    // 24
count /= 4;    // 6
count **= 2;   // 36
count ??= 100; // 36 (no change — 36 is not null/undefined)

let maybeNull = null;
maybeNull ??= "assigned now"; // "assigned now"

// Logical assignment
let a = null;
a ||= "default";  // a = "default" (since null is falsy)
let b = "existing";
b &&= b.toUpperCase(); // b = "EXISTING" (since "existing" is truthy)
```

---

## Chapter 4: Control Flow

Control flow is largely the same as C, but with some important additions.

### if / else if / else

```javascript
// File: grading-system.js
function calculateGrade(score, maxScore) {
    const percentage = (score / maxScore) * 100;

    let grade, feedback;

    if (percentage >= 90) {
        grade = "A";
        feedback = "Excellent work!";
    } else if (percentage >= 80) {
        grade = "B";
        feedback = "Good job!";
    } else if (percentage >= 70) {
        grade = "C";
        feedback = "Satisfactory.";
    } else if (percentage >= 60) {
        grade = "D";
        feedback = "Needs improvement.";
    } else {
        grade = "F";
        feedback = "Please see the instructor.";
    }

    return {
        score,
        maxScore,
        percentage: percentage.toFixed(1),
        grade,
        feedback
    };
}

console.log(calculateGrade(92, 100));  // { score: 92, ..., grade: 'A', ... }
console.log(calculateGrade(45, 100));  // { score: 45, ..., grade: 'F', ... }
console.log(calculateGrade(7, 10));    // { score: 7, ..., grade: 'B', ... }
```

### switch

```javascript
// File: order-status.js
function getOrderStatusMessage(status) {
    switch (status) {
        case "pending":
            return "Your order has been received and is awaiting processing.";

        case "processing":
            return "Your order is being prepared.";

        case "shipped":
            return "Your order is on the way!";

        case "delivered":
            return "Your order has been delivered. Enjoy!";

        case "cancelled":
        case "refunded":  // Fall-through: both cases share this message
            return "Your order has been cancelled. A refund will be processed.";

        default:
            return `Unknown status: ${status}`;
    }
}

console.log(getOrderStatusMessage("shipped"));   // Your order is on the way!
console.log(getOrderStatusMessage("refunded"));  // Your order has been cancelled...
console.log(getOrderStatusMessage("lost"));      // Unknown status: lost
```

### for Loops

JavaScript has several loop types. This is where it differs significantly from C.

```javascript
// 1. Classic C-style for loop
for (let i = 0; i < 5; i++) {
    console.log(i);  // 0, 1, 2, 3, 4
}

// 2. for...of — iterate over VALUES of an iterable (arrays, strings, Sets, Maps)
//    This is like Python's "for x in list"
const fruits = ["apple", "banana", "cherry"];
for (const fruit of fruits) {
    console.log(fruit);  // apple, banana, cherry
}

// With index using entries()
for (const [index, fruit] of fruits.entries()) {
    console.log(`${index}: ${fruit}`);  // 0: apple, etc.
}

// Iterating over a string
for (const char of "hello") {
    console.log(char);  // h, e, l, l, o
}

// 3. for...in — iterate over KEYS of an object
//    (Do NOT use for arrays — use for...of or forEach)
const config = { host: "localhost", port: 3000, debug: true };
for (const key in config) {
    console.log(`${key}: ${config[key]}`);  // host: localhost, etc.
}

// 4. while loop (same as C)
let retries = 0;
const MAX_RETRIES = 3;
while (retries < MAX_RETRIES) {
    console.log(`Attempt ${retries + 1}`);
    retries++;
}

// 5. do...while (same as C, guaranteed at least one execution)
let input;
do {
    input = "some_value";  // Simulating user input
} while (!input);
```

**Real-world example — processing a log file:**

```javascript
// File: log-processor.js
function analyzeServerLogs(logs) {
    const errorCounts = {};
    const slowRequests = [];
    let totalResponseTime = 0;

    for (const log of logs) {
        // Count errors by status code
        if (log.statusCode >= 400) {
            const key = String(log.statusCode);
            errorCounts[key] = (errorCounts[key] ?? 0) + 1;
        }

        // Track slow requests (> 1000ms)
        if (log.responseTime > 1000) {
            slowRequests.push({
                path: log.path,
                responseTime: log.responseTime,
                timestamp: log.timestamp
            });
        }

        totalResponseTime += log.responseTime;
    }

    const avgResponseTime = logs.length > 0
        ? totalResponseTime / logs.length
        : 0;

    return {
        totalRequests: logs.length,
        errorCounts,
        slowRequests: slowRequests.sort((a, b) => b.responseTime - a.responseTime),
        avgResponseTime: Math.round(avgResponseTime)
    };
}

// Sample data
const sampleLogs = [
    { path: "/api/users", statusCode: 200, responseTime: 120, timestamp: "2024-01-15T10:00:00Z" },
    { path: "/api/orders", statusCode: 500, responseTime: 2500, timestamp: "2024-01-15T10:01:00Z" },
    { path: "/api/products", statusCode: 200, responseTime: 85, timestamp: "2024-01-15T10:02:00Z" },
    { path: "/api/users/123", statusCode: 404, responseTime: 45, timestamp: "2024-01-15T10:03:00Z" },
    { path: "/api/checkout", statusCode: 500, responseTime: 3200, timestamp: "2024-01-15T10:04:00Z" },
    { path: "/api/search", statusCode: 200, responseTime: 1800, timestamp: "2024-01-15T10:05:00Z" },
];

const report = analyzeServerLogs(sampleLogs);
console.log(JSON.stringify(report, null, 2));
/*
{
  "totalRequests": 6,
  "errorCounts": { "500": 2, "404": 1 },
  "slowRequests": [
    { "path": "/api/checkout", "responseTime": 3200, ... },
    { "path": "/api/orders", "responseTime": 2500, ... },
    { "path": "/api/search", "responseTime": 1800, ... }
  ],
  "avgResponseTime": 1292
}
*/
```

### break, continue, and Labels

```javascript
// break and continue work exactly like C
for (let i = 0; i < 10; i++) {
    if (i === 3) continue;  // skip 3
    if (i === 7) break;     // stop at 7
    console.log(i);          // 0, 1, 2, 4, 5, 6
}

// Labels — for breaking out of nested loops (rare but useful)
outer: for (let i = 0; i < 3; i++) {
    for (let j = 0; j < 3; j++) {
        if (i === 1 && j === 1) break outer;  // breaks BOTH loops
        console.log(`${i},${j}`);
    }
}
// Output: 0,0  0,1  0,2  1,0
```

---

## Chapter 5: Functions — The Heart of JavaScript

Functions in JavaScript are **first-class citizens** — they can be stored in variables, passed as arguments, and returned from other functions. This is fundamentally different from C (where function pointers exist but are clunky) and similar to Python.

### Function Declarations vs Expressions

```javascript
// 1. Function Declaration — HOISTED (can be called before it's defined in code)
function greet(name) {
    return `Hello, ${name}!`;
}

// 2. Function Expression — NOT hoisted
const greet2 = function(name) {
    return `Hello, ${name}!`;
};

// 3. Arrow Function — concise syntax, different 'this' behavior (covered in Ch 11)
const greet3 = (name) => {
    return `Hello, ${name}!`;
};

// Arrow function shorthand (implicit return when body is single expression)
const greet4 = name => `Hello, ${name}!`;  // parens optional for single param

// Multi-line arrow function needs explicit return
const calculate = (a, b) => {
    const sum = a + b;
    return sum * 2;
};
```

**Hoisting** means function declarations are moved to the top of their scope before code executes. This is unique to JS:

```javascript
// This works because of hoisting!
const result = add(3, 4);  // 7 — called BEFORE definition
console.log(result);

function add(a, b) {
    return a + b;
}

// This does NOT work (function expression)
// const result2 = multiply(3, 4);  // ReferenceError
// const multiply = (a, b) => a * b;
```

### Parameters — Default, Rest, and Destructured

```javascript
// Default parameters (like Python's default arguments)
function createUser(name, role = "viewer", isActive = true) {
    return { name, role, isActive };
}
console.log(createUser("Alice"));              // { name: 'Alice', role: 'viewer', isActive: true }
console.log(createUser("Bob", "admin"));       // { name: 'Bob', role: 'admin', isActive: true }
console.log(createUser("Carol", "editor", false)); // { name: 'Carol', role: 'editor', isActive: false }

// Rest parameters — collect remaining args into an array (like Python's *args)
function logEvent(eventType, ...details) {
    console.log(`Event: ${eventType}`);
    console.log(`Details: ${details.join(", ")}`);
}
logEvent("purchase", "item: laptop", "amount: $999", "user: alice");
// Event: purchase
// Details: item: laptop, amount: $999, user: alice

// Destructured parameters — extract object properties directly in the signature
function createApiRequest({ url, method = "GET", headers = {}, body = null }) {
    return {
        url,
        method,
        headers: { "Content-Type": "application/json", ...headers },
        body: body ? JSON.stringify(body) : null
    };
}

const request = createApiRequest({
    url: "https://api.example.com/users",
    method: "POST",
    body: { name: "Alice", email: "alice@example.com" }
});
console.log(request);
```

### The `arguments` Object vs Rest Parameters

```javascript
// Old way — arguments object (NOT available in arrow functions)
function oldSum() {
    let total = 0;
    for (let i = 0; i < arguments.length; i++) {
        total += arguments[i];
    }
    return total;
}

// New way — rest parameters (preferred)
function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3, 4, 5));  // 15
```

### Functions as Values — The Foundation of Functional Programming

```javascript
// File: event-system.js

// Storing functions in variables
const handlers = {
    onLogin: function(user) {
        console.log(`User logged in: ${user.email}`);
    },
    onLogout: (user) => {
        console.log(`User logged out: ${user.email}`);
    },
    onError: (error) => {
        console.error(`Error occurred: ${error.message}`);
    }
};

// Passing functions as arguments
function executeWithLogging(fn, ...args) {
    const start = Date.now();
    console.log(`Starting execution of ${fn.name || "anonymous function"}`);

    const result = fn(...args);

    const elapsed = Date.now() - start;
    console.log(`Completed in ${elapsed}ms`);
    return result;
}

function processPayment(amount, currency) {
    // Simulate processing time
    let sum = 0;
    for (let i = 0; i < 1000000; i++) sum += i;
    return { success: true, amount, currency, transactionId: "tx_" + Date.now() };
}

const result = executeWithLogging(processPayment, 99.99, "USD");
console.log(result);

// Returning functions from functions
function createMultiplier(factor) {
    return (number) => number * factor;  // Returns a new function!
}

const double = createMultiplier(2);
const triple = createMultiplier(3);
const tenX = createMultiplier(10);

console.log(double(5));   // 10
console.log(triple(5));   // 15
console.log(tenX(5));     // 50

// Real use case: creating rate-limited functions
function createRateLimiter(fn, limitPerSecond) {
    let callsThisSecond = 0;
    let windowStart = Date.now();

    return function(...args) {
        const now = Date.now();

        // Reset window if a second has passed
        if (now - windowStart >= 1000) {
            callsThisSecond = 0;
            windowStart = now;
        }

        if (callsThisSecond >= limitPerSecond) {
            console.log("Rate limit exceeded, request dropped");
            return null;
        }

        callsThisSecond++;
        return fn(...args);
    };
}

function sendNotification(userId, message) {
    console.log(`Sending to ${userId}: ${message}`);
    return true;
}

const rateLimitedNotify = createRateLimiter(sendNotification, 2);  // 2 per second

rateLimitedNotify("u1", "Hello");    // Sends
rateLimitedNotify("u2", "World");    // Sends
rateLimitedNotify("u3", "Again");    // Rate limit exceeded
```

### Immediately Invoked Function Expressions (IIFE)

```javascript
// Pattern: define and immediately call a function
// Used to create isolated scopes, especially in older code
const result = (function() {
    const privateData = "this cannot be accessed from outside";
    return {
        getData: () => privateData,
        processData: () => privateData.toUpperCase()
    };
})();

console.log(result.getData());  // "this cannot be accessed from outside"
```

---

## Chapter 6: Arrays — In Depth

Arrays in JavaScript are **dynamic, heterogeneous, and reference types**. Unlike C arrays, they resize automatically. Unlike Python lists, they have a rich set of built-in methods.

### Creating and Accessing Arrays

```javascript
// Creation
const empty = [];
const numbers = [1, 2, 3, 4, 5];
const mixed = [1, "hello", true, null, { name: "Alice" }, [1, 2]]; // heterogeneous
const fromConstructor = new Array(5); // [empty × 5] — avoid this
const filled = new Array(5).fill(0);  // [0, 0, 0, 0, 0]
const range = Array.from({ length: 5 }, (_, i) => i + 1);  // [1, 2, 3, 4, 5]

// Access
const arr = ["a", "b", "c", "d", "e"];
console.log(arr[0]);           // "a"
console.log(arr[arr.length - 1]); // "e" — last element (no negative indexing!)
console.log(arr.at(-1));       // "e" — modern negative indexing

// Length
console.log(arr.length);  // 5

// Arrays are mutable even with const — const prevents reassignment, not mutation
const nums = [1, 2, 3];
nums.push(4);       // OK — mutating the array
nums[0] = 99;       // OK — mutating element
// nums = [1, 2, 3]; // Error — reassigning the variable
```

### Mutating Methods (modify the original array)

```javascript
const stack = [];

// push/pop — stack operations (end of array)
stack.push("first");    // ["first"]
stack.push("second");   // ["first", "second"]
stack.push("third");    // ["first", "second", "third"]
const last = stack.pop(); // removes and returns "third"
console.log(stack);     // ["first", "second"]

// unshift/shift — queue operations (beginning of array)
const queue = ["a", "b", "c"];
queue.unshift("z");     // ["z", "a", "b", "c"]
const first = queue.shift(); // removes and returns "z"
console.log(queue);     // ["a", "b", "c"]

// splice — the most powerful mutator: remove, insert, or replace at any position
const arr = [10, 20, 30, 40, 50];

// splice(startIndex, deleteCount, ...itemsToInsert)
const removed = arr.splice(1, 2);   // remove 2 elements starting at index 1
console.log(removed);  // [20, 30]
console.log(arr);      // [10, 40, 50]

arr.splice(1, 0, 100, 200);  // insert at index 1, delete 0
console.log(arr);      // [10, 100, 200, 40, 50]

// reverse and sort
const letters = ["c", "a", "b"];
letters.sort();           // ["a", "b", "c"] — sorts in place
letters.reverse();        // ["c", "b", "a"] — reverses in place

// Sorting numbers — CRITICAL: default sort converts to strings!
const nums = [10, 9, 2, 1, 100];
nums.sort();              // [1, 10, 100, 2, 9] — WRONG (lexicographic)!
nums.sort((a, b) => a - b);  // [1, 2, 9, 10, 100] — correct ascending
nums.sort((a, b) => b - a);  // [100, 10, 9, 2, 1] — correct descending
```

### Non-Mutating Methods (return new array, original unchanged)

```javascript
const original = [1, 2, 3, 4, 5];

// slice(start, end) — extract a portion (end is exclusive, like Python)
console.log(original.slice(1, 3));  // [2, 3]
console.log(original.slice(-2));    // [4, 5]
console.log(original.slice());      // [1, 2, 3, 4, 5] — shallow copy

// concat — combine arrays
const a = [1, 2], b = [3, 4], c = [5, 6];
const combined = a.concat(b, c, [7, 8]);  // [1, 2, 3, 4, 5, 6, 7, 8]

// flat — flatten nested arrays
const nested = [1, [2, 3], [4, [5, 6]]];
console.log(nested.flat());    // [1, 2, 3, 4, [5, 6]] — one level
console.log(nested.flat(2));   // [1, 2, 3, 4, 5, 6]   — two levels
console.log(nested.flat(Infinity)); // fully flatten

// join — convert to string
console.log([1, 2, 3].join("-"));  // "1-2-3"
console.log([1, 2, 3].join(""));   // "123"
```

### Iteration Methods — The Big 8

These are the most important array methods in modern JS. They all take a **callback function**.

```javascript
// File: array-methods-demo.js

const employees = [
    { id: 1, name: "Alice",   dept: "Engineering", salary: 95000, yearsExp: 5 },
    { id: 2, name: "Bob",     dept: "Marketing",   salary: 72000, yearsExp: 3 },
    { id: 3, name: "Carol",   dept: "Engineering", salary: 110000, yearsExp: 8 },
    { id: 4, name: "David",   dept: "Marketing",   salary: 68000, yearsExp: 2 },
    { id: 5, name: "Eve",     dept: "Engineering", salary: 88000, yearsExp: 4 },
    { id: 6, name: "Frank",   dept: "HR",          salary: 65000, yearsExp: 6 },
];

// 1. forEach — execute a function for each element, returns undefined
//    Use when you need side effects (logging, mutating external state)
employees.forEach(emp => console.log(`${emp.name}: $${emp.salary}`));

// 2. map — transform each element, returns new array of same length
const names = employees.map(emp => emp.name);
// ["Alice", "Bob", "Carol", "David", "Eve", "Frank"]

const salaryInfo = employees.map(emp => ({
    name: emp.name,
    monthlySalary: Math.round(emp.salary / 12)
}));
// [{ name: "Alice", monthlySalary: 7917 }, ...]

// 3. filter — keep elements that pass a test, returns new array
const engineers = employees.filter(emp => emp.dept === "Engineering");
// [Alice, Carol, Eve]

const seniorEmployees = employees.filter(emp => emp.yearsExp >= 5);
// [Alice, Carol, Frank]

// 4. reduce — accumulate a single value from all elements
//    reduce(callback, initialValue)
//    callback(accumulator, currentElement) => newAccumulator
const totalSalary = employees.reduce((total, emp) => total + emp.salary, 0);
// 498000

// More complex reduce: group by department
const byDepartment = employees.reduce((groups, emp) => {
    const dept = emp.dept;
    if (!groups[dept]) {
        groups[dept] = [];
    }
    groups[dept].push(emp);
    return groups;
}, {});
/*
{
  Engineering: [Alice, Carol, Eve],
  Marketing: [Bob, David],
  HR: [Frank]
}
*/

// 5. find — returns FIRST element that passes a test (or undefined)
const alice = employees.find(emp => emp.name === "Alice");
const notFound = employees.find(emp => emp.salary > 500000); // undefined

// 6. findIndex — returns INDEX of first match (or -1)
const carolIndex = employees.findIndex(emp => emp.name === "Carol"); // 2

// 7. some — returns true if ANY element passes the test
const hasHighEarner = employees.some(emp => emp.salary > 100000); // true

// 8. every — returns true if ALL elements pass the test
const allFullTime = employees.every(emp => emp.yearsExp > 0); // true
const allHighEarner = employees.every(emp => emp.salary > 100000); // false

// CHAINING — the real power
const avgEngineerSalary = employees
    .filter(emp => emp.dept === "Engineering")
    .map(emp => emp.salary)
    .reduce((sum, salary, _, arr) => sum + salary / arr.length, 0);

console.log(`Average engineer salary: $${Math.round(avgEngineerSalary)}`);
// Average engineer salary: $97667
```

### Searching and Checking

```javascript
const arr = [10, 20, 30, 20, 40];

arr.includes(20);           // true
arr.indexOf(20);            // 1 (first occurrence)
arr.lastIndexOf(20);        // 3 (last occurrence)
arr.indexOf(99);            // -1 (not found)
```

---

## Chapter 7: Objects — In Depth

Objects are the central data structure of JavaScript. Unlike C structs (fixed layout, stack-allocated), JS objects are **dynamic hash maps** that can have properties added or removed at runtime.

### Creating Objects

```javascript
// 1. Object literal (most common)
const user = {
    id: 1,
    name: "Alice",
    email: "alice@example.com",
    isActive: true,
    address: {                    // nested object
        street: "123 Main St",
        city: "Mumbai",
        country: "India"
    },
    roles: ["admin", "user"],     // array property
    greet() {                     // method shorthand (equivalent to greet: function() {...})
        return `Hi, I'm ${this.name}`;
    }
};

// 2. Constructor function (old style, covered more in Ch 11)
function createProduct(name, price, category) {
    return { name, price, category };  // property shorthand: name: name becomes name
}

// 3. Object.create() (prototype-based, covered in Ch 11)
// 4. class syntax (covered in Ch 12)
```

### Accessing Properties

```javascript
const config = { host: "localhost", port: 3000, "content-type": "application/json" };

// Dot notation — use for known, valid identifier property names
console.log(config.host);    // "localhost"
console.log(config.port);    // 3000

// Bracket notation — use for dynamic keys or special characters
console.log(config["port"]);          // 3000
console.log(config["content-type"]);  // "application/json" (can't use dot!)

// Dynamic property access
function getConfig(key) {
    return config[key];  // key is a variable
}
console.log(getConfig("host"));  // "localhost"
```

### Modifying Objects

```javascript
const server = { host: "localhost", port: 3000 };

// Add property
server.ssl = true;
server["timeout"] = 5000;

// Modify property
server.port = 8080;

// Delete property
delete server.timeout;

// Check if property exists
"host" in server           // true
"timeout" in server        // false
server.hasOwnProperty("host")  // true (vs inherited properties — see Ch 11)
```

### Object Methods You Must Know

```javascript
const product = {
    id: "p001",
    name: "Laptop",
    price: 999.99,
    stock: 50
};

// Object.keys — array of own property names
Object.keys(product);    // ["id", "name", "price", "stock"]

// Object.values — array of own property values
Object.values(product);  // ["p001", "Laptop", 999.99, 50]

// Object.entries — array of [key, value] pairs (like Python's dict.items())
Object.entries(product); // [["id", "p001"], ["name", "Laptop"], ...]

// Iterating object properties
for (const [key, value] of Object.entries(product)) {
    console.log(`${key}: ${value}`);
}

// Object.assign — copy properties from source to target
const defaults = { timeout: 5000, retries: 3, debug: false };
const userConfig = { timeout: 10000, debug: true };
const config = Object.assign({}, defaults, userConfig);
// { timeout: 10000, retries: 3, debug: true }
// Note: {} is the target — we create a new object to avoid mutating defaults

// Object.freeze — make object immutable (shallow)
const CONSTANTS = Object.freeze({ MAX_USERS: 1000, VERSION: "2.1.0" });
CONSTANTS.MAX_USERS = 2000;  // silently fails (throws in strict mode)
console.log(CONSTANTS.MAX_USERS);  // 1000

// Object.fromEntries — create object from [key, value] pairs (inverse of Object.entries)
const entries = [["name", "Alice"], ["age", 30]];
const obj = Object.fromEntries(entries);  // { name: "Alice", age: 30 }

// Transform object values using map + fromEntries
const prices = { apple: 1.5, banana: 0.5, cherry: 3.0 };
const discounted = Object.fromEntries(
    Object.entries(prices).map(([fruit, price]) => [fruit, price * 0.9])
);
// { apple: 1.35, banana: 0.45, cherry: 2.7 }
```

**Real-world example — configuration management system:**

```javascript
// File: config-manager.js

class ConfigManager {
    #config = {};   // private field (# prefix, covered in Ch 12)
    #defaults = {};
    #validators = {};

    constructor(defaults) {
        this.#defaults = Object.freeze({ ...defaults });
        this.#config = { ...defaults };
    }

    setValidator(key, validatorFn) {
        this.#validators[key] = validatorFn;
        return this;  // enables chaining
    }

    set(key, value) {
        if (this.#validators[key]) {
            const error = this.#validators[key](value);
            if (error) throw new Error(`Invalid config for "${key}": ${error}`);
        }
        this.#config[key] = value;
        return this;
    }

    get(key) {
        return this.#config[key] ?? this.#defaults[key];
    }

    getAll() {
        return { ...this.#config };  // return a copy, not the original
    }

    reset(key) {
        if (key) {
            this.#config[key] = this.#defaults[key];
        } else {
            this.#config = { ...this.#defaults };
        }
        return this;
    }

    toJSON() {
        return JSON.stringify(this.#config, null, 2);
    }
}

const appConfig = new ConfigManager({
    port: 3000,
    host: "localhost",
    maxConnections: 100,
    timeout: 5000,
    debug: false
});

appConfig
    .setValidator("port", v => (v < 1 || v > 65535) ? "Port must be 1-65535" : null)
    .setValidator("maxConnections", v => (v < 1) ? "Must be at least 1" : null)
    .set("port", 8080)
    .set("debug", true);

console.log(appConfig.get("port"));       // 8080
console.log(appConfig.get("host"));       // "localhost"
console.log(appConfig.toJSON());

try {
    appConfig.set("port", 99999);          // throws: Port must be 1-65535
} catch (e) {
    console.error(e.message);
}
```

---

## Chapter 8: Destructuring and Spread

These are modern JS features (ES6+) that you'll use constantly in real code.

### Array Destructuring

```javascript
// Basic — extract values by position (like C's multiple assignment or Python's tuple unpacking)
const [first, second, third] = [10, 20, 30];
console.log(first, second, third);  // 10 20 30

// Skip elements
const [, second2, , fourth] = [1, 2, 3, 4];
console.log(second2, fourth);  // 2 4

// Default values
const [a = 0, b = 0, c = 0] = [1, 2];
console.log(a, b, c);  // 1 2 0

// Rest element
const [head, ...tail] = [1, 2, 3, 4, 5];
console.log(head);  // 1
console.log(tail);  // [2, 3, 4, 5]

// Swap variables (elegant, no temp variable needed!)
let x = 1, y = 2;
[x, y] = [y, x];
console.log(x, y);  // 2 1

// From function return
function getMinMax(arr) {
    return [Math.min(...arr), Math.max(...arr)];
}
const [min, max] = getMinMax([3, 1, 4, 1, 5, 9, 2, 6]);
console.log(min, max);  // 1 9
```

### Object Destructuring

```javascript
// Basic — extract by property name
const user = { id: 1, name: "Alice", email: "alice@example.com", role: "admin" };
const { id, name, email } = user;
console.log(id, name, email);  // 1 Alice alice@example.com

// Rename while destructuring
const { name: username, email: userEmail } = user;
console.log(username, userEmail);  // Alice alice@example.com

// Default values
const { role = "viewer", isActive = true } = user;
console.log(role, isActive);  // admin true (role from object, isActive is default)

// Nested destructuring
const config = {
    server: { host: "localhost", port: 3000 },
    database: { host: "db.example.com", name: "myapp" }
};
const { server: { host: serverHost, port }, database: { name: dbName } } = config;
console.log(serverHost, port, dbName);  // localhost 3000 myapp

// Rest in objects
const { id: userId, ...profileData } = user;
console.log(userId);      // 1
console.log(profileData); // { name: "Alice", email: "alice@example.com", role: "admin" }

// In function parameters (very common pattern!)
function renderUserCard({ name, email, role = "viewer", avatar = "/default-avatar.png" }) {
    return `
        <div class="user-card">
            <img src="${avatar}" alt="${name}" />
            <h3>${name}</h3>
            <p>${email}</p>
            <span class="badge">${role}</span>
        </div>
    `;
}
console.log(renderUserCard(user));
```

### Spread Operator `...`

The spread operator **expands** an iterable into individual elements.

```javascript
// Spread in arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];            // [1, 2, 3, 4, 5, 6]
const withMiddle = [...arr1, 99, ...arr2];      // [1, 2, 3, 99, 4, 5, 6]

// Copy an array (shallow copy)
const original = [1, 2, 3];
const copy = [...original];
copy.push(4);
console.log(original); // [1, 2, 3] — unchanged!

// Spread in objects (shallow merge)
const defaults = { timeout: 5000, retries: 3, debug: false };
const override = { timeout: 10000, debug: true };
const merged = { ...defaults, ...override };
// { timeout: 10000, retries: 3, debug: true }
// Later spread wins — override.timeout overwrites defaults.timeout

// Immutable updates (key pattern in React state management)
const user = { id: 1, name: "Alice", settings: { theme: "dark" } };
const updatedUser = { ...user, name: "Alicia" };  // all props + overridden name
const updatedSettings = {
    ...user,
    settings: { ...user.settings, theme: "light" }  // deep update
};

// Spread in function calls
function sum(a, b, c) { return a + b + c; }
const args = [1, 2, 3];
console.log(sum(...args));  // 6 — equivalent to sum(1, 2, 3)

// Real-world: Building request options
function buildRequest(baseOptions, ...middlewareOptions) {
    return middlewareOptions.reduce(
        (opts, middleware) => ({ ...opts, ...middleware }),
        baseOptions
    );
}

const request = buildRequest(
    { method: "POST", url: "/api/users" },
    { headers: { "Authorization": "Bearer token123" } },
    { headers: { "Content-Type": "application/json" }, timeout: 5000 }
);
// Note: headers from second middleware overwrites first!
// Use proper deep merge for nested objects in production
console.log(request);
```

---

## Chapter 9: The Module System

JavaScript has two module systems: **CommonJS** (used in Node.js, `.cjs` files) and **ES Modules** (modern standard, `.mjs` or `.js` with `"type": "module"` in package.json).

In TypeScript and modern Node.js, you'll primarily use ES Modules.

### ES Modules

```javascript
// File: utils/math.js
// Named exports — export specific items
export const PI = 3.14159265358979;

export function add(a, b) { return a + b; }

export function multiply(a, b) { return a * b; }

export class Vector2D {
    constructor(x, y) {
        this.x = x;
        this.y = y;
    }
    magnitude() {
        return Math.sqrt(this.x ** 2 + this.y ** 2);
    }
    add(other) {
        return new Vector2D(this.x + other.x, this.y + other.y);
    }
}

// Default export — one per file, can be named anything on import
export default function calculateDistance(v1, v2) {
    const dx = v1.x - v2.x;
    const dy = v1.y - v2.y;
    return Math.sqrt(dx ** 2 + dy ** 2);
}
```

```javascript
// File: main.js
// Named imports
import { PI, add, multiply, Vector2D } from "./utils/math.js";

// Default import (name is chosen by importer)
import distance from "./utils/math.js";

// Rename on import
import { add as addNumbers, PI as MathPI } from "./utils/math.js";

// Import everything as a namespace object
import * as MathUtils from "./utils/math.js";

console.log(PI);             // 3.14159...
console.log(add(2, 3));      // 5
console.log(MathUtils.multiply(4, 5));  // 20

const v1 = new Vector2D(3, 4);
const v2 = new Vector2D(0, 0);
console.log(v1.magnitude());  // 5
console.log(distance(v1, v2)); // 5
```

**Real-world example — a modular HTTP client:**

```javascript
// File: http/errors.js
export class HttpError extends Error {
    constructor(statusCode, message, response) {
        super(message);
        this.name = "HttpError";
        this.statusCode = statusCode;
        this.response = response;
    }
}

export class NotFoundError extends HttpError {
    constructor(url) {
        super(404, `Resource not found: ${url}`);
    }
}

export class UnauthorizedError extends HttpError {
    constructor() {
        super(401, "Authentication required");
    }
}
```

```javascript
// File: http/client.js
import { HttpError, NotFoundError, UnauthorizedError } from "./errors.js";

const DEFAULT_TIMEOUT = 10000;

async function request(url, options = {}) {
    const { method = "GET", headers = {}, body, timeout = DEFAULT_TIMEOUT } = options;

    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), timeout);

    try {
        const response = await fetch(url, {
            method,
            headers: { "Content-Type": "application/json", ...headers },
            body: body ? JSON.stringify(body) : undefined,
            signal: controller.signal
        });

        clearTimeout(timeoutId);

        if (response.status === 404) throw new NotFoundError(url);
        if (response.status === 401) throw new UnauthorizedError();
        if (!response.ok) {
            throw new HttpError(response.status, `HTTP ${response.status}: ${response.statusText}`, response);
        }

        return await response.json();

    } catch (error) {
        clearTimeout(timeoutId);
        if (error.name === "AbortError") {
            throw new Error(`Request timeout after ${timeout}ms`);
        }
        throw error;
    }
}

export const http = {
    get: (url, options) => request(url, { ...options, method: "GET" }),
    post: (url, body, options) => request(url, { ...options, method: "POST", body }),
    put: (url, body, options) => request(url, { ...options, method: "PUT", body }),
    delete: (url, options) => request(url, { ...options, method: "DELETE" }),
};

export default http;
```

---

## Chapter 10: Error Handling

JavaScript uses `try/catch/finally` like many languages, but has some important nuances.

### try / catch / finally

```javascript
// Basic structure
try {
    // Code that might throw
    const result = riskyOperation();
    console.log(result);
} catch (error) {
    // Handle the error
    console.error("Something went wrong:", error.message);
} finally {
    // Always runs — use for cleanup (closing files, connections, etc.)
    cleanup();
}
```

### Error Types

```javascript
// Built-in error types
new Error("Generic error");
new TypeError("Wrong type");       // wrong type used
new RangeError("Out of range");    // value out of valid range
new ReferenceError("Not defined"); // variable not found
new SyntaxError("Invalid syntax"); // parse error
new URIError("Invalid URI");

// All errors have:
const err = new Error("Something failed");
err.message   // "Something failed"
err.name      // "Error"
err.stack     // Stack trace string
```

### Custom Error Classes

```javascript
// File: errors/domain-errors.js
export class AppError extends Error {
    constructor(message, code, details = {}) {
        super(message);
        this.name = this.constructor.name;  // "AppError" or subclass name
        this.code = code;
        this.details = details;
        this.timestamp = new Date().toISOString();

        // Capture stack trace (V8-specific, optional)
        if (Error.captureStackTrace) {
            Error.captureStackTrace(this, this.constructor);
        }
    }

    toJSON() {
        return {
            error: this.name,
            code: this.code,
            message: this.message,
            details: this.details,
            timestamp: this.timestamp
        };
    }
}

export class ValidationError extends AppError {
    constructor(field, message) {
        super(message, "VALIDATION_ERROR", { field });
    }
}

export class DatabaseError extends AppError {
    constructor(operation, originalError) {
        super(`Database error during ${operation}`, "DB_ERROR", {
            operation,
            originalMessage: originalError.message
        });
    }
}

export class NotFoundError extends AppError {
    constructor(resource, id) {
        super(`${resource} with id ${id} not found`, "NOT_FOUND", { resource, id });
    }
}
```

```javascript
// File: user-service.js
import { ValidationError, DatabaseError, NotFoundError } from "./errors/domain-errors.js";

function validateUser(userData) {
    const errors = [];

    if (!userData.name || userData.name.trim().length < 2) {
        errors.push(new ValidationError("name", "Name must be at least 2 characters"));
    }

    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(userData.email)) {
        errors.push(new ValidationError("email", "Invalid email format"));
    }

    if (userData.age !== undefined && (userData.age < 0 || userData.age > 150)) {
        errors.push(new ValidationError("age", "Age must be between 0 and 150"));
    }

    return errors;
}

async function createUser(userData) {
    // Validate
    const validationErrors = validateUser(userData);
    if (validationErrors.length > 0) {
        throw validationErrors[0]; // throw first error
    }

    // Simulate DB operation
    try {
        // const user = await db.insert("users", userData);
        const user = { id: Math.random().toString(36).slice(2), ...userData };
        return user;
    } catch (dbError) {
        throw new DatabaseError("createUser", dbError);
    }
}

async function getUserById(id) {
    try {
        // const user = await db.findOne("users", { id });
        const users = { "abc123": { id: "abc123", name: "Alice", email: "alice@example.com" } };
        const user = users[id];

        if (!user) throw new NotFoundError("User", id);
        return user;
    } catch (error) {
        if (error instanceof NotFoundError) throw error; // re-throw known errors
        throw new DatabaseError("getUserById", error);
    }
}

// Using the service
async function main() {
    try {
        const user = await createUser({ name: "A", email: "not-an-email" });
    } catch (error) {
        if (error instanceof ValidationError) {
            console.log(`Validation failed on field "${error.details.field}": ${error.message}`);
        }
    }

    try {
        const user = await getUserById("nonexistent");
    } catch (error) {
        if (error instanceof NotFoundError) {
            console.log(`Not found: ${error.message}`);  // User with id nonexistent not found
        }
    }
}

main();
```

---

# PART 2: JAVASCRIPT ADVANCED

---

## Chapter 11: Prototypes and the Object Model

This is the most unique aspect of JavaScript's OOP. Unlike C++ or Java with class-based inheritance, JavaScript uses **prototypal inheritance**. Every object has a hidden link to another object called its **prototype**. When you access a property, JS looks up the prototype chain.

### The Prototype Chain

```javascript
// When you create an object literal, its prototype is Object.prototype
const obj = { name: "Alice" };

// obj's prototype chain:
// obj -> Object.prototype -> null

// Object.prototype has methods like toString, hasOwnProperty, etc.
console.log(obj.toString());           // "[object Object]"
console.log(obj.hasOwnProperty("name")); // true

// When you create an array, its prototype is Array.prototype
const arr = [1, 2, 3];
// arr -> Array.prototype -> Object.prototype -> null

// That's where map, filter, push etc. come from!
console.log(Object.getPrototypeOf(arr) === Array.prototype); // true
```

### Constructor Functions and `new`

Before ES6 classes, this was how you created "class-like" objects:

```javascript
// Constructor function (PascalCase by convention)
function Person(name, age) {
    // When called with 'new', 'this' is a new empty object
    this.name = name;
    this.age = age;
    // Automatically returns 'this' when called with 'new'
}

// Methods go on the prototype — shared across ALL instances (efficient!)
Person.prototype.greet = function() {
    return `Hi, I'm ${this.name}, age ${this.age}`;
};

Person.prototype.birthday = function() {
    this.age++;
};

const alice = new Person("Alice", 30);
const bob = new Person("Bob", 25);

console.log(alice.greet());  // "Hi, I'm Alice, age 30"
console.log(bob.greet());    // "Hi, I'm Bob, age 25"

// Both alice and bob share the SAME greet function via prototype
console.log(alice.greet === bob.greet);  // true

// Prototype chain
console.log(Object.getPrototypeOf(alice) === Person.prototype);  // true
```

### Inheritance with Prototypes

```javascript
function Animal(name, sound) {
    this.name = name;
    this.sound = sound;
}

Animal.prototype.speak = function() {
    return `${this.name} says ${this.sound}!`;
};

function Dog(name) {
    Animal.call(this, name, "Woof");  // call parent constructor
    this.tricks = [];
}

// Set up inheritance chain
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;  // fix constructor reference

Dog.prototype.learn = function(trick) {
    this.tricks.push(trick);
};

Dog.prototype.perform = function() {
    return this.tricks.map(t => `${this.name} performs ${t}`).join(", ");
};

const rex = new Dog("Rex");
console.log(rex.speak());    // "Rex says Woof!" (inherited from Animal)
rex.learn("sit");
rex.learn("shake");
console.log(rex.perform());  // "Rex performs sit, Rex performs shake"
console.log(rex instanceof Dog);    // true
console.log(rex instanceof Animal); // true
```

> **Note:** Modern JavaScript uses `class` syntax (Chapter 12) which is cleaner. Understanding prototypes helps you debug and understand how JS works under the hood.

---

## Chapter 12: Classes

ES6 `class` is **syntactic sugar** over prototypes. Under the hood, it still uses prototypal inheritance, but the syntax is much cleaner.

```javascript
// File: models/user.js

class User {
    // Class fields (modern syntax)
    #id;           // private field
    #passwordHash; // private field
    isActive = true;  // public field with default value
    static #count = 0; // static private field

    constructor(name, email, password) {
        User.#count++;
        this.#id = `user_${User.#count}_${Date.now()}`;
        this.name = name;
        this.email = email;
        this.#passwordHash = this.#hashPassword(password);
        this.createdAt = new Date();
    }

    // Private method
    #hashPassword(password) {
        // In real code, use bcrypt or similar
        return `hashed_${password}_${this.#id}`;
    }

    // Instance methods
    checkPassword(password) {
        return this.#hashPassword(password) === this.#passwordHash;
    }

    updateEmail(newEmail) {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(newEmail)) {
            throw new Error("Invalid email format");
        }
        this.email = newEmail;
        return this;  // enables method chaining
    }

    deactivate() {
        this.isActive = false;
        return this;
    }

    // Getter — accessed like a property, but computed
    get displayName() {
        return `${this.name} (${this.email})`;
    }

    get id() {
        return this.#id;  // read-only public access to private field
    }

    // Setter
    set displayName(value) {
        const parts = value.split(" ");
        if (parts.length < 1) throw new Error("Display name too short");
        this.name = parts[0];
    }

    // Static method — called on the class, not instances
    static getCount() {
        return User.#count;
    }

    static fromJSON(json) {
        const data = typeof json === "string" ? JSON.parse(json) : json;
        return new User(data.name, data.email, data.password ?? "");
    }

    // Serialization
    toJSON() {
        return {
            id: this.#id,
            name: this.name,
            email: this.email,
            isActive: this.isActive,
            createdAt: this.createdAt.toISOString()
        };
    }

    toString() {
        return `User<${this.#id}: ${this.name}>`;
    }
}

// Inheritance
class AdminUser extends User {
    #permissions;

    constructor(name, email, password, permissions = []) {
        super(name, email, password);  // MUST call super() first
        this.#permissions = new Set(permissions);
    }

    hasPermission(permission) {
        return this.#permissions.has(permission);
    }

    grantPermission(permission) {
        this.#permissions.add(permission);
        return this;
    }

    revokePermission(permission) {
        this.#permissions.delete(permission);
        return this;
    }

    get permissions() {
        return [...this.#permissions];  // return copy of Set as array
    }

    // Override parent method
    toJSON() {
        return {
            ...super.toJSON(),  // include parent's JSON
            permissions: this.permissions,
            type: "admin"
        };
    }
}

// Usage
const alice = new User("Alice", "alice@example.com", "secret123");
console.log(alice.id);                  // user_1_...
console.log(alice.displayName);         // "Alice (alice@example.com)"
console.log(alice.checkPassword("secret123"));  // true
console.log(User.getCount());           // 1

alice.updateEmail("alice@newdomain.com").deactivate();
console.log(JSON.stringify(alice.toJSON(), null, 2));

const admin = new AdminUser("Bob", "bob@example.com", "admin_pass", ["read", "write"]);
console.log(admin.hasPermission("write"));  // true
admin.grantPermission("delete");
console.log(admin.permissions);  // ["read", "write", "delete"]
console.log(admin instanceof User);       // true
console.log(admin instanceof AdminUser);  // true
```

---

## Chapter 13: Asynchronous JavaScript — Callbacks, Promises, Async/Await

This is arguably the most important and most confusing topic in JavaScript. In C, most I/O is synchronous (your thread blocks until the disk/network responds). In JavaScript, I/O is **asynchronous** — you start an operation and provide a callback to be invoked when it completes, while your code continues executing.

### Callbacks — The Foundation

```javascript
// setTimeout — schedule a function to run after a delay
// This is the simplest async operation
console.log("1: Start");

setTimeout(() => {
    console.log("3: This runs after 2 seconds");
}, 2000);

console.log("2: This runs immediately");
// Output order: 1, 2, 3 — because setTimeout doesn't block!
```

**Callback Hell** — the problem with nested callbacks:

```javascript
// This pattern (pyramid of doom) is what promises solve
function getUserOrders(userId, callback) {
    fetchUser(userId, function(err, user) {
        if (err) return callback(err);

        fetchOrders(user.id, function(err, orders) {
            if (err) return callback(err);

            fetchOrderDetails(orders[0].id, function(err, details) {
                if (err) return callback(err);

                applyDiscount(details, user.membershipLevel, function(err, finalPrice) {
                    if (err) return callback(err);

                    callback(null, { user, orders, details, finalPrice });
                    // We're 5 levels deep now — hard to read, debug, handle errors
                });
            });
        });
    });
}
```

### Promises — A Better Way

A **Promise** represents a value that will be available in the future. It has three states:
- **pending** — initial state, neither fulfilled nor rejected
- **fulfilled** — operation completed successfully
- **rejected** — operation failed

```javascript
// Creating a Promise
function fetchUser(userId) {
    return new Promise((resolve, reject) => {
        // Simulate async database lookup
        setTimeout(() => {
            if (userId <= 0) {
                reject(new Error("Invalid user ID"));
                return;
            }
            resolve({ id: userId, name: "Alice", email: "alice@example.com" });
        }, 500);
    });
}

// Using a Promise
fetchUser(1)
    .then(user => {
        console.log("Got user:", user);
        return user.id;  // Pass data to next .then()
    })
    .then(userId => {
        console.log("User ID:", userId);
    })
    .catch(error => {
        console.error("Error:", error.message);
    })
    .finally(() => {
        console.log("Done (always runs)");
    });
```

**Chaining Promises:**

```javascript
// File: order-pipeline.js

function fetchUser(userId) {
    return new Promise(resolve => setTimeout(() =>
        resolve({ id: userId, name: "Alice", membershipLevel: "gold" }), 100));
}

function fetchOrders(userId) {
    return new Promise(resolve => setTimeout(() =>
        resolve([
            { id: "o1", items: 3, total: 150.00, status: "pending" },
            { id: "o2", items: 1, total: 49.99, status: "shipped" }
        ]), 100));
}

function calculateDiscount(orders, membershipLevel) {
    return new Promise(resolve => {
        const discountRate = { gold: 0.15, silver: 0.10, bronze: 0.05 }[membershipLevel] ?? 0;
        const discountedOrders = orders.map(order => ({
            ...order,
            discount: order.total * discountRate,
            finalTotal: order.total * (1 - discountRate)
        }));
        resolve(discountedOrders);
    });
}

// Chain — each .then() can return a value OR a new Promise
fetchUser(1)
    .then(user => {
        console.log(`Processing orders for ${user.name}`);
        return fetchOrders(user.id).then(orders => ({ user, orders }));
    })
    .then(({ user, orders }) => calculateDiscount(orders, user.membershipLevel))
    .then(discountedOrders => {
        console.log("Final orders:", JSON.stringify(discountedOrders, null, 2));
    })
    .catch(err => console.error("Pipeline failed:", err.message));
```

**Promise combinators:**

```javascript
// Promise.all — run promises concurrently, wait for ALL to complete
// Fails fast if any one fails
async function loadDashboard(userId) {
    const [user, orders, notifications, preferences] = await Promise.all([
        fetchUser(userId),
        fetchOrders(userId),
        fetchNotifications(userId),
        fetchPreferences(userId)
    ]);
    return { user, orders, notifications, preferences };
}
// Total time ≈ max of individual times (parallel, not sequential)

// Promise.allSettled — like all, but NEVER fails; returns status of each
const results = await Promise.allSettled([
    fetchUser(1),
    fetchUser(-1),     // will reject
    fetchOrders(1),
]);
results.forEach(result => {
    if (result.status === "fulfilled") {
        console.log("Success:", result.value);
    } else {
        console.log("Failed:", result.reason.message);
    }
});

// Promise.race — resolves/rejects with whichever promise settles FIRST
// Useful for timeouts
function withTimeout(promise, ms) {
    const timeout = new Promise((_, reject) =>
        setTimeout(() => reject(new Error(`Timeout after ${ms}ms`)), ms)
    );
    return Promise.race([promise, timeout]);
}

try {
    const user = await withTimeout(fetchUser(1), 200);
    console.log(user);
} catch (e) {
    console.error(e.message);  // either the fetch error or timeout error
}

// Promise.any — resolves with the FIRST fulfilled promise (ignores rejections)
// Useful for trying multiple sources
const fastestServer = await Promise.any([
    fetch("https://server1.example.com/data"),
    fetch("https://server2.example.com/data"),
    fetch("https://server3.example.com/data"),
]);
```

### Async/Await — The Modern Way

`async/await` is **syntactic sugar** over Promises. It makes async code look synchronous.

```javascript
// An async function always returns a Promise
async function getUser(id) {
    return { id, name: "Alice" };  // automatically wrapped in Promise.resolve()
}

// await pauses execution of the async function until the Promise resolves
async function processUserOrder(userId, orderId) {
    try {
        // These run sequentially (each awaits the previous)
        const user = await fetchUser(userId);
        const order = await fetchOrderById(orderId);

        if (order.userId !== user.id) {
            throw new Error("Order doesn't belong to this user");
        }

        const discounted = await applyDiscount(order, user.membershipLevel);
        return discounted;

    } catch (error) {
        // Catches both synchronous throws AND rejected promises
        console.error(`Failed to process order: ${error.message}`);
        throw error;  // re-throw to let caller handle it too
    }
}

// Using it
processUserOrder(1, "o1")
    .then(result => console.log("Success:", result))
    .catch(err => console.error("Error:", err.message));

// Or with await
const result = await processUserOrder(1, "o1");
```

**Real-world example — a complete API service:**

```javascript
// File: services/product-service.js

class ProductService {
    constructor(baseUrl, authToken) {
        this.baseUrl = baseUrl;
        this.headers = {
            "Authorization": `Bearer ${authToken}`,
            "Content-Type": "application/json"
        };
    }

    async #request(method, path, body = null) {
        const url = `${this.baseUrl}${path}`;
        const options = { method, headers: this.headers };
        if (body) options.body = JSON.stringify(body);

        const response = await fetch(url, options);

        if (!response.ok) {
            const errorData = await response.json().catch(() => ({}));
            throw new Error(`API Error ${response.status}: ${errorData.message ?? response.statusText}`);
        }

        return response.json();
    }

    async getProducts(filters = {}) {
        const params = new URLSearchParams(filters).toString();
        return this.#request("GET", `/products${params ? "?" + params : ""}`);
    }

    async getProduct(id) {
        return this.#request("GET", `/products/${id}`);
    }

    async createProduct(data) {
        return this.#request("POST", "/products", data);
    }

    async updateProduct(id, updates) {
        return this.#request("PATCH", `/products/${id}`, updates);
    }

    async deleteProduct(id) {
        return this.#request("DELETE", `/products/${id}`);
    }

    // Batch operations
    async getProductsWithInventory(productIds) {
        const products = await Promise.all(
            productIds.map(id => this.getProduct(id))
        );

        const inventoryChecks = await Promise.allSettled(
            products.map(p => this.#request("GET", `/inventory/${p.id}`))
        );

        return products.map((product, i) => ({
            ...product,
            inventory: inventoryChecks[i].status === "fulfilled"
                ? inventoryChecks[i].value
                : { available: null, error: "Could not fetch inventory" }
        }));
    }
}

// Usage
async function main() {
    const service = new ProductService("https://api.shop.com", "token_abc123");

    try {
        // Get filtered products
        const laptops = await service.getProducts({ category: "laptop", maxPrice: 1000 });
        console.log(`Found ${laptops.length} laptops`);

        // Create a new product
        const newProduct = await service.createProduct({
            name: "Gaming Laptop Pro",
            price: 999.99,
            category: "laptop",
            stock: 50
        });
        console.log("Created:", newProduct);

        // Batch fetch with inventory
        const withInventory = await service.getProductsWithInventory(["p1", "p2", "p3"]);
        withInventory.forEach(p => {
            console.log(`${p.name}: ${p.inventory.available ?? "N/A"} in stock`);
        });

    } catch (error) {
        console.error("Service error:", error.message);
    }
}

main();
```

---

## Chapter 14: The Event Loop Explained

Understanding the event loop is critical for writing correct async JavaScript. Here's exactly what happens when JS code runs.

### The Stack, Queue, and Heap

JavaScript has:
- **Call Stack** — where function calls are tracked (like C's call stack)
- **Heap** — where objects are stored in memory
- **Task Queue (Macro-task queue)** — where callbacks from setTimeout, setInterval, I/O are queued
- **Microtask Queue** — where Promise callbacks (.then, .catch) and `queueMicrotask()` callbacks are queued

**The Event Loop algorithm:**
1. Execute all code in the Call Stack until it's empty
2. Drain the entire Microtask Queue (run ALL microtasks, including new ones added during this step)
3. Take ONE task from the Task Queue and run it
4. Go to step 2

```javascript
// This example demonstrates the execution order
console.log("1: Synchronous");

setTimeout(() => console.log("5: Macro-task (setTimeout)"), 0);

Promise.resolve()
    .then(() => console.log("3: Microtask 1"))
    .then(() => console.log("4: Microtask 2"));

queueMicrotask(() => console.log("3b: Microtask (queueMicrotask)"));

console.log("2: Synchronous");

// Output order:
// 1: Synchronous
// 2: Synchronous
// 3: Microtask 1
// 3b: Microtask (queueMicrotask)
// 4: Microtask 2
// 5: Macro-task (setTimeout)

// Why? Sync code runs first (1, 2), then ALL microtasks (3, 3b, 4), then macro-tasks (5)
```

### Practical Implications

```javascript
// Problem: Why does this NOT work as expected?
const results = [];
for (let i = 0; i < 3; i++) {
    setTimeout(() => results.push(i), 0);
}
// After all timeouts fire:
// results = [0, 1, 2] — correct with 'let'

// With 'var' (classic closure bug):
const results2 = [];
for (var i = 0; i < 3; i++) {
    setTimeout(() => results2.push(i), 0); // captures the SAME 'i' variable
}
// results2 = [3, 3, 3] — 'var' is function-scoped, loop incremented it to 3!

// This is why we use 'let' in for loops!
```

---

## Chapter 15: Closures and Scope

A **closure** is a function that retains access to its outer scope even after the outer function has returned. This is one of the most powerful and commonly used features in JavaScript.

### Lexical Scope

```javascript
// JavaScript uses lexical (static) scope:
// a function's scope is determined by where it's DEFINED, not where it's CALLED

const x = "global";

function outer() {
    const x = "outer";

    function inner() {
        const x = "inner";
        console.log(x);  // "inner" — nearest scope
    }

    function alsoInner() {
        console.log(x);  // "outer" — own scope has no x, goes up to outer's scope
    }

    inner();      // "inner"
    alsoInner();  // "outer"
}

outer();
console.log(x);  // "global"
```

### Closures in Practice

```javascript
// A closure is created when a function "closes over" variables from its outer scope

function makeCounter(initialValue = 0) {
    let count = initialValue;  // this variable lives in the closure

    return {
        increment() { return ++count; },
        decrement() { return --count; },
        reset() { count = initialValue; return count; },
        getCount() { return count; }
    };
}

const counter1 = makeCounter(0);
const counter2 = makeCounter(100);

console.log(counter1.increment()); // 1
console.log(counter1.increment()); // 2
console.log(counter2.increment()); // 101
// counter1 and counter2 have SEPARATE 'count' variables in their closures!
console.log(counter1.getCount());  // 2
console.log(counter2.getCount());  // 101
```

**Real-world closure example — memoization:**

```javascript
// File: utils/memoize.js
// Memoization: cache the results of expensive function calls

function memoize(fn) {
    const cache = new Map();  // This lives in the closure

    return function(...args) {
        const key = JSON.stringify(args);

        if (cache.has(key)) {
            console.log(`Cache hit for ${fn.name}(${args.join(", ")})`);
            return cache.get(key);
        }

        console.log(`Cache miss for ${fn.name}(${args.join(", ")}), computing...`);
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

// Expensive calculation example
function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

const fastFib = memoize(function fibonacci(n) {
    if (n <= 1) return n;
    return fastFib(n - 1) + fastFib(n - 2);  // uses memoized version!
});

console.time("first call");
console.log(fastFib(40));  // 102334155 — computed
console.timeEnd("first call");

console.time("second call");
console.log(fastFib(40));  // 102334155 — from cache (near instant)
console.timeEnd("second call");

// Real-world: caching API responses
function createApiCache(fetchFn, ttlMs = 60000) {
    const cache = new Map();

    return async function(key) {
        const now = Date.now();
        const cached = cache.get(key);

        if (cached && (now - cached.timestamp) < ttlMs) {
            return cached.data;  // Return from cache if not expired
        }

        const data = await fetchFn(key);
        cache.set(key, { data, timestamp: now });
        return data;
    };
}

const cachedUserFetch = createApiCache(
    async (id) => {
        // Simulate API call
        return { id, name: "Alice", loadedAt: new Date().toISOString() };
    },
    5000  // 5 second TTL
);
```

---

## Chapter 16: Higher-Order Functions and Functional Patterns

Higher-order functions (HOFs) are functions that take functions as arguments or return functions. You've already seen `map`, `filter`, `reduce`. Let's go deeper.

```javascript
// File: functional-patterns.js

// 1. COMPOSE — create a pipeline of functions (right to left)
const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);

// 2. PIPE — like compose but left to right (more readable)
const pipe = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);

// 3. CURRY — transform f(a, b, c) into f(a)(b)(c)
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn(...args);
        }
        return (...moreArgs) => curried(...args, ...moreArgs);
    };
}

// Usage example — data processing pipeline
const users = [
    { name: "alice smith", age: 30, salary: 95000, active: true },
    { name: "bob jones", age: 25, salary: 72000, active: false },
    { name: "carol white", age: 35, salary: 110000, active: true },
    { name: "dave brown", age: 28, salary: 68000, active: true },
];

// Build reusable transformation functions
const capitalize = str => str.replace(/\b\w/g, c => c.toUpperCase());
const formatCurrency = n => `$${n.toLocaleString()}`;

const transformUser = pipe(
    user => ({ ...user, name: capitalize(user.name) }),
    user => ({ ...user, salary: formatCurrency(user.salary) }),
    user => ({ ...user, ageGroup: user.age >= 30 ? "senior" : "junior" })
);

// Curried filter and map
const filterBy = curry((key, value, arr) => arr.filter(item => item[key] === value));
const mapWith = curry((fn, arr) => arr.map(fn));
const sortBy = curry((key, arr) => [...arr].sort((a, b) => a[key] > b[key] ? 1 : -1));

const processUsers = pipe(
    filterBy("active", true),
    mapWith(transformUser),
    sortBy("name")
);

const result = processUsers(users);
console.log(JSON.stringify(result, null, 2));
```

---

## Chapter 17: Iterators and Generators

### Iterators

An **iterator** is any object with a `next()` method that returns `{ value, done }`. An **iterable** is any object with a `[Symbol.iterator]()` method that returns an iterator.

```javascript
// Custom iterator — a range object like Python's range()
function createRange(start, end, step = 1) {
    return {
        [Symbol.iterator]() {  // Makes this object iterable
            let current = start;
            return {
                next() {
                    if (current < end) {
                        const value = current;
                        current += step;
                        return { value, done: false };
                    }
                    return { value: undefined, done: true };
                }
            };
        }
    };
}

const range = createRange(0, 10, 2);
for (const n of range) {
    console.log(n);  // 0, 2, 4, 6, 8
}

// Spread works too because it's iterable
console.log([...createRange(1, 6)]);  // [1, 2, 3, 4, 5]
```

### Generators

A **generator function** (`function*`) returns a generator object that implements the iterator protocol. The `yield` keyword pauses execution and sends a value.

```javascript
// Basic generator
function* counter(start = 0) {
    let n = start;
    while (true) {
        yield n++;  // pause here, return n, then resume on next()
    }
}

const gen = counter(5);
console.log(gen.next()); // { value: 5, done: false }
console.log(gen.next()); // { value: 6, done: false }
console.log(gen.next()); // { value: 7, done: false }

// Finite generator
function* fibonacci() {
    let [a, b] = [0, 1];
    while (true) {
        yield a;
        [a, b] = [b, a + b];
    }
}

function take(n, iterable) {
    const result = [];
    for (const value of iterable) {
        result.push(value);
        if (result.length >= n) break;
    }
    return result;
}

console.log(take(10, fibonacci())); // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

// Real-world: paginated API fetching
async function* fetchAllPages(baseUrl) {
    let page = 1;
    let hasMore = true;

    while (hasMore) {
        const response = await fetch(`${baseUrl}?page=${page}&limit=100`);
        const data = await response.json();

        yield data.items;  // yield each page's items

        hasMore = data.hasNextPage;
        page++;
    }
}

async function processAllUsers(apiUrl) {
    const allUsers = [];
    for await (const pageUsers of fetchAllPages(apiUrl)) {
        // for await...of works with async generators
        allUsers.push(...pageUsers);
        console.log(`Loaded ${allUsers.length} users so far...`);
    }
    return allUsers;
}
```

---

## Chapter 18: Symbols, WeakMap, WeakSet

### Symbols

Symbols are unique, immutable identifiers. They're primarily used to avoid property name collisions.

```javascript
// Every Symbol() call creates a UNIQUE symbol
const id1 = Symbol("id");
const id2 = Symbol("id");
console.log(id1 === id2);  // false — even with same description!

// Use as unique property keys (won't clash with other code's properties)
const USER_ID = Symbol("userId");
const METADATA = Symbol("metadata");

const user = {
    name: "Alice",
    [USER_ID]: "usr_abc123",   // Symbol as property key
    [METADATA]: { createdAt: new Date(), version: 2 }
};

console.log(user[USER_ID]);    // "usr_abc123"
console.log(user.name);        // "Alice"

// Symbol properties are NOT enumerated
console.log(Object.keys(user));   // ["name"] — symbol props excluded
console.log(Object.getOwnPropertySymbols(user)); // [Symbol(userId), Symbol(metadata)]
```

### WeakMap and WeakSet

These hold **weak references** — if there are no other references to a key, it can be garbage collected.

```javascript
// WeakMap — keys must be objects, values can be anything
// Use case: storing metadata about objects without preventing GC
const elementCache = new WeakMap();

function processElement(element) {
    if (elementCache.has(element)) {
        return elementCache.get(element);
    }

    const result = expensiveComputation(element);
    elementCache.set(element, result);
    return result;
}

// When 'element' is no longer referenced anywhere else,
// WeakMap automatically cleans up the entry — prevents memory leaks!

// Real use: private data for class instances (before # syntax)
const _private = new WeakMap();

class SecureConfig {
    constructor(secretKey) {
        _private.set(this, { secretKey, accessCount: 0 });
    }

    access() {
        const priv = _private.get(this);
        priv.accessCount++;
        return priv.secretKey;
    }

    getAccessCount() {
        return _private.get(this).accessCount;
    }
}

// WeakSet — stores objects weakly, useful for tracking without preventing GC
const processedRequests = new WeakSet();

function processRequest(request) {
    if (processedRequests.has(request)) {
        return "Already processed";
    }
    processedRequests.add(request);
    // ... process
    return "Processed";
}
```

---

## Chapter 19: Proxy and Reflect

`Proxy` lets you intercept and customize operations on objects (property access, assignment, function calls, etc.). It's powerful for validation, logging, and building reactive systems.

```javascript
// File: reactive-store.js

function createReactiveObject(target, onChange) {
    return new Proxy(target, {
        get(obj, prop, receiver) {
            const value = Reflect.get(obj, prop, receiver);
            // If the value is an object, make it reactive too
            if (typeof value === "object" && value !== null) {
                return createReactiveObject(value, onChange);
            }
            return value;
        },

        set(obj, prop, value, receiver) {
            const oldValue = obj[prop];
            const result = Reflect.set(obj, prop, value, receiver);
            if (result && oldValue !== value) {
                onChange({ type: "set", prop, oldValue, newValue: value, target: obj });
            }
            return result;
        },

        deleteProperty(obj, prop) {
            const oldValue = obj[prop];
            const result = Reflect.deleteProperty(obj, prop);
            if (result) {
                onChange({ type: "delete", prop, oldValue, target: obj });
            }
            return result;
        }
    });
}

// Usage — like Vue.js's reactivity system
const state = createReactiveObject(
    { user: { name: "Alice", age: 30 }, cart: [] },
    (change) => {
        console.log(`Change detected: ${change.type} "${change.prop}" from`, change.oldValue, "to", change.newValue);
    }
);

state.user.name = "Alicia";  // Change detected: set "name" from Alice to Alicia
state.user.age = 31;         // Change detected: set "age" from 30 to 31
```

---

## Chapter 20: Regular Expressions

Regular expressions in JavaScript work similarly to other languages, but with JS-specific methods.

```javascript
// File: text-processing.js

// Creating regexes
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
const phoneRegex = /^\+?[\d\s\-\(\)]{10,15}$/;
const urlRegex = /^https?:\/\/(www\.)?[-a-zA-Z0-9@:%._+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%_+.~#?&//=]*)$/;

// Flags: i=case-insensitive, g=global (find all), m=multiline, s=dotAll
const caseInsensitive = /hello/i;
const findAll = /\d+/g;

// String methods with regex
const text = "Phone: 555-1234, Alt: 555-5678";

// test() — returns boolean
console.log(emailRegex.test("user@example.com"));  // true
console.log(emailRegex.test("not-an-email"));       // false

// match() — returns array of matches
console.log(text.match(/\d+/g));  // ["555", "1234", "555", "5678"]

// matchAll() — returns iterator of all matches with groups
const dateText = "Dates: 2024-01-15 and 2024-02-20";
const dateRegex = /(\d{4})-(\d{2})-(\d{2})/g;
for (const match of dateText.matchAll(dateRegex)) {
    console.log(`Full: ${match[0]}, Year: ${match[1]}, Month: ${match[2]}, Day: ${match[3]}`);
}

// replace() / replaceAll()
const masked = "Card: 4111-1111-1111-1111".replace(/\d{4}-\d{4}-\d{4}/, "****-****-****");
// "Card: ****-****-****-1111"

// Named capture groups (very useful for complex patterns)
const logLine = "2024-01-15T10:30:45Z ERROR [auth-service] Login failed for user@example.com";
const logRegex = /(?<timestamp>\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z) (?<level>\w+) \[(?<service>[^\]]+)\] (?<message>.+)/;
const logMatch = logLine.match(logRegex);
if (logMatch?.groups) {
    const { timestamp, level, service, message } = logMatch.groups;
    console.log({ timestamp, level, service, message });
}

// Real-world: Input sanitization and parsing
function parseCSVLine(line) {
    const fields = [];
    const regex = /("(?:[^"]*(?:""[^"]*)*)")|([^,]+)|(?<=,|^)(?=,|$)/g;

    // Simpler approach for basic CSV
    return line.split(",").map(field => {
        field = field.trim();
        if (field.startsWith('"') && field.endsWith('"')) {
            return field.slice(1, -1).replace(/""/g, '"');
        }
        return field;
    });
}

function extractEmails(text) {
    const emailRegex = /\b[A-Za-z0-9._%+\-]+@[A-Za-z0-9.\-]+\.[A-Z|a-z]{2,}\b/g;
    return [...new Set(text.match(emailRegex) ?? [])];
}

const document = `
    Contact alice@company.com for billing.
    For support, email support@company.com or help@company.com.
    Don't contact alice@company.com twice.
`;

console.log(extractEmails(document));
// ["alice@company.com", "support@company.com", "help@company.com"]
```

---

# PART 3: TYPESCRIPT

---

## Chapter 21: TypeScript Setup and Configuration

TypeScript is a **typed superset of JavaScript** developed by Microsoft. Every valid JS file is valid TypeScript. TypeScript adds:
- Static type annotations
- Type inference
- Interfaces and type aliases
- Generics
- Enums
- Decorators
- Better IDE support

TypeScript compiles to JavaScript — the browser/Node.js never sees TS directly.

### Setup

```bash
# Install TypeScript
npm install -g typescript ts-node

# Initialize a TypeScript project
mkdir my-ts-project
cd my-ts-project
npm init -y
npm install typescript ts-node @types/node --save-dev

# Initialize TypeScript config
npx tsc --init
```

This creates `tsconfig.json`. Here's a practical configuration:

```json
{
  "compilerOptions": {
    "target": "ES2022",           // compile to which JS version
    "module": "commonjs",         // module system
    "lib": ["ES2022"],            // which built-in APIs to include
    "outDir": "./dist",           // output directory
    "rootDir": "./src",           // source directory
    "strict": true,               // enable ALL strict checks (recommended!)
    "esModuleInterop": true,      // better CommonJS/ES module interop
    "skipLibCheck": true,         // skip type checking of .d.ts files
    "forceConsistentCasingInFileNames": true,
    "noUnusedLocals": true,       // error on unused variables
    "noUnusedParameters": true,   // error on unused function parameters
    "noImplicitReturns": true,    // error if not all paths return a value
    "noFallthroughCasesInSwitch": true,  // error on switch fallthrough
    "resolveJsonModule": true,    // allow importing .json files
    "declaration": true,          // generate .d.ts type declaration files
    "sourceMap": true             // generate source maps for debugging
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

```bash
# Run TypeScript files directly (development)
ts-node src/index.ts

# Compile to JavaScript (production)
npx tsc

# Watch mode (auto-recompile on change)
npx tsc --watch
```

---

## Chapter 22: Basic Types and Type Annotations

```typescript
// File: src/01-basic-types.ts

// Type annotations use : Type syntax (after variable name, like Rust/Swift)
// TypeScript can INFER types — you don't always need to annotate

// Primitives
let age: number = 25;
let name: string = "Alice";
let isActive: boolean = true;

// TypeScript infers these automatically:
let inferredAge = 25;           // TypeScript knows this is number
let inferredName = "Alice";     // TypeScript knows this is string
// inferredAge = "hello";       // Error: Type 'string' is not assignable to type 'number'

// Arrays — two equivalent syntaxes
let numbers: number[] = [1, 2, 3];
let strings: Array<string> = ["a", "b", "c"];
let matrix: number[][] = [[1, 2], [3, 4]];

// Tuple — fixed-length array with specific types at each position
let point: [number, number] = [10, 20];
let entry: [string, number, boolean] = ["Alice", 30, true];

// Named tuple (more readable)
type RGB = [red: number, green: number, blue: number];
const color: RGB = [255, 128, 0];

// any — disables type checking (avoid! use as last resort)
let anything: any = 42;
anything = "now a string";  // no error
anything.nonexistent.method();  // no error — but will crash at runtime!

// unknown — safer version of any (must check type before using)
let userInput: unknown = getUserInput();
if (typeof userInput === "string") {
    console.log(userInput.toUpperCase());  // OK — we checked the type
}
// console.log(userInput.toUpperCase());  // Error — could be anything!

// never — represents impossible values (function that always throws, infinite loop)
function throwError(message: string): never {
    throw new Error(message);
    // nothing after this is reachable
}

function exhaustiveCheck(value: never): never {
    throw new Error(`Unhandled case: ${value}`);
}

// void — function that returns nothing (like C's void)
function logMessage(message: string): void {
    console.log(message);
    // no return statement
}

// null and undefined
let maybeNull: string | null = null;
maybeNull = "hello";        // OK
// maybeNull = undefined;   // Error with strict null checks

// With strict mode, null and undefined are NOT assignable to other types
// let name: string = null;  // Error in strict mode!
let optionalName: string | null | undefined = undefined;

// Type assertions — you know more than TypeScript
const input = document.getElementById("username") as HTMLInputElement;
// or using angle-bracket syntax (not allowed in .tsx files)
const input2 = <HTMLInputElement>document.getElementById("username");
```

### Function Types

```typescript
// Parameter and return type annotations
function divide(a: number, b: number): number {
    if (b === 0) throw new Error("Division by zero");
    return a / b;
}

// Arrow function with types
const multiply = (a: number, b: number): number => a * b;

// Optional parameters (must come after required params)
function greet(name: string, greeting?: string): string {
    return `${greeting ?? "Hello"}, ${name}!`;
}

// Default parameters
function createUser(name: string, role: string = "viewer"): { name: string; role: string } {
    return { name, role };
}

// Rest parameters
function sum(...numbers: number[]): number {
    return numbers.reduce((a, b) => a + b, 0);
}

// Function type signature
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;
const subtract: MathOperation = (a, b) => a - b;

// Overloaded function signatures
function formatDate(date: Date): string;
function formatDate(timestamp: number): string;
function formatDate(dateOrTimestamp: Date | number): string {
    const date = typeof dateOrTimestamp === "number"
        ? new Date(dateOrTimestamp)
        : dateOrTimestamp;
    return date.toISOString().split("T")[0];
}

console.log(formatDate(new Date()));       // "2024-01-15"
console.log(formatDate(1705276800000));    // "2024-01-15"
```

---

## Chapter 23: Interfaces and Type Aliases

Both `interface` and `type` define custom types, but they have important differences.

```typescript
// File: src/02-interfaces-types.ts

// TYPE ALIAS — can represent ANY type
type UserId = string;
type Timestamp = number;
type Status = "active" | "inactive" | "suspended";  // union of literals

type Point = {
    x: number;
    y: number;
};

// INTERFACE — specifically for object shapes
interface User {
    id: UserId;
    name: string;
    email: string;
    status: Status;
    createdAt: Timestamp;
    address?: {           // optional property (?)
        street: string;
        city: string;
        country: string;
    };
    readonly apiKey: string;  // readonly — cannot be modified after creation
}

// Interfaces can be extended
interface AdminUser extends User {
    permissions: string[];
    lastLogin: Timestamp;
}

// Interfaces can be merged (declaration merging) — types cannot
interface Window {
    myCustomProperty: string;  // adds to existing Window interface
}

// Types are better for:
// 1. Union types
type StringOrNumber = string | number;
type ID = string | number;

// 2. Intersection types (combine multiple types)
type Employee = User & {
    employeeId: string;
    department: string;
    salary: number;
};

// 3. Tuple types
type Coordinate = [number, number, number];

// 4. Mapped types (covered in Ch 25)

// Interfaces are better for:
// 1. Object shapes that might be extended
// 2. When you want declaration merging
// 3. Class implementation

// Implementing an interface in a class
interface Serializable {
    toJSON(): Record<string, unknown>;
    fromJSON(data: Record<string, unknown>): void;
}

interface Validatable {
    validate(): ValidationResult;
}

interface ValidationResult {
    isValid: boolean;
    errors: string[];
}

class Product implements Serializable, Validatable {
    constructor(
        public id: string,
        public name: string,
        public price: number,
        public stock: number
    ) {}

    validate(): ValidationResult {
        const errors: string[] = [];

        if (!this.name || this.name.trim().length < 2) {
            errors.push("Name must be at least 2 characters");
        }
        if (this.price < 0) {
            errors.push("Price cannot be negative");
        }
        if (!Number.isInteger(this.stock) || this.stock < 0) {
            errors.push("Stock must be a non-negative integer");
        }

        return { isValid: errors.length === 0, errors };
    }

    toJSON(): Record<string, unknown> {
        return { id: this.id, name: this.name, price: this.price, stock: this.stock };
    }

    fromJSON(data: Record<string, unknown>): void {
        this.name = data.name as string;
        this.price = data.price as number;
        this.stock = data.stock as number;
    }
}

// Function interfaces (callable types)
interface Transformer<T, U> {
    (input: T): U;
}

const numberToString: Transformer<number, string> = n => n.toString();
```

---

## Chapter 24: Generics

Generics allow you to write reusable, type-safe code that works with multiple types. Like C++ templates but more ergonomic.

```typescript
// File: src/03-generics.ts

// WITHOUT generics — not type-safe
function firstItemAny(arr: any[]): any {
    return arr[0];
}
const item = firstItemAny([1, 2, 3]);
// TypeScript doesn't know this is a number!

// WITH generics — type-safe
function firstItem<T>(arr: T[]): T | undefined {
    return arr[0];
}
const num = firstItem([1, 2, 3]);         // TypeScript infers: number | undefined
const str = firstItem(["a", "b", "c"]);  // TypeScript infers: string | undefined
const none = firstItem([]);              // undefined

// Generic with multiple type parameters
function zip<A, B>(arrA: A[], arrB: B[]): [A, B][] {
    const length = Math.min(arrA.length, arrB.length);
    return Array.from({ length }, (_, i) => [arrA[i], arrB[i]]);
}

const zipped = zip([1, 2, 3], ["a", "b", "c"]);
// Type: [number, string][]
// Value: [[1, "a"], [2, "b"], [3, "c"]]

// Generic constraints — T must have certain properties
interface HasId {
    id: string | number;
}

function findById<T extends HasId>(items: T[], id: string | number): T | undefined {
    return items.find(item => item.id === id);
}

const users = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" }
];
const alice = findById(users, 1);  // TypeScript knows: { id: number, name: string } | undefined

// Generic classes
class TypedStack<T> {
    private items: T[] = [];

    push(item: T): void {
        this.items.push(item);
    }

    pop(): T | undefined {
        return this.items.pop();
    }

    peek(): T | undefined {
        return this.items[this.items.length - 1];
    }

    get size(): number {
        return this.items.length;
    }

    isEmpty(): boolean {
        return this.items.length === 0;
    }

    toArray(): T[] {
        return [...this.items];
    }
}

const numberStack = new TypedStack<number>();
numberStack.push(1);
numberStack.push(2);
// numberStack.push("hello");  // Error! string is not assignable to number

const stringStack = new TypedStack<string>();
stringStack.push("hello");
stringStack.push("world");

// Generic with default type
class EventEmitter<Events extends Record<string, unknown[]> = Record<string, unknown[]>> {
    private listeners = new Map<keyof Events, Function[]>();

    on<E extends keyof Events>(event: E, listener: (...args: Events[E]) => void): void {
        const existing = this.listeners.get(event) ?? [];
        this.listeners.set(event, [...existing, listener]);
    }

    emit<E extends keyof Events>(event: E, ...args: Events[E]): void {
        const eventListeners = this.listeners.get(event) ?? [];
        eventListeners.forEach(listener => listener(...args));
    }

    off<E extends keyof Events>(event: E, listener: Function): void {
        const existing = this.listeners.get(event) ?? [];
        this.listeners.set(event, existing.filter(l => l !== listener));
    }
}

// Define event types
interface AppEvents {
    login: [userId: string, timestamp: number];
    logout: [userId: string];
    error: [error: Error, context: string];
    dataUpdate: [entityType: string, entityId: string, data: unknown];
}

const emitter = new EventEmitter<AppEvents>();

emitter.on("login", (userId, timestamp) => {
    // TypeScript knows: userId is string, timestamp is number
    console.log(`User ${userId} logged in at ${new Date(timestamp)}`);
});

emitter.emit("login", "user_123", Date.now());
// emitter.emit("login", 123, Date.now());  // Error! first arg should be string
```

**Real-world example — a generic repository pattern:**

```typescript
// File: src/repository.ts

interface Entity {
    id: string;
    createdAt: Date;
    updatedAt: Date;
}

interface Repository<T extends Entity> {
    findById(id: string): Promise<T | null>;
    findAll(filter?: Partial<T>): Promise<T[]>;
    create(data: Omit<T, "id" | "createdAt" | "updatedAt">): Promise<T>;
    update(id: string, data: Partial<Omit<T, "id" | "createdAt">>): Promise<T | null>;
    delete(id: string): Promise<boolean>;
    count(filter?: Partial<T>): Promise<number>;
}

// In-memory implementation for testing
class InMemoryRepository<T extends Entity> implements Repository<T> {
    protected items = new Map<string, T>();

    async findById(id: string): Promise<T | null> {
        return this.items.get(id) ?? null;
    }

    async findAll(filter?: Partial<T>): Promise<T[]> {
        const all = [...this.items.values()];
        if (!filter) return all;

        return all.filter(item =>
            Object.entries(filter).every(([key, value]) =>
                item[key as keyof T] === value
            )
        );
    }

    async create(data: Omit<T, "id" | "createdAt" | "updatedAt">): Promise<T> {
        const now = new Date();
        const item = {
            ...data,
            id: `${Date.now()}_${Math.random().toString(36).slice(2)}`,
            createdAt: now,
            updatedAt: now,
        } as T;

        this.items.set(item.id, item);
        return item;
    }

    async update(id: string, data: Partial<Omit<T, "id" | "createdAt">>): Promise<T | null> {
        const existing = this.items.get(id);
        if (!existing) return null;

        const updated = { ...existing, ...data, updatedAt: new Date() };
        this.items.set(id, updated);
        return updated;
    }

    async delete(id: string): Promise<boolean> {
        return this.items.delete(id);
    }

    async count(filter?: Partial<T>): Promise<number> {
        return (await this.findAll(filter)).length;
    }
}

// Define specific entities
interface UserEntity extends Entity {
    name: string;
    email: string;
    role: "admin" | "user" | "guest";
    isActive: boolean;
}

interface ProductEntity extends Entity {
    name: string;
    price: number;
    category: string;
    stock: number;
}

// Specific repositories extending the generic base
class UserRepository extends InMemoryRepository<UserEntity> {
    async findByEmail(email: string): Promise<UserEntity | null> {
        for (const user of this.items.values()) {
            if (user.email === email) return user;
        }
        return null;
    }

    async findActiveUsers(): Promise<UserEntity[]> {
        return this.findAll({ isActive: true } as Partial<UserEntity>);
    }
}

class ProductRepository extends InMemoryRepository<ProductEntity> {
    async findByCategory(category: string): Promise<ProductEntity[]> {
        return this.findAll({ category } as Partial<ProductEntity>);
    }

    async findLowStock(threshold: number): Promise<ProductEntity[]> {
        const all = await this.findAll();
        return all.filter(p => p.stock < threshold);
    }
}

// Usage
async function demoRepository() {
    const userRepo = new UserRepository();
    const productRepo = new ProductRepository();

    const alice = await userRepo.create({
        name: "Alice",
        email: "alice@example.com",
        role: "admin",
        isActive: true
    });
    console.log("Created user:", alice);

    const found = await userRepo.findByEmail("alice@example.com");
    console.log("Found by email:", found?.name);

    await userRepo.update(alice.id, { role: "user" });
    const updated = await userRepo.findById(alice.id);
    console.log("Updated role:", updated?.role);

    const laptop = await productRepo.create({
        name: "Laptop",
        price: 999,
        category: "electronics",
        stock: 5
    });

    const lowStock = await productRepo.findLowStock(10);
    console.log("Low stock items:", lowStock.map(p => p.name));
}

demoRepository();
```

---

## Chapter 25: Advanced Types

```typescript
// File: src/04-advanced-types.ts

// ============================================
// 1. UNION TYPES — A OR B
// ============================================

type StringOrNumber = string | number;
type Status = "pending" | "processing" | "shipped" | "delivered" | "cancelled";

// Discriminated unions — a union where each type has a unique literal property
// This is one of the most important TypeScript patterns
type Shape =
    | { kind: "circle"; radius: number }
    | { kind: "rectangle"; width: number; height: number }
    | { kind: "triangle"; base: number; height: number };

function calculateArea(shape: Shape): number {
    switch (shape.kind) {  // TypeScript narrows the type in each case
        case "circle":
            return Math.PI * shape.radius ** 2;  // TypeScript knows: shape.radius exists
        case "rectangle":
            return shape.width * shape.height;    // TypeScript knows: shape.width, shape.height
        case "triangle":
            return (shape.base * shape.height) / 2;
        default:
            // If you add a new shape and forget to handle it, TypeScript will error here
            const _exhaustive: never = shape;
            throw new Error(`Unhandled shape: ${_exhaustive}`);
    }
}

const circle: Shape = { kind: "circle", radius: 5 };
console.log(calculateArea(circle));  // 78.54...

// ============================================
// 2. INTERSECTION TYPES — A AND B
// ============================================

type Timestamped = {
    createdAt: Date;
    updatedAt: Date;
};

type SoftDeletable = {
    deletedAt: Date | null;
    isDeleted: boolean;
};

type BaseRecord = {
    id: string;
};

// Product has ALL properties from all three types
type FullProduct = BaseRecord & Timestamped & SoftDeletable & {
    name: string;
    price: number;
};

// ============================================
// 3. LITERAL TYPES
// ============================================

type Direction = "north" | "south" | "east" | "west";
type DiceValue = 1 | 2 | 3 | 4 | 5 | 6;
type PixelSize = `${number}px`;  // template literal type!

const size: PixelSize = "16px";  // OK
// const bad: PixelSize = "16em"; // Error!

// ============================================
// 4. UTILITY TYPES — TypeScript's built-in type helpers
// ============================================

interface UserProfile {
    id: string;
    name: string;
    email: string;
    age: number;
    bio: string;
    avatar: string;
}

// Partial<T> — all properties become optional
type PartialUser = Partial<UserProfile>;
// { id?: string; name?: string; email?: string; ... }

// Required<T> — all optional properties become required
interface Config {
    host?: string;
    port?: number;
}
type RequiredConfig = Required<Config>;
// { host: string; port: number }

// Readonly<T> — all properties become readonly
type ReadonlyUser = Readonly<UserProfile>;
// Can't modify any property

// Pick<T, K> — select specific properties
type UserSummary = Pick<UserProfile, "id" | "name" | "avatar">;
// { id: string; name: string; avatar: string }

// Omit<T, K> — exclude specific properties
type UserWithoutId = Omit<UserProfile, "id">;
// { name: string; email: string; age: number; bio: string; avatar: string }

// Record<K, V> — create an object type with specific key and value types
type UserMap = Record<string, UserProfile>;
type StatusCounts = Record<Status, number>;

// ReturnType<T> — extract return type of a function
function getUser(): { id: string; name: string } {
    return { id: "1", name: "Alice" };
}
type GetUserReturn = ReturnType<typeof getUser>;
// { id: string; name: string }

// Parameters<T> — extract parameter types of a function
type GetUserParams = Parameters<typeof getUser>;
// [] (no params)

// Exclude<T, U> — remove types from union
type NumberOrString = string | number | boolean;
type OnlyStringOrNumber = Exclude<NumberOrString, boolean>;
// string | number

// Extract<T, U> — keep only types in union that match
type OnlyStrings = Extract<NumberOrString, string>;
// string

// NonNullable<T> — remove null and undefined
type MaybeString = string | null | undefined;
type DefinitelyString = NonNullable<MaybeString>;
// string

// ============================================
// 5. MAPPED TYPES
// ============================================

// Create a new type by transforming each property of an existing type
type Optional<T> = {
    [K in keyof T]?: T[K];
};

type Mutable<T> = {
    -readonly [K in keyof T]: T[K];  // -readonly removes readonly modifier
};

type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

// Get only the function-valued keys of an object
type FunctionKeys<T> = {
    [K in keyof T]: T[K] extends Function ? K : never;
}[keyof T];

interface UserService {
    id: string;
    name: string;
    getUser: (id: string) => Promise<UserProfile>;
    updateUser: (id: string, data: Partial<UserProfile>) => Promise<UserProfile>;
    deleteUser: (id: string) => Promise<void>;
}

type ServiceMethods = FunctionKeys<UserService>;
// "getUser" | "updateUser" | "deleteUser"

// ============================================
// 6. CONDITIONAL TYPES
// ============================================

// T extends U ? TrueType : FalseType
type IsArray<T> = T extends any[] ? "yes" : "no";
type Test1 = IsArray<number[]>;  // "yes"
type Test2 = IsArray<number>;    // "no"

// Unwrap an array type
type ArrayElement<T> = T extends (infer U)[] ? U : T;
type NumElement = ArrayElement<number[]>;  // number
type StrElement = ArrayElement<string>;    // string (not an array, returns itself)

// Deep partial
type DeepPartial<T> = {
    [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

interface DeepConfig {
    server: {
        host: string;
        port: number;
        ssl: {
            enabled: boolean;
            cert: string;
        };
    };
    database: {
        host: string;
        name: string;
    };
}

type PartialDeepConfig = DeepPartial<DeepConfig>;
// All nested properties are optional too
const config: PartialDeepConfig = {
    server: { ssl: { enabled: true } }  // Only providing partial config
};
```

---

## Chapter 26: Enums

```typescript
// File: src/05-enums.ts

// Numeric enum (default — values auto-increment from 0)
enum Direction {
    North = 0,
    South = 1,
    East = 2,
    West = 3
}
// Or just:
enum Direction2 {
    North,   // 0
    South,   // 1
    East,    // 2
    West     // 3
}

console.log(Direction.North);   // 0
console.log(Direction[0]);      // "North" — reverse mapping!

// String enum (more debuggable, recommended over numeric)
enum UserRole {
    Admin = "ADMIN",
    Editor = "EDITOR",
    Viewer = "VIEWER",
    Guest = "GUEST"
}

const role: UserRole = UserRole.Admin;
console.log(role);  // "ADMIN"

// Const enum — fully erased at compile time (inline values)
// More efficient but can't use reverse mapping
const enum HttpStatus {
    OK = 200,
    Created = 201,
    BadRequest = 400,
    Unauthorized = 401,
    NotFound = 404,
    InternalServerError = 500
}

function handleResponse(status: HttpStatus): string {
    switch (status) {
        case HttpStatus.OK: return "Success";
        case HttpStatus.NotFound: return "Resource not found";
        case HttpStatus.Unauthorized: return "Please log in";
        default: return `Unexpected status: ${status}`;
    }
}

// Real-world: Order status management
enum OrderStatus {
    Pending = "PENDING",
    PaymentProcessing = "PAYMENT_PROCESSING",
    PaymentFailed = "PAYMENT_FAILED",
    Confirmed = "CONFIRMED",
    Preparing = "PREPARING",
    ReadyForShipment = "READY_FOR_SHIPMENT",
    Shipped = "SHIPPED",
    Delivered = "DELIVERED",
    Cancelled = "CANCELLED",
    Refunded = "REFUNDED"
}

const VALID_TRANSITIONS: Record<OrderStatus, OrderStatus[]> = {
    [OrderStatus.Pending]: [OrderStatus.PaymentProcessing, OrderStatus.Cancelled],
    [OrderStatus.PaymentProcessing]: [OrderStatus.PaymentFailed, OrderStatus.Confirmed],
    [OrderStatus.PaymentFailed]: [OrderStatus.Pending, OrderStatus.Cancelled],
    [OrderStatus.Confirmed]: [OrderStatus.Preparing, OrderStatus.Cancelled],
    [OrderStatus.Preparing]: [OrderStatus.ReadyForShipment],
    [OrderStatus.ReadyForShipment]: [OrderStatus.Shipped],
    [OrderStatus.Shipped]: [OrderStatus.Delivered],
    [OrderStatus.Delivered]: [OrderStatus.Refunded],
    [OrderStatus.Cancelled]: [],
    [OrderStatus.Refunded]: [],
};

function transitionOrder(currentStatus: OrderStatus, newStatus: OrderStatus): OrderStatus {
    const validNext = VALID_TRANSITIONS[currentStatus];
    if (!validNext.includes(newStatus)) {
        throw new Error(`Invalid transition from ${currentStatus} to ${newStatus}`);
    }
    return newStatus;
}

let orderStatus = OrderStatus.Pending;
orderStatus = transitionOrder(orderStatus, OrderStatus.PaymentProcessing);
orderStatus = transitionOrder(orderStatus, OrderStatus.Confirmed);
console.log(orderStatus);  // "CONFIRMED"

try {
    transitionOrder(orderStatus, OrderStatus.Shipped);  // Throws!
} catch (e) {
    console.error((e as Error).message);
    // Invalid transition from CONFIRMED to SHIPPED
}
```

---

## Chapter 27: Classes in TypeScript

TypeScript adds access modifiers, abstract classes, decorators, and more to JavaScript classes.

```typescript
// File: src/06-ts-classes.ts

// Access modifiers
class BankAccount {
    public readonly accountNumber: string;  // public (default), readonly
    private balance: number;                // only accessible within class
    protected owner: string;               // accessible in class AND subclasses

    // Shorthand: declare and initialize in constructor params
    constructor(
        owner: string,
        initialBalance: number = 0,
        private readonly currency: string = "USD"  // private shorthand
    ) {
        this.accountNumber = `ACC_${Date.now()}_${Math.random().toString(36).slice(2)}`;
        this.owner = owner;
        this.balance = initialBalance;
    }

    deposit(amount: number): void {
        if (amount <= 0) throw new Error("Deposit amount must be positive");
        this.balance += amount;
    }

    withdraw(amount: number): void {
        if (amount <= 0) throw new Error("Withdrawal amount must be positive");
        if (amount > this.balance) throw new Error("Insufficient funds");
        this.balance -= amount;
    }

    get currentBalance(): number {
        return this.balance;
    }

    getStatement(): string {
        return `Account ${this.accountNumber}: ${this.balance} ${this.currency}`;
    }
}

// Abstract classes — can't be instantiated, must be subclassed
abstract class Animal {
    constructor(protected name: string, protected age: number) {}

    // Abstract method — subclasses MUST implement this
    abstract makeSound(): string;

    // Concrete method — inherited by subclasses
    describe(): string {
        return `${this.name} is ${this.age} years old`;
    }
}

class Dog extends Animal {
    constructor(name: string, age: number, private breed: string) {
        super(name, age);
    }

    makeSound(): string {  // Must implement abstract method
        return "Woof!";
    }

    fetch(item: string): string {
        return `${this.name} fetches the ${item}!`;
    }
}

class Cat extends Animal {
    makeSound(): string {
        return "Meow!";
    }
}

// const animal = new Animal("x", 1);  // Error: Cannot instantiate abstract class
const dog = new Dog("Rex", 3, "Labrador");
const cat = new Cat("Whiskers", 5);

console.log(dog.makeSound());   // Woof!
console.log(cat.describe());    // Whiskers is 5 years old

// Static members
class IdGenerator {
    private static instance: IdGenerator;
    private counter = 0;

    private constructor() {}  // private — prevents direct instantiation (Singleton)

    static getInstance(): IdGenerator {
        if (!IdGenerator.instance) {
            IdGenerator.instance = new IdGenerator();
        }
        return IdGenerator.instance;
    }

    generate(prefix: string = "id"): string {
        return `${prefix}_${++this.counter}_${Date.now()}`;
    }
}

const gen1 = IdGenerator.getInstance();
const gen2 = IdGenerator.getInstance();
console.log(gen1 === gen2);  // true — same instance (Singleton)
console.log(gen1.generate("user")); // user_1_...
console.log(gen1.generate("order")); // order_2_...
```

---

## Chapter 28: Modules and Namespaces in TypeScript

```typescript
// TypeScript adds `import type` — import only the type, not the runtime value
// Useful for type-only imports (ensures no runtime cost)

// File: types/models.ts
export interface UserProfile {
    id: string;
    name: string;
    email: string;
}

export type ApiResponse<T> = {
    data: T;
    status: "success" | "error";
    message?: string;
};

// File: services/user-service.ts
import type { UserProfile, ApiResponse } from "../types/models";  // type-only import

async function getUser(id: string): Promise<ApiResponse<UserProfile>> {
    // fetch...
    return {
        data: { id, name: "Alice", email: "alice@example.com" },
        status: "success"
    };
}

// Module augmentation — add types to existing modules
declare module "express" {
    interface Request {
        user?: UserProfile;
        requestId?: string;
    }
}
```

---

## Chapter 29: Decorators

Decorators are a TypeScript feature (also a JavaScript proposal) for adding metadata and behavior to classes, methods, and properties.

```typescript
// tsconfig.json: "experimentalDecorators": true

// File: src/07-decorators.ts

// METHOD DECORATOR
function log(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    const originalMethod = descriptor.value;

    descriptor.value = async function(...args: any[]) {
        const start = Date.now();
        console.log(`[${propertyKey}] Called with:`, args);

        try {
            const result = await originalMethod.apply(this, args);
            console.log(`[${propertyKey}] Completed in ${Date.now() - start}ms`);
            return result;
        } catch (error) {
            console.error(`[${propertyKey}] Failed after ${Date.now() - start}ms:`, error);
            throw error;
        }
    };

    return descriptor;
}

// PROPERTY DECORATOR
function validate(validator: (value: any) => boolean, errorMessage: string) {
    return function(target: any, propertyKey: string) {
        let value: any;
        Object.defineProperty(target, propertyKey, {
            get() { return value; },
            set(newValue: any) {
                if (!validator(newValue)) {
                    throw new Error(`Validation failed for ${propertyKey}: ${errorMessage}`);
                }
                value = newValue;
            }
        });
    };
}

// CLASS DECORATOR
function singleton<T extends { new(...args: any[]): {} }>(constructor: T) {
    let instance: T;
    return class extends constructor {
        constructor(...args: any[]) {
            if (instance) return instance;
            super(...args);
            instance = this as any;
        }
    };
}

// PARAMETER DECORATOR
function required(target: any, methodName: string, parameterIndex: number) {
    const existingRequired: number[] = Reflect.getOwnMetadata("required", target, methodName) ?? [];
    existingRequired.push(parameterIndex);
    Reflect.defineMetadata("required", existingRequired, target, methodName);
}

// Using decorators
class UserService {
    @log
    async getUser(id: string) {
        // Simulate DB call
        await new Promise(r => setTimeout(r, 100));
        return { id, name: "Alice", email: "alice@example.com" };
    }

    @log
    async createUser(name: string, email: string) {
        await new Promise(r => setTimeout(r, 200));
        return { id: Date.now().toString(), name, email };
    }
}

@singleton
class AppConfig {
    private config: Record<string, unknown> = {};

    set(key: string, value: unknown): void {
        this.config[key] = value;
    }

    get(key: string): unknown {
        return this.config[key];
    }
}

// Usage
const service = new UserService();
service.getUser("123");   // Logs: [getUser] Called with: ["123"]
                          //       [getUser] Completed in 102ms

const config1 = new AppConfig();
const config2 = new AppConfig();
console.log(config1 === config2);  // true — singleton
```

---

## Chapter 30: TypeScript with Real-World Patterns

Let's put everything together in a realistic application pattern.

```typescript
// File: src/complete-example/index.ts
// A type-safe, modular REST API service layer

// ==================== TYPES ====================
type HttpMethod = "GET" | "POST" | "PUT" | "PATCH" | "DELETE";

interface RequestConfig<TBody = unknown> {
    url: string;
    method?: HttpMethod;
    headers?: Record<string, string>;
    body?: TBody;
    timeout?: number;
    retries?: number;
}

interface ApiResponse<TData> {
    data: TData;
    status: number;
    headers: Record<string, string>;
}

// ==================== ERRORS ====================
class ApiError extends Error {
    constructor(
        message: string,
        public readonly statusCode: number,
        public readonly response?: unknown
    ) {
        super(message);
        this.name = "ApiError";
    }
}

// ==================== HTTP CLIENT ====================
class HttpClient {
    private readonly defaultHeaders: Record<string, string>;

    constructor(
        private readonly baseUrl: string,
        private readonly defaultTimeout: number = 10000
    ) {
        this.defaultHeaders = {
            "Content-Type": "application/json",
            "Accept": "application/json"
        };
    }

    setAuthToken(token: string): void {
        this.defaultHeaders["Authorization"] = `Bearer ${token}`;
    }

    async request<TResponse, TBody = unknown>(
        config: RequestConfig<TBody>
    ): Promise<ApiResponse<TResponse>> {
        const {
            url,
            method = "GET",
            headers = {},
            body,
            timeout = this.defaultTimeout,
            retries = 0
        } = config;

        const fullUrl = `${this.baseUrl}${url}`;
        const controller = new AbortController();
        const timeoutId = setTimeout(() => controller.abort(), timeout);

        let lastError: Error | null = null;

        for (let attempt = 0; attempt <= retries; attempt++) {
            try {
                const response = await fetch(fullUrl, {
                    method,
                    headers: { ...this.defaultHeaders, ...headers },
                    body: body ? JSON.stringify(body) : undefined,
                    signal: controller.signal
                });

                clearTimeout(timeoutId);

                const responseHeaders: Record<string, string> = {};
                response.headers.forEach((value, key) => {
                    responseHeaders[key] = value;
                });

                if (!response.ok) {
                    const errorBody = await response.json().catch(() => null);
                    throw new ApiError(
                        `HTTP ${response.status}: ${response.statusText}`,
                        response.status,
                        errorBody
                    );
                }

                const data: TResponse = await response.json();
                return { data, status: response.status, headers: responseHeaders };

            } catch (error) {
                lastError = error as Error;

                if (error instanceof ApiError && error.statusCode < 500) {
                    throw error;  // Don't retry client errors
                }

                if (attempt < retries) {
                    const delay = Math.min(1000 * 2 ** attempt, 10000);  // exponential backoff
                    await new Promise(resolve => setTimeout(resolve, delay));
                }
            }
        }

        throw lastError!;
    }

    get<TResponse>(url: string, config?: Omit<RequestConfig, "url" | "method" | "body">) {
        return this.request<TResponse>({ url, method: "GET", ...config });
    }

    post<TResponse, TBody = unknown>(url: string, body: TBody, config?: Omit<RequestConfig, "url" | "method" | "body">) {
        return this.request<TResponse, TBody>({ url, method: "POST", body, ...config });
    }

    put<TResponse, TBody = unknown>(url: string, body: TBody, config?: Omit<RequestConfig, "url" | "method" | "body">) {
        return this.request<TResponse, TBody>({ url, method: "PUT", body, ...config });
    }

    patch<TResponse, TBody = unknown>(url: string, body: TBody, config?: Omit<RequestConfig, "url" | "method" | "body">) {
        return this.request<TResponse, TBody>({ url, method: "PATCH", body, ...config });
    }

    delete<TResponse>(url: string, config?: Omit<RequestConfig, "url" | "method" | "body">) {
        return this.request<TResponse>({ url, method: "DELETE", ...config });
    }
}

// ==================== DOMAIN TYPES ====================
interface User {
    id: string;
    name: string;
    email: string;
    role: "admin" | "editor" | "viewer";
    isActive: boolean;
    createdAt: string;
}

interface PaginatedResponse<T> {
    items: T[];
    total: number;
    page: number;
    pageSize: number;
    hasNextPage: boolean;
}

interface CreateUserDto {
    name: string;
    email: string;
    role?: User["role"];
}

interface UpdateUserDto {
    name?: string;
    email?: string;
    role?: User["role"];
    isActive?: boolean;
}

// ==================== USER SERVICE ====================
class UserService {
    constructor(private readonly client: HttpClient) {}

    async getUsers(params?: {
        page?: number;
        pageSize?: number;
        search?: string;
        role?: User["role"];
    }): Promise<PaginatedResponse<User>> {
        const queryString = params
            ? "?" + new URLSearchParams(
                Object.fromEntries(
                    Object.entries(params)
                        .filter(([, v]) => v !== undefined)
                        .map(([k, v]) => [k, String(v)])
                )
            )
            : "";

        const response = await this.client.get<PaginatedResponse<User>>(
            `/users${queryString}`,
            { retries: 2 }
        );
        return response.data;
    }

    async getUserById(id: string): Promise<User> {
        const response = await this.client.get<User>(`/users/${id}`);
        return response.data;
    }

    async createUser(data: CreateUserDto): Promise<User> {
        const response = await this.client.post<User, CreateUserDto>("/users", data);
        return response.data;
    }

    async updateUser(id: string, data: UpdateUserDto): Promise<User> {
        const response = await this.client.patch<User, UpdateUserDto>(`/users/${id}`, data);
        return response.data;
    }

    async deleteUser(id: string): Promise<void> {
        await this.client.delete<void>(`/users/${id}`);
    }

    async activateUser(id: string): Promise<User> {
        return this.updateUser(id, { isActive: true });
    }

    async deactivateUser(id: string): Promise<User> {
        return this.updateUser(id, { isActive: false });
    }
}

// ==================== USAGE ====================
async function main(): Promise<void> {
    const client = new HttpClient("https://api.example.com");
    client.setAuthToken("your_auth_token_here");

    const userService = new UserService(client);

    try {
        // Get paginated list
        const { items: users, total } = await userService.getUsers({
            page: 1,
            pageSize: 20,
            role: "admin"
        });
        console.log(`Found ${total} admin users`);

        // Create a new user
        const newUser = await userService.createUser({
            name: "Priya Sharma",
            email: "priya@company.com",
            role: "editor"
        });
        console.log("Created:", newUser);

        // Update the user
        const updated = await userService.updateUser(newUser.id, {
            name: "Priya S.",
            isActive: true
        });
        console.log("Updated:", updated);

        // Process all users
        for (const user of users) {
            if (!user.isActive) {
                await userService.activateUser(user.id);
                console.log(`Activated ${user.name}`);
            }
        }

    } catch (error) {
        if (error instanceof ApiError) {
            console.error(`API Error ${error.statusCode}: ${error.message}`);
            if (error.statusCode === 401) {
                console.log("Please refresh your authentication token");
            }
        } else {
            console.error("Unexpected error:", error);
        }
    }
}

main();
```

---

## Final Chapter: TypeScript Configuration Patterns for Real Projects

```typescript
// ==================== tsconfig for Node.js backend ====================
/*
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
*/

// ==================== Key Packages to know ====================
// @types/node         — Node.js type definitions
// @types/express      — Express framework types
// zod                 — Runtime type validation (highly recommended)
// ts-node             — Run TypeScript directly in Node.js
// tsx                 — Faster alternative to ts-node
// vitest / jest + ts-jest — Testing
// eslint + @typescript-eslint — Linting

// ==================== Zod for runtime validation ====================
// npm install zod
import { z } from "zod";  // not included by default, install separately

const UserSchema = z.object({
    name: z.string().min(2).max(100),
    email: z.string().email(),
    age: z.number().int().min(0).max(150).optional(),
    role: z.enum(["admin", "editor", "viewer"]).default("viewer"),
});

type UserInput = z.infer<typeof UserSchema>;  // TypeScript type from Zod schema!

function processUser(rawData: unknown): UserInput {
    const result = UserSchema.safeParse(rawData);  // doesn't throw
    if (!result.success) {
        console.error("Validation errors:", result.error.format());
        throw new Error("Invalid user data");
    }
    return result.data;
}

const valid = processUser({ name: "Alice", email: "alice@example.com" });
console.log(valid);  // { name: "Alice", email: "alice@example.com", role: "viewer" }

const invalid = processUser({ name: "A", email: "not-an-email" });
// Logs errors and throws
```

---

# APPENDIX: QUICK REFERENCE

## JavaScript vs Python Quick Comparison

| Python | JavaScript Equivalent |
|---|---|
| `def fn():` | `function fn() {}` or `const fn = () => {}` |
| `f"{name}"` | `` `${name}` `` |
| `None` | `null` (intentional) / `undefined` (unset) |
| `True / False` | `true / false` |
| `list.append(x)` | `array.push(x)` |
| `list[-1]` | `array.at(-1)` |
| `dict.items()` | `Object.entries(obj)` |
| `for k, v in d.items():` | `for (const [k, v] of Object.entries(obj))` |
| `[x for x in list if cond]` | `list.filter(x => cond).map(x => x)` |
| `lambda x: x * 2` | `x => x * 2` |
| `async/await` | Same! |
| `try/except` | `try/catch` |
| `class X(Y):` | `class X extends Y` |
| `super().__init__()` | `super()` |
| `@decorator` | `@decorator` (same, but TypeScript/experimental in JS) |
| `*args` | `...args` |
| `**kwargs` | `...options` (rest in objects works differently) |

## Common Gotchas for JS Newcomers

1. **`==` vs `===`** — Always use `===`. `==` coerces types.
2. **`var` vs `let/const`** — Never use `var`. Always `const`, use `let` when you need to reassign.
3. **`this` in arrow functions** — Arrow functions don't have their own `this`. Use regular functions for methods in classes/objects where `this` matters.
4. **Array sort** — Default sort is lexicographic (alphabetical). Always pass a comparator: `arr.sort((a, b) => a - b)`.
5. **`typeof null`** — Returns `"object"` (historical bug). Check null with `=== null`.
6. **`NaN !== NaN`** — Use `Number.isNaN(x)` to check for NaN.
7. **Floating point** — `0.1 + 0.2 !== 0.3`. Use `Math.round(x * 100) / 100` or a decimal library for money.
8. **Async always returns a Promise** — An `async` function always returns a Promise, even if you return a plain value.
9. **`const` objects are mutable** — `const` prevents reassignment, not mutation. `const obj = {}; obj.x = 1;` is valid.
10. **Optional chaining beats manual null checks** — Use `obj?.prop?.nested` instead of `obj && obj.prop && obj.prop.nested`.

---

*End of JS/TS Mastery Guide — Happy Coding!*
