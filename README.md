# Pics

Image host for my blog [raylei.space](https://raylei.space), served through jsDelivr:

```
https://cdn.jsdelivr.net/gh/0Rayhlei0/Pics@main/<path>
```

## Layout

```
blog_img/                 site-wide banners and logo, shared by many posts
posts/<post>/             everything one post uses, <post> = the post's file name
    cover.jpg             the post cover
    01.png                images in the order they first appear in the post
    02-some_name.png      a readable original name is kept as a suffix
inbox/                    ad-hoc uploads (e.g. PicGo); moved into posts/<post>/ when used
unused/                   files no published post references
legacy-map.json           old path -> new path (before Dec 2026 covers lived in cover_img/
                          and images in post_img/)
```

Files are added and moved by the blog tool (`npm run blog -- images <N>` and
`npm run blog -- organize <N>` in the blog repo), so the folders stay in sync with the posts.

Old links such as `@latest/post_img/...` still work: `@latest` points to the last release
(v1.0.35), which keeps the old layout.
