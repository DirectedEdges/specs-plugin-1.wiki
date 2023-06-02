The EightShapes Specs plugin Pro upgrade formats attributes as tokens managed by the [Tokens Studio for Figma](https://docs.tokens.studio/) plugin available in the [Figma Community](https://www.figma.com/community/plugin/843461159747178978/Tokens-Studio-for-Figma-(Figma-Tokens)).

## Examples

![image](https://github.com/EightShapes/specs-plugin/assets/1165904/a89e94e6-28ad-440d-bc28-da3988a26df8)
Comparing Anatomy attributes of basic outputs (on the left) versus Token Studio tokens (on the right)

![image](https://github.com/EightShapes/specs-plugin/assets/1165904/edba0906-312e-44eb-9e7b-8eac878fbe30)
Comparing Layout and spacing attributes of basic outputs (on the left) versus with Token Studio tokens (on the right)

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

## Attribute support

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
* `dimension`, as applied to:
  * `Spacing` > `Gap`, `All`, `Left`, `Right`, `Bottom`, `Top`
  * `Sizing` > `Height`, `Width`
  * `Border Radius` > `All`, `Top`, `Bottom`, `Right`, `Left`
  * `Border Weight` > `All`, `Top`, `Bottom`, `Right`, `Left`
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

### Not supported

The following attributes to which Token Studio tokens can be applied are not detected by the EightShapes Plugin:

* `alpha` (the `a` of `rgba` values)
* `asset`
* `border` as a composite of `borderColor`, `borderWidth` and `borderStyle`
* `composition`
* `description`
* `dimension`, as applied to:
  * `Sizing` > `All`
  * `Border radius`, when applied to `Top`, `Bottom`, `Left` and `Right` set simultaneously to the same value
  * `Border width`, when applied to `Top`, `Bottom`, `Left` and `Right` set simultaneously to the same value
* `fontWeights`
* `horizontalPadding` (instead, refer to `paddingLeft`)
* `sizing` (instead, refer to `width` and `height`)
* `verticalPadding` (instead, refer to `paddingTop`)
* `visibility`
