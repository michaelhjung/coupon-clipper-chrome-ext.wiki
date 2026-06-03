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