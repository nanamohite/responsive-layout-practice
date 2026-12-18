# Responsive Layout Practice

A beginner-friendly set of two small webpages for practicing HTML and CSS. The table page presents student information in a semantic, scrollable table. The div page uses a responsive header, hero section, CSS Grid cards, and footer to show a common landing-page layout.

Both examples use plain HTML and CSS, include no JavaScript or frameworks, and are designed mobile-first so they work on phones, tablets, and desktop screens.

## Project objectives

- Practice the basic structure of an HTML document and semantic elements.
- Build and style a data table with table-specific HTML elements.
- Use `div` elements to group page sections and card content.
- Apply Flexbox and CSS Grid to arrange content.
- Use responsive CSS techniques to make pages adapt to different screen sizes.
- Consider readability, color contrast, keyboard focus, and clear navigation.

## Technologies used

- HTML5
- CSS3 (Flexbox, Grid, media queries, custom properties, and `clamp()`)
- Visual Studio Code and a web browser

## Folder structure

```text
responsive-layout-practice/
├── README.md
├── table-layout/
│   ├── index.html
│   └── style.css
├── div-layout/
│   ├── index.html
│   └── style.css
└── assets/
    └── images/
```

The images folder is available for your own practice images; these pages do not need external images to work.

## Table layout

Open `table-layout/index.html` to view a student directory with ID, name, email, course, and status columns.

The HTML table elements each have a purpose:

- `<table>` contains the complete table.
- `<thead>` groups the column headings.
- `<tbody>` groups the student records.
- `<tr>` creates one row.
- `<th>` creates a heading cell. The column headings use `scope="col"` so assistive technology can identify them.
- `<td>` contains an individual value in a data row.
- `<caption>` gives the table an accessible, visible title.

Tables are intended for related data like this roster, rather than for arranging an entire webpage. On narrow screens, the table is placed in a horizontally scrollable wrapper. Its columns keep enough width to remain readable, while the rest of the page does not overflow.

## Div layout

Open `div-layout/index.html` to view a simple learning-resources landing page. It uses a header with a logo and navigation links, a hero message and call-to-action, three resource cards, and a footer.

`<div>` is a generic container used to group related content so it can be laid out or styled together. It has no meaning on its own, so the page also uses semantic elements such as `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` to describe important page regions.

## Table layout and div layout: what is the difference?

The table page uses a table because its information has rows and columns that belong together. The div page uses containers and semantic page regions because it presents sections and cards, not tabular data. CSS Grid and Flexbox control the visual layout of the div page. Using a table just to position page content makes the structure harder to adapt and understand.

## Responsive web design

Responsive web design means creating a page that remains usable at different viewport sizes. These examples:

- Include the viewport meta tag so mobile browsers use the device's actual width.
- Start with compact, single-column layouts, then add columns at wider breakpoints.
- Use flexible widths, `max-width`, and relative units such as `rem` and `%`.
- Use `clamp()` for headings that grow smoothly but stay within sensible limits.
- Use media queries to adjust navigation, spacing, and card columns for tablet and desktop.
- Keep the table in its own scrollable region on small screens rather than shrinking its text until it is difficult to read.

## CSS concepts used

- **CSS variables:** shared colors, spacing, and other values are stored in `:root` custom properties.
- **Box model:** padding, borders, and margins control the space around content.
- **Flexbox:** aligns the logo and navigation and arranges elements in a row or column.
- **CSS Grid:** places the resource cards into a responsive set of columns.
- **Media queries:** apply layout changes at specific minimum viewport widths.
- **`clamp()`:** sets a responsive value with a minimum and maximum size.
- **Hover and focus states:** make interactive links and buttons easier to identify with a mouse or keyboard.

## Run the project in VS Code

1. Open this project folder in Visual Studio Code.
2. In the Explorer, open `table-layout/index.html` or `div-layout/index.html`.
3. Use **Open with Live Server** if you have the Live Server extension, or open either HTML file directly in your browser.
4. Resize the browser window or use its device emulation tools to check a phone-sized, tablet-sized, and desktop-sized viewport.

No installation, build step, or internet connection is required.

## Expected learning outcomes

After exploring and editing these examples, you should be able to:

- Explain the roles of the main table elements and build a simple accessible data table.
- Use containers and semantic HTML regions to organize a webpage.
- Choose between a table for data and Grid/Flexbox for page layout.
- Use mobile-first CSS, media queries, flexible sizing, and responsive typography.
- Recognize the value of readable content, visible focus, and layouts that work on small screens.

Try changing the student records, adding a card, adjusting the colors, or experimenting with the media-query breakpoints to see how the pages respond.
