This guide teaches you how to add the automatic call screening to your Pixel device from unsupported countries
TODO: Link to Automatic Call Screening

TODO: Check if Play Store can upgrade an improperly signed GMS

For this guide, I'm using a Pixel 6 Pro with root

TODO: SCREENSHOTS, ALL OF THEM

# ⚠️ Warning ⚠️
This guide comes with a few compromises that you'll need to note
1. Your wallet data will be cleared
2. You'll need to re-setup Wear OS
3. Notifications _may be delayed_ (haven't encountered this)
4. You'll need to add your country code to all your calls and messages (hyperlink to note)

As usual with all guides, I'm not responsible if something goes wrong, but feel free to go to the discussions and 
post your problem there.

TODO: ADD VERSION INFO to requirements
TODO: Sort by optional
# Prerequisites:
- Pixel IMS (link) or CarrierVanityManager
- App Manager (or any signing tool) (optional) (link)
- A file manager (Personally I recommend Material File Manager) (link)
- Pixel Xpert (or anything that allows you to bypass signature verification) (link) (optional)
- GMS Flags (link)

Ready? Let's go!

# Steps
1. Open GMS Flags. If you see the screenshot below, continue. Otherwise, go to step (TODO)
![img.png](Automatic%20Call%20Screening/version_number_2.png)

### Installing an older version of Google Play Services
**⚠️ Warning ⚠️: This part will clear your Wallet data and Wear OS data**

🔗 Note: This part of the guide rips from this [website](https://telegra.ph/Temporary-fix-for-GMS-FlagsGoogle-Play-Services-Unsupported-Schema-Error-11-24)
with a few key differences

Before we continue, let's explain why we are downgrading GMS (Google Play Services/Google Mobile Services). As you'll
note in the screenshot, Google has introduced a new schema to stop apps like GMS Flags and GAppsMod from working.
Therefore, we must downgrade our GMS version to get the old schema back to get automatic call screening working.
Here's a screenshot to scare you with the new schema. (LINK TODO)
![img_1.png](Automatic%20Call%20Screening/protobuf_scary.png)

1. Download [Google Play Services v24.38.63](https://www.apkmirror.com/apk/google-inc/google-play-services/google-play-services-24-38-63-release/)
for Android 12-15 and [v24.38.34](https://www.apkmirror.com/apk/google-inc/google-play-services/google-play-services-24-38-34-release/)
for Android 11 and below
2. To know which package you need to download, go to your app info and find Google Play Services (show system) and
   scroll to the bottom, to find its version number. Keep note of the last few digits, as you'll see in the screenshots
   below
![img.png](Automatic%20Call%20Screening/version_number_1.png)
![img.png](Automatic%20Call%20Screening/img.png)

information_source: **Before we commence, you'll need to make a decision** 

When you downgrade GMS, the Play Store automatically updates GMS to the latest version. And as you guessed, that brings
the ugly schema back. There is one way (currently testing) to make Play Store fail to update GMS. And that is to sign
the APK with your own key. If you want to proceed with this step, continue onto the next step. Otherwise, go to (TODO)

## Overwriting GMS's APK signature
1. 

CREDITS
(TODO)