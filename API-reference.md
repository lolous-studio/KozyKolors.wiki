# Palette constructor class
```js
let palette = new Palette(color, bestPractice, highContrast);
```
*color:* Is a string. The color to make the palette from in HEX format.

*bestPractice:* _Optional_, `true` by default, is a boolean that when true, Kozy will find the closest best color to use _(experimental)_.

*highContrast:* _Optional_, `false` by default, is a boolean that when true, Kozy will make the color pallette easier to read for disabled people. We recommend you to add a toggle somewhere on your site as Kozy can be really hard to read even for anyone.