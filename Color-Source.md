## User Selection
User selects emission color.

## Gradient
A gradient is mapped to a map to determine color. 

## AudioLink
User selects colors for each AudioLink band.
### Band Map
The band map defines where each band of the emission will show. This should be an RGBA image. The value of each channel corresponds with an AudioLink band. Red for bass, green for low mids, blue for high mids, and alpha for treble. For the alpha channel only, the value from the channel is subtracted from one. This is done to make creating an image for the band map easier. A fully transparent image will result in 100% weight for the treble band.