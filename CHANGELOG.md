# Changelog

All notable changes to this module are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versioning follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.8] - 2026-12-14

### Added

- **Latvian and Estonian translations.** The module now ships in Polish and eleven more
  languages.

### Fixed

- **Screen titles are translated.** The title passed to the panel was plain English text.

## [0.1.7] - 2026-12-10

### Added

- **Translations in nine languages**: French, Spanish, Italian, German, Czech, Portuguese
  (Portugal), Ukrainian, Lithuanian and Slovak, in `translations/<locale>/`.

## [0.1.6] - 2026-11-26

### Fixed

- **Product slides**: the "Say it differently on this slide" switch was always off
  when the screen opened, so saving again erased the slide's own heading, sentence,
  price, photo and button addresses. The switch now starts on whenever the slide
  has any of them.

### Changed

- **Buttons**: the button address is set separately for each language, so the
  English page can link to English pages. An address saved before applies to every
  language, so nothing changes until you edit it.

## [0.1.5] - 2026-11-16

### Changed

- New module logo: the letter Q in the project gradient.
- Files in `src/` stop when opened directly instead of through PrestaShop.

## [0.1.4] - 2026-11-15

### Security

- **Button links accept only `http`, `https`, `mailto`, `tel` and addresses within the
  shop.** A `javascript:` address is not saved and is not shown.
- **Background image and poster addresses accept only `http`, `https` and addresses
  within the shop.** Characters that could break out of the style attribute are
  encoded, so a file name like `photo (1).jpg` still works.

## [0.1.3] - 2026-11-15

### Security

- Every back-office screen of the module checks the employee's permissions. Before,
  any logged-in employee, whatever their profile, could change the home page slides.
  The screens now belong to the module's own menu tab (`AdminQuinceSlider`): grant it
  to a profile under **Advanced Parameters → Team → Permissions**. SuperAdmin needs
  nothing. A profile that had access through the hidden `AdminQuince` tab needs access
  to this tab now.

## [0.1.2] - 2026-11-10

### Added

- Polish translation of every text the module shows, in the back office and in the shop.

## [0.1.1] - 2026-11-10

### Fixed

- The countdown on a slide now counts. A slide with an end date shows the days, hours
  and minutes left in the corner of the slide (above the content on narrow screens)
  and hides it once the date has passed. In 0.1.0 the date could be set, but the
  slide showed an empty box. A date already in the past is not put on the page.

## [0.1.0] - 2026-11-10

First public release.

### Added

- A band of slides placed in a column of a Quince Engine home page section, through
  the `displayQuinceHomeSlider` hook.
- Four kinds of background: a colour, a gradient, a photo with an optional faded
  edge, or a muted YouTube or Vimeo video with a still image shown while it loads.
- Slide content: a line above the heading, the heading, a sentence, up to four short
  claims, a price with the price before and up to two buttons.
- Slides about a product: the name, the sentence, the price, the photo and the button
  address come from the catalogue, unless the shop types its own.
- Layout across the slide or in a panel, aligned left or centred, with a photo beside
  the text.
- Band settings: height, full or page width, automatic rotation with seconds per slide,
  arrows and dots.
- Back office screen with slides reordered by dragging.
- Declared dependency on Quince Engine.
