Aether Fieldtypes is the shared fieldtype add-on for UAMS Statamic sites. It supplies the form fieldtypes, their Control Panel components, the public form partials, the validation rules, the Alpine helper that the partials rely on, and an owner check that keeps each fieldtype handle with exactly one package.

This wiki holds the long-form documentation: a walkthrough, task guides, troubleshooting and a reference for everything release `v0.8.0` ships. The [README](https://github.com/UAMS-Web/aether-fieldtypes#readme) keeps the overview, the requirements and installation.

## Getting started

*   [Installation (README)](https://github.com/UAMS-Web/aether-fieldtypes#installation): add the package to a Statamic install.
*   [Walkthrough](Walkthrough): from a fresh install to a rendered form field.

## Guides

*   [Check that every handle has one owner](Check-handle-ownership): run the owner check from a host's test suite.
*   [Address search endpoint](Address-search-endpoint): the GPS address-search endpoint, its settings and the egress guard a host binds.

## Fieldtypes

*   [Fieldtypes and core Statamic](Fieldtypes-and-core): why each kind of value has its own fieldtype, and how they relate to core's fieldtypes and Statamic 6.44's form fieldtypes.
*   [Text and number fieldtypes](Fieldtypes-text-and-numbers): `text`, `email`, `url`, `password`, `username`, `hidden`, `identifier`, `css_selector`, `xpath`, `mask_field`, `zip_code`, `phone`, `integer`, `float`, `range`, `currency`.
*   [Choice fieldtypes](Fieldtypes-choices): `checkboxes`, `radio`, `select`, `option`, `true_false`, `consent`, `trigger`, `terms`, `terms_search_index`, `entries`, `list`.
*   [Date and time fieldtypes](Fieldtypes-dates-and-times): `date`, `date_field_select`, `partial_date`, `month`, `week`, `time`.
*   [Composite, media and layout fieldtypes](Fieldtypes-composite-media-and-layout): `address`, `gps`, `name`, `quantitative_value`, `assets`, `audio`, `video`, `signature`, `replicator`, `section`, `subsection`, `html`, `product`, `total`.

## Reference

*   [Validation rules](Validation-rules): every rule class and the asset file-size and file-type scopes.
*   [Choice submission limits](Choice-submission-limits): the per-choice cap and the listener that enforces it.
*   [Form field partials](Form-field-partials): the public Antlers partials and how a host overrides one.
*   [Map settings](Map-settings): the `maps` configuration the GPS picker reads.
*   [Alpine helper](Alpine-helper): the entry a host imports and the engines it registers.
*   [Owner check](Owner-check): `OwnerMap`, its results and its messages.

## Troubleshooting

*   [Troubleshooting](Troubleshooting): one entry per symptom, with its cause and fix.

## Project

*   [Project](Project): where the add-on is developed and how to report a problem.
