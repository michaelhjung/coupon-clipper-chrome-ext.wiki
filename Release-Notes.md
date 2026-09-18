[ 9/18/26 UPDATE - Version 2.0.0 ]:

Major rewrite of the extension under the hood. Your clipped-coupon history and settings from 1.5.x carry over automatically.

* Added support for CVS ExtraCare!
* New feature - Auto-clip (off by default, turn it on in Settings): when you open a supported store's coupon page while signed in, the extension clips everything for you automatically. Runs at most once every 30 minutes per store
* New feature - Adaptive backoff: automatically slows down when a store starts rate limiting, then speeds back up. Your rate-limit setting is now the starting point / fastest speed
* New feature - Estimated savings total (dollar-off coupons only) alongside the clipped-coupon count
* New feature - Totals sync across devices via your Chrome profile (can be turned off in Settings)
* New feature - "Count" and "Load All" buttons in the popup to see how many coupons are available without clipping
* New feature - Progress is shown on the page, in the tab title, and on the toolbar icon badge; auto-clip sends a notification when it finishes
* New feature - Dedicated Settings page (right-click the extension icon → Options)
* Improvement - Clipping is now handled by a background worker, so closing the popup no longer interrupts a run
* Improvement - Re-running Clip All never double-counts coupons that were already clipped
* Bug fix - Some "Spend $X, get $Y off" coupons were being valued at $X instead of $Y
* Bug fix - Opening a second tab on the same store during an auto-clip no longer starts a duplicate run

[ 11/6/25 UPDATE - Version 1.5.0 ]:
* Added feature - keep a history count of all coupons clipped via the extension
* Added feature - manually adjust rate limiting

[ 11/6/25 UPDATE - Version 1.4.6 ]:
* Bug fix - updated logic for grabbing storeId as sometimes they were coming back as undefined/null for some users

[ 11/2/25 UPDATE - Version 1.4.5 ]:
* Added console logs for better debugging

[ 10/16/25 UPDATE - Version 1.4.4 ]:
* Found that some stores used a different format in their offer details to show coupon metadata. Updated the logic for grabbing this data and added fallbacks

[ 10/13/25 UPDATE - Version 1.4.3 ]: 
* Added back Raley's, as the issues were found to be due to Albertsons and the San Diego "Grocery Pricing Transparency Ordinance" - not related to the chrome extension software

[ 10/8/25 UPDATE - Version 1.4.2 ]: 
* Removing support for Raley's as it breaks logic for clipping on other websites

[ 10/4/25 UPDATE - Version 1.4.1 ]: 
* Decrease max attempts for Raley's load logic, remove unnecessary error when not on exact coupon page since the coupon page URL changes frequently

[ 10/2/25 UPDATE - Version 1.4.0 ]: 
* Added support for Raley's!

[ 8/24/25 UPDATE - Version 1.3.4 ]: 
* Bug fix - clipping on starmarket.com wasn't working

[ 8/6/25 UPDATE - Version 1.3.3 ]:
* Improve icon image quality

[ 8/5/25 UPDATE - Version 1.3.2 ]:
* Further bug fixes as I think they changed some backend API logic for some of their websites

[ 8/1/25 UPDATE - Version 1.3.1 ]:
* Updated coupon page URLs as some Albertsons Co websites have changed them

[ 6/23/25 - Version 1.3.0 ]:
* Update loader to have total coupons available count, progress bar, and "stop clipping" button
* Update logo/icon

[ 4/16/25 - Version 1.2.1 ]:
* Bug fixes:
  * Update manifest to allow added websites
  * When closing the page too early while coupons are clipping some already clipped coupons show as not clipped

[ 4/15/25 - Version 1.2.0 ]:
* Added support for more Albertsons-owned affiliated stores including: Acme, Andronico's, Balducci's, Carrs, Haggen, Jewel-Osco, Kings Food Markets, Pavilions, Randalls, Shaw's, Star Market, and Tom Thumb
* New feature: save last selected store as default selected

[ 4/14/25 - Version 1.1.0 ]:
* Around Thursday, 4/10/25, it seems the Albertons' developers blocked the old way of clipping coupons through a simple script. I've updated the logic to work around this
* New feature: show a live count while the coupons are being clipped