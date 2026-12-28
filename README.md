# Parent Teacher Conference Form

A responsive parent-teacher conference sign-up form built with plain HTML and CSS. I designed and coded this project myself
[Leia em português](README.pt-BR.md)

![Preview of the Parent Teacher Conference Form](preview.png)

## What it does

- Collects the student's name and grade, the parent or guardian's name, a preferred contact method and optional notes.
- Checks the required fields in the browser, with no JavaScript.
- Uses a custom animated radio button for the contact method.
- Keeps the form centered and readable on any screen size.

## Run it

1. Download or clone this repository.
2. Open `index.html` in your browser.

Open `showcase.html` to see the live form next to its source code.

## Files

| File | Description |
| --- | --- |
| `index.html` | The form markup |
| `styles.css` | All the styling |
| `showcase.html` | The live form next to its code, in one page |
| `preview.png` | The screenshot shown above |

## What I practiced

- **Form structure:** `fieldset` and `legend` group related fields, and each `label` is linked to its input with `for` and `id`.
- **Built-in validation:** `required`, `type="number"` and `placeholder`.
- **A custom radio button:** `appearance: none`, a `::before` dot, `:checked`, `transform` and `transition`.
- **Precise selectors:** `label:not(.contact-method)` and `input:not(.contact-method-radio-btn)`.
- **A flexible container:** `width: 80%`, `max-width: 600px` and `margin: 20px auto`.
- **Interactive states:** a `:hover` color on the submit button.
- A responsive parent-teacher conference sign-up form built with plain. 
## Credits

(https://www.freecodecamp.org/). The workshop idea comes from their Responsive Web Design curriculum.
