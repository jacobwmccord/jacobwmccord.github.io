# ibtmap

This is an interactive sky map for use with the [Itty Bitty Telescope](https://nightsky.jpl.nasa.gov/media/documents/resources/ibtmanual2.pdf) (IBT), or any telescope without a built-in star-finding function.

It supports display of basic sky objects (planets, bright stars, significant astronomical radio sources) and plotting microphone output from an IBT speaker directly on a sky map.

The app is best run on a mobile device with orientation and audio sensors, but can provide a basic sky map even on a desktop (_note: Android devices have not been tested yet_). The page can also be [cached for offline use](https://www.cdc.gov/niosh/mining/tools/installpwa.html).

### How to Use

1. Set up your telescope, open the map, and select the __"Calibrate"__ button.
2. Choose your input type. __"Visible Light"__ will just track telescope orientation, while __"Radio"__ will also plot microphone input. Allow any necessary permissions (orientation and/or microphone).
3. Select your location.
4. Align your device and telescope, for example, you could hold your phone parallel to a finderscope, or against the reciever arm of an IBT. Anything that allows the device and telescope to move as one combined unit will work.
5. While keeping the device and telescope aligned, point your telescope at one of the given alignment targets. Once the telescope is pointed, select the appropriate alignment target.
6. That's it! You should see a red marker for your telescope orientation, and additional plotted data on the map if you're using audio.

### Notes

- You can use the target icon in the top-left to follow the telescope pointer.
- If you close the website or app (or even just temporarily switch away from them), you'll have to recalibrate, unless you _ensure_ the device is at the same orientation immediately before and after opening/closing the app.
- The audio data plot is a weighted average of overall volume and average pitch. The value at a particular point in the sky will remain unchanged unless you point the IBT back at that point to overwrite it with new data.


### Future

Custom observing locations; additional calibration targets; other astronomical radio sources on the map