# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive recipe page for a simple omelette: hero image, introduction, preparation times, ingredients, step-by-step instructions and a nutrition table. It renders full-bleed on phones and as a centred card from tablet width up, matching all three Figma layouts.

### Screenshot

![Recipe page as a centred card at desktop width](./screenshot.jpg)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/recipe-page-with-semantic-lists-accessible-table-and-figma-tokens-M04KMov3TN)
- Repository: [GitHub](https://github.com/Avi-E-Koenig/recipe-page)
- Live Site URL: [avi-e-koenig.github.io/recipe-page](https://avi-e-koenig.github.io/recipe-page/)

## My process

Values come from the Figma file (colors, two font families, four text presets, the spacing scale and radii). I verified the build by measuring every section against the Figma frames at mobile (375px), tablet (768px) and desktop (1440px).

### Built with

- Semantic HTML5 markup (`article`, `header`, labelled `section`s, `ul`/`ol`, `table`)
- CSS custom properties mirroring the Figma tokens
- CSS Grid
- Mobile-first layout with one breakpoint (full-bleed → card)
- Self-hosted fonts (Outfit variable + Young Serif)

### What I learned

**Pick the element for the content, not for the look.** The ingredients and preparation times are unordered lists, the instructions are an ordered list (so screen readers announce "3 of 6"), and the nutrition data is a real table with row headers:

```html
<table class="nutrition" aria-describedby="nutrition-desc">
  <caption class="visually-hidden">
    Nutritional values per serving
  </caption>
  <tbody>
    <tr>
      <th scope="row">Calories</th>
      <td>277kcal</td>
    </tr>
  </tbody>
</table>
```

**One expression for two design widths.** The card is 616px on the 768px tablet frame and 736px on desktop. Both come from the same rule, so there is no tablet breakpoint:

```css
.recipe {
  width: min(46rem, 100% - 9.5rem);
}
```

**Custom bullets without losing list semantics.** The design's 4px dots come from `li::before`, with a `--dot-color` custom property so the preparation box can switch to rose while ingredients stay brown. The lists keep `role="list"` because removing list styles drops their semantics in Safari.

### What tripped me up

**Dividers pushed everything down.** My first build was 5px taller than the design (1705 vs 1700). In Figma the divider lines take no space, but each CSS `border` adds 1px: two section dividers plus three table rows. Subtracting the border width from the neighbouring padding fixed all three breakpoints at once:

```css
.recipe__section + .recipe__section {
  padding-top: calc(var(--space-400) - var(--divider-width));
  border-top: var(--divider);
}
```

**The hero image behaves differently per breakpoint.** On mobile it scales naturally (375×171), but on tablet the 300px-tall slot is narrower than the image's aspect ratio. A fixed height with `object-fit: cover` from the tablet breakpoint keeps it cropped instead of squashed.

### Continued development

- Style `::marker` for the bullets as well, once browser support for sizing markers is consistent, instead of drawing dots with `::before`.
- Add `Recipe` structured data (JSON-LD) so search engines can show times and nutrition.

### Useful resources

- [MDN – `<table>` accessibility](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Advanced#tables_for_visually_impaired_users) - Row headers with `scope` and captions.
- [MDN – `::marker`](https://developer.mozilla.org/en-US/docs/Web/CSS/::marker) - Which properties a list marker accepts.

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the structure and reviewed the result; Claude drafted the markup and CSS, pulled exact values from the Figma file, and ran the checks.
- Verification was tool-driven: computed-geometry comparison against the three Figma frames, screenshots from 320px to 1440px, and WCAG contrast calculations (every pair at least 5.85:1).
- The geometry comparison caught the 5px divider drift, which was invisible in screenshots.

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
