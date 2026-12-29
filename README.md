# Scribbler Blogging Website

A beginner-friendly BTech Web Development project built with HTML5, CSS3, and vanilla JavaScript.

## Features
- Responsive homepage with Scribbler branding and navigation
- Sign Up and Sign In modal forms with basic validation
- Blog post listing cards, open/read and delete with confirmation
- Create and edit posts
- Like posts and add comments
- Posts, likes, comments, and demo user accounts saved in browser Local Storage
- Five starter posts are automatically added on first visit

## Folder structure
```text
Scribbler/
├── index.html
├── html/
│   ├── postslist.html
│   ├── post.html
│   └── createpost.html
├── styles/
│   └── style.css
├── scripts/
│   └── app.js
├── images/
│   └── background.jpg
└── README.md
```
The original college starter files and image have been retained; the provided posts list was rebuilt with functional styling and JavaScript.

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in Chrome, Firefox, or another modern browser.
3. Navigate using the header links. No server, database, or build process is needed.
4. For a more convenient development workflow, open the folder in VS Code and use the Live Server extension (optional).

## Local Storage note
This is a front-end demonstration. Accounts and passwords are stored in your browser's Local Storage and are **not secure**; do not use real passwords. Data is saved only in the browser/device where the project is used. Clear browser site data to reset it.

## Upload to GitHub
1. Sign in to GitHub and click **New repository**.
2. Name it `scribbler-blogging-website`, choose Public, and create the repository.
3. Click **Add file → Upload files**.
4. Extract this project ZIP on your computer and drag its project files/folders into the upload area.
5. Add a commit message such as `Complete Scribbler blogging website` and click **Commit changes**.

## Viva quick explanation
- HTML creates page structure and forms.
- CSS styles the page and adapts the layout for mobile screens using media queries.
- JavaScript handles form validation, rendering post cards, creating/editing/deleting posts, likes, and comments.
- Local Storage stores data as JSON strings. `JSON.stringify()` converts objects to text and `JSON.parse()` reads them back.
- This project has no backend, so user accounts are only a simple front-end demo.
