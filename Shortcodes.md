## Episode Shortcodes

Use these in an episode post:

- `[podlove-episode-downloads]`: Display downloads in a dropdown menu.
- `[podlove-episode-downloads style="buttons"]` : Display download buttons for all available formats.
- `[podlove-web-player]`: Display a web player.

## Episode Data

`[podlove-episode field="..."]` displays the fields data.

**Parameters**
- field: (required) Name of the data field. Possible values:
```
title, subtitle, summary, slug, duration, chapters, image
```

- format: (optional) used by `duration` field. Possible values: `full`, `HH:MM:SS`. Default: `HH:MM:SS`

`[podlove-episode-subtitle]` *deprecated! use [podlove-episode field="subtitle"]*

`[podlove-episode-summary]` *deprecated! use [podlove-episode field="summary"]*

`[podlove-episode-slug]` *deprecated! use [podlove-episode field="slug"]*

`[podlove-episode-duration]` *deprecated! use [podlove-episode field="duration"]*

`[podlove-episode-chapters]` *deprecated! use [podlove-episode field="chapters"]*

## Podcast Data

`[podlove-podcast field="..."]` displays the fields data.
Alias: `[podlove-show field="..."]`

**Parameters**
- field: (required) Name of the data field. Possible values:
```
title, slug, subtitle, cover_image, summary, author_name, owner_name, owner_email,
publisher_name, publisher_url, license_name, license_url, keywords, explicit,
label, episode_prefix, media_file_base_uri, uri_delimiter, episode_number_length, language
```

## Contributors module

`[podlove-contributors]` Lists all contributors.

**Parameters**
- separator: (optional) Default: ", "

## Episode templates

`[podlove-template id="Template Title"]` Renders configured episode template.

`[podlove-template title="..."]` is *deprecated! use `[podlove-template id="..."]`*

**Parameters**

- title: (required) Title of template to render.
- autop: (optional) Wraps blocks of text in p tags. 'yes' or 'no'. Default: 'yes'