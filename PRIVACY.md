# Privacy policy — SofaHero Public

This policy describes the behavior of SofaHero Public 0.0.1 (versionCode 55). It does not cover Projectivy Launcher, Sofadrop, external media players or GitHub.

## Local operation
SofaHero stores preferences, such as appearance, language, playback and metadata settings, on your device. It reads the current wallpaper and associated title/playback metadata from Sofadrop to provide its interface. Title details and preview images are processed on demand; the application's working metadata and image cache is held in memory rather than a persistent app-managed media cache. Settings are retained until cleared. Android and other applications may maintain their own caches.

The optional TMDB API key or read access token you supply is encrypted using AES-GCM with a key in Android Keystore and stored locally. SofaHero does not require a separate SofaHero account.

## Accessibility
SofaHero Controller uses Android's Accessibility Service to observe launcher focus/window changes, retrieve Projectivy interface elements, filter relevant remote-control keys, and display or dismiss the Hero interface. Android grants the service the ability to retrieve window content and filter key events; its purpose is launcher integration, not collecting typed messages or recording viewing activity for a developer service. You can disable the service in Android settings at any time.

## Network requests and external apps
When you open details, request a trailer, or test a configured connection, SofaHero may contact TMDB, Wikidata, Wikipedia, TVmaze and image hosts (including TMDB and YouTube) as required by the selected data source or feature. These requests may reveal your IP address, requested title identifiers, language/region, and ordinary HTTP request information to those services. Your TMDB credential is used with the TMDB API when applicable. External playback passes a title or video link to the selected player.

Those services process data under their own policies:
- [TMDB](https://www.themoviedb.org/privacy-policy)
- [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy)
- [TVmaze](https://www.tvmaze.com/privacy)
- [YouTube / Google](https://policies.google.com/privacy)

## Diagnostics and data sharing
The reviewed version does not contain a dedicated developer analytics, advertising, or remote crash-reporting service. Local Android diagnostic logs may include title identifiers, timings, operation status and error information. They are not automatically submitted to the developer by SofaHero. If you choose to share logs in a GitHub issue, review them and remove personal information and credentials first. GitHub's own privacy policy applies to your use of the repository.

## Your choices
Remove your TMDB credential in SofaHero settings, disable Accessibility in Android settings, or clear application storage/uninstall to remove local settings and credentials. Clearing storage resets configuration. Third-party request logs are subject to the respective provider's retention policy.

## Contact
For privacy-related questions, use the repository's Issues page without posting sensitive data. This document may be updated with future releases.
