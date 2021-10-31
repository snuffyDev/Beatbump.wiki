# The Issue

With the recent iOS 15 update autoplay doesn't work, only when Safari is open (eg. if you switch to a different app, Safari will refuse to play the next song).

# The Solution

Currently the only fix I've been able to find is this:

- Open the Settings App
- Scroll down to Safari
- Open Safari's Settings
  - Scroll all the way to the bottom
  - Open "Advanced"
  - Tap on "Experimental Features"

Within Experimental Features scroll down until you find 'GPU Process: Media' and 'GPU Process: Video Capture'. Disable both of those settings and force-quit out of Safari, then you can relaunch Safari and enjoy Beatbump again! 

## Visual Aids
| <img src="https://i.imgur.com/AixbUFo.jpg" width="300px" height="auto" alt="disabled settings"/> | <img src="https://github.com/snuffyDev/Beatbump/blob/master/.repo/images/wiki_ios.gif" width="300px" height="auto"/>
|-- |-- |
| _Ensure these settings are disabled_ | _GIF Walkthrough_