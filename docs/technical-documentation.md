# Technical Documentation — Assignment 4

## Project Overview

This responsive personal portfolio web application is built with HTML, CSS, and JavaScript. It presents my background and projects, including an About section with my portrait and KFUPM logo. Visitors can filter project cards, load and sort my public GitHub repositories, switch between light and dark themes, and use a validated demo contact form. The design includes sticky navigation, a responsive hero and About layout, and interactive project cards.
## Project Structure

```text
repository-root/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
└── .gitignore
```

- `index.html` contains the website content.
- `css/styles.css` contains the design and responsive layout.
- `js/script.js` handles GitHub repository loading and sorting, project filters, theme persistence, and contact-form validation.
- `assets/images/` contains the project illustrations, personal picture, and KFUPM logo.
- `docs/` contains the assignment documentation.

## Technical Implementation

The HTML uses semantic elements such as `header`, `nav`, `main`, `section`, `article`, `form`, and `footer`.

CSS Flexbox lays out the navigation, and the sticky header stays at the top while visitors scroll. CSS Grid creates the hero and About layouts and organizes the project cards. On narrow screens, the About layout stacks and the project cards appear in one column; at widths of 768 pixels or more, the project cards appear in two columns. Project cards lift slightly on hover, and form fields show a focus style when selected.

JavaScript in `js/script.js` handles the project category filters, fetches public repositories from the GitHub API, and lets visitors sort them by creation date. It saves the selected theme in `localStorage` and handles the contact form’s validation and confirmation. The form is a demo and does not send messages.
### GitHub repository API

The script requests up to five public repositories from the GitHub API. It checks whether the request succeeded, converts the response to JSON, and creates a card for each repository with its name, description, main language, and GitHub link. If the request fails, the page displays a user-friendly error message.

### Repository sorting

The sorting menu lets visitors choose newest or oldest repositories. When the selection changes, `loadRepositories()` makes a new API request using the selected direction, clears the previous cards, and displays the returned repositories.

### Project category filters

The project filter buttons show all projects or only the projects in the selected category. Each project card’s `data-category` value is compared with the selected filter.

### Theme state

When the page loads, the script reads the saved theme from `localStorage`. Clicking the theme button switches the page’s `dark-mode` class and saves the new choice, so it remains selected after a refresh.

### Contact form

The form checks that the name, email, and message are not empty, then checks the email format. It displays a success or error message. This is a front-end demo; it does not send messages.

## Accessibility

The website includes:

- Semantic page elements and a labeled main navigation.
- Labels and required-field validation for the contact form.
- Alternative text for the project images, my portrait, and the KFUPM logo.
- Visible focus styles for navigation links, buttons, and form fields.
- Polite live announcements for repository loading and contact-form feedback.

## Testing

The website was tested in Safari at mobile-sized and laptop-sized widths. The GitHub repository cards and sorting, theme persistence, project filters, and contact form were checked. PageSpeed Insights was run for both mobile and desktop.
## Performance Testing

- Tool: Google PageSpeed Insights
- Test date: 2026-11-27
- URL: [Assignment 4 live website](https://layan-alshanbari.github.io/202370730-LayanAlshanbari-assignment4/)

### Desktop

- Performance: 100
- Accessibility: 100
- Best Practices: 100
- SEO: 100
- First Contentful Paint: 0.2 s
- Largest Contentful Paint: 0.3 s
- Total Blocking Time: 0 ms
- Cumulative Layout Shift: 0.001
- Speed Index: 0.3 s

### Mobile

- Performance: 99
- Accessibility: 100
- Best Practices: 100
- SEO: 100
- Agentic Browsing: 2/2
- First Contentful Paint: 0.8 s
- Largest Contentful Paint: 0.8 s
- Total Blocking Time: 0 ms
- Cumulative Layout Shift: 0
- Speed Index: 3.6 s
- Test device: Emulated Moto G Power
- Test date: 2026-11-28
- Findings: Lighthouse suggested reducing render-blocking requests, improving image delivery, and using longer cache lifetimes. It also reported that images do not have explicit width and height attributes.
## Known Limitations

The contact form validates the fields and displays a confirmation message, but it does not send or store messages. The GitHub repository section requires an internet connection, displays up to five public repositories, and shows an error message if the API request fails.