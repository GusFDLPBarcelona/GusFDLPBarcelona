# Inside Tangoneta

[Castellano](README.md) · **English**

A website in three languages with online registration for an international tango event, and the admin panel that runs it. **The names, texts and data in these videos are made up.** The panel is in Spanish and Italian, the languages of the people who use it.

**[Visit the site](https://tangoneta.com)** · Angular 21 · TypeScript · Firebase

[Registrations](#registrations) · [Texts](#texts-in-three-languages) · [Programme](#programme) · [Team](#team) · [Prices](#prices) · [Signing in](#signing-in) · [How it works](#how-it-works-inside)

---

## Registrations

Each request comes from the form on the website. It can be filtered by status or role, opened, given an **internal note** and marked as answered, paid or cancelled.

![Unanswered requests are filtered, one is opened, a note is added and it is marked as answered](panel-inscripciones.gif)

---

## Texts in three languages

Spanish, English and Italian are edited **together, on the same screen**. If a translation is missing, the panel says so.

![The panel warns that a translation is missing, it is typed in and the warning goes away](panel-textos.gif)

---

## Programme

When the date changes, **the name of the day corrects itself in all three languages**.

![The date of a day is changed and its name goes from Friday to Thursday in all three languages](panel-programa.gif)

---

## Team

People are added and reordered with the arrows, just as they will appear on the website.

![One person is moved up the list and another is added](panel-equipo.gif)

---

## Prices

If someone tries to leave with unsaved changes, **the panel asks first**.

![A price is changed, someone tries to leave and the panel warns about unsaved changes](panel-precios.gif)

---

## Signing in

The panel can be switched between Spanish and Italian from the very first screen.

![The language of the sign-in screen is changed and the panel is opened](panel-entrar.gif)

---

## How it works inside

- **A registration is not lost if the email fails.** It is saved first, and then the confirmation is sent, in the language the person read the site in. If it does not go out, the panel flags it.
- **Anyone can register, but nobody outside can read the registrations.** That is decided by the database rules, which also check the data before accepting it.
- **Having an account is not enough to get into the panel.** You have to be on the administrators list, and that list cannot be changed from the website.
- **The texts do not go blank if the database fails.** The site shows the ones it ships with.
- **Two people can write notes at the same time without overwriting each other.** Each note is saved separately.
- **People who only visit the site never download the panel.** Its code is loaded only when someone opens it.

---

[← Back to my profile](https://github.com/GusFDLPBarcelona/GusFDLPBarcelona/blob/main/README.en.md)
