# Palette constructor class
creates a palette from a chosen color.
```js
let palette = new Palette(color, bestPractice, highContrast);
```
## usage:
- **color:** Is a string. The color to make the palette from in HEX format.
- **bestPractice:** _Optional_, `true` by default, is a boolean that when true, Kozy will find the closest best color to use _(experimental)_.
- **highContrast:** _Optional_, `false` by default, is a boolean that when true, Kozy will make the color pallette easier to read for disabled people. We recommend you to add a toggle somewhere on your site as Kozy can be really hard to read even for anyone.

## returns:
```
{
  "baseColor": hexColor,
  "raw": {
    "v100": [h, s, l],
    "v90": [h, s, l],
    "v80": [h, s, l],
    "v70": [h, s, l],
    "v60": [h, s, l],
    "v50": [h, s, l],
    "v40": [h, s, l],
    "v30": [h, s, l],
    "v20": [h, s, l],
    "v10": [h, s, l],
    "v5": [h, s, l],
    "v1": [h, s, l],
  }
}
```
- **hexColor from baseColor** is the inputted hexadecimal color.
- **[h, s, l]** is an array of 3 integer corresponding to the hue, saturation and lightness of the color in HSL format.

# Hex to Hsl
Convert hexadecimal (HEX) to hue, saturation lightness (HSL).
## Usage:
```js
let hsl = hexToHsl(color);
```
- *color:* Is a string. The color to make the palette from in HEX format.

## Returns:
```
[h, s, l]
```
- **[h, s, l]** is an array of 3 integer corresponding to the hue, saturation and lightness of the color in HSL format.