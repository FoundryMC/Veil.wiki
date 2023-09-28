Veil provides an expansive Color class, with a basic Filter system for said colors. The Color class itself contains a lot of utility methods, including methods to saturate, desaturate, lighten, darken, invert and mix colors. Colors can be created from RGB(A) float values, RGB(A) int values and RGBA hex values (including strings), and can be processed back into one of those, i.e you can go from an RGBA float value, to a Veil Color, to a hex string.

Veil also provides some default colors, along with some useful vanilla Minecraft colors - such as the 3 vanilla tooltip color values.

## Filters
Veil provides some basic Color filters by default, Sepia and Grayscale. By calling `FILTER.apply(Color color, float value);`, you will apply the filter to that color.

IFilterType is a functional interface, allowing extensibility by other developers in their projects. 