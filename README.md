# Task 1 — Responsive Web Design with Flexbox and Grid

## Project overview

This project is a responsive editorial webpage created for **Level 2 (Intermediate), Task 1**.

**Task description:** Build a responsive webpage layout using CSS Flexbox and Grid.

**Objectives:**
- Use Flexbox for page layout and alignment.
- Use CSS Grid for organizing sections, such as a photo gallery or blog layout.
- Ensure the layout adapts to desktop, tablet, and mobile screen sizes.

The implementation is a fictional travel and photography journal named **Fieldnotes**. It combines an editorial landing page, an asymmetric photo gallery, and a three-card story section to demonstrate responsive layout techniques with modern CSS.

## 1. Technologies used

| Technology / resource | Purpose |
|---|---|
| HTML5 | Semantic page structure and content |
| CSS3 | Flexbox, Grid, responsive breakpoints, and animation |
| Google Fonts | Playfair Display, DM Sans, and DM Mono |
| SVG | Custom browser favicon |
| Unsplash | Remote photography used in the gallery and story cards |
| GitHub | Source-code hosting |
| GitHub Pages (optional) | Static website hosting |

**No JavaScript, framework, package manager, backend, or build tool is required.** The website is a static HTML and CSS project.

## 2. Website sections

### Header and navigation
- Fieldnotes wordmark and custom symbol.
- Responsive navigation links to the main page sections.
- Flexbox alignment keeps the brand, navigation, and call-to-action aligned.

### Hero section
- Editorial headline, short introduction, and navigation actions.
- Featured landscape photograph with layered text.
- CSS Grid creates the two-column desktop layout.
- The layout changes to a single column on smaller screens.

### Photo gallery
- An asymmetric five-image gallery.
- CSS Grid controls the four-column desktop composition, item spans, and spacing.
- Tablet rules reorganize the gallery into two columns.
- Mobile rules stack the images into a single column.
- Images use descriptive alternative text and lazy loading where appropriate.

### Journal stories
- Three editorial story cards with photographs, categories, reading-time labels, and summaries.
- CSS Grid creates the desktop card layout.
- At smaller widths, the cards become two columns and then one column.

### About section
- Short introduction to the fictional Fieldnotes journal.
- CSS Grid balances the illustration, copy, and supporting detail.
- The composition adapts for tablet and mobile screens.

### Footer
- Brand identity, short description, and back-to-top link.
- Flexbox distributes the footer content and allows it to wrap on narrow screens.

## 3. How Flexbox and Grid are used

This project intentionally uses both layout systems for different jobs.

### CSS Flexbox

Flexbox is used for one-dimensional alignment and distribution:

- **Header:** aligns the logo, navigation, and header link horizontally.
- **Navigation:** distributes the page links with consistent gaps.
- **Hero actions:** aligns the primary and secondary links and allows wrapping.
- **Hero note:** aligns its icon and supporting text.
- **Section headings:** positions heading groups and descriptions.
- **Gallery footer:** distributes the collection note and navigation link.
- **Story metadata:** places category and reading time at opposite ends of a row.
- **About section details:** stacks labels and supporting text.
- **Footer:** distributes the brand, description, and back-to-top link, then wraps them on mobile.

### CSS Grid

Grid is used for two-dimensional page composition:

- **Hero:** creates the main copy-and-image desktop layout.
- **Photo gallery:** creates the asymmetric four-column image arrangement, including items that span multiple columns or rows.
- **Story cards:** organizes three equal editorial columns.
- **About section:** organizes the graphic, description, and supporting information.
- **Responsive layouts:** changes column counts and item placement at tablet and mobile breakpoints.

Flexbox and Grid are not interchangeable in this implementation: Flexbox handles alignment within components, while Grid defines the larger page and content structures.

## 4. Responsive behavior

The stylesheet includes three main responsive ranges:

| Breakpoint | Layout behavior |
|---|---|
| Above 1020px | Full desktop composition, four-column gallery, three story columns |
| 1020px and below | Adjusted spacing, image sizes, and about-section structure |
| 740px and below | Compact header, two-column hero and gallery, reflowed story cards |
| 520px and below | Single-column hero, gallery, and story layout; stacked footer |

The layout uses flexible widths, fractional Grid tracks, minimum sizing, wrapping, and responsive typography so content can adapt to available space.

## 5. Design and interaction

- Calm editorial art direction with warm paper, forest green, sage, and terracotta colors.
- Custom typography using Playfair Display, DM Sans, and DM Mono.
- Asymmetric photo gallery and editorial story cards.
- Subtle entrance, image-zoom, hover, and link transitions.
- CSS-only decorative graphics.
- Sticky header with translucent background treatment.
- Semantic HTML landmarks and heading structure.
- Skip-to-content link and visible keyboard focus styles.
- Reduced-motion support for users who prefer less animation.
- Descriptive image alternative text.

## 6. Project folder structure

```text
Responsive-Web-Design-with-Flexbox-and-Grid/
│
├── index.html                 # Main responsive webpage
├── README.md                  # Project documentation and setup guide
│
└── assets/
    ├── css/
    │   └── styles.css         # Flexbox, Grid, responsive rules, and styling
    │
    └── images/
        └── favicon.svg        # Custom Fieldnotes browser icon
```

## 7. Setup and run the project

### Requirements

You need:
- A modern web browser such as Chrome, Edge, Firefox, or Safari.
- Git to clone the repository, if you are downloading it through Git.
- Visual Studio Code is recommended but optional.

**You do not need Node.js, npm, PHP, Composer, a database, or a build process.**

### Method A — Download using Windows CMD

1. Open **Command Prompt (CMD)**.
2. Move to the directory where you want to store your projects. For example:

   ```cmd
   cd /d D:\Projects
   ```

   If the folder does not exist, create it first:

   ```cmd
   mkdir D:\Projects
   cd /d D:\Projects
   ```

3. Clone the repository:

   ```cmd
   git clone https://github.com/Zhir-Error/Responsive-Web-Design-with-Flexbox-and-Grid.git
   ```

4. Enter the project directory:

   ```cmd
   cd Responsive-Web-Design-with-Flexbox-and-Grid
   ```

5. Open the project in Visual Studio Code (if installed):

   ```cmd
   code .
   ```

6. Open `index.html` in your browser:

   ```cmd
   start index.html
   ```

The webpage should now open locally.

### Method B — Download from GitHub without Git

1. Open https://github.com/Zhir-Error/Responsive-Web-Design-with-Flexbox-and-Grid.
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the ZIP file to a folder on your computer.
5. Open the extracted project folder.
6. Double-click `index.html` to open the webpage.

### Method C — Run through Visual Studio Code Live Server (optional)

Live Server is optional. It provides a local URL and refreshes the page when you save changes.

1. Open the project folder in Visual Studio Code.
2. Open the **Extensions** panel.
3. Search for **Live Server** and install it.
4. Open `index.html`.
5. Right-click inside the editor and select **Open with Live Server**.
6. Your browser will open the local webpage.

## 8. How to customize the project

### Change text and content

Open `index.html` and update:
- Main headline and introduction.
- Gallery labels and image descriptions.
- Story titles, categories, and summaries.
- About-section content.
- Footer text.

The Fieldnotes name and editorial content are fictional demonstration content and can be replaced with your own project or brand.

### Change photographs

Find the relevant `<img>` elements in `index.html` and replace their `src` URLs with your chosen image URLs or local image paths.

For local images, create an additional folder such as `assets/images/photos/`, add your image files, and use paths such as:

```html
<img src="assets/images/photos/my-photo.jpg" alt="A description of the photograph">
```

Always write useful alternative text describing the image. The current photographs are loaded from Unsplash and therefore require an internet connection.

### Change colors and fonts

Open `assets/css/styles.css`. The main colors, fonts, and container width are defined at the top in the `:root` section as CSS variables. Update those values to change the visual theme consistently.

Google Fonts are loaded externally. If you are offline, the CSS fallback fonts will be used.

### Adjust layout behavior

The Flexbox and Grid rules are grouped by component in the stylesheet. Responsive rules are located in the media queries near the end of the file. When changing the grid tracks or item spans, check each responsive breakpoint so the gallery does not overflow or leave unintended gaps.

## 9. Publish with GitHub Pages

GitHub Pages can host this static webpage without a separate backend.

1. Open the repository: https://github.com/Zhir-Error/Responsive-Web-Design-with-Flexbox-and-Grid.
2. Select **Settings**.
3. Select **Pages** from the sidebar.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`.
6. Select folder `/(root)`.
7. Click **Save**.
8. Wait for GitHub Pages to complete the deployment.
9. Open the published URL and verify the page.
10. Add the live URL to the repository's **About → Website** field.

No build command or output directory is required. GitHub Pages serves the root-level `index.html` file directly.

## 10. Testing and verification checklist

Before submitting or publishing the project, check the following:

- [ ] The webpage opens without missing local files.
- [ ] Header navigation links reach the correct sections.
- [ ] The desktop hero uses the intended two-column layout.
- [ ] The desktop photo gallery displays the intended asymmetric Grid composition.
- [ ] Story cards align correctly on desktop.
- [ ] Flexbox alignment and wrapping behave correctly in the header, actions, metadata, and footer.
- [ ] The gallery rearranges without horizontal overflow at tablet widths.
- [ ] The hero, gallery, stories, about section, and footer fit narrow mobile screens.
- [ ] All photographs load when an internet connection is available.
- [ ] Images have meaningful alternative text.
- [ ] Keyboard users can navigate links and see visible focus indicators.
- [ ] The skip-to-content link works.
- [ ] Reduced-motion preferences are respected.
- [ ] The favicon appears in the browser tab.

Test at several viewport widths, for example 1440px, 1024px, 768px, 390px, and 320px.

## 11. External resources

- **Google Fonts:** Playfair Display, DM Sans, and DM Mono.
- **Photography:** images are loaded from Unsplash image URLs.

The external font and photograph resources require an internet connection. Local HTML, CSS, and favicon files are stored in this repository.

## 12. Known limitations and scope

- This is a static responsive webpage built with HTML5 and CSS3.
- There is no JavaScript, backend, database, authentication, or content management system.
- Gallery and story links demonstrate in-page navigation; they do not open separate article pages.
- Photographs are remote Unsplash assets and may not load without an internet connection.
- Google Fonts are also external resources; fallback fonts are provided.
- The layout includes responsive breakpoints and accessibility-conscious styles, but final appearance should still be checked in real browsers and on actual devices.
- This is a demonstration editorial concept. Replace the sample brand and content before using it as a real publication.

## 13. Author

**Zheer Araz**  
GitHub: https://github.com/Zhir-Error

---

**Task:** Codveda Internship — Level 2 (Intermediate), Task  1 — Responsive Web Design with Flexbox and Grid
