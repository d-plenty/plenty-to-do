# Household check: org.plentysoftware.todo.debug

## Problems

- Reinstall: 2 devices for this app are on the server
- Leave and join again: no "Disconnect this app" on the Plenty Connect page

## Plenty Connect app first


![Plenty Connect app: joined](shots/001-plenty-connect-app-joined.png)  
Plenty Connect app: joined

- the Plenty Connect app joined the test household


## light


![light: first open 1](shots/002-light-first-open-1.png)  
light: first open 1

![light: first open 2](shots/003-light-first-open-2.png)  
light: first open 2

![light: first open 3](shots/004-light-first-open-3.png)  
light: first open 3

![light: first open 4](shots/005-light-first-open-4.png)  
light: first open 4

![light: main screen](shots/006-light-main-screen.png)  
light: main screen

![light: tab New to-do](shots/007-light-tab-new-to-do.png)  
light: tab New to-do

![light: tab Today, tab 1 of 3](shots/008-light-tab-today-tab-1-of-3.png)  
light: tab Today, tab 1 of 3

![light: tab Lists, tab 2 of 3](shots/009-light-tab-lists-tab-2-of-3.png)  
light: tab Lists, tab 2 of 3

![light: tab Settings, tab 3 of 3](shots/010-light-tab-settings-tab-3-of-3.png)  
light: tab Settings, tab 3 of 3

![light: top bar No date](shots/011-light-top-bar-no-date.png)  
light: top bar No date

![light: top bar Today](shots/012-light-top-bar-today.png)  
light: top bar Today

![light: settings](shots/013-light-settings.png)  
light: settings

![Settings > Lists and look, Planner](shots/014-settings-lists-and-look-planner.png)  
Settings > Lists and look, Planner

- Settings > Lists and look, Planner: opened a new screen or dialog

![Settings > Make it yours](shots/015-settings-make-it-yours.png)  
Settings > Make it yours

- Settings > Make it yours: opened a new screen or dialog

![Settings > Accessibility](shots/016-settings-accessibility.png)  
Settings > Accessibility

- Settings > Accessibility: opened a new screen or dialog

![Settings > Language and region](shots/017-settings-language-and-region.png)  
Settings > Language and region

- Settings > Language and region: opened a new screen or dialog

![Settings > Reminders, On](shots/018-settings-reminders-on.png)  
Settings > Reminders, On

- Settings > Reminders, On: opened a new screen or dialog

- Settings > When someone changes a list: changed something on the page

![Settings > When someone changes a list (changed)](shots/019-settings-when-someone-changes-a-list-changed.png)  
Settings > When someone changes a list (changed)

![Settings > About When someone changes a list](shots/020-settings-about-when-someone-changes-a-list.png)  
Settings > About When someone changes a list

- Settings > About When someone changes a list: opened a new screen or dialog

- Settings > When a new list is added: changed something on the page

![Settings > When a new list is added (changed)](shots/021-settings-when-a-new-list-is-added-changed.png)  
Settings > When a new list is added (changed)

![Settings > About When a new list is added](shots/022-settings-about-when-a-new-list-is-added.png)  
Settings > About When a new list is added

- Settings > About When a new list is added: opened a new screen or dialog

- Settings > Notification settings: opened another app (com.android.settings)

![Settings > About Notification settings](shots/023-settings-about-notification-settings.png)  
Settings > About Notification settings

- Settings > About Notification settings: opened a new screen or dialog

![Settings > Plenty Connect](shots/024-settings-plenty-connect.png)  
Settings > Plenty Connect

- Settings > Plenty Connect: opened a new screen or dialog

![Settings > Home Assistant, Not linked on your server](shots/025-settings-home-assistant-not-linked-on-your-server.png)  
Settings > Home Assistant, Not linked on your server

- Settings > Home Assistant, Not linked on your server: opened a new screen or dialog

![Settings > Your data](shots/026-settings-your-data.png)  
Settings > Your data

- Settings > Your data: opened a new screen or dialog

![Settings > Backups, No backups yet](shots/027-settings-backups-no-backups-yet.png)  
Settings > Backups, No backups yet

- Settings > Backups, No backups yet: opened a new screen or dialog

![Settings > Recycle bin](shots/028-settings-recycle-bin.png)  
Settings > Recycle bin

- Settings > Recycle bin: opened a new screen or dialog

![Settings > About Recycle bin](shots/029-settings-about-recycle-bin.png)  
Settings > About Recycle bin

- Settings > About Recycle bin: opened a new screen or dialog

![Settings > Privacy and security](shots/030-settings-privacy-and-security.png)  
Settings > Privacy and security

- Settings > Privacy and security: opened a new screen or dialog

![Settings > Advanced](shots/031-settings-advanced.png)  
Settings > Advanced

- Settings > Advanced: opened a new screen or dialog

- Settings > Help: opened another app (com.android.chrome)

![Settings > About](shots/032-settings-about.png)  
Settings > About

- Settings > About: opened a new screen or dialog


## Scenarios (checked on the server)


- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_NO9zSq0f.", "removed", null], ["Work phone", "dev_2p1VCy8k.", "on", null], ["Google sdk_gphone64_x86_64", "dev_pftHHAOC.", "on", null]], "records": {"todo": {"dev_2p1VCy8k.": 2, "dev_pftHHAOC.": 2, "(other)": 1}}}

![reinstalled: first open 1](shots/033-reinstalled-first-open-1.png)  
reinstalled: first open 1

![reinstalled: first open 2](shots/034-reinstalled-first-open-2.png)  
reinstalled: first open 2

![reinstalled: first open 3](shots/035-reinstalled-first-open-3.png)  
reinstalled: first open 3

![reinstalled: after Use Plenty Connect](shots/036-reinstalled-after-use-plenty-connect.png)  
reinstalled: after Use Plenty Connect

![reinstalled: first open 4](shots/037-reinstalled-first-open-4.png)  
reinstalled: first open 4

- uninstalled and installed again: {"devices": [["Old Pixel", "dev_NO9zSq0f.", "removed", null], ["Work phone", "dev_2p1VCy8k.", "on", null], ["Google sdk_gphone64_x86_64", "dev_pftHHAOC.", "removed", "dev_x859-ju-pbOj"], ["Google sdk_gphone64_x86_64", "dev_x859-ju-.", "on", null]], "records": {"todo": {"dev_2p1VCy8k.": 2, "dev_x859-ju-.": 2, "(other)": 1}}}

![reinstalled: main screen](shots/038-reinstalled-main-screen.png)  
reinstalled: main screen
# The test household

- Declan (admin): the app on the emulator joins as him.
- Sam: shares a calendar (Sam's footy), a note (Holiday ideas) and a list (Camping gear) with Declan, can edit;
  keeps a diary note and a text to himself (Declan must not see them).
- The household: Family calendar (with Dinner at Nan's), School terms (a calendar link, from the server),
  Groceries list, a Wi-Fi note (view only), Aunty May (a family contact), a library card in Wallet.
- Declan's old phone (removed from the server): one of each thing for every app, "From your old phone (…)". They must come back.
- Declan's work phone (still on the server): one of each, "From your other phone (…)". They stay that phone's.

## Server log
```
plenty-connect: not set up yet. Open the web page and use this setup code: TEST-HOUS-EHLD
Plenty Connect 0.11.0 on port 8787, data in /tmp/household-ef0tdJ
```
