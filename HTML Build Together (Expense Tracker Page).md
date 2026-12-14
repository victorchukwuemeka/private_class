# HTML: Build Together

One project, eight builds. We start with an empty file and finish with a complete multi-section Expense Tracker page that uses real HTML features: tables, forms, details, dialogs, meters and more. Every concept is taught at the moment the project needs it.

**Tools needed:** a code editor (VS Code) and a browser (Chrome). Nothing to install.

**How to run each class:** explain the goal, type the code together, refresh the browser, then give the exercise.

## Build 1: The empty page

**Goal:** see how the browser reads a file.

**Concepts:** what HTML is, tags and elements, the page skeleton, opening a file in the browser, dev tools.

Create a folder `expense-tracker` and a file `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Expense Tracker</title>
  </head>
  <body>
    <h1>My Expense Tracker</h1>
    <p>Welcome. This page will track where my money goes.</p>
  </body>
</html>
```

Explain: `head` is information about the page, `body` is what people see. The browser reads top to bottom and draws what it finds.

**Dev tools:** right click, Inspect. Click the `h1` in the Elements panel and edit its text live. Refresh and watch the change disappear, which shows that the file is the source of truth.

**Exercise:** change the title and the paragraph, then find them in dev tools.

## Build 2: A list of expenses

**Goal:** show the first expenses.

**Concepts:** headings `h1` to `h6`, paragraphs, unordered and ordered lists, nesting, comments.

```html
<h2>This week</h2>
<ul>
  <li>Lunch: 2500</li>
  <li>Transport: 1500</li>
  <li>Data bundle: 3000</li>
</ul>

<h2>Top 3 biggest expenses</h2>
<ol>
  <li>Data bundle</li>
  <li>Lunch</li>
  <li>Transport</li>
</ol>

<!-- Comments are notes for humans. The browser ignores them. -->
```

**Exercise:** add five of your own expenses. Make a nested list where "Food" contains Lunch and Snacks.

## Build 3: Upgrade to a table

**Goal:** the list feels cramped, so we need columns.

**Concepts:** `table`, `thead`, `tbody`, `tfoot`, `tr`, `th`, `td`, `caption`, `colspan`.

```html
<table>
  <caption>Expenses for this week</caption>
  <thead>
    <tr>
      <th>Date</th>
      <th>Item</th>
      <th>Category</th>
      <th>Amount (NGN)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>2026-12-14</td><td>Lunch</td><td>Food</td><td>2500</td></tr>
    <tr><td>2026-12-14</td><td>Bus fare</td><td>Transport</td><td>1500</td></tr>
    <tr><td>2026-12-15</td><td>Data bundle</td><td>Bills</td><td>3000</td></tr>
  </tbody>
  <tfoot>
    <tr><th colspan="3">Total</th><td>7000</td></tr>
  </tfoot>
</table>
```

Tip: add `<table border="1">` for now so the grid is visible. Real styling comes later with CSS.

**Exercise:** add three more rows and update the total.

## Build 4: Page structure and navigation

**Goal:** turn one long page into a real site layout.

**Concepts:** semantic elements (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`), links, anchors with `id`, absolute versus relative links.

```html
<body>
  <header>
    <h1>My Expense Tracker</h1>
    <nav>
      <a href="#expenses">Expenses</a> |
      <a href="#add">Add expense</a> |
      <a href="#budget">Budget</a> |
      <a href="#tips">Tips</a>
    </nav>
  </header>

  <main>
    <section id="expenses">
      <h2>Expenses</h2>
      <!-- the table goes here -->
    </section>

    <section id="add">
      <h2>Add expense</h2>
    </section>

    <section id="budget">
      <h2>Budget</h2>
    </section>

    <section id="tips">
      <h2>Money tips</h2>
    </section>
  </main>

  <footer>
    <p>Built by me, with HTML.</p>
    <a href="https://developer.mozilla.org/en-US/docs/Web/HTML" target="_blank" rel="noopener">Learn more HTML on MDN</a>
  </footer>
</body>
```

Explain why semantic tags matter: screen readers, search engines and readable code. Click the nav links and watch the page jump.

**Exercise:** add a link back to the top of the page in the footer.

## Build 5: The Add Expense form

**Goal:** let a person type an expense.

**Concepts:** `form`, `label`, `input` types, `select`, `textarea`, `button`, `required`, `placeholder`, `name`, `for` and `id` pairing.

```html
<section id="add">
  <h2>Add expense</h2>
  <form>
    <p>
      <label for="item">Item</label><br>
      <input type="text" id="item" name="item" placeholder="e.g. Lunch" required>
    </p>
    <p>
      <label for="amount">Amount (NGN)</label><br>
      <input type="number" id="amount" name="amount" min="0" required>
    </p>
    <p>
      <label for="date">Date</label><br>
      <input type="date" id="date" name="date" required>
    </p>
    <p>
      <label for="category">Category</label><br>
      <select id="category" name="category">
        <option value="food">Food</option>
        <option value="transport">Transport</option>
        <option value="bills">Bills</option>
        <option value="fun">Fun</option>
      </select>
    </p>
    <p>
      <label for="note">Note</label><br>
      <textarea id="note" name="note" rows="3"></textarea>
    </p>
    <p>
      <label><input type="checkbox" name="recurring"> This repeats every month</label>
    </p>
    <button type="submit">Save expense</button>
  </form>
</section>
```

Try submitting with empty fields and see the browser stop you. That is free validation from `required`.

Be honest with the class: the form looks right but does not save anything yet. Saving needs JavaScript or a server, which is the next course. HTML builds the structure.

**Exercise:** add a radio button group for "Paid with": Cash, Card, Transfer.

## Build 6: Budget dashboard widgets

**Goal:** make the page feel like an app.

**Concepts:** `progress`, `meter`, `details` and `summary`, `dialog`, `abbr`, `mark`, `time`.

```html
<section id="budget">
  <h2>Budget</h2>

  <p>Monthly budget used:</p>
  <progress value="7000" max="20000">35%</progress>

  <p>Food spending level:</p>
  <meter min="0" max="10000" low="4000" high="8000" optimum="2000" value="2500">2500</meter>

  <details>
    <summary>What counts as a Bill?</summary>
    <p>Data, electricity, rent, subscriptions and anything you pay on a schedule.</p>
  </details>

  <p>Last updated: <time datetime="2026-12-14">14 December 2026</time></p>
  <p>Your <mark>biggest expense</mark> this week was the data bundle.</p>
  <p><abbr title="Naira">NGN</abbr> is the currency used here.</p>

  <button onclick="document.getElementById('help').showModal()">Help</button>
  <dialog id="help">
    <h3>How to use this page</h3>
    <p>Add an expense with the form, then check your budget bar.</p>
    <form method="dialog"><button>Close</button></form>
  </dialog>
</section>
```

Note the single line of `onclick` on the Help button. It is the only JavaScript in the whole course, and it opens the built-in dialog. Tell learners that HTML alone can already do this much.

**Exercise:** change the `value` on `progress` and `meter` and watch the bars move.

## Build 7: Media and images

**Goal:** make the page visual.

**Concepts:** `img`, `alt` text, `figure` and `figcaption`, width and height, `audio`, `video`, relative file paths, folder organisation.

Create an `images` folder next to `index.html` and add a picture, for example `piggy-bank.png`.

```html
<section id="tips">
  <h2>Money tips</h2>

  <figure>
    <img src="images/piggy-bank.png" alt="A piggy bank with coins" width="200">
    <figcaption>Save before you spend.</figcaption>
  </figure>

  <article>
    <h3>The 50/30/20 rule</h3>
    <p>Put 50 percent of income on needs, 30 percent on wants and 20 percent on savings.</p>
  </article>

  <aside>
    <p><strong>Tip:</strong> write down every expense for one full week.</p>
  </aside>
</section>
```

Explain: `alt` text is for blind users and for when the image fails to load. A broken image path is the most common beginner bug, so practise reading the dev tools Network tab to find the 404.

**Exercise:** add your own image and a second figure.

## Build 8: Final polish and the big finish

**Goal:** finish with something that looks and feels complete.

**Concepts:** `meta` tags, favicon, accessibility basics, validating HTML, one tiny CSS block, publishing.

Add to the `head`:

```html
<meta name="description" content="A simple expense tracker built with HTML.">
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>💰</text></svg>">
<style>
  body { font-family: system-ui, sans-serif; max-width: 800px; margin: 2rem auto; padding: 0 1rem; line-height: 1.6; }
  table { border-collapse: collapse; width: 100%; }
  th, td { border: 1px solid #ccc; padding: 0.5rem; text-align: left; }
  th { background: #f3f3f3; }
  nav a { margin-right: 1rem; }
  progress, meter { width: 100%; }
</style>
```

That is the only CSS in this course, just enough to make the HTML look good. The full CSS course comes next.

**Checklist before we call it done:**

1. Every image has `alt` text.
2. Every input has a matching `label`.
3. There is exactly one `h1`.
4. Headings go in order (h1, h2, h3).
5. Paste the page into the W3C validator (validator.w3.org) and fix any errors.

**Publish it:** drag the folder to Netlify Drop (app.netlify.com/drop) or push to GitHub and enable GitHub Pages. The learner sends the live link to a friend. That is the moment it becomes real.

## What the learner has built

A live, multi-section Expense Tracker site with a header and navigation, a data table, a validated form, a budget dashboard with progress and meter bars, a pop up help dialog, expandable sections, images and a footer. All of it is real, semantic HTML.

## Suggested pace

Builds 1 and 2 in the first class. Builds 3 and 4 in the second. Build 5 on its own. Builds 6 and 7 together. Build 8 as the finale. Adjust to how the learner is doing.

## What comes next

1. **CSS course:** style the same expense tracker, with colors, layout, flexbox, grid and responsive design.
2. **JavaScript course:** make the form actually add rows to the table and calculate the total.
3. **Backend course:** save expenses so they stay after refresh.

Same project all the way through, so the learner watches one idea grow from a plain page into a real app.
