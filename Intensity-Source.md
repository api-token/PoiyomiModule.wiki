## User Defined
User selects the intensity of the emission.
## Curve
The strength of the emission is mapped to a curve. The `Intensity Curve Map` property should be a grayscale image, with black representing the beginning of the curve and white representing the end.
## AudioLink
Users can select whether to use just one band from AudioLink, or to map each band to a map. When `Map` is selected, each band is mapped similar to the `Curve` source. However, the `Band Map` should be an RGBA image. The value of each channel corresponds with an AudioLink band. Red for bass, green for low mids, blue for high mids, and alpha for treble. For the alpha channel only, the value from the channel is subtracted from one. This is done to make creating an image for the band map easier. A fully transparent image will result in 100% weight for the treble band. The curve for each band will scale the volume and by extension the intensity.