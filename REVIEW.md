# Portfolio Review & Enhancement Plan

Reviewed: 2026-10-25. No source files have been changed. Each fix below is a suggestion, waiting for your approval.

## Summary

The production build succeeds, but `ng test` fails to compile and there are 10 bugs. Most of the bugs take a few lines each to fix. Bugs 1, 4 and 8 were confirmed by running the build and the tests.

Suggested order:

1. Bugs 1, 2, 3, 6, 7 (a few lines each)
2. Bug 5: make the contact form actually send messages
3. Compress the 2.7 MB About image
4. Add GitHub or demo links to the project cards, and add meta tags
5. Code quality, accessibility and housekeeping

---

## 1. Bugs

### Bug 1: the site icon is missing in the built site
`angular.json` (lines 23-26) copies `src/favicon.ico`, which doesn't exist, but not `public/`, where your icon is. `portfolio_icon.ico` doesn't appear in `dist/`.

```json
"assets": [
  { "glob": "**/*", "input": "public" },
  "src/assets"
],
```

### Bug 2: the footer's Quick Links don't work
`footer.component.ts` doesn't import `RouterLink`, so `routerLink="/about"` and the other links render with no `href`. Clicking them does nothing.

```ts
import { Component } from '@angular/core';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-footer',
  imports: [RouterLink],
  templateUrl: './footer.component.html',
  styleUrl: './footer.component.scss',
})
export class FooterComponent {
  currentYear = new Date().getFullYear();
}
```

### Bug 3: two headings are probably black on the dark background
Two headings have no text colour class, and nothing in the project sets a default text colour:
- `about.component.html` line 12: "About Me"
- `contact.component.html` line 13: "Let's Work Together"

Fix: add `text-white` to each `<h1>` class list.

### Bug 4: the `<script>` blocks in templates never run
Angular removes `<script>` tags from component templates. The `<script>` blocks at the bottom of `home`, `about`, `projects` and `footer` `.html` do nothing. The `.counter` and `.filter-btn` elements they look for don't exist anyway.

Fix: delete those `<script>` blocks. If you want scroll-reveal animations, move the logic into a small directive. The CSS `animate-fade-in-up` animation already works without them.

### Bug 5: the contact form doesn't send anything
`contact.component.ts` line 18 only runs `console.log`, so visitors' messages are lost and they get no feedback.

Fix: send the form to a free service such as Formspree, Web3Forms or EmailJS, and show a success or error message. Formspree example:

```ts
import { Component, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { FormsModule, NgForm } from '@angular/forms';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-contact',
  imports: [FormsModule, RouterLink],
  templateUrl: './contact.component.html',
  styleUrl: './contact.component.scss',
})
export class ContactComponent {
  private http = inject(HttpClient);
  activeFaq: number | null = null;
  status: 'idle' | 'sending' | 'sent' | 'error' = 'idle';

  toggleFaq(faqNumber: number) {
    this.activeFaq = this.activeFaq === faqNumber ? null : faqNumber;
  }

  onSubmit(form: NgForm) {
    if (!form.valid) return;
    this.status = 'sending';
    this.http.post('https://formspree.io/f/YOUR_FORM_ID', form.value, {
      headers: { Accept: 'application/json' },
    }).subscribe({
      next: () => { this.status = 'sent'; form.resetForm(); },
      error: () => { this.status = 'error'; },
    });
  }
}
```

This also needs `provideHttpClient()` added to `app.config.ts`, and a status message in the template.

### Bug 6: the "Twitter" button opens LinkedIn
`contact.component.html` line 178 links the Twitter icon to your LinkedIn URL. Use your X profile link or remove the button.

### Bug 7: the footer's social links go nowhere
`footer.component.html` lines 30 and 37 use `href="#"`. Use your real links:
- LinkedIn: `https://www.linkedin.com/in/abdallah-mokhtar-373a69104/`
- GitHub: `https://github.com/Abdallah-Mokhtar5`

### Bug 8: `ng test` fails to compile
`app.component.spec.ts` (lines 17-28) checks for a `title` property and an `<h1>` that no longer exist:
`TS2339: Property 'title' does not exist on type 'AppComponent'.`

Fix: delete the two tests "should have the 'my-portfolio' title" and "should render title". Also add `provideRouter([])` to the test setup, because `AppComponent` uses the router.

### Bug 9: a `<main>` inside another `<main>`
`app.component.html` has a `<main>` inside another `<main>`, which isn't valid HTML. It also uses a hard-coded height. Replace the whole file with:

```html
<div class="min-h-screen flex flex-col">
  <app-navbar></app-navbar>
  <main class="flex-grow">
    <router-outlet></router-outlet>
  </main>
  <app-footer></app-footer>
</div>
```

### Bug 10: the active link in the mobile menu is nearly unreadable
`navbar.component.html` lines 55-57 use `text-indigo-600` (dark) on the dark navy background. Replace `routerLinkActive="text-indigo-600 font-semibold"` with `routerLinkActive="text-blue-400 font-semibold"`.

---

## 2. Performance

- `src/assets/images/IMG-4587.jpg` is 2.7 MB but shown at only 256 px. Resize it to about 600 px and convert it to WebP (around 50 KB).
- Use Angular's `NgOptimizedImage` (`ngSrc` with `width`/`height`) for lazy loading, and add `priority` to the home profile picture.
- Replace the Unsplash project images with real screenshots. Talabat and Company Management use the same photo.

## 3. Content and credibility

- Add a GitHub repo or live demo link to each project card. Recruiters look for these first.
- Make your email and phone clickable: `<a href="mailto:abdalla.mokhtar55@gmail.com">` and `<a href="tel:+201142546876">`.
- Add a "Download CV" button (put the PDF in `public/`).
- Make the LinkedIn and GitHub links in Contact open in a new tab: `target="_blank" rel="noopener noreferrer"`.
- Use one job title everywhere. The home page says "Full Stack Web Developer", but the footer says "Full Stack .NET Developer".
- Replace the skill bars, which use made-up percentages, with tag lists or "years of experience".
- Make the About timeline a single column on phones; right now each card gets about half the screen width.
- Consider whether you want your personal phone number on a public site.

## 4. SEO and sharing

- Change `<title>MyPortfolio</title>` in `src/index.html` to something like `Abdallah Mokhtar | Full Stack .NET & Angular Developer`.
- Add a meta description and Open Graph tags to `src/index.html`:

```html
<meta name="description" content="Full Stack .NET & Angular developer based in Cairo. Projects, experience and contact.">
<meta property="og:title" content="Abdallah Mokhtar | Full Stack Developer">
<meta property="og:description" content="Full Stack .NET & Angular developer based in Cairo.">
<meta property="og:image" content="https://YOUR-DOMAIN/assets/images/personal-picturen.jpeg">
<meta name="twitter:card" content="summary_large_image">
```

- Give each page its own title by adding `title: 'About | Abdallah Mokhtar'` and so on to each route in `app.routes.ts`.
- If the site is hosted on Vercel, refreshing `/about` may return a 404. If it does, add `vercel.json`:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

## 5. Code quality

- The same `@keyframes fadeInUp`, `.bg-clip-text` and `html { scroll-behavior }` CSS is copied into five templates' `<style>` blocks. Move it once into `src/styles.scss` and delete the inline `<style>` blocks.
- The projects, skills, FAQ items and nav links are each written out by hand. Move them into arrays in the `.ts` files and render them with `@for`, so adding a project means adding one object.
- `navbar.component.ts` has three menu flags (`menuOpen`, `mobileMenuOpen`, `isMobileMenuOpen`) but only `menuOpen` is used. Delete the others.
- Replace the manual scroll-to-top subscription in `app.component.ts` with:
  ```ts
  provideRouter(routes, withInMemoryScrolling({ scrollPositionRestoration: 'top' }))
  ```
- In `navbar.component.html`, use `@if (menuOpen)` instead of `*ngIf`, and remove `CommonModule`.
- In `contact.component.ts`, type the form parameter as `NgForm` instead of `any`.
- The build warns that `@import "tailwindcss"` in `styles.scss` uses deprecated Sass syntax. Rename the file to `styles.css` (Tailwind v4 doesn't need Sass) and update `angular.json`.

## 6. Accessibility

- Respect `prefers-reduced-motion`. There are many constant pulse, bounce and float animations, and content starts at `opacity: 0`.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
  .animate-fade-in-up { opacity: 1 !important; }
}
```

- Add `aria-hidden="true"` to decorative SVG icons, and an `aria-label` to the icon-only social links (for example `aria-label="LinkedIn"`).
- Add `[attr.aria-expanded]="menuOpen"` to the hamburger button, and `[attr.aria-expanded]` to the FAQ buttons.

## 7. Housekeeping

- Replace the default Angular README with a description of the project, the tech stack, how to run it, and the live link.
- Rename `personal-picturen.jpeg`; the extra "n" looks like a typo. Update the reference in `home.component.html` too.
- Angular 19 is likely past its support window. Plan an upgrade with `ng update @angular/core @angular/cli`, one major version at a time.
