# Drupal 10 Callback Modal Form

## Description
Lightweight AJAX-based callback form for Drupal 10.
No Webform. No Form API. Built for performance and frontend control.

---

## Features
- Modal-based phone callback form
- AJAX submission
- Custom phone validation (JS)
- Controller-based backend processing
- No external Drupal modules required

---

## Requirements
- Drupal 10.x
- Custom theme for modal markup

---

## Installation
1. Place module in `modules/custom/callback_phone`
2. Enable module
3. Attach modal markup in theme
4. Customize JS if needed
5. **OPTIONAL:** To output it as a modal window you can download and plug in the .js file offered in `themes (theme-level modal example)` folder

---

## Architecture
- Backend: Drupal 10 Controller + JSON responses
- Frontend: JavaScript (no jQuery, no frameworks)
- Validation: Custom client-side phone validation

---

## Notes
This module is intentionally minimal and designed for real-world frontend-driven projects.

The `themes (theme-level modal example)` directory contains an example of theme-level
JavaScript used to render the form as a modal window. The module itself does not depend on it.

---

## License
MIT