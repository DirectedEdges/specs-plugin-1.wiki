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

* `Background blur`
* `Border color`
* `Border radius`
* `Border radius bottom left`
* `Border radius bottom right`
* `Border radius top left`
* `Border radius top right`
* `Border width`
* `Border width bottom`
* `Border width left`
* `Border width right`
* `Border width top`
* `Box shadow`
* `Dimension`, as applied to:
  * `Spacing` > `Gap`, `All`, `Left`, `Right`, `Bottom`, `Top`
  * `Sizing` > `Height`, `Width`
  * `Border Radius` > `All`, `Top`, `Bottom`, `Right`, `Left`
  * `Border Weight` > `All`, `Top`, `Bottom`, `Right`, `Left`
  * `Background blur`
* `Fill`
* `Font family`
* `Font size`
* `Height`
* `Horizontal resizing`
* `Item spacing` (in Token Studio, `Gap`)
* `Line height`
* `Layer blur`
* `Layout alignment`
* `Layout direction`
* `Letter spacing`
* `Opacity`
* `Padding top`
* `Padding bottom`
* `Padding left`
* `Padding right`
* `Paragraph indent`
* `Paragraph spacing`
* `Sizing`, as applied to:
  * `Sizing` > `Height`, `Width`
* `Spacing`
* `Text align horizontal`
* `Text case`
* `Text decoration`
* `Typography`
* `Vertical resizing`
* `Width`

### Not supported

The following attributes to which Token Studio tokens can be applied are not detected by the EightShapes Plugin:

* `Alpha` (the `a` of `rgba` values)
* `Asset`
* `Border` as a composite of `borderColor`, `borderWidth` and `borderStyle`
* `Composition`
* `Description`
* `Dimension`, as applied to:
  * `Sizing` > `All`
  * `Border radius`, when applied to `Top`, `Bottom`, `Left` and `Right` set simultaneously to the same value
  * `Border width`, when applied to `Top`, `Bottom`, `Left` and `Right` set simultaneously to the same value
* `Font weight`
* `Sizing`, as applied as:
  * `Sizing` > `All`. This applies space to both height and width simultaneously, and neither will be detected.
* `Visibility`
