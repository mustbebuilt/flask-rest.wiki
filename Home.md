# 📝 Understanding HTTP Methods in Web Development

### Focus on GET and POST Methods with Flask and HTML Forms

---

## 🌐 Introduction to HTTP Methods

In web development, HTTP (HyperText Transfer Protocol) is the foundation for data communication between a client (usually a web browser) and a server. When a client interacts with a server—such as loading a webpage or submitting a form—it sends an **HTTP request**, which includes a specific **HTTP method** to define the intended action.

Two of the most common methods used in web development are:

* **GET**: For retrieving data.
* **POST**: For submitting data to be processed.

These methods are especially relevant when working with **HTML forms** and **Flask** routes.

---

## 🧾 HTML Forms and HTTP Methods

HTML forms allow users to submit input to a server. The `method` attribute of a form determines how the form data is sent:

```html
<!-- GET form -->
<form action="/submit_get" method="get">
  <input type="text" name="food">
  <input type="submit">
</form>

<!-- POST form -->
<form action="/submit" method="post">
  <input type="text" name="food">
  <input type="submit">
</form>
```
> [!Note]
> The `name` attribute is important here as this is the label used in a name:value pair.  For example, if we enter `chips` in the above the name:value pair is `food:chips`.

* **GET**: Sends data as URL query parameters (`?food=pizza`).  Along with been exposed in the URL, this value can be seen in the 'Payload' feature of the Google Chrome Inspector as a 'Query String Parameter'.
* **POST**: Sends data in the HTTP request body.  This value can be seen in the 'Payload' feature of the Google Chrome Inspector as a 'Form Data'.

---

## 🔁 GET vs. POST in Flask

Here's how Flask handles GET and POST methods using routes and the `request` object.

### ✅ GET Method

Used for retrieving data without modifying server state.

**Key Features:**

* Data is sent via the **URL** (query string).
* **Visible** in the browser's address bar and history.
* Can be **bookmarked** and **cached**.
* **Less secure** for sensitive data.
* Ideal for **idempotent operations** (no side effects).

**Flask Example:**

```python
@app.route('/form_get', methods=['GET'])
def form_get():
    return render_template('form_get.html')

@app.route('/submit_get', methods=['GET'])
def submit_get():
    favorite_food = request.args.get('food')
    return render_template('result_get.html', food=favorite_food)
```

**Dynamic GET Example (URL path parameter):**

Query strings with the use of `?` can be replaced with cleaner route parameters.  The following uses `<food>`  passed in the URL and is retrieved with a GET request.

```python
@app.route('/choice/<food>')
def result(food):
    return render_template('result_get.html', food=food)
```

For example `localhost/choice/chips` provides a value of `chips`.

---

### ✅ POST Method

Used for submitting data to the server, often resulting in a change (e.g., saving to a database).

**Key Features:**

* Data is sent in the **request body**.
* Not visible in the URL or browser history.
* Cannot be bookmarked or cached.
* **More secure** for handling sensitive data.
* Suitable for **actions that change server state**.

**Flask Example:**

```python
@app.route('/form', methods=['GET'])
def form():
    return render_template('form.html')

@app.route('/submit', methods=['POST'])
def submit():
    favorite_food = request.form.get('food')
    return render_template('result.html', food=favorite_food)
```

---

## 📊 Summary Comparison

| Feature                   | GET                             | POST                 |
| ------------------------- | ------------------------------- | -------------------- |
| Data Location             | URL query string (`?key=value`) | HTTP request body    |
| Visibility                | Visible in URL                  | Hidden from URL      |
| Browser History           | Saved                           | Not saved            |
| Bookmarkable              | Yes                             | No                   |
| Secure for Sensitive Data | No                              | Yes (relatively)     |
| Can Change Server State   | No                              | Yes                  |
| Flask Access Method       | `request.args.get()`            | `request.form.get()` |

---

## ✅ Summary

In web development, **understanding when to use GET or POST** is crucial for both functionality and security:

* Use **GET** for simple retrieval operations, search filters, and safe requests.
* Use **POST** when dealing with sensitive or impactful actions like submitting forms, uploading files, or updating data.

Flask provides simple and clear syntax for handling both methods, making it easy to align form behavior with best practices.

