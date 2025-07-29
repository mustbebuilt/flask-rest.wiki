This Flask application illustrates how **GET** and **POST** HTTP methods work in practice:

---

### GET Method

Used when retrieving data **without making changes** on the server.

#### Key Features:

* **Data is sent via URL query parameters** (e.g., `?food=pizza`).
* **Visible in browser history** and URL bar.
* **Can be bookmarked and cached**.
* **Not secure** for sensitive data (e.g., passwords).
* **Used for idempotent operations** (won’t change server state).

#### Flask Examples:

```python
@app.route('/form_get', methods=['GET'])
def form_get():
    return render_template('form_get.html')

@app.route('/submit_get', methods=['GET'])
def submit_get():
    favorite_food = request.args.get('food')
    return render_template('result_get.html', food=favorite_food)
```

* `request.args.get('food')`: Retrieves data from the URL query string.
* Used for simple data retrieval.

Also:

```python
@app.route('/choice/<food>')
def result(food):
    return render_template('result_get.html', food=food)
```

* Shows how route parameters (`<food>`) can also pass data with a GET request.

---

### POST Method

Used when submitting data that **modifies** server state (e.g., saving form data).

#### Key Features:

* **Data is sent in the request body**, not the URL.
* **Not visible in the URL** or browser history.
* **Cannot be bookmarked or cached**.
* **More secure** for sensitive or personal data.
* Typically used for form submissions or updates.

#### Flask Examples:

```python
@app.route('/form', methods=['GET'])
def form():
    return render_template('form.html')

@app.route('/submit', methods=['POST'])
def submit():
    favorite_food = request.form.get('food')
    return render_template('result.html', food=favorite_food)
```

* `request.form.get('food')`: Retrieves form data from a POST request.
* Used when user input is submitted and possibly processed or stored.

---

### ✅ Summary Comparison Table

| Feature                     | GET                        | POST                      |
| --------------------------- | -------------------------- | ------------------------- |
| Data Location               | URL (query string)         | Request body              |
| Visibility                  | Visible in URL             | Hidden from URL           |
| Bookmarkable                | Yes                        | No                        |
| Secure (for sensitive data) | No                         | Yes (relatively)          |
| Typical Use                 | Retrieving/displaying data | Submitting/modifying data |
| Flask Retrieval             | `request.args.get()`       | `request.form.get()`      |

---

Let me know if you want a visual breakdown of the request flow or a diagram for better understanding.
