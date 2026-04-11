# Web Builder Code Blocks

Plain HTML / CSS / JS version of the testimonial + trust-indicator components,
ready to paste into any page builder (Webflow, GoHighLevel, WordPress custom
HTML block, etc.).

There are **three** blocks:

1. CSS stylesheet — paste into a `<style>` block or the builder's custom CSS area.
2. Custom HTML — paste into a custom HTML / embed block.
3. Custom JS — paste into a custom `<script>` block (optional; adds a subtle
   fade-in on scroll).

---

## 1) CSS Stylesheet

```css
/* ---------- Font ---------- */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

.tm-scope,
.tm-scope * {
  font-family: 'Poppins', sans-serif;
  box-sizing: border-box;
}

/* ---------- Testimonial grid ---------- */
.tm-grid {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;                 /* gap-6 */
  padding: 2rem 1rem;
}

/* ---------- Single card ---------- */
.tm-card {
  max-width: 20rem;            /* max-w-80 */
  width: 100%;
  background: #000;
  color: #fff;
  border-radius: 1rem;         /* rounded-2xl */
  overflow: hidden;
}

.tm-card__media {
  position: relative;
  overflow: hidden;
  border-radius: 1rem;
  margin-top: -1px;
}

.tm-card__media img {
  height: 270px;
  width: 100%;
  border-radius: 1rem;
  object-fit: cover;
  object-position: top;
  display: block;
  transition: transform 0.3s ease;
}

.tm-card__media:hover img {
  transform: scale(1.05);      /* hover:scale-105 */
}

.tm-card__media::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 15rem;               /* h-60 */
  pointer-events: none;
  background: linear-gradient(to top, #000 0%, rgba(0,0,0,0) 100%);
  z-index: 10;
}

.tm-card__body {
  padding: 0 1rem 1rem;        /* px-4 pb-4 */
}

.tm-card__quote {
  font-weight: 500;
  border-bottom: 1px solid #4b5563; /* border-gray-600 */
  padding-bottom: 1.25rem;     /* pb-5 */
  margin: 0;
}

.tm-card__name {
  margin-top: 1rem;
  margin-bottom: 0;
}

.tm-card__role {
  font-size: 0.875rem;         /* text-sm */
  font-weight: 500;
  margin: 0;
  background: linear-gradient(to right, #8B5CF6, #E0724A, #9938CA);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

/* ---------- Trust indicator (demo block) ---------- */
.tm-trust {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem 1rem;
}

.tm-trust__divider {
  display: flex;
  align-items: center;
}

.tm-trust__divider > .tm-trust__avatars {
  padding-right: 0.75rem;      /* pr-3 */
  border-right: 1px solid #d1d5db; /* divide-gray-300 */
}

.tm-trust__divider > .tm-trust__meta {
  padding-left: 0.75rem;       /* pl-3 */
}

.tm-trust__avatars {
  display: flex;
}

.tm-trust__avatars img {
  width: 3rem;                 /* w-12 */
  height: 3rem;                /* h-12 */
  border-radius: 9999px;
  border: 2px solid #fff;
  object-fit: cover;
  margin-left: -0.75rem;       /* -space-x-3 */
  transition: transform 0.2s ease;
  background: #e5e7eb;
}

.tm-trust__avatars img:first-child {
  margin-left: 0;
}

.tm-trust__avatars img:nth-child(1) { z-index: 1; }
.tm-trust__avatars img:nth-child(2) { z-index: 2; }
.tm-trust__avatars img:nth-child(3) { z-index: 3; }
.tm-trust__avatars img:nth-child(4) { z-index: 4; }

.tm-trust__avatars img:hover {
  transform: translateY(-4px);
}

.tm-trust__stars {
  display: flex;
  align-items: center;
}

.tm-trust__stars svg {
  width: 18px;
  height: 18px;
}

.tm-trust__score {
  color: #4b5563;              /* text-gray-600 */
  font-weight: 500;
  margin: 0 0 0 0.5rem;
}

.tm-trust__caption {
  font-size: 0.875rem;
  color: #6b7280;              /* text-gray-500 */
  margin: 0;
}

.tm-trust__caption strong {
  font-weight: 500;
  color: #1f2937;              /* text-gray-800 */
}

/* ---------- Optional scroll reveal ---------- */
.tm-reveal {
  opacity: 0;
  transform: translateY(16px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.tm-reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}
```

---

## 2) Custom HTML Block

```html
<section class="tm-scope">
  <!-- Trust indicator -->
  <div class="tm-trust">
    <div class="tm-trust__divider">
      <div class="tm-trust__avatars">
        <img src="https://images.unsplash.com/photo-1633332755192-727a05c4013d?q=80&w=200" alt="User 1">
        <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?q=80&w=200" alt="User 2">
        <img src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?q=80&w=200&h=200&auto=format&fit=crop" alt="User 3">
        <img src="https://randomuser.me/api/portraits/men/75.jpg" alt="User 4">
      </div>
      <div class="tm-trust__meta">
        <div class="tm-trust__stars">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#FACC15" stroke="#FACC15" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 2 3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01z"/></svg>
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#FACC15" stroke="#FACC15" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 2 3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01z"/></svg>
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#FACC15" stroke="#FACC15" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 2 3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01z"/></svg>
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#FACC15" stroke="#FACC15" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 2 3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01z"/></svg>
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#FACC15" stroke="#FACC15" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 2 3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01z"/></svg>
          <p class="tm-trust__score">5.0</p>
        </div>
        <p class="tm-trust__caption">Trusted by <strong>100,000+</strong> users</p>
      </div>
    </div>
  </div>

  <!-- Testimonial cards -->
  <div class="tm-grid">
    <article class="tm-card tm-reveal">
      <div class="tm-card__media">
        <img src="https://images.unsplash.com/photo-1633332755192-727a05c4013d?q=80&w=600" alt="">
      </div>
      <div class="tm-card__body">
        <p class="tm-card__quote">&ldquo;Radiant made undercutting all of our competitors an absolute breeze.&rdquo;</p>
        <p class="tm-card__name">&mdash; John Doe</p>
        <p class="tm-card__role">Content Marketing</p>
      </div>
    </article>

    <article class="tm-card tm-reveal">
      <div class="tm-card__media">
        <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?q=80&w=600" alt="">
      </div>
      <div class="tm-card__body">
        <p class="tm-card__quote">&ldquo;Radiant made undercutting all of our competitors an absolute breeze.&rdquo;</p>
        <p class="tm-card__name">&mdash; John Doe</p>
        <p class="tm-card__role">Content Marketing</p>
      </div>
    </article>

    <article class="tm-card tm-reveal">
      <div class="tm-card__media">
        <img src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?q=80&w=600&h=600&auto=format&fit=crop" alt="">
      </div>
      <div class="tm-card__body">
        <p class="tm-card__quote">&ldquo;Radiant made undercutting all of our competitors an absolute breeze.&rdquo;</p>
        <p class="tm-card__name">&mdash; John Doe</p>
        <p class="tm-card__role">Content Marketing</p>
      </div>
    </article>
  </div>
</section>
```

---

## 3) Custom JS Block (optional)

Drops in a lightweight IntersectionObserver so each card fades up as it enters
the viewport. Remove this block if your builder already provides animations.

```html
<script>
  (function () {
    var targets = document.querySelectorAll('.tm-scope .tm-reveal');
    if (!targets.length) return;

    if (!('IntersectionObserver' in window)) {
      targets.forEach(function (el) { el.classList.add('is-visible'); });
      return;
    }

    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          io.unobserve(entry.target);
        }
      });
    }, { threshold: 0.15 });

    targets.forEach(function (el) { io.observe(el); });
  })();
</script>
```

---

## Paste order

1. CSS block → theme / custom CSS area (or inside a `<style>` tag at the top of the embed).
2. HTML block → custom HTML / embed widget.
3. JS block → footer scripts area (or inline after the HTML).

All class names are prefixed with `tm-` and scoped under `.tm-scope` so they
will not collide with other styles on your page.
