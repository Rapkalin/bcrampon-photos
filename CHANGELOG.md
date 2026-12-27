## <a name="changelog"></a> CHANGELOG && COMING RELEASES

* [1.1 - Changelog history](#changelog)
* [1.2 - Next release to come](#next-release)
* [1.3 - backlog](#backlog)

### <a name="changelog"></a> >>> 1.1 - Change log
#### => Tag 1.2.2 (current) / 2026.12.27
- [Fix] Site down (HTTP 500): the server runs PHP 8.1 while composer.json required 8.5. Accept PHP 8.1 again, and install with PHP 8.1 in the CI so that a dependency too recent for the server stops the deployment

#### => Tag 1.2.1 / 2026.12.25
- [Evol] CI sends the deployed packages to Yojimo (vulnerability watch) after each production deployment

#### => Tag 1.2.0 / 2026.10.23
- [Evol] Update PHP to 8.5 (composer.json + CI workflows, Composer latest instead of 2.2)
- [Evol] Update Wordpress core to 7.1.3
- [Evol] Update composer plugin versions (jetpack 16.3.1, wpforms-lite 2.0.3, w3-total-cache 2.11.0, google-site-kit 1.190.0, media-library-assistant 3.43, cookie-law-info 3.5.7, categories-images 3.3.4, mobile-menu 2.9)
- [Evol] Update PHP libs (composer/installers 2.3, vlucas/phpdotenv 5.7, symfony/var-dumper 8.1) and adapt Dotenv usage in wp-config.php and scripts

#### => Tag 1.1.1 / 2026.09.03
- [Evol] Disable comments site wide (no submission from users nor bots, no notification email, existing comments hidden)

#### => Tag 1.1.0 / 2026.09.03
- [Evol] Update Wordpress core to 7.1
- [Evol] Update composer plugin versions (jetpack 16.1.3, wpforms-lite 2.0.1.1, w3-total-cache 2.10.5, google-site-kit 1.186.0, media-library-assistant 3.40, performance-lab 4.2.0, webp-uploads 2.7.1, dominant-color-images 1.3.0, cookie-law-info 3.5.5, akismet 5.7.2)
- [Evol] Update W3 Total Cache and Performance Lab drop-ins (advanced-cache.php, object-cache.php)
- [Evol] Update fr_FR core translations to 7.1

#### Tag 1.0.0 / 2026.06.08
- [BCRPM-1] Update Wordpress core to 7.0.0

### <a name="next-release"></a> >>> 1.2- Next release to come
#### => Tag 1.2.3
- [Evol] xxx

### <a name="backlog"></a> >>> 1.3- Backlog
- [Evol] xxx
