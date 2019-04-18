## Before you begin:
* Install the Pi into it's case
* Install the probe you've chosen, this is the GPIO Pinout configuration that I used: [GPIO Pinout](GIO-Pinout)
* Install [balenaEtacher](https://www.balena.io/etcher/) on the computer you'll use to flash the SD card
* Ensure that you have created an account at [Balena.io](https://balena.io)
* Ensure you have the [balina-cli](https://www.balena.io/docs/reference/cli/#npm-install) installed

## Balena Installation

### Create the Application

Start by creating a new application on your Balena dashboard. I'll be calling mine `PiProbes`. Select `Raspberry Pi 3` for the device type. Leave the project type as `Starter`.

![](https://i.imgur.com/15dj7z0.gif)

### Enable the 1-Wire interface

Enable the 1-Wire interface for your whole fleet by adding `RESIN_HOST_CONFIG_dtoverlay` = `w1-gpio` to your fleet configuration.

![](https://i.imgur.com/5Xh8d8R.gif)

### Create a Device Image and Flash it

Create a device image by clicking the `+ Add Device` button within your application. Select either `Development` or `Production` for the image type. I'll be using Production. Enable wireless if desired and enter your Wifi credentials. Then download the image.

![](https://assets.balena.io/blog-common/2018_balenaDash/download_image.gif)
##### [GIF credit](https://www.balena.io/blog/deploy-network-wide-ad-blocking-with-pi-hole-and-a-raspberry-pi/)

After the image has downloaded, open balenaEtcher, select the image zip file, ensure the right disk is selected, and finally then flash it.

![](https://www.balena.io/blog/content/images/2018/11/image11.gif)
##### [GIF credit](https://www.balena.io/blog/deploy-network-wide-ad-blocking-with-pi-hole-and-a-raspberry-pi/)

Once the image has flashed, insert the SD card into your Pi and turn it on. You'll see it populate in the devices section of your dashboard.

### Deploy the project

Authorize the `balena-cli` with your account. You only need to do this the first time you use the `belena-cli`.

![](https://i.imgur.com/KwcXor7.gif)

Clone this repo to your machine, enter that directory and checkout to the latest tag. Then deploy piProbe to your application, in my example the application name is `PiProbes`.

```bash
git clone https://github.com/MelonSmasher/piProbe.git && cd piProbe;
git checkout $(git describe --tags `git rev-list --tags --max-count=1`);
balena deploy PiProbes;
```

![](https://i.imgur.com/4cb0vAJ.gif)