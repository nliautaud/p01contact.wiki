p01contact supports localization of the forms, messages and administrative infos.

Languages are defined by their [ISO 639-1](https://wikipedia.org/wiki/ISO_639-1) two-letters code.

The language of default forms, administrative panels and received mails can be defined trough code with `P01contact->default_lang`. This variable is set to the CMS language when used as a plugin. This value can be overrided in the [settings](settings) to one of the available translations.

Additionally each form can be called in a distinct language, for example for a multi-language site, by filling in the language parameter. For example in [tags syntax](syntax) : 

    (% contact fr %)

Bundled languages : 

- English / French (official)
- Bulgarian
- Czech
- Danish
- German
- Georgian / Kartuli
- Italian
- Lithuanian
- Macedonian
- Dutch
- Norwegian
- Polish
- Romanian
- Russian
- Slovak
- Serbian
- Spanish
- Swedish

> Some languages files are not up to date for version 1 and 1.1, see [Translations for v1](https://github.com/nliautaud/p01contact/issues/18).

## Adding a language, improving translations

The languages files are located in the `lang/` directory.

Each file is named as a [ISO 639-1](https://wikipedia.org/wiki/ISO_639-1) two-letters code, and contains a list of strings defined by a *string key*. For example, in the english file, the key `sent` would be associated to the string `Email sent`.

The two main files that should be used as reference to populate the other languages are the `English (en)` and `French (fr)` ones.

The top of the files should contain authors, modified date and compatibility information. Credit yourself here.

### On Github

- Browse to https://github.com/nliautaud/p01contact/tree/master/p01-contact/lang
> From version 1.1 language files will be defined in `YAML`. Until this version is released, prefer using the 1.1 branch and editing the translations in `yml` files : https://github.com/nliautaud/p01contact/tree/1.1/p01-contact/lang
- Open a file and use the *Edit this file* button, or create a new file with *Create a new file*.
- Make changes, describe your modifications and *Commit changes*.

or

- Fork the project, commit your changes and create a Pull request.