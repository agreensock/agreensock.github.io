# agreensock 📚

Ainsley's book review blog, built with Jekyll and hosted free on GitHub Pages at
https://agreensock.github.io

## Adding a new review

1. Copy `_review-template.md` into the `_posts` folder.
2. Rename it with the date first, like `_posts/2026-12-01-the-book-title.md`.
3. Fill in the details at the top (title, author, rating, and `source:` as NetGalley, LibraryThing or StoryGraph).
   Add `favorite: true` to put it on the Favorites page, `manga: true` for a blue "manga" tag, and `graphic_novel: true` for a peach "graphic novel" tag.
4. Write the review underneath.
5. If you have a cover image, drop it in `assets/covers/` and point `cover:` at it.
6. Commit and push. GitHub rebuilds the site in a minute or two.

The thank-you note for ARCs is added automatically for NetGalley and LibraryThing reviews
(StoryGraph reviews don't get one, since those aren't free copies).

## Updating what you're reading

- **Current reads:** edit `_data/currently_reading.yml`. It shows at the top of the home page with a purple progress bubble. Add `manga: true` to a book to give it a blue "manga" tag, or `graphic_novel: true` for a peach "graphic novel" tag.
- **Favorites:** add `favorite: true` to a review, or list books you haven't reviewed in `_data/favorites.yml`.

## Changing site settings

Edit `_config.yml` to change the blog name, tagline, or add your NetGalley,
LibraryThing, and StoryGraph profile links (they show up in the footer).

## Previewing on your computer (optional)

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000
