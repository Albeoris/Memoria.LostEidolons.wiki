Colorize preferred gifts in the camp dialogues in different color.

## Configuration

Some features are **turned on by default**. To change them you need to edit the [[configuration file|Features/Configuration]].

```
[Camp.Activities.Gifts]

## Colorize preferred gifts in the camp dialogues in different color. See [PreferredGiftsColor]
# Setting type: Boolean
# Default value: true
ColorizePreferredGifts = true

## Colorize common gifts in the camp dialogues in different color. See [CommonGiftsColor]
# Setting type: Boolean
# Default value: true
ColorizeCommonGifts = true

## Color of preferred gifts.
# Setting type: Color
# Default value: cyan
# Acceptable values: #RRGGBBAA, None, black, blue, clear, cyan, gray, green, magenta, red, white, yellow
PreferredGiftsColor = cyan

## Color of common gifts.
# Setting type: Color
# Default value: #7D7D7DFF
# Acceptable values: #RRGGBBAA, None, black, blue, clear, cyan, gray, green, magenta, red, white, yellow
CommonGiftsColor = #7D7D7DFF
```