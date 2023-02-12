# FAQ
The text found on this page was copied and proofread from [here](https://web.archive.org/web/20120224051322/http://gp2xwiz.co.uk/wiki/FAQ) on the Wayback Engine.
## How do I install emulators, games and other applications?
Unlike Windows applications, which tend to install themselves, there is no need to do that with Wiz applications. Simply unzip the archive it comes in, consult the `README` file and then copy the required files to a folder somewhere on your SD card. Then, if using the default Wiz menu, you simply select `Launcher`, navigate to the applications folder and select the `appname.gpe` file.

However, not all applications are the same and these instructions may not apply to all of them. Generally speaking, following these instructions should work and any extra information required will usually be supplied in a `README`.

## How do I get the menu back up in my emulator?
There are many emulators released for the Wiz and these button combinations change all the time, so it is best to check the `README` file for your particular emulator which should contain this information under the controls section. However, if you are unable to do this for some reason, then here is a list of some common emulators and their key combinatons used to get back to the emulator menu. Keep in mind that it may not be entirely up to date:
* **Dr. PocketSnes** - Press the Volume +/- at the same time.
* **Picodrive** - Press the "Select" button.
* **MAME4All** - Press the L + R + "Select" buttons.
* **GPFCE** - Press L + "Select" buttons.
* **VICE** - Press the "Select" button.
* **gpSP** - Press the "Y" button.

## The touchscreen is inaccurate. Does this mean my Wiz is faulty?
The short answer to this question is no. The first thing you should try is going to the Wiz `Settings` menu and selecting `Calibration`. Then follow the on-screen instructions to calibrate your touchscreen.  

Sometimes, one-sided pressure from the case can cause inaccuracy. In this case, try softly pushing the case onto the device, through putting light pressure onto spots left and right of the screen. This should only help if there are gross inaccuracies.  

Changing the Wiz clock speed by overclocking or underclocking is known to cause issues with touchscreen accuracy.

## Why are my video files not playing correctly on the Wiz?
An expanded port of [Mplayer](https://dl.openhandhelds.org/cgi-bin/wiz.cgi?0,0,0,0,114,413) by Ikari is available which has support for H/W YUV 4:2:0 layer, overclocking, subtitles, multiple file formats, and several additional features over the built-in Wiz player. It is available on the [Wiz Archive](https://dl.openhandhelds.org/cgi-bin/wiz.cgi) at [OpenHandhelds.org](https://www.openhandhelds.org/index.php)

Currently the built-in Wiz video player only supports videos compressed using either MP4, DivX, or XviD codecs. Furthermore, even if a video file uses the correct codec for compression it may still not play back correctly on the Wiz if it has a resolution that is too large relative to the screens.

If your video files do have issues during playback then try re-encoding them to use one of the correct video codecs and have a resolution of 320x240. A resolution larger than this does not yield any benefit when played back on the Wiz. Furthermore, MP4 playback is rather haphazard in the version 1.0 Wiz firmware, so for the best playback performance it is best to use either the DivX or XviD codec with an AVI container.

## Is it safe to overclock my Wiz?
Yes. Overclocking your Wiz is perfectly safe, though it may marginally reduce the life of your console. Selecting a clock speed that is too high will cause the system to freeze, crash or restart.

A large majority of Wiz handhelds can be overclocked up to 800Mhz with no ill effects.