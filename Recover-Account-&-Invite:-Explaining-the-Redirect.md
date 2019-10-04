# 1. What The Hey?

The **Recover Account** and **Invite Player** functions use Expo's push notification service and a player's phone number to do their job. Apparently when in production, Expo handles directing a player to the Walkertreker app seamlessly. However, **in development**, the operation does not work so seamlessly, because you're running the front-end off of your computer, which is in turn hosted via Expo. To get around this problem, **Kim created a redirect link** that, upon recovery or invite, the push notification sends out. This redirect links to Walkertreker's Expo host address. 

* Kim's redirect is [here](https://github.com/kimmcconnell/walkertreker-redirect/blob/gh-pages/index.html)

Brooke and Stuart's redirect are copies of Kim's:

* Brooke's redirect is [here](https://github.com/BrookeZK/walkertreker-redirect/blob/master/index.html)

* Stuart's redirect is [here](https://github.com/MCStuart/walkertreker-redirect/blob/gh-pages/index.html)

# 2. What to do?
**You'll need to:**
* Change code in the redirect
* Publish redirect to gh-pages
* Change link in the walkertrekker-api code to match the link to your gh-pages

## Change code in the redirect
Unfortunately the redirect has been more or less a black box to us. The awesome Kim put it together and we didn't get a full explanation of it, only the basics.

**To-Do:**
* Make your own copy of the redirect
* Grab the expo host address from the metro bundler highlighted by the **red box** and **red arrow**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/redirect-expo-address.png|alt=metro-bundler-redirect]]

* Update code highlighted by the **red box** in the redirect with that address

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/redirect-code.png|alt=redirect]]

## Publish your redirect to gh-pages
This is self-explanatory.

## Change link in the walkertrekker-api code to the link to your gh-pages
See the pictures below to find out where to change the redirect in the walkertrekker-api code.

**`walkertrekker-api/app/routes/campaign.js`**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/campaign-redirec-link.png|alt=campaign-redirect]]

**`walkertrekker-api/app/routes/player.js`**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/player-redirect-link.png|alt=player-redirect]]

## Notes
I found that the redirect worked well for **Android**, but not so well for **iOS**. This wasn't a priority for us to look into, because presumably it would all be handled correctly in production. 

## Good Luck!