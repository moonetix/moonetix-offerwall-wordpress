# Changelog

All notable changes to this plugin are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/). The same list ships in `readme.txt` for WordPress.org.

## [Unreleased]

### Changed

- The settings page and the readme say where the postback URL and secret key are now: in the Postback section of your offerwall.

## [1.0.1] - 2026-11-27

### Changed

- Clearer plugin name, description, and tags in the WordPress.org directory. No code changes.
- Tested with WordPress 7.1.

## [1.0.0] - 2026-11-11

### Added

- Offerwall, balance, and reward history blocks and shortcodes, with signed offerwall links.
- Postback endpoint with HMAC-SHA256 check and once-per-transaction crediting, to a built-in balance, myCRED, or GamiPress.
- Floating Earn button, reward notices, and a one-click Earn page with a block pattern.
- Postbacks tab with search, balance changes on user profiles, setup check, Site Health test, and dashboard widget.
- Privacy export and erase, keys in wp-config.php, and an optional "Rewards by Moonetix" link.
- TeraWallet (WooCommerce wallet) as a place for rewards, with your own points-to-currency rate.
- Who can earn: all logged-in users or chosen roles, with your own message for everyone else.
- Earn button on chosen devices, hidden on chosen pages and on the cart and checkout; menu items and buttons that open the offerwall.
- Share calculator for the conversion rate and split to user.

[1.0.1]: https://github.com/moonetix/moonetix-offerwall-wordpress/releases/tag/v1.0.1
[1.0.0]: https://github.com/moonetix/moonetix-offerwall-wordpress/releases/tag/v1.0.0
