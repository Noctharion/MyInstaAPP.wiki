# Updates

Open **MyInsta → More settings → Updates** to see the installed version, the latest release and its notes, and to check manually. Releases, notes and downloads are published on the [official website](https://myinsta.dev/releases).

## Channels

Every MyInsta build belongs to one channel:

| Channel | What it is |
| --- | --- |
| **Dev** | Development and test builds. |
| **Alpha** | Early test releases. |
| **Beta** | Public test releases, for example **v27.1.0 Beta 1**. |
| **Stable** | Regular releases. |

The channel is part of the release name; the version number itself does not encode a channel. **Offer beta releases** (on by default) lets Stable and Dev builds also see the latest beta, labelled Beta, without changing the installed build's channel.

An Alpha or Beta build that has been replaced, by a newer build of its channel or by a Beta or Stable release of the same or a newer version, shows **Update required** and asks you to update before you keep using the app.

## Package and architecture

The updater matches the installed Clone/UnClone package and APK architecture. An unavailable matching release does not substitute a different package or architecture. MyInsta's version, Instagram's base version and the release build number are separate values.

## Download and install

Ad-free downloads are downloaded in the app, checked against the published SHA-256 and signing certificate, and then handed to Android's installer; Android may ask you to allow installs from Instagram (or MyInsta for Clone) and to confirm. A release signed with a different key cannot update the installed app. External downloads open in your browser. A protected beta asks for the beta password before the download starts.

**Automatic updates** (off by default) downloads and checks new releases in the background on Wi-Fi, then asks Android to install them. Android may still ask you to confirm, and a protected beta needs its password first.

## Notifications and Home announcement

Eligible newer releases can produce an Android notification and a Home announcement with patch notes. Dismissing an announcement does not install anything. Notification visibility also depends on Android's permissions and channel settings. Temporary network failures keep the last valid release information; a release appears only after it is published.

Use [official support](https://myinsta.dev/support) if the expected variant is unavailable. Language-pack corrections have a separate publication workflow described in [Translations](Translations).
