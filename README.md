# Writing a post
1. In `_posts`, add a file named `YEAR-MONTH-DAY-short-title.md`, such as `2027-01-15-my-post.md`.
2. Start it with this, then write in Markdown underneath:

       ---
       title: My post
       description: One sentence, shown when the link is shared.
       categories: data-science
       math: true
       ---

   `categories` is one of `data-science`, `research`, `thoughts` or `books`. Keep `math: true` only if the post has equations: `$$ ... $$` on its own line, `\\( ... \\)` inside a sentence.
3. Commit. GitHub rebuilds the site by itself, usually within a few minutes. Posts dated in the future stay hidden.

# Adding a book
Put the cover in `assets/covers`, then copy an entry in `_data/books.yml` and edit it. Add `note:` for your thoughts. It appears in that year's post. For a new year, copy `_posts/2027-01-01-books-read-in-2026.md`, and change the year in its name, title, description and last line.

# Changing the name
Edit the top of `_config.yml`. The home page text is in `index.md`.
