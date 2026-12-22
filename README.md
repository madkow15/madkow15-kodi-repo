# Madkow15 Kodi repository

Install this repository once and Kodi keeps the **Madkow15** skin up to date by itself.

Works with Kodi 21 (Omega) and Kodi 22.

## Install

1. In Kodi go to **Settings → System → Add-ons** and turn on **Unknown sources** (only needed once).
2. Download **[repository.madkow15.zip](https://github.com/madkow15/madkow15-kodi-repo/raw/main/repository.madkow15.zip)** and keep it as a zip. Don't unzip it.
3. **Settings → Add-ons → Install from zip file**, then pick `repository.madkow15.zip`.
4. **Settings → Add-ons → Install from repository → Madkow15 Repository → Look and feel → Skin → Madkow15 → Install.**
5. Say **Yes** when Kodi asks whether to switch to the new skin.

### Already installed the skin from a zip?

Do all the steps anyway. In step 4 the button says **Update** or **Reinstall** instead of Install. Installing it through the repository is what tells Kodi where its updates come from. Your skin settings are kept.

## Updates

Kodi checks for updates when it starts and about once a day after that. To check right away:
**Settings → Add-ons → My add-ons → Look and feel → Skin → Madkow15**, open the info screen, then choose **Update**.

If updates don't arrive, check **Settings → System → Add-ons → Updates**. It should say *Install updates automatically*, or *Notify, but don't install* if you'd rather approve each one.

## What's in this repository

Only finished, installable add-ons. The skin's source code is kept elsewhere.

```
repository.madkow15.zip      the file to install (step 2 above)
addons.xml, addons.xml.md5   the list Kodi reads to find new versions
zips/<add-on>/               the add-on zips, each with a .sha256 checksum Kodi verifies
```

Only the owner can change this repository. Kodi checks every download against its `.sha256` checksum before installing it.
