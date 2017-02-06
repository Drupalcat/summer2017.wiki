## Where are stored the translations?
Translations are stored at `_data/translations.yml` with the following structure:

`slogan: `
 
  &nbsp;&nbsp;`ca: El proper gran esdeveniment Drupal a Barcelona`

  &nbsp;&nbsp;`en: Next big Drupal event in Barcelona`

  &nbsp;&nbsp;`es: El próximo gran evento Drupal en Barcelona`


`learn_more: `

  &nbsp;&nbsp;`ca: descobreix més`

  &nbsp;&nbsp;`en: discover more`

  &nbsp;&nbsp;`es: descubre más`



## How to load translations?

To load a translation in any place it is needed to use:

`{{ site.data.translations.KEY["LANGUAGE"] }}`

For instance, to load catalan version of _slogan_ you need to use 

`{{ site.data.translations.slogan["ca"] }}`.

In order to write less code the variable _T_ is defined in the main layouts (landing.html and default.html) like:

`{% assign T = site.data.translations %}`

This definition lets us load translations as follows:

`{{ T.slogan["ca"] }}`

or using the _current_language_ 

`{{ T.slogan[current_language] }}`

variable or _page.language_ variable

`{{ T.slogan[page.language] }}`

## Who sets or defines _current_language_?

_get-current-language.html_ in `_includes` directoy sets _current_language_. It parses the url and uses the first element after the base url to detect the language of the site. This element is checked agains _site.enabled_languages_ (from `_config.yml`). If the element is not in _site.enabled_languages_, site default language is provided.

### What's the site default language?
In `_config.yml` is defined _site.enabled_languages_. For instance: 

`enabled_languages: ["ca", "en", "es"]`

The first array item ("ca") is the default language.
 
