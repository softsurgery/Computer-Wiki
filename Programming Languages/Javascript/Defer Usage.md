In JavaScript, the `defer` **attribute** is used with external scripts to tell the browser to download the JavaScript file without stopping HTML parsing, then execute it after the HTML has been fully parsed.

### **1. Without** `defer` **(can cause an error)**

**HTML:**

```html
<head>
  <script src="script.js"></script>
</head>
<body>
  <h1 id="title">Hello World</h1>
</body>
```

**JavaScript (script.js):**

```js
let title = document.getElementById("title");

title.textContent = "Hello JavaScript!";
```

**What happens?**

- The browser starts reading HTML.
    
- It encounters the script and stops parsing HTML.
    
- JavaScript executes immediately.
    
- The `<h1>` element doesn't exist in the DOM yet.
    
- `title` becomes `null`.
    

Error

```
Cannot set properties of null (setting 'textContent')
```

### **2. With** `defer` **(works correctly)**

**HTML:**

```html
<head>
  <script src="script.js" defer></script>
</head>
<body>
  <h1 id="title">Hello World</h1>
</body>
```

**JavaScript (script.js):**

```js
let title = document.getElementById("title");

title.textContent = "Hello JavaScript!";
```

**What happens?**

- The browser downloads the JavaScript file while parsing HTML.
    
- It finishes parsing the HTML.
    
- It executes the JavaScript.
    
- The `<h1>` element now exists in the DOM.
    

Works correctly

### **3. Quick comparison**

|Without `defer`|With `defer`|
|---|---|
|Executes immediately when encountered|Executes after HTML parsing|
|Can block HTML parsing|Doesn't block HTML parsing while downloading|
|May access elements before they exist|HTML elements are ready before execution|

**Remember:** `defer` is especially useful when placing JavaScript files inside the HTML `<head>`, because it ensures the HTML is parsed before your JavaScript executes.