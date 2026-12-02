# ParkEt website

A static Turkish-language site for ParkEt. The repository contains the home page, privacy policy, technical support and data requests, terms, and the AdMob publisher file. No package installation or build is required.

## GitHub Pages

In Settings → Pages, choose **Deploy from a branch**, select **main** and **/ (root)**, then save. Check the Pages deployment before entering the URLs in App Store Connect.

| App Store Connect field | URL |
| --- | --- |
| Marketing URL | https://altayate.github.io/parket-site/ |
| Privacy Policy URL | https://altayate.github.io/parket-site/privacy/ |
| Support URL | https://altayate.github.io/parket-site/support/ |
| User Privacy Choices URL (optional) | https://altayate.github.io/parket-site/privacy/#tercihler |

## AdMob

AdMob looks for the publisher file at the root of the website hostname. For the default Pages URL, publish a copy of this repository's app-ads.txt at https://altayate.github.io/app-ads.txt via the account's root Pages site. A copy under /parket-site/ alone does not satisfy that lookup.
