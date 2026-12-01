# hugo-ipa-vowel-chart

A Hugo "theme" containing a shortcode to display an SVG image of vowels on an IPA vowel chart.

## Installation

Within your Hugo site's Git repo, run:

```bash
git submodule add https://github.com/nai888/hugo-ipa-vowel-chart.git themes/hugo-ipa-vowel-chart
```

Then, in your `hugo.toml` file, add the theme. Note that Hugo IPA Vowel Chart is *not* a full theme, merely a single shortcode, so you'll want to pair it with another theme.

```toml
theme = ['hugo-ipa-vowel-chart', ...]
```

To later update the theme submodule:

```bash
git submodule update --remote themes/hugo-ipa-vowel-chart
```

## Usage

To add the vowel chart to your page, use the `vowel-chart` shortcode, specifying which vowels to display on the chart. The example here shows all the vowels the shortcode can process.

```go
{{< vowel-chart "i ɨ ɯ ɪ ʊ e ɘ ɤ e̞ ə ɤ̞ ɛ ɜ ʌ æ a ä ɑ y ʉ u ʏ ø ɵ o ø̞ o̞ œ ɞ ɔ ɐ ɶ ɒ" >}}
```

When the hugo site is generated, the above shortcode will display a comprehensive diagram of vowels.

![All vowels](./static/full-diagram.png)

An optional second argument specifies the maximum width of the diagram (since otherwise SVGs expand to fill their container).

```go
{{< vowel-chart "a e i o u y" "16rem" >}}
```

![Smaller diagram](./static/small-diagram.png)

Alternatively, rather than specifying the width in the shortcode, you could use CSS:

```css
svg.vowel-chart {
  max-width: 16rem;
}
```

Specifying the width within the shortcode will always override the CSS.
