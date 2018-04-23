# Installation
- [Safari Extension Gallery](#safari-extension-gallery)
- [Manual Installation](#manual-installation)

## Safari Extension Gallery
The preferred method of installation is to install from the [extension gallery](https://safari-extensions.apple.com/details/?id=com.el1t.uBlock-3NU33NW2M3).
This allows the extension to update automatically, and the submissions are approved by Apple. However, [updates](#automatic-updates) will be delayed due to the approval process.

## Manual Installation
This method is more prone to error and does not offer manual updates, but does allow you to install older versions (may need to uninstall existing version first to downgrade).
- Download [`uBlock0.safariextz`](https://github.com/el1t/uBlock/releases/latest)
- Open the downloaded extension
- At this point, you may be presented with a popup asking if you want to install from the Gallery
    - To continue installing manually, click **Install from Developer**
- In final Safari popup:
    - Click **Trust**

### Troubleshooting

If clicking *Trust* [does not work](https://github.com/el1t/uBlock-Safari/issues/6), you may [need to use keyboard controls](https://discussions.agilebits.com/discussion/57442/safari-extensions-dont-install-but-no-error-message):

> 1. Launch **System Preferences** and open the **Keyboard** pane.
> 1. Switch to the **Shortcuts** tab.
> 1. Toggle **All Controls** to selected.
> 1. Re-attempt to install the extension and use the `Tab` key on the keyboard to highlight **Trust**.
> 1. Press the `Space bar` key to press the **Trust** button once selected.


# Updating
Before updating, I recommend backing up uBlock settings if possible, just in case.
- [Automatic Updates](#automatic-updates) (*Safari Extension Gallery only*)
- [Manual Updates](#manual-updates)

## Automatic Updates
If you installed the extension through Safari's [Extension Gallery](https://safari-extensions.apple.com), then make sure that you have **Automatically update extensions from the Safari Extension Gallery** checked at the bottom of Safari > Preferences > Extensions. Just note that due to Apple's approval process, automatic updates may arrive weeks after a new release is published on Github.

## Manual Updates
Shortly after a release is available for download, you can easily update to it manually through Safari.
- Safari > Preferences
- Select the Extensions tab
- Select Updates (see screenshot below)
- Click update

Alternatively, you can perform a [manual installation](#manual-installation) of the newer version.

[[https://user-images.githubusercontent.com/5885378/31588279-8ea292fc-b1bd-11e7-802e-293619464b80.png|alt=Extension Updates Screenshot]]