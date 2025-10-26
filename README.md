# The Weekly Wallet Blog

This repository contains the static HTML and CSS files for "The Weekly Wallet," a humorous and vibrant companion blog for the main `cataloguethisweek.com` website. The site is designed to entertain users with satirical takes on the international supermarket experience, all built without JavaScript.

## Project Overview

The blog's purpose is to make saving money fun. It abandons the dry, serious tone of typical finance blogs in favor of witty commentary, bold design, and humorous stories that every shopper can relate to. It supports the main `cataloguethisweek.com` platform by providing engaging, shareable content that keeps users entertained while they search for the best deals.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** Spanish
*   **Theme:** Bold & Colorful (Utilizing a vibrant, comic-book-inspired color palette of bright yellow, magenta, and cyan).
*   **Font:** Lobster (A bold, decorative display font from Google Fonts, chosen for its fun and energetic character).
*   **Tone of Voice:** Humorous & Witty

This results in a blog with a loud, fun, and energetic aesthetic that positions bargain-hunting as a hilarious game.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the bold theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid for a seamless experience on all screen sizes.
*   **Dependencies:** The only external resources are the "Lobster" and "Montserrat" fonts fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html              # Homepage - Features the latest humorous articles
├── offers.html             # A directory of weekly flyers, framed as "battle plans"
├── about.html              # About Us page with a funny "origin story"
├── contact.html            # A contact page with witty form labels
├── styles.css              # All CSS styles for the website
├── article-iga-au.html     # Humorous take on IGA in Australia
├── article-sobeys-ca.html  # Humorous take on Sobeys in Canada
├── article-penny-de.html   # Humorous take on PENNY in Germany
├── article-asda-uk.html    # Humorous take on ASDA in the UK
├── article-meijer-us.html  # Humorous take on Meijer in the US
├── article-spar-za.html    # Humorous take on SPAR in South Africa
└── README.md               # This documentation file
```

### How to Add a New Article

Adding a new satirical article is straightforward:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-supermarket-es.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-iga-au.html`) and paste it into your new file.
3.  **Update Head Content:** In the `<head>` section, update the `<title>` and `<meta>` description/keywords tags in Spanish to reflect the new article's topic.
4.  **Update Article Header:** Change the `<h1>` to the new article's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word humorous article, maintaining the witty tone in Spanish.
6.  **Update Sidebars:** Update the "Otras Aventuras" list in your new article's sidebar. It is also best practice to add a link to your new story in the sidebars of the *other* existing articles.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Artículos Recientes" section. Update the link, title, and excerpt to point to your new article file.