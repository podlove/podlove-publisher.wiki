## Episode Shortcodes

Use these in an episode post:

- `[podlove-episode-downloads]`: Display download buttons for all available formats.
- `[podlove-web-player]`: Display a web player.

Access raw episode data:

- `[podlove-episode-subtitle]`
- `[podlove-episode-summary]`
- `[podlove-episode-slug]`
- `[podlove-episode-duration]`
- `[podlove-episode-chapters]`

Access raw podcast data:

`[podlove-podcast-data field="..."]` displays the fields data.

**Parameters**
- field: (required) Name of the data field. Possible values:
```
title, slug, subtitle, cover_image, summary, author_name, owner_name, owner_email,
publisher_name, publisher_url, license_name, license_url, keywords, explicit,
label, episode_prefix, media_file_base_uri, uri_delimiter, episode_number_length, language
```

### Contributors module

`[podlove-contributors]` Lists all contributors.

**Parameters**
- separator: (optional) Default: ", "

### Episode templates

`[podlove-template title="Template Title"]` Renders configured episode template.

**Parameters**

- title: (required) Title of template to render.
- autop: (optional) Wraps blocks of text in p tags. 'yes' or 'no'. Default: 'yes'