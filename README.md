# tuhinm.com

Source for [tuhinm.com](https://tuhinm.com), a blog built with [Hugo](https://gohugo.io) and a small theme that lives in this repo.

## Run it

```bash
hugo server          # http://localhost:1313, live reload
hugo --gc --minify   # production build into ./public
```

## Write a post

```bash
hugo new posts/my-title.md
```

Write it, set `draft: false`, commit and push to `main`. GitHub Actions builds and publishes it.

## Where things are

- `content/`: the home greeting and posts
- `layouts/`, `assets/`: templates, styles, picture and icons
- `hugo.yaml`: settings, social links and colour palette
