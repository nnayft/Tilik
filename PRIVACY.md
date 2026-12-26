# Privacy

[Bahasa Indonesia](PRIVACY.id.md) · [Back to Tilik](README.md) · [FAQ](FAQ.md)

Last changed: 2 January 2027, for Tilik 0.9.9.

**In short:** Tilik has no account, no server, no ads and no analytics. The maker of Tilik cannot see your records. They stay on your phone and your PC unless you send them somewhere yourself.

This page covers the Android app and Tilik.exe for Windows.

## What Tilik keeps on your phone

| What | Where it comes from |
| --- | --- |
| Water, sleep, feelings, to-dos, Focus and exercise | You enter it. Sleep is also estimated from the time the phone was switched off at night |
| Steps | The step sensor, and Health Connect if you allow it |
| Height and weight, only if you fill them in. Every weight is kept with its day | You |
| Journal posts with their photos, videos and voice notes | You |
| Meals with their photos and what you add to them, only if you use Food | You |
| Data use, screen time, storage, names of the apps in those lists | Android, after you turn on usage access |
| Your goals and settings | You |

This is stored in Tilik's own space on the phone, which Android closes to other apps. Android's automatic cloud backup is turned off for Tilik.

**The journal** can be locked with the fingerprint or PIN of your phone. The lock keeps people out of the journal pages. It does not encrypt the journal separately, so a good screen lock on your phone still matters.

**The To-do widget** shows your to-dos on the home screen, where anyone who sees the screen can read them. You add it yourself, and you can remove it any time.

**The Food widget** shows the photos or names of your last three meals in the same way.

**Photos with Tilik** are saved in Tilik and in your gallery, in Pictures/Tilik. You can turn off the copy in Tilik on the Album page of the journal. If another app copies your gallery to a cloud, such as Google Photos, these photos go along. That is a setting of that app.

**Photos and videos you post in your journal** stay in Tilik on this phone and are not copied to your gallery. Deleting a post deletes them too.

**Videos with Tilik** that you save outside the journal are only in your gallery, in Movies/Tilik. The last one you made also stays in the temporary files of the app until you make a new one.

**Photos of your food** stay in Tilik on this phone and are not copied to your gallery. Tilik does not look at what is on them.

**Voice notes** stay in Tilik on this phone.

## What Tilik keeps on your PC

Tilik.exe keeps its settings, your water and Focus records, your to-dos, the times of your meal reminders, the list of files that were sent, and a copy of your old wallpaper in the folder `%APPDATA%\Tilik`. Files from your phone go to your Downloads folder. These records are not encrypted, so anyone who can use your Windows account can read them.

The keys for a new to-do work in every program because Windows tells Tilik when exactly those keys are pressed. Tilik does not see anything else you type.

## When something leaves your device

**Looking for updates.** Tilik reads a small file from its page on GitHub: on the phone when you open the app, on the PC when it starts and every hour, and when you ask for it. If you tap Download, the new version comes from there too. Tilik sends nothing about you. As with any website, GitHub sees your IP address and handles it under the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

**Your PC.** Only after you scan its code. The phone and the PC then talk directly over your own Wi-Fi or hotspot, encrypted. They share water, Focus, phone battery, steps, to-dos and which of breakfast, lunch and dinner you noted today, and you can turn each of these off on the PC page of the phone. The length of your streak and the accessory Tilik wears go along as well. What you ate, your journal, feelings, weight, photos, voice notes and sleep are not shared. Files, links and text go over only when you send them.

**Discord.** Off until you turn it on. Tilik then tells the Discord app on your PC that you are focusing and since when, and Discord shows it to others. If you also turn on "Show the app too", the name of the app you work in is added. Titles, pages and health records are never sent.

**Backups and sharing.** A backup file goes where you save it. With your journal, photos, videos or voice notes in it, the file is encrypted with your password. Without them it has no password, so anyone who has the file can read it, including your meals and weight. A picture you share goes to the app you pick.

**Other apps you open from Tilik**, such as Spotify or YouTube Music, follow their own rules.

Tilik does not sell or pass on data. The maker has none to sell.

## What the permissions are for

The [list in the README](README.md#privacy) names each permission and its use. You can turn any of them off in the settings of your phone. Only the part that needs it stops working. The camera and the microphone are on only while you use them.

Data from Health Connect is only read, only for your steps, and stays under the same rules as everything else here. It is not used for ads and not given to anyone.

## Deleting your data

- **One record:** a journal post, photo, Focus session, exercise, meal or to-do can be deleted in Tilik.
- **Everything on the phone:** remove Tilik. Photos in your gallery, files in Download/Tilik and backups are outside the app, so delete them yourself.
- **Everything on the PC:** turn off **Start with Windows** in Tilik's settings, right-click Tilik and choose **Quit**, then delete Tilik.exe and the folder `%APPDATA%\Tilik`.
- **The connection:** choose **Disconnect** on the phone or the PC. If the other one is off, Tilik keeps what it needs to tell it for up to 30 days, and then deletes that too.

The maker has no copy, so there is nothing to request and nothing to restore.

## Children

Tilik is not made for children in particular. It does not ask for a name, an age or an address.

## Changes and questions

If Tilik starts to handle data differently, this page changes with that version, and the date at the top too.

Questions: [open an issue on GitHub](https://github.com/nnayft/Tilik/issues/new). Issues are public, so please leave out anything private.
