# Mohammad Danyal Khan — Portfolio (Flutter Web)

A single-page Flutter web portfolio built from your resume: hero, About,
Skills, Projects, Education, and Contact — all in one scrollable page with
a sticky nav bar that jumps to each section.

## Run it locally

You'll need the Flutter SDK installed (https://docs.flutter.dev/get-started/install).

```bash
cd danyal_portfolio
flutter pub get
flutter run -d chrome
```

## Build for deployment

```bash
flutter build web
```

This outputs a static site into `build/web/`. You can host that folder on
any static host — GitHub Pages, Netlify, Vercel, Firebase Hosting, etc.

For GitHub Pages specifically, since Flutter web deploys to a subpath, build with:

```bash
flutter build web --base-href "/your-repo-name/"
```

## Photo, resume, and social links

- Your headshot lives at `assets/images/profile.png` and is declared in
  `pubspec.yaml` under `flutter: assets:`.
- Your résumé PDF lives at `web/resume.pdf` — this is a static file (not a
  Flutter asset), so it's just copied as-is into `build/web/` and opened
  directly in a new tab via the "Download Resume" buttons.
- LinkedIn, GitHub, and email links are in `lib/data/portfolio_data.dart`
  (`linkedinUrl`, `githubUrl`, `email`) and power the icon buttons in the
  hero and Contact section.

To swap the photo or résumé later, just replace those two files with the
same names, or update the paths in `portfolio_data.dart`.

## Where to edit things

All the actual content (name, projects, skills, education, contact info)
lives in one place: `lib/data/portfolio_data.dart`. Edit that file to
update your info — you don't need to touch any of the widget files.

## Project structure

```
lib/
  main.dart                    entry point
  theme/app_theme.dart         colors, type styles, breakpoints
  data/portfolio_data.dart     all resume content (edit this to update info)
  widgets/
    nav_bar.dart                sticky top nav with scroll-to-section
    hero_section.dart            hero with animated "Dart class" signature element
    about_section.dart
    skills_section.dart
    projects_section.dart
    education_section.dart
    contact_section.dart
    footer.dart
    section_header.dart         shared section layout/heading
    tag_chip.dart                monospace skill/tech tags
    reveal_on_scroll.dart        fade+slide-in animation on scroll
  screens/home_screen.dart      assembles all sections
```

## Design notes

The visual identity leans into the fact that you're a Flutter/Dart
developer without leading with it: the hero now opens with your
photo and a conventional intro (name, role, one-line pitch, resume +
projects buttons, social icons) — the kind of first impression a
recruiter expects. The "class FlutterDeveloper { ... }" typed code
card moved to the About section as a smaller, secondary detail, so
the developer personality is still there without dominating the
first screen.

Palette is a light, corporate theme — warm ivory background (never
stark white), deep navy for primary actions and headings, muted
bronze for secondary emphasis and the "available for work" banner.

Update `PortfolioData.email`, `.phone`, and social links in
`portfolio_data.dart` if you add GitHub/LinkedIn later — a couple of
buttons in `contact_section.dart` are easy to extend once you have those URLs.
