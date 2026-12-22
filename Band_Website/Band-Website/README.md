# Midnight Echo – Music Band Website

A simple website for an indie rock band. It shows the band bio, music videos, upcoming event dates and merchandise.

Made using only **HTML and CSS** (no JavaScript).

## Sections
- **The Band:** story of the band, numbers, and the four members
- **Music Videos:** 6 video cards that open YouTube
- **Events:** upcoming shows with date, venue, time and status (Tickets Open, Sold Out, Coming Soon)
- **Merch:** T-shirt, hoodie, vinyl, poster, mug and cap with prices
- **Contact:** booking phone, email and social media

## Files
```
Band-Website/
├── index.html   -> the whole website
├── style.css    -> all the design
└── README.md
```

## How to run
Extract the folder and double-click **index.html**.

## How to edit
- **Band name / members:** change the text in `index.html` (search for "Midnight Echo").
- **Video link:** in each `video-card`, change `href="https://www.youtube.com/"` to your YouTube video link.
- **New event:** copy one `<article class="event"> ... </article>` block and change the date, name, venue and tag.
- **New merch item:** copy one `<article class="merch"> ... </article>` block and change name, details and price.
- **Colours:** change the values at the top of `style.css` under `:root`.

## Technologies
HTML5, CSS3 (Flexbox, Grid, gradients, clip-path)

## Author
Neha Velvankar
