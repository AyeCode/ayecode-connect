=== AyeCode Connect ===
Contributors: stiofansisland, paoltaia, ayecode, Ismiaini
Donate link: https://www.ko-fi.com/stiofan
License: GPLv3
License URI: http://www.gnu.org/licenses/gpl-3.0.html
Tags:  ayecode, service, geodirectory, userswp, getpaid
Requires at least: 6.0
Requires PHP: 7.2
Tested up to: 7.2
Stable tag: 2.0.5

Use this service plugin to easily activate any of our products, open a support ticket and view documentation all from your wp-admin!

== Description ==

To take full advantage of this plugin you should have one of our plugins installed.

[GeoDirectory](https://wordpress.org/plugins/geodirectory/) | [UsersWP](https://wordpress.org/plugins/userswp/) | [GetPaid](https://wordpress.org/plugins/invoicing/) | [BlockStrap](https://wordpress.org/plugins/blockstrap-page-builder-blocks/)

AyeCode Connect is a service plugin, meaning that it will have no functionality until you connect your site to ours. This link allows us to provide extra services to your site such as live documentation search and submission of support tickets.
After connecting your site you can install our update plugin which will give you the ability to automatically sync license keys of purchases and also be able to remotely install and update purchased products.

You will be able to remotely manage your activated sites and licences all from your account area on our site.

Works on local sites too: you can connect a site running on localhost or a private network. It collects our updates (such as licence changes) itself when you open the admin, so nothing needs to reach it from outside. On a local site our update plugin is installed by hand (the Connect screen gives you a download link and the steps), and temporary support user access is not available.

You can also use our one click demo importer.

Cloudflare Turnstile Captcha: you can activate Cloudflare turnstile on your site which will add a captcha to all AyeCode Ltd products ( GeoDirectory, UsersWP, GetPaid, BlockStrap ).
Our implementation of Turnstile is loaded only when the field is shown on the screen which helps with speed and SEO of your site.
NOTE: Your site does NOT have to be using Cloudflare to be able to use Cloudflare Turnstile.

== Security ==

To report a security vulnerability, please review our [vulnerability disclosure policy](https://ayecode.io/vulnerability-disclosure-policy/).

== Installation ==

= Minimum Requirements =

* WordPress 6.0 or greater
* PHP version 7.2 or greater
* MySQL 8.0 or MariaDB 10.4 or greater

= Automatic installation =

Automatic installation is the easiest option. To do an automatic install of AyeCode Connect, log in to your WordPress dashboard, navigate to the Plugins menu and click Add New.

In the search field type "AyeCode Connect" and click Search Plugins. Once you've found our plugin you install it by simply clicking Install Now.

= Manual installation =

The manual installation method involves downloading our AyeCode Connect plugin and uploading it to your webserver via your favourite FTP application. The WordPress documentation will tell you more [here](https://wordpress.org/documentation/article/manage-plugins/#manual-upload-via-wordpress-admin).

= Updating =

Automatic updates should seamlessly work. We always suggest you backup up your website before performing any automated update to avoid unforeseen problems.


== Frequently Asked Questions ==

= Do you have T&C's and a Privacy Policy? =

Yes, please see our [terms & conditions](https://ayecode.io/terms-and-conditions/) and [privacy policy.](https://ayecode.io/privacy-policy/)

= What does a connected site send to AyeCode? =

When your site is connected it checks in with us once a day, to keep your licences, updates and support working and to warn you about problems. It sends the site address and name, the plugins installed (with their versions and whether they are active), the active theme, the WordPress, PHP and MySQL versions, whether it is a multisite, its language, and whether Turnstile protection is on. We keep only the most recent copy and delete it when you disconnect the site. We do not collect your site's content or your visitors' data. See our [terms & conditions](https://ayecode.io/terms-and-conditions/).

= Can I connect a local or staging site? =

Yes. A staging site on a public address works like any other site. A site on localhost or a private network connects the same way and collects updates from us itself, because our server cannot reach it. Install our update plugin by hand on it (the Connect screen shows how). Temporary support user access is not available there.

= Do I need to pay to use this? =

No, you can register a free account on our site which will provide you with live documentation search and the ability to get support directly from your wp-admin area.

= Is my connection to your site safe? =

Yes, our system will only connect via HTTPS ensuring all passed data is encrypted.
Every command we send to your site is signed by us, only accepted for your site, and expires, so it cannot be forged or replayed.
Additionally, we built our systems in such a way that;
Should your database or our database (or both) be compromised, this would not result in access to your site.
Should your files or our files (or both) be compromised, this would not result in access to your site.

= Your demo importer is not working? =

If your host runs "mod security" on your hosting and has some specific additional rules active, this can block some of our API calls. Please contact our support for help with this.

== Screenshots ==

1. Pre Connection.
2. Connection Screen.
3. Connected.

== Changelog ==

= 2.0.5 - 2026-12-31 =
* Remote commands are accepted only as signed messages, the older unsigned path from old server is now removed - FIXED/SECURITY

= 2.0.4 - 2026-12-30 =
* Update SD 1.2.40 - UPDATED
* sync_licenses logging in error log even debug log is disabled - FIXED

= 2.0.3 - 2026-12-09 =
* Turnstile key verification request without a valid security token no longer marks the keys as unverified - SECURITY
* About 1 in 50 support access keys could not be used to sign in, as the key was altered by URL decoding; keys made before this update now work too - FIXED
* Other AyeCode plugins can make signed requests to the AyeCode API through Connect with ayecode_connect_api_request(), without handling the site token - ADDED
* Other AyeCode plugins can add a section to the Connect settings screen with the ayecode_connect_settings_sections action - ADDED
* The daily check-in accepts data from other AyeCode plugins through the ayecode_connect_checkin_data filter, and fires ayecode_connect_checked_in after it is sent - ADDED
* Update AUI 0.2.61 - UPDATED

= 2.0.2 - 2026-12-02 =
* Demo import failed with "Fail to generate download package" on sites connected with Connect 2.0, as the download request was signed with a token those sites do not have - FIXED
* When a demo download cannot be prepared, the import shows the reason the AyeCode API gave - CHANGED
* Update AUI 0.2.60 and SD 1.2.39 - CHANGED

= 2.0.1 - 2026-10-23 =
* Plugins and themes are only installed when AyeCode sends the command to the site, never from commands the site fetches itself - CHANGED
* When WP Easy Updates cannot be installed for the site (local site, firewall or Cloudflare challenge), the Connect screen says why and how to install it by hand - ADDED
* Activating WP Easy Updates on a connected site syncs its licences straight away, instead of at the next daily check - ADDED
* The Connect screen shows "Waiting for approval" after you click Connect Site, and an error when the site cannot reach the AyeCode API - ADDED
* Arriving from the AyeCode account's "connect a site" link goes straight on to connecting after the plugin is activated - ADDED
* Temporary support user access is not offered on local sites, which our support team cannot reach - CHANGED

= 2.0.0 - 2026-10-13 =
* New API: the plugin now talks to api.ayecode.io, with the old ayecode.io endpoints kept as a fallback during the move - CHANGED
* Remote commands from AyeCode are verified by Ed25519 signature; the IP address check is no longer the security gate - SECURITY
* Each command is bound to this site, expires, and cannot be replayed - SECURITY
* Legacy commands from the old server are accepted only from the real connecting IP (REMOTE_ADDR), never from forwarded headers - SECURITY
* After connecting, an older WP Easy Updates (1.x) is replaced with 2.0 through the API - CHANGED
* Plugin and theme installs only download over HTTPS from api.ayecode.io, wordpress.org or AyeCode's own sites - SECURITY
* The site can now collect its commands instead of waiting to be called (groundwork for connecting local sites) - ADDED
* Connecting a site sets up update notifications and one click installs straight away, including sites behind a proxy or CDN - FIXED
* Connection no longer depends on the server reaching this site; registration completes from the site side - CHANGED
* A per-site token is used for update and licence calls once connected; sites already connected get one automatically on upgrade - ADDED
* Public signing keys and the legacy IP list are refreshed daily from api.ayecode.io - ADDED
* Settings page warns when the site is on a local domain - ADDED
* The licence toggle stays off until the updates plugin is active, since licences are managed by it - CHANGED
* WP-CLI: `wp ayecode-connect status`, `pull` and `sync-licences` for support - ADDED
* UWP login always fails when Turnstile is enabled for WP login and disabled for UWP login - FIXED

= 1.4.23 - 2026-09-30 =
* Turnstile stopped working after saving the settings page when keys are set in wp-config.php - FIXED
* Turnstile settings page showed keys set in wp-config.php as "Not Verified" and asked to verify them - FIXED
* Turnstile "Verify Keys" button failed when the settings page is loaded from a custom admin menu location - FIXED
* Saving the Turnstile settings page removed previously saved keys when keys are set in wp-config.php - FIXED
* Update AUI 0.2.56 and SD 1.2.37 - CHANGED

= 1.4.22 - 2026-09-08 =
* WP Login blocked by Turnstile captcha when Wordfence 2FA is active - FIXED

= 1.4.21 - 2026-08-18 =
* Merge AUI 0.2.52 & SD 1.2.35 - CHANGED

= 1.4.20 - 2026-07-29 =
* Fix PHP 8.5 compatibility notices - COMPATIBILITY

= 1.4.19 - 2026-07-01 =
* AUI 0.2.51 & SD 1.2.33 - CHANGED

= 1.4.18 - 2026-06-17 =
* Enhance capability validation within the Turnstile captcha to prevent unauthorized access - SECURITY

= 1.4.17 - 2026-06-17 =
* Turnstile captcha support for UWP Getresponse, Aweber, Constant Contact, Newsletter, Active Campaign, and Campaign Monitor addon forms - ADDED

= 1.4.16 - 2026-04-02 =
* WordPress 7.0 compatibility - COMPATIBILITY

= 1.4.15 - 2026-01-22 =
* Merge AUI 0.2.43, SD 1.2.31 & AyeCode Connect Helper 1.0.5 - CHANGED

= 1.4.14 - 2025-12-04 =
* Remove unused plugin array elements from API calls to prevent issues with servers with low max_input_vars - FIXED

= 1.4.13 - 2025-10-16 =
* Turnstile captcha support for UWP Active Campaign addon forms - ADDED
* Turnstile captcha support for UWP Brevo addon forms - ADDED

= 1.4.12 - 2025-09-29 =
* Disable turnstile captcha on GetPaid Checkout Form is not working - FIXED

= 1.4.11 - 2025-09-11 =
* Set English as a default language for the support user - CHANGED
* Turnstile captcha support for UWP MailPoet addon forms - ADDED
* Turnstile captcha support for UWP MailChimp addon forms - ADDED

= 1.4.10 - 2025-08-28 =
* Turnstile captcha is not working on WPS Hide Login page - FIXED
* Shows warning for mailerlite Turnstile captcha - FIXED

= 1.4.9 - 2025-08-07 =
* Site auto disconnected when url contains www. - FIXED
* Turnstile captcha support for UWP Mailerlite addon forms - ADDED

= 1.4.8 - 2025-05-28 =
* Allow links to documentation in error responses - CHANGED
* New support widget, removing 3rd party scripts and adding link to view all your tickets - CHANGED

= 1.4.7 - 2025-03-13 =
* Added turnstile support for GeoDirectory Pay Per Lead addon - ADDED

= 1.4.6 - 2025-03-06 =
* Backend user page "Send Reset Link" button not working due to turnstile check - FIXED
* Enhance timeout error logging during demo site import - CHANGED
* Auto login fails when Auto Approve + Auto Login enabled in UWP register - FIXED

= 1.4.5 - 2025-02-06 =
* Captcha don't render on Turnstile setting page when disabled for admin role - FIXED

= 1.4.4 - 2025-01-27 =
* Cloned staging site modifies the connected site url - FIXED
* Option added to validate Turnstile api keys - ADDED
* Staging sites can look connected when not authorised, now auto disconnected on authorisation fail - CHANGED
* Verify keys not working for interactive captcha - FIXED

= 1.4.2 - 2024-12-20 =
* Turnstile protection switches not indicating off value - FIXED

= 1.4.1 - 2024-12-16 =
* SuperDuper Class includes file missing from last update - FIXED

= 1.4.0 - 2024-12-12 =
* Cloudflare Turnstile Captcha feature (supports all AyeCode products) - ADDED

= 1.3.9 - 2024-11-18 =
* MU Helper plugin ajax call missing nonce check - FIXED

= 1.3.8 - 2024-11-12 =
* Composer packages updated - CHANGED

= 1.3.7 - 2024-10-10 =
* WPMU plugin install fix sometimes fails to install - IMPROVED

= 1.3.6 - 2024-09-12 =
* WP Nav block get_pages() function updated to use SD version for better memory use - CHANGED

= 1.3.5 - 2024-09-03 =
* Import on fresh site broken when import data contains UsersWP plugin - FIXED

= 1.3.4 - 2024-08-12 =
* Sometimes MU plugin install shows class WP_Filesystem_Base not found - FIXED
* Better debugging info - ADDED
* Nav block not showing without GD addon - FIXED

= 1.3.2 - 2024-07-17 =
* Super Duper lib updated to latest - UPDATED

= 1.3.1 - 2024-07-16 =
* BootStrap 5 compatibility changes - CHANGED
* Show message when plugin not installed due to inactive licence - CHANGED

= 1.3.0 - 2024-07-02 =
* Import demo import - CHANGED
* Demo Import screen improvements - CHANGED

= 1.2.19 - 2024-06-06 =
* Function auto_detect_line_endings is deprecated - FIXED
* Support user auto expiry time extended from 3 > 7 days - CHANGED
* Added AyeNav block which allows GeoDirectory and UsesWP dynamic menu items to be added to the core WP Navigation block - ADDED

= 1.2.18 - 2024-01-29 =
* AUI Updated to latest version - CHANGED

= 1.2.17 - 2023-12-14 =
* Update textdomain - CHANGED

= 1.2.16 =
* Loco translate can cause connected site to disconnect - FIXED

= 1.2.15 =
* PHP deprecated notice "Creation of dynamic property" - FIXED

= 1.2.14 =
* Changes for upcoming Bootstrap v5 option - ADDED

= 1.2.12 =
* Spelling mistake error which could prevent GetPaid extensions showing correctly - FIXED

= 1.2.11 =
* Persistent Object cache plugins can make connection fail - FIXED
* Changes to allow for event tickets demo import - ADDED
* More debugging calls added - ADDED

= 1.2.10 =
* Added strip/replace functionality to demo content to prevent Mod Security blocking some demo imports - ADDED

= 1.2.9 =
* Added warning if coming soon plugin detected that connection might not work - ADDED
* Some servers limit the POST parameters which can cause some licenses not to sync - FIXED

= 1.2.8 =
* Added constant to be able to disable SSL verify for servers that fail this check - ADDED
* Better error debugging functionality - ADDED

= 1.2.7 =
* Some reports of 401 errors on connection for access keys with capital letters - FIXED

= 1.2.6 =
* get_plugins() might be undefined in sync_licenses call in some servers - FIXED
* Added the ability to debug remote calls if constant is defined - ADDED
* Removed double sanitization and extra sanitization in some functions - CHANGED/ADDED
* Readme text clarified at the request of the plugin review team - CHANGED

= 1.2.5 =
* Prevent GD Social Importer activation redirect on import - FIXED

= 1.2.4 =
* Fix PHP Non-static method error - FIXED
* Non-static method AyeCode_Demo_Content::prevent_redirects() should not be called statically - FIXED

= 1.2.3 =
* Demo import not always preventing plugin activation re-direct which can cause first import to fail - FIXED
* Demo import can now open demo import screen via direct URL link - ADDED

= 1.2.2 =
* Demo import might not create the menu if menu with same name already exists - FIXED
* Demo import category images not removed when new demo imported - FIXED
* Demo importer added support for elementor pro imports - ADDED
* Demo importer added support for Kadence theme imports - ADDED
* Demo importer now places old template pages in trash instead of fully deleting - CHANGED

= 1.2.1 =
* AyeCode UI now only loads on specified screen_ids so we add our screen ids - FIXED

= 1.2.0 =
* One click demo import option added for connected users - ADDED
* Licenses now auto sync when a new plugin or theme is installed - ADDED
* Settings now moved to their own admin settings item so we can have sub items - CHANGED

= 1.1.8 =
* Multisite undefined function wpmu_delete_user() issue - FIXED

= 1.1.7 =
* WP 5.5 requires API permissions callback param - ADDED

= 1.1.6 =
* CloudFlare can cause our server validation methods to fail resulting in licenses not being added - FIXED
* Stored keys will be cleared when deactivating 'One click addon installs' - CHANGED

= 1.1.5 =
* WPML dynamic URL change can disconnect a site - FIXED
* Warning added if another plugin may be calling the get_plugins() function too early in which case we can install a must use plugin to try and resolve - ADDED

= 1.1.4 =
* License sync now checks if site_id and site_url are correct and will work before syncing - CHANGED
* Detect and disconnect if site_url changes and invalidates licences - ADDED

= 1.1.3 =
* Support user on network not able to access all plugin settings - FIXED
* Max API timeout changed from 10 to 20 seconds - CHANGED
* When the website URL changes a notice will show asking to re-connect the new URL - ADDED

= 1.1.2 =
* WP_DEBUG being active can affect initial connection - FIXED

= 1.1.1 =
* If support user not set PHP Notice can show if debugging enabled - FIXED
* Remove support user if plugin deactivated - ADDED
* Remove support user immediately if site disconnected - CHANGED

= 1.1.0 =
* Support widget and live documentation search now available - ADDED
* Temporary Support User Access feature now available - ADDED

= 1.0.6 =
* Extensions screen can still request key if no addons installed on first sync - FIXED
* Small spelling mistakes - FIXED

= 1.0.5 =
* If switching a connected user account the license keys are not immediately updated - FIXED
* Deactivate and remove all licence keys when disconnecting a site - CHANGED

= 1.0.4 =
* Added connected notice when activating from product extensions page - ADDED
* Changes added to be able to detect if activating site is a network site - ADDED

= 1.0.3 =
* Added settings link to plugins page - ADDED

= 1.0.2 =
* First wp.org release - WOOHOO

= 1.0.1 =
* Warning added that localhost sites won't work - ADDED

= 1.0.0 =
* First release - YAY


= Resources used to build this plugin =

* Image for Demo Import Screen ( kadencewp-icon-dark.svg ), Copyright Kadence WP
  License: CC0 Public Domain
  Source: https://www.kadencewp.com/brand-assets/

* Image for Demo Import Screen ( blockstrap-logo.jpg ), Copyright AyeCode Ltd
  License: CC0 Public Domain
  Source: https://ayecode.io/

* Image for Connection Screen ( connect-site.png ), Copyright AyeCode Ltd
  License: CC0 Public Domain
  Source: https://ayecode.io/

* Image for Plugins screens ( ayeccode.png ), Copyright AyeCode Ltd
  License: CC0 Public Domain
  Source: https://ayecode.io/

* Image for Plugins screens ( ayeccode.svg ), Copyright AyeCode Ltd
  License: CC0 Public Domain
  Source: https://ayecode.io/

* Images for Support Popup ( team*.jpg ), Copyright AyeCode Ltd
  License: CC0 Public Domain
  Source: https://ayecode.io/

== Upgrade Notice ==

= 2.0.0 =
Major update. AyeCode Connect now uses the new api.ayecode.io service and signed commands. Connected sites stay connected and switch over automatically. Please also update WP Easy Updates to 2.0.0.
