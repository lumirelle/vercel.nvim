# Color Schema

**Source:** These colors come from Vercel's `--ds-*` design tokens, documented at <https://vercel.com/geist/colors> (right-click a swatch to copy raw HSL or HEX). Light values come from the `:root, :host, .light-theme, ...` rule and dark values from `.dark, .dark-theme, .invert-theme`.

**HSL to HEX:** Every token stores an HSL triple (`H, S%, L%`) as `--ds-{family}-{step}-value`, which the site consumes as `--ds-{family}-{step}: hsla(var(--ds-<family>-<step>-value), 1)`. The hex values below are the browser-computed sRGB values (equivalent to right-click → Copy HEX); differences of 1/255 or less are rounding, not palette changes.

## Light

```ts
const LIGHT_COLOR_SCHEME = {
  gray: {
    100: '#f2f2f2', // --ds-gray-100-value
    200: '#ebebeb', // --ds-gray-200-value
    300: '#e6e6e6', // --ds-gray-300-value
    400: '#ebebeb', // --ds-gray-400-value
    500: '#c9c9c9', // --ds-gray-500-value
    600: '#a8a8a8', // --ds-gray-600-value
    700: '#8f8f8f', // --ds-gray-700-value
    800: '#7d7d7d', // --ds-gray-800-value
    900: '#4d4d4d', // --ds-gray-900-value
    1000: '#171717', // --ds-gray-1000-value
  },
  blue: {
    100: '#f0f7ff', // --ds-blue-100-value
    200: '#ebf5ff', // --ds-blue-200-value
    300: '#e0f0ff', // --ds-blue-300-value
    400: '#cce6ff', // --ds-blue-400-value
    500: '#99ceff', // --ds-blue-500-value
    600: '#52aeff', // --ds-blue-600-value
    700: '#0072f5', // --ds-blue-700-value
    800: '#0062d1', // --ds-blue-800-value
    900: '#0068d6', // --ds-blue-900-value
    1000: '#00254d', // --ds-blue-1000-value
  },
  amber: {
    100: '#fff6e6', // --ds-amber-100-value
    200: '#fff4d6', // --ds-amber-200-value
    300: '#fef0cd', // --ds-amber-300-value
    400: '#ffdd8f', // --ds-amber-400-value
    500: '#ffc96b', // --ds-amber-500-value
    600: '#f5b047', // --ds-amber-600-value
    700: '#ffb224', // --ds-amber-700-value
    800: '#ff990a', // --ds-amber-800-value
    900: '#a35200', // --ds-amber-900-value
    1000: '#4e2009', // --ds-amber-1000-value
  },
  red: {
    100: '#fff0f0', // --ds-red-100-value
    200: '#ffebeb', // --ds-red-200-value
    300: '#ffe6e6', // --ds-red-300-value
    400: '#fdd8d8', // --ds-red-400-value
    500: '#f8b9b9', // --ds-red-500-value
    600: '#f87275', // --ds-red-600-value
    700: '#e5484d', // --ds-red-700-value
    800: '#da2f35', // --ds-red-800-value
    900: '#cb2a2f', // --ds-red-900-value
    1000: '#391417', // --ds-red-1000-value
  },
  green: {
    100: '#effbef', // --ds-green-100-value
    200: '#ebfaeb', // --ds-green-200-value
    300: '#daf6da', // --ds-green-300-value
    400: '#c6f1c7', // --ds-green-400-value
    500: '#99e69e', // --ds-green-500-value
    600: '#6cda75', // --ds-green-600-value
    700: '#45a557', // --ds-green-700-value
    800: '#398e4a', // --ds-green-800-value
    900: '#297a3a', // --ds-green-900-value
    1000: '#1b311e', // --ds-green-1000-value
  },
  teal: {
    100: '#eefcf9', // --ds-teal-100-value
    200: '#e5faf6', // --ds-teal-200-value
    300: '#d4f7f0', // --ds-teal-300-value
    400: '#bef4eb', // --ds-teal-400-value
    500: '#86ead9', // --ds-teal-500-value
    600: '#45dec5', // --ds-teal-600-value
    700: '#12a594', // --ds-teal-700-value
    800: '#0d8c7d', // --ds-teal-800-value
    900: '#067a6e', // --ds-teal-900-value
    1000: '#073c34', // --ds-teal-1000-value
  },
  purple: {
    100: '#f9f0ff', // --ds-purple-100-value
    200: '#f9f1fe', // --ds-purple-200-value
    300: '#f4e8fc', // --ds-purple-300-value
    400: '#eddcf9', // --ds-purple-400-value
    500: '#d5b1f1', // --ds-purple-500-value
    600: '#bf89ec', // --ds-purple-600-value
    700: '#8e4ec6', // --ds-purple-700-value
    800: '#763da9', // --ds-purple-800-value
    900: '#7820bc', // --ds-purple-900-value
    1000: '#2e004d', // --ds-purple-1000-value
  },
  pink: {
    100: '#ffebf5', // --ds-pink-100-value
    200: '#feecf2', // --ds-pink-200-value
    300: '#fce3ec', // --ds-pink-300-value
    400: '#f9d7e2', // --ds-pink-400-value
    500: '#f5b8cc', // --ds-pink-500-value
    600: '#ee87a7', // --ds-pink-600-value
    700: '#ea3e83', // --ds-pink-700-value
    800: '#df2670', // --ds-pink-800-value
    900: '#bd2864', // --ds-pink-900-value
    1000: '#430a23', // --ds-pink-1000-value
  },
  background: {
    100: '#ffffff', // --ds-background-100-value
    200: '#fafafa', // --ds-background-200-value
  },
}
```

## Dark

```ts
const DARK_COLOR_SCHEME = {
  gray: {
    100: '#1a1a1a', // --ds-gray-100-value
    200: '#1f1f1f', // --ds-gray-200-value
    300: '#292929', // --ds-gray-300-value
    400: '#2e2e2e', // --ds-gray-400-value
    500: '#454545', // --ds-gray-500-value
    600: '#878787', // --ds-gray-600-value
    700: '#8f8f8f', // --ds-gray-700-value
    800: '#7d7d7d', // --ds-gray-800-value
    900: '#a1a1a1', // --ds-gray-900-value
    1000: '#ededed', // --ds-gray-1000-value
  },
  blue: {
    100: '#0f1c2e', // --ds-blue-100-value
    200: '#10233d', // --ds-blue-200-value
    300: '#0f2f57', // --ds-blue-300-value
    400: '#0d3868', // --ds-blue-400-value
    500: '#0a4380', // --ds-blue-500-value
    600: '#0091ff', // --ds-blue-600-value
    700: '#0072f5', // --ds-blue-700-value
    800: '#0062d1', // --ds-blue-800-value
    900: '#52a8ff', // --ds-blue-900-value
    1000: '#ebf6ff', // --ds-blue-1000-value
  },
  amber: {
    100: '#291800', // --ds-amber-100-value
    200: '#331b00', // --ds-amber-200-value
    300: '#4d2a00', // --ds-amber-300-value
    400: '#573300', // --ds-amber-400-value
    500: '#6b4105', // --ds-amber-500-value
    600: '#e79d13', // --ds-amber-600-value
    700: '#ffb224', // --ds-amber-700-value
    800: '#ff990a', // --ds-amber-800-value
    900: '#f2a20d', // --ds-amber-900-value
    1000: '#fef3dc', // --ds-amber-1000-value
  },
  red: {
    100: '#2a1314', // --ds-red-100-value
    200: '#3c1618', // --ds-red-200-value
    300: '#561a1e', // --ds-red-300-value
    400: '#671e21', // --ds-red-400-value
    500: '#832126', // --ds-red-500-value
    600: '#e5484d', // --ds-red-600-value
    700: '#e5484d', // --ds-red-700-value
    800: '#d93036', // --ds-red-800-value
    900: '#ff6166', // --ds-red-900-value
    1000: '#feecee', // --ds-red-1000-value
  },
  green: {
    100: '#0b2212', // --ds-green-100-value
    200: '#0f2e18', // --ds-green-200-value
    300: '#12361b', // --ds-green-300-value
    400: '#0c451b', // --ds-green-400-value
    500: '#126426', // --ds-green-500-value
    600: '#1a9338', // --ds-green-600-value
    700: '#45a557', // --ds-green-700-value
    800: '#398e4a', // --ds-green-800-value
    900: '#62c073', // --ds-green-900-value
    1000: '#e5fbea', // --ds-green-1000-value
  },
  teal: {
    100: '#04201b', // --ds-teal-100-value
    200: '#062822', // --ds-teal-200-value
    300: '#083a33', // --ds-teal-300-value
    400: '#053d35', // --ds-teal-400-value
    500: '#085e53', // --ds-teal-500-value
    600: '#0c9784', // --ds-teal-600-value
    700: '#12a594', // --ds-teal-700-value
    800: '#0d8c7d', // --ds-teal-800-value
    900: '#0ac7b4', // --ds-teal-900-value
    1000: '#e0faf4', // --ds-teal-1000-value
  },
  purple: {
    100: '#231528', // --ds-purple-100-value
    200: '#2e1938', // --ds-purple-200-value
    300: '#422154', // --ds-purple-300-value
    400: '#4f2768', // --ds-purple-400-value
    500: '#5f2e85', // --ds-purple-500-value
    600: '#8e4ec6', // --ds-purple-600-value
    700: '#8e4ec6', // --ds-purple-700-value
    800: '#763da9', // --ds-purple-800-value
    900: '#bf7af0', // --ds-purple-900-value
    1000: '#f8edfc', // --ds-purple-1000-value
  },
  pink: {
    100: '#28151d', // --ds-pink-100-value
    200: '#3a1726', // --ds-pink-200-value
    300: '#4f1c31', // --ds-pink-300-value
    400: '#551b33', // --ds-pink-400-value
    500: '#6c1e3e', // --ds-pink-500-value
    600: '#b31a57', // --ds-pink-600-value
    700: '#ea3e83', // --ds-pink-700-value
    800: '#df2670', // --ds-pink-800-value
    900: '#f75f8f', // --ds-pink-900-value
    1000: '#feecf4', // --ds-pink-1000-value
  },
  background: {
    100: '#0a0a0a', // --ds-background-100-value
    200: '#000000', // --ds-background-200-value
  },
}
```

