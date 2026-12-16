# User Flow: Blog des Lauréats Home Page

## 1. User Flow Goals and People

### Main Users

- **Youssef (student and reader):** He reads the blog to learn from other people's experiences, get interview advice, and find technical tutorials.
- **Sara (graduate and author):** She wants to easily open her account, write articles, and see her published posts.
- **Visitor or recruiter:** They want to learn about the graduates and the skills they learned at the school.

### Main Goals

1. Help users quickly understand the blog when they open the home page.
2. Let users browse and filter articles by category easily.
3. Let users read article summaries and open full articles.
4. Help users discover authors' professional profiles and their LinkedIn and GitHub links.
5. Let graduates and moderators open the login page.

---

## 2. User Flow Diagram

The home page has five main steps. Users arrive at the site, find articles, and read them or open an author's profile.

```mermaid
flowchart TD
    A["1. Open the home page (/)"] --> B["2. See the Hero Section"]
    B --> C["3. Browse categories or search"]

    C --> D{"What does the user want to do?"}
    D -- "Choose a category" --> E["Filter the articles"]
    D -- "Enter a keyword" --> F["Search by keyword"]
    D -- "Open the graduate area" --> G["Login page (/login)"]

    E --> H["Show the results"]
    F --> H

    H --> I{"Are there results?"}
    I -- "Yes" --> J["Show the article cards"]
    I -- "No" --> K["Show an empty state"]

    J --> L{"What does the user want to read?"}
    L -- "Click an article" --> M["Open a quick-read window"]
    M --> N["Open the full article"]
    L -- "Click the author's profile" --> O["Open the graduate's public profile"]

    K --> P["Reset the filters"]
    P --> C

    J --> Q["Move between article pages"]
```

---

## 3. Steps and What the Site Does

### Step 1 — Open the Site and Use the Navigation Bar

- **Start:** The user opens the home page at `/`.
- **What they see:** The Blog des Lauréats logo, a search bar, a link to the articles, and an “Graduate Area” button.
- **On mobile:** Navigation links are inside a menu. The user opens it with the menu icon. Alpine.js controls the menu.

### Step 2 — Discover the Hero Section

- **Content:** A heading explains the blog's purpose. A short text says that graduates share their experiences and advice.
- **Extra information:** A Solicode Tanger badge and key project numbers, such as the number of graduates and published articles.
- **Main button (CTA):** “Explore the articles”. It takes the user to the article section.

### Step 3 — Search and Filter by Category

- **Parts:** A search bar and clickable category labels:
  - All (selected by default).
  - Career Advice.
  - Laravel Tutorials.
  - Career Opportunities.
  - Architecture and Best Practices.

- **What the site does:** When the user chooses a category or enters a keyword, Alpine.js updates the results without reloading the page. It uses the current category (`activeCategory`) and search term.

### Step 4 — Browse Article Cards

Each article card shows important information:

- A colored label showing the article category.
- The title and a short summary.
- The author's photo and name.
- The publication date.
- The estimated reading time.

**What the user can do:**

- **Click an article:** Open a window to read a short version.
- **Read the full article:** Open the article's page.
- **Click the author's name or photo:** Open the public profile and visit the author's LinkedIn and GitHub pages.

### Step 5 — Move Between Article Pages

- **How it works:** Articles are shown nine at a time.
- **Page controls:** The user can move to another page when there are more than nine articles.
- **Why:** This makes articles easier to browse and keeps the home page from becoming too crowded.

---

## 4. Special Situations

### No Results

If no articles match the search or selected filters:

- Show a simple image.
- Show this message: “No articles found for this search or category.”
- Show a “Reset filters” button to return to the full article list.

### Mobile View

On small screens:

- Show articles in one column.
- Let users scroll sideways through the category filters.
- Use a menu that can be opened and closed instead of the full navigation bar.
- Adjust text, buttons, and spacing to fit the screen.

### Error

If a page or resource is unavailable:

- Show a clear message that the requested content is temporarily unavailable.
- Show a “Back to home” button to help the user continue.
