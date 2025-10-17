# Markdown Viewer

This is a simple, single-file web application that renders a Markdown file (`input.md`) into styled HTML using Tailwind CSS and the `marked.js` library.

## Features

-   **Markdown to HTML Conversion:** Automatically converts `input.md` content into HTML.
-   **Responsive Design:** Built with Tailwind CSS for a mobile-first, responsive layout.
-   **Single File:** All code contained within `index.html` for easy deployment.
-   **Dynamic Styling:** Basic styling applied to rendered Markdown elements for readability.

## Setup and Usage

1.  **Save the files:** Ensure `index.html` and `input.md` are in the same directory.
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser.

The application will fetch `input.md` from the same directory, convert its content to HTML, and display it in a styled format.

## Technologies Used

-   **HTML5:** For the page structure.
-   **Tailwind CSS:** For styling and responsive design (via CDN).
-   **Marked.js:** A markdown parser and compiler (via CDN).

## Customization

You can easily modify `input.md` to change the content displayed. To customize the appearance, edit the Tailwind CSS classes within the JavaScript section of `index.html` that targets specific HTML elements generated from Markdown, or add your own custom CSS rules.
