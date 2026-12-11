# Nexcent – Responsive Landing Page
 
A responsive landing page built with **HTML5** and **CSS3** from a Figma design (Nexcent), created as the final project of the Front-End module at Skillwill.
 
## Preview
 
Open `index.html` in a browser (or use the VS Code *Live Server* extension).
 
> Add your screenshots to a `screenshots/` folder and list them here:
>
> - `screenshots/desktop.png`
> - `screenshots/tablet.png`
> - `screenshots/mobile.png`
> - `screenshots/w3c-validation.png`
 
## Sections
 
1. **Header / Navbar** – logo, navigation links, Login and Sign up
2. **Hero** – headline, description, Register button, illustration, slider dots
3. **Our Clients** – row of client logos
4. **Manage your entire community** – three cards
5. **Feature** (x2) – illustration and text with a Learn More button
6. **Stats** – four numbers with icons
7. **Testimonial** – quote, author, client logos
8. **Blog** ("Caring is the new marketing") – three article cards
9. **Call to action** – "Get a Demo" button
10. **Footer** – links, social icons, subscribe form
 
## Project structure
 
```
nexcent/
├── index.html
├── README.md
├── css/
│   ├── style.css        # variables, utilities, layout, components, media queries
│   └── keyframes.css    # @keyframes and animation classes
└── assets/
    └── images/
        └── icons/
```
 
## Technologies and techniques
 
**HTML**
- Semantic tags: `header`, `nav`, `main`, `section`, `article`, `figure`, `blockquote`, `footer`
- Heading hierarchy (`h1`–`h3`), lists for navigation, logos and stats
- `<img>` with `src` and `alt`
- Anchor links (`#section`), external links with `target="_blank"` and `rel="noopener noreferrer"`, and a `mailto:` link
- Subscribe form with `action`, `method`, `autocomplete`, `label` (`for`/`id`), `type="email"` and `required`
 
**CSS**
- `:root` variables for colors, typography (font-size / line-height from Figma) and border radius
- CSS reset and `box-sizing: border-box`
- Google Fonts (Inter)
- Utility classes: typography (`.h1`–`.h4`, `.body-1`–`.body-4`) and flex helpers (`.d-flex`, `.f-center`, `.f-space-between`, `.a-center`, `.f-column`)
- Layout with **Flexbox**, wrapped in a shared `.container` (max-width 1152px)
- Native CSS nesting with BEM-style class names
- Link states: `:link`, `:visited`, `:hover`, `:active`
- Box model and visual properties: `margin`, `padding`, `border-radius`, `box-shadow`
- 2D transforms and transitions on buttons and cards (`transform: scale()`, `translateY()`)
- `@keyframes` animations (fade in, slide, float, pulse), disabled for users with `prefers-reduced-motion`
 
## Responsive design
 
| Device  | Breakpoint          |
|---------|---------------------|
| Desktop | above 1024px        |
| Tablet  | `max-width: 1024px` |
| Mobile  | `max-width: 768px`  |
 
Images use `max-width: 100%` and `height: auto` (or `object-fit`) so they scale with their container, and sections stack into one column on mobile.
 
## Design
 
Figma design: Nexcent ([ link is here](https://www.figma.com/design/aXzertwiQLH2E7jIPsuc9n/Minimal-Landing-Page-Design-%7C-Website-Home-Page-Design-%7C-Agency-Website-UI-Design--Community-?node-id=0-1&p=f&t=AUkQ3X0U8R7NFpQA-0)).
 
## Author
 
Natali Shanava– Skillwill Front-End course