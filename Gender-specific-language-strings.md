In some languages a sentence changes with the gender of the person it talks about. In Czech, "The password you entered is too short" is *Zadal jste příliš krátké heslo* to a man and *Zadala jste příliš krátké heslo* to a woman.

Genders can show members wording that matches the gender they chose in their profile. A translator adds a small file for each gender that needs different wording, holding only the strings that change. Everything else keeps coming from the normal language pack.

## Who sees it

The wording follows the **person reading the page**:

- A member who chose a gender sees that gender's strings, if their board language has a file for it.
- Guests, members with **None Specified**, and languages without a file see the normal wording.

Wording about *another* member, such as "Posted" next to someone else's post, isn't supported. phpBB uses one string for the whole page, so a topic with posts by men and women can't show both forms.

## Where the files go

```
ext/phpbbmodders/genders/language/<language>/gendered/<gender>.php
```

- `<language>` is the language pack's folder name, such as `cs` or `de_x_sie`.
- `<gender>` is the gender's identifier from the table below.

Only the reader's own language is used. A board whose default is English won't apply a Czech file to an English reader, and a Czech reader with no Czech file sees the normal Czech text.

There's no on/off switch. To stop using a file, delete it.

| Identifier | Gender |
|---|---|
| `fa-mars` | Male |
| `fa-venus` | Female |
| `fa-intersex` | Intersex |
| `fa-mars-double` | Mars Double |
| `fa-mars-stroke` | Mars Stroke |
| `fa-mars-stroke-h` | Mars Stroke H |
| `fa-mars-stroke-v` | Mars Stroke V |
| `fa-mercury` | Mercury |
| `fa-neuter` | Neuter |
| `fa-transgender` | Transgender |
| `fa-transgender-alt` | Transgender Alt |
| `fa-venus-double` | Venus Double |
| `fa-venus-mars` | Venus Mars |
| `fa-genderless` | Genderless |

Each gender reads only its own file. When several genders use the same wording, copy the file under each name.

## File format

A normal phpBB language file. Put in only the keys whose wording changes:

```php
<?php
/**
 *
 * Genders extension for the phpBB Forum Software package
 * Czech wording for members who chose Female
 *
 * @license GNU General Public License, version 2 (GPL-2.0)
 *
 */

if (!defined('IN_PHPBB'))
{
	exit;
}

if (empty($lang) || !is_array($lang))
{
	$lang = [];
}

$lang = array_merge($lang, [
	'TOO_SHORT_NEW_PASSWORD'	=> 'Zadala jste příliš krátké heslo.',
	'TOO_SHORT_USER_PASSWORD'	=> 'Zadala jste příliš krátké heslo.',
]);
```

Save it as UTF-8 without a BOM, like any phpBB language file.

Keys can come from any language file: phpBB's own (`common.php`, `ucp.php`, `posting.php`, ...) or another extension's. Copy the key exactly from that file.

## Examples

### Czech, where the language pack is written for men

If the Czech pack already uses the masculine form, only women need a file:

```
language/cs/gendered/fa-venus.php
```

holding the feminine forms, as in the example above. Men keep the normal pack text. If other genders should get the feminine wording too, copy the file as, for example, `fa-venus-double.php`.

### A language pack written with a neutral form

If the pack uses a neutral form such as *Zadal(a) jste příliš krátké heslo.*, add a file for each side:

`language/cs/gendered/fa-mars.php`

```php
$lang = array_merge($lang, [
	'TOO_SHORT_NEW_PASSWORD'	=> 'Zadal jste příliš krátké heslo.',
]);
```

`language/cs/gendered/fa-venus.php`

```php
$lang = array_merge($lang, [
	'TOO_SHORT_NEW_PASSWORD'	=> 'Zadala jste příliš krátké heslo.',
]);
```

Everyone else keeps the neutral form.

### Strings with plural forms

Some phpBB strings are arrays with one entry per plural form. A file replaces the whole array, so include every form, not only the ones that change:

```php
$lang = array_merge($lang, [
	'EXAMPLE_PLURAL_KEY'	=> [
		1	=> '…one…',
		2	=> '…few…',
		3	=> '…many…',
	],
]);
```

Use the same numbering as the language pack's own entry for that key.

## Find every key with the same wording

phpBB often has several keys with the same sentence, used in different places. The password example above has two:

| Key | Where it shows |
|---|---|
| `TOO_SHORT_NEW_PASSWORD` | Changing the password in the User Control Panel |
| `TOO_SHORT_USER_PASSWORD` | Registration |

Only overriding one of them leaves the other page unchanged. Search the language pack for the sentence, not just the key you started from, and add every key it turns up.

Some strings only show to people who can't have a gender yet. Registration is the main case: the visitor is a guest until the account exists, so `TOO_SHORT_USER_PASSWORD` stays in the normal wording there.

## Checking it works

1. Log in as a member whose profile gender matches the file, with the board language set to that language.
2. Open a page that uses the string, for example **User Control Panel → Account settings**, and submit a one-letter new password to see `TOO_SHORT_NEW_PASSWORD`.
3. Log in as a member with a different gender, or log out, and the normal wording should come back.

New or changed files take effect on the next page load. If a change doesn't show, purge the board cache (ACP → General → Purge the cache).
