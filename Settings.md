> ***
> This page may not reflect the latest version. See https://github.com/nliautaud/p01contact/releases for the latest changelog.
> ***

The configuration panel containing the following settings is displayed using :

```php
echo $p01contact->panel();
```

In GetSimple, access it from the admin panel, in the _Plugins_ tab.

## Enable

When disabled, the forms are displayed and all the process are executed (fields verifications, etc...) but finally, instead of sending the mail a message "Plugin disabled" is displayed.

## Default email

Email used for default forms. Prevails to the one defined in code.

A default email defined trough code, as in the following example, may be indicated in italic below. In GetSimple, this is for example set to the admin email.

```php
$p01contact->default_email = 'email@domain.ext';
```

To send a mail, a form need at least one valid email address defined in the tag, in code or in settings. 

## Language

The language used in forms. Prevails to the one defined in code.
List of existing translations, those beginning with "~" are partially translated.

The default language is English, or may be set trough code as in the following example. in GetSimple, this is defined according to the CMS language settings.

```php
$p01contact->default_lang = 'fr';
```

## Messages minimum length

Minimum number of characters to write in message fields to be valid.

This setting does not affect the textarea fields.

## Default parameters

This setting let you defining the form structure used when no structure has been set in tag, in other words default tags.

Use the form construction syntax described above.

## Fields checklists

Blacklist : indicating values that must not be present in the field to send email.\\ 
Whitelist : indicating possibles values required for the field to send email.

All values must be separated by commas.

## Debug mode

The debug mode disable mail sending and display p01-contact object data structure. If a form is posted, it display data sent and the email that would have been sent.
