# Les Ruches de l'Ouest - Artisanal Honey Producer

A multi-page website for a local honey producer in Brittany. This project marks my transition from pure CSS to **SASS**, implementing modular styles and advanced layout techniques like CSS Grid and Flexbox.

## Technical Highlights

- **SASS Architecture:** Organized with partials (`_variables.scss`, `_mixins.scss`) and modular layout files for better maintainability.
- **Modern Layouts:** Uses **CSS Grid** for the product catalog and **Flexbox** for the navigation and presentation sections.
- **Reusable Components:** Implemented SCSS `@mixins` for buttons, banners, and typography to ensure design consistency.
- **Multi-page Navigation:** Fully functional links between Home and Product pages.

##  Built with

- **HTML5** (Semantic structure)
- **SASS / SCSS** (Modular styling)
- **CSS Grid & Flexbox**
- **Google Fonts API** (Integration of 'Rubik' and 'Momo Signature')

## What I learned from this project

### 1. Mastering SASS Mixins
Instead of repeating code, I created a `_mixins.scss` file to manage complex styles. For example, my button logic includes transitions and hover effects in one place:

```scss
@mixin button {
  background-color: #49311A;
  border-radius: 30px;
  transition: background-color 0.3s ease, transform 0.2s ease;
  
  &:hover {
    transform: scale(1.1);
  }
}
```

2. Grid for Product Displays
I used grid-template-columns: repeat(3, 1fr) to create a professional-looking shop interface that remains clean and organized.

3. Maintaining a Design System
By using a _variables.scss file, I ensured that the "honey" color palette (#3E2500, #F4D09C) and typography remained consistent across all pages.

Author
GitHub - @m4nnnn
