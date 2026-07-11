# Mr.-tushar-
hello
/* ==========================================================================
   TUSHAR VAID — PORTFOLIO STYLES
   Design tokens: deep charcoal-indigo background, violet primary accent,
   teal secondary accent. Inter for body/UI, Poppins for display headlines.
   ========================================================================== */

:root {
  /* Color tokens */
  --bg: #0d1321;
  --bg-alt: #101729;          /* trust strip band */
  --card: #1a2138;
  --card-border: #2a2f4a;
  --text-heading: #f5f7fa;
  --text-body: #a9b1c3;
  --accent-violet: #7b61ff;
  --accent-violet-soft: rgba(123, 97, 255, 0.15);
  --accent-teal: #2dd4bf;
  --accent-teal-soft: rgba(45, 212, 191, 0.15);

  /* Type */
  --font-display: 'Poppins', 'Inter', sans-serif;
  --font-body: 'Inter', sans-serif;

  /* Layout */
  --container-width: 1160px;
  --radius-lg: 20px;
  --radius-md: 14px;
  --radius-sm: 10px;
}

/* ---------- RESET ---------- */
* { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  * { animation-duration: 0.001ms !important; transition-duration: 0.001ms !important; }
}

body {
  background: var(--bg);
  color: var(--text-body);
  font-family: var(--font-body);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }

.container {
  width: 100%;
  max-width: var(--container-width);
  margin: 0 auto;
  padding: 0 24px;
}

.accent-violet { color: var(--accent-violet); }
.accent-teal { color: var(--accent-teal); }

/* Visible keyboard focus for accessibility */
a:focus-visible,
button:focus-visible {
  outline: 2px solid var(--accent-teal);
  outline-offset: 3px;
  border-radius: 4px;
}

/* ---------- BUTTONS ---------- */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 13px 28px;
  border-radius: 999px;
  font-family: var(--font-body);
  font-weight: 600;
  font-size: 0.95rem;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, color 0.2s ease;
  cursor: pointer;
  border: 1.5px solid transparent;
}

.btn--primary {
  background: var(--accent-violet);
  color: #ffffff;
  box-shadow: 0 8px 24px rgba(123, 97, 255, 0.35);
}

.btn--primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 28px rgba(123, 97, 255, 0.45);
}

.btn--ghost {
  background: transparent;
  color: var(--accent-teal);
  border-color: var(--accent-teal);
}

.btn--ghost:hover {
  background: var(--accent-teal-soft);
  transform: translateY(-2px);
}

/* ==========================================================================
   NAVBAR
   ========================================================================== */
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(13, 19, 33, 0.85);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--card-border);
}

.navbar__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 72px;
}

.navbar__logo {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.25rem;
  color: var(--text-heading);
}

.navbar__nav {
  display: flex;
  gap: 36px;
}

.navbar__link {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--text-body);
  transition: color 0.2s ease;
  position: relative;
}

.navbar__link:hover { color: var(--accent-teal); }

.navbar__toggle {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 32px;
  height: 32px;
  background: none;
  border: none;
  cursor: pointer;
}

.navbar__toggle span {
  display: block;
  height: 2px;
  width: 100%;
  background: var(--text-heading);
  border-radius: 2px;
  transition: transform 0.25s ease, opacity 0.25s ease;
}

/* ==========================================================================
   HERO
   ========================================================================== */
.hero {
  padding: 88px 0 72px;
}

.hero__inner {
  display: grid;
  grid-template-columns: 1.15fr 0.85fr;
  align-items: center;
  gap: 56px;
}

.hero__greeting {
  color: var(--text-body);
  font-size: 1.05rem;
  margin-bottom: 8px;
}

.hero__name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(2.2rem, 4.5vw, 3.4rem);
  color: var(--text-heading);
  line-height: 1.15;
}

.hero__role {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: clamp(1.05rem, 2vw, 1.3rem);
  color: var(--text-heading);
  margin-top: 14px;
  line-height: 1.5;
}

.hero__divider {
  display: block;
  width: 72px;
  height: 4px;
  background: var(--accent-teal);
  border-radius: 4px;
  margin: 22px 0;
}

.hero__bio {
  font-size: 1rem;
  color: var(--text-body);
  max-width: 520px;
  margin-bottom: 32px;
}

.hero__actions {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.hero__photo-wrap {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero__glow {
  position: absolute;
  width: 88%;
  height: 88%;
  border-radius: 32px;
  background: linear-gradient(135deg, var(--accent-violet), var(--accent-teal));
  filter: blur(48px);
  opacity: 0.45;
  z-index: 0;
}

.hero__photo {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 380px;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: var(--radius-lg);
  border: 1px solid var(--card-border);
}

/* ==========================================================================
   TRUST STRIP
   ========================================================================== */
.trust-strip {
  background: var(--bg-alt);
  border-top: 1px solid var(--card-border);
  border-bottom: 1px solid var(--card-border);
  padding: 26px 0;
}

.trust-strip__inner {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-evenly;
  align-items: center;
  gap: 20px;
}

.trust-strip__item {
  font-family: var(--font-body);
  font-weight: 500;
  font-size: 0.9rem;
  color: var(--text-body);
  opacity: 0.7;
  letter-spacing: 0.02em;
  transition: color 0.2s ease, opacity 0.2s ease;
}

.trust-strip__item:hover {
  color: var(--accent-teal);
  opacity: 1;
}

/* ==========================================================================
   ABOUT
   ========================================================================== */
.about { padding: 96px 0; }

.about__inner {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 56px;
  align-items: start;
}

.about__services {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.service-card {
  background: var(--card);
  border: 1px solid var(--card-border);
  border-radius: var(--radius-md);
  padding: 26px;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.service-card:hover {
  transform: translateY(-3px);
  border-color: var(--accent-violet);
}

.service-card__icon {
  width: 46px;
  height: 46px;
  border-radius: 12px;
  background: var(--accent-violet-soft);
  color: var(--accent-violet);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 16px;
}

.service-card__icon svg { width: 22px; height: 22px; }

.service-card__title {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1.05rem;
  color: var(--text-heading);
  margin-bottom: 8px;
}

.service-card__desc {
  font-size: 0.92rem;
  color: var(--text-body);
}

.section-heading {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(1.7rem, 3vw, 2.2rem);
  color: var(--text-heading);
  margin-bottom: 20px;
}

.section-heading--center { text-align: center; margin-bottom: 10px; }

.section-subheading {
  text-align: center;
  max-width: 560px;
  margin: 0 auto 48px;
  color: var(--text-body);
}

.about__bio {
  font-size: 1rem;
  color: var(--text-body);
  margin-bottom: 36px;
  max-width: 520px;
}

.stats {
  display: flex;
  gap: 40px;
  flex-wrap: wrap;
  margin-bottom: 32px;
}

.stat__number {
  display: block;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 2rem;
  color: var(--accent-teal);
}

.stat__label {
  display: block;
  font-size: 0.85rem;
  color: var(--text-body);
  margin-top: 4px;
}

.about__photo {
  width: 96px;
  height: 96px;
  object-fit: cover;
  border-radius: 50%;
  border: 2px solid var(--accent-teal);
}

/* ==========================================================================
   PROJECTS
   ========================================================================== */
.projects { padding: 96px 0; background: var(--bg-alt); }

.projects__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}

.project-card {
  background: var(--card);
  border: 1px solid var(--card-border);
  border-radius: var(--radius-md);
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
}

.project-card:hover {
  transform: translateY(-6px);
  border-color: var(--accent-teal);
  box-shadow: 0 20px 40px rgba(45, 212, 191, 0.18);
}

.project-card__image {
  width: 100%;
  aspect-ratio: 16 / 10;
  background: linear-gradient(135deg, rgba(123, 97, 255, 0.25), rgba(45, 212, 191, 0.2));
}

.project-card__image--placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-body);
  font-size: 0.85rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.project-card__body { padding: 24px; }

.project-card__title {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1.05rem;
  color: var(--text-heading);
  margin-bottom: 10px;
}

.project-card__desc {
  font-size: 0.9rem;
  color: var(--text-body);
  margin-bottom: 18px;
}

.project-card__link {
  font-weight: 600;
  font-size: 0.9rem;
  color: var(--accent-violet);
  transition: color 0.2s ease;
}

.project-card__link:hover { color: var(--accent-teal); }

/* ==========================================================================
   CONTACT / FOOTER
   ========================================================================== */
.contact { padding: 100px 0 0; text-align: center; }

.contact__inner { max-width: 640px; margin: 0 auto; padding-bottom: 60px; }

.contact__cta { margin-top: 8px; }

.contact__socials {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin: 32px 0 18px;
}

.social-icon {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 1px solid var(--card-border);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-body);
  transition: color 0.2s ease, border-color 0.2s ease, transform 0.2s ease;
}

.social-icon svg { width: 20px; height: 20px; }

.social-icon:hover {
  color: var(--accent-teal);
  border-color: var(--accent-teal);
  transform: translateY(-2px);
}

.contact__details {
  font-size: 0.95rem;
  color: var(--text-body);
}

.contact__details a:hover { color: var(--accent-teal); }

.footer {
  border-top: 1px solid var(--card-border);
  padding: 24px 0;
  text-align: center;
}

.footer p {
  font-size: 0.85rem;
  color: var(--text-body);
  opacity: 0.7;
}

/* ==========================================================================
   RESPONSIVE — tablet
   ========================================================================== */
@media (max-width: 900px) {
  .hero__inner { grid-template-columns: 1fr; }
  .hero__photo-wrap { order: -1; margin-bottom: 16px; }
  .hero__photo { max-width: 280px; margin: 0 auto; }
  .hero__text { text-align: center; }
  .hero__divider { margin-inline: auto; }
  .hero__actions { justify-content: center; }
  .hero__bio { margin-inline: auto; }

  .about__inner { grid-template-columns: 1fr; }
  .about__bio { margin-inline: auto; }
  .stats { justify-content: center; }
  .about__photo { margin: 0 auto; }

  .projects__grid { grid-template-columns: repeat(2, 1fr); }
}

/* ==========================================================================
   RESPONSIVE — mobile (~375px)
   ========================================================================== */
@media (max-width: 640px) {
  .navbar__nav {
    position: absolute;
    top: 72px;
    left: 0;
    right: 0;
    background: var(--bg);
    border-bottom: 1px solid var(--card-border);
    flex-direction: column;
    align-items: center;
    gap: 0;
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease;
  }

  .navbar__nav.is-open { max-height: 260px; }

  .navbar__nav .navbar__link {
    width: 100%;
    text-align: center;
    padding: 16px 0;
    border-bottom: 1px solid var(--card-border);
  }

  .navbar__toggle { display: flex; }

  .navbar__toggle.is-open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
  .navbar__toggle.is-open span:nth-child(2) { opacity: 0; }
  .navbar__toggle.is-open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

  .hero { padding: 48px 0 56px; }
  .hero__actions { flex-direction: column; align-items: stretch; }
  .btn { text-align: center; }

  .trust-strip__inner { justify-content: center; gap: 16px 24px; }

  .about { padding: 64px 0; }
  .projects { padding: 64px 0; }
  .projects__grid { grid-template-columns: 1fr; }

  .stats { gap: 28px; justify-content: space-between; }
  .stat__number { font-size: 1.6rem; }

  .contact { padding-top: 64px; }
  
}

