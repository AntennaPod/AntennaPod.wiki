# AntennaPod infrastructure

This document describes what services and accounts are in use for AntennaPod. The goal is to make it clear who has which passwords and keys.

## App distribution
- F-Droid
  - Automatic updates from GitHub tags
  - F-Droid's signing keys
- Google Play
  - Developer account owned by project gmail account, recovery email address is project email address
  - @ByteHamster has full access, @keunes to communications (but also to the project email address, so can restore)
  - Upload using Gradle Play Publisher
    - API key: @ByteHamster
  - AntennaPod signing keys
    - @mfietz, @ByteHamster, @danieloeh
- Amazon App Store
  - Outdated
  - None of the current developers has access

## Web
- Main website (https://antennapod.org)
  - Hosted on GitHub Pages
  - Source: https://github.com/AntennaPod/antennapod.github.io
  - Maintainer: @Keunes
- Forum (https://forum.antennapod.org)
  - Hosted by @ByteHamster (personal root server)
  - Powered by [Discourse](https://github.com/discourse/discourse)
  - Admin: @ByteHamster, @Keunes
  - Moderators: @ByteHamster, @Keunes, @Matth78
- Domain/DNS (`antennapod.org`)
  - Managed by @ByteHamster
- Wiki
  - https://github.com/AntennaPod/AntennaPod/wiki
  - No longer used
- Google Groups
  - https://groups.google.com/g/antennapod
  - No longer used, replaced with forum
  - Owners: @ByteHamster, @Keunes

## Email
- `info@`
  - Managed by @ByteHamster and @Keunes
  - Used for the required contact address on Google Play
  - Auto responder tells users to write on forum or GitHub instead
- `@forum.antennapod.org`
  - Managed by @ByteHamster (catch-all mailbox)
  - Used by the forum, checked every 5 minutes
    - Allows to post+reply via email
- Project email address (not public)
  - Redirect to @ByteHamster and @Keunes
  - Used for accounts, recovery email addresses, etc
- Gmail project email address (not public)

## Social media
- Twitter
  - https://twitter.com/antennapod
  - Email address of @mfietz
  - @ByteHamster, @mfietz, @Keunes have the password
- Mastodon
  - https://fosstodon.org/@antennapod
  - project email address
  - @ByteHamster, @Keunes have the password
- Blusky
  - https://bsky.app/profile/AntennaPod.org
  - project email address
  - @Keunes has access
- YouTube
  - https://www.youtube.com/@antennapod-app
  - Gmail project email address
  - @ByteHamster has access
- LinkedIn
  - https://www.linkedin.com/company/antennapod
  - @keunes has access

## Development
- Translations
  - https://hosted.weblate.org/projects/antennapod/
  - Team managers @keunes, @ByteHamster
- Translations (old, for archive purposes)
  - https://transifex.com/antennapod/antennapod
  - Pulled manually before releasing
  - Team managers @mfietz, @keunes, @ByteHamster
- Source repo
  - https://github.com/AntennaPod
  - Organization owners: @ByteHamster, @danieloeh, @mfietz, @TomHennen, @keunes
