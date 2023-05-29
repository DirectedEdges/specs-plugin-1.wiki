The EightShapes Specs plugin Pro upgrade formats attributes as tokens managed by the [Tokens Studio for Figma](https://docs.tokens.studio/) plugin available in the [Figma Community](https://www.figma.com/community/plugin/843461159747178978/Tokens-Studio-for-Figma-(Figma-Tokens)).

## Examples

![image](https://github.com/EightShapes/specs-plugin/assets/1165904/45abd1b5-f98e-49b9-84cb-e061db38e4db)
Comparison of Anatomy basic attribute output (on the left) with Token Studio tokens (on the right)

![image](https://github.com/EightShapes/specs-plugin/assets/1165904/27c7f384-68ab-4abe-ad29-5a5ef674c64b)
Comparison of Layout and spacing basic attribute output (on the left) with Token Studio tokens (on the right)

## Getting started

To display Tokens Studio tokens:

1. Open the EightShapes Specs plugin.
2. Click on the Upgrade button.
3. Checkout to subscribe to EightShapes Specs plugin Pro.
4. Select one or more items to which Tokens Studio tokens have been applied.
5. Click on the Create Specs button.
6. View results

## Details

* Tokens are replaced in all three sections: Anatomy, Properties, and Layout and Spacing.
* Tokens, when detected, are favored over both hardcoded attribute values as well as Figma styles for color, text and effects.

### Supported attributes

Relative to Tokens Studio's [available properties](https://github.com/tokens-studio/figma-plugin/blob/main/src/constants/Properties.ts), the EightShapes Specs plugin currently supports the following attributes:

* `backgroundBlur`
* `borderColor`
* `borderRadius`
* `borderRadiusBottomLeft`
* `borderRadiusBottomRight`
* `borderRadiusTopLeft`
* `borderRadiusTopRight`
* `borderWidth`
* `borderWidthBottom`
* `borderWidthLeft`
* `borderWidthRight`
* `borderWidthTop`
* `boxShadow`
* `fill`
* `fontFamilies`
* `fontSizes`
* `height`
* `horizontalResizing`
* `itemSpacing`
* `lineHeights`
* `layerBlur`
* `layoutAlignment`
* `layoutDirection`
* `letterSpacing`
* `opacity`
* `paddingTop`
* `paddingBottom`
* `paddingLeft`
* `paddingRight`
* `paragraphIndent`
* `paragraphSpacing`
* `spacing`
* `textAlignHorizontal`
* `textCase`
* `textDecoration`
* `typography`
* `verticalResizing`
* `width`

The following properties are not directly supported:

* `alpha` (the `a` of `rgba` values)
* `asset`
* `border` (instead, refer to more specific border properties)
* `composition`
* `description`
* `dimension` (instead, refer to `itemSpacing` and `paddingTop`)
* `fontWeights`
* `horizontalPadding` (instead, refer to `paddingLeft`)
* `sizing` (instead, refer to `width` and `height`)
* `verticalPadding` (instead, refer to `paddingTop`)
* `visibility`
