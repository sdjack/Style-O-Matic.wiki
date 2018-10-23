Grid
================
##### Grid: ver.0.0.0 
**Typical render usage:**

```js
const GridExample = () => (
  <Grid>
    Example Content
  </Grid>
);

export default GridExample;
```
---
**Generated Styles:**
```css

.ui-grid {
  display: block;
  padding: 0;
  max-width: 1200px;
  margin-left: auto;
  margin-right: auto; }
.ui-grid-row {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: space-around;
  align-content: space-around;
  max-width: 100%;
  padding-left: 20px;
  padding-right: 20px;
  margin-bottom: 4px; }
  .ui-grid-row > .ui-grid-row {
    padding: 12px 0 12px 24px; }
.ui-grid-column,
.ui-grid-row-column {
  display: inline-block;
  flex-grow: 1;
  flex-shrink: 1;
  margin: 2px 0.1em 6px;
  padding-left: 0.25%;
  padding-right: 0.25%;
  padding-bottom: 0.4em; }
  .ui-grid-column.ui-panel,
  .ui-grid-row-column.ui-panel {
    margin: 0.33em 0.1em; }
  .ui-grid-column.span-1,
  .ui-grid-row-column.span-1 {
    flex-basis: 7.8%; }
  .ui-grid-column.span-2,
  .ui-grid-row-column.span-2 {
    flex-basis: 16.1%; }
  .ui-grid-column.span-3,
  .ui-grid-row-column.span-3 {
    flex-basis: 24.5%; }
  .ui-grid-column.span-4,
  .ui-grid-row-column.span-4 {
    flex-basis: 32.5%; }
  .ui-grid-column.span-5,
  .ui-grid-row-column.span-5 {
    flex-basis: 41.1%; }
  .ui-grid-column.span-6,
  .ui-grid-row-column.span-6 {
    flex-basis: 49.5%; }
  .ui-grid-column.span-7,
  .ui-grid-row-column.span-7 {
    flex-basis: 57.8%; }
  .ui-grid-column.span-8,
  .ui-grid-row-column.span-8 {
    flex-basis: 65.5%; }
  .ui-grid-column.span-9,
  .ui-grid-row-column.span-9 {
    flex-basis: 74.6%; }
  .ui-grid-column.span-10,
  .ui-grid-row-column.span-10 {
    flex-basis: 82.8%; }
  .ui-grid-column.span-11,
  .ui-grid-row-column.span-11 {
    flex-basis: 91.2%; }
  .ui-grid-column.span-12,
  .ui-grid-row-column.span-12 {
    flex-basis: 99.5%; }
  @media screen and (max-width: 1024px) {
    .ui-grid-column,
    .ui-grid-row-column {
      flex-basis: auto; } }
.ui-grid-divider {
  padding: 2px 14px 2px 2px;
  border: 0px solid rgba(0, 0, 0, 0);
  border-right: 1px solid rgba(0, 0, 0, 0.2);
  border-bottom: 0px solid rgba(0, 0, 0, 0); }
  @media screen and (max-width: 1024px) {
    .ui-grid-divider {
      padding: 2px 2px 14px 2px;
      border-right: 0px solid rgba(0, 0, 0, 0);
      border-bottom: 1px solid rgba(0, 0, 0, 0.2); } }
.ui-grid-post-divider {
  padding: 2px 2px 2px 14px; }
  @media screen and (max-width: 1024px) {
    .ui-grid-post-divider {
      padding: 14px 2px 2px 2px; } }
```
---
**SCSS Vars:**
```scss
$color-black: rgba(0,0,0,1)
$color-white: rgba(255,255,255,1)
$color-grey: rgba(223,223,223,1)
$color-dark: rgba(63,67,72,1)
$color-darker: rgba(47,51,56,1)
$color-darkest: rgba(31,35,40,1)
$color-muted: rgba(153,153,153,1)
$color-light: rgba(207,211,216,1)
$color-lighter: rgba(223,227,232,1)
$color-lightest: rgba(239,243,248,1)
$color-ultra-light: rgba(245,248,251,1)
$color-black-contrast: rgba(255,255,255,1)
$color-white-contrast: rgba(0,0,0,1)
$color-grey-contrast: rgba(255,255,255,1)
$color-red: rgba(211,47,47,1)
$color-orange: rgba(245,124,0,1)
$color-yellow: rgba(251,192,45,1)
$color-green: rgba(56,142,60,1)
$color-blue: rgba(25,118,210,1)
$color-indigo: rgba(48,63,159,1)
$color-violet: rgba(123,31,162,1)
$color-red-active: rgba(229,131,131,1)
$color-orange-active: rgba(255,174,92,1)
$color-yellow-active: rgba(253,222,145,1)
$color-green-active: rgba(104,196,109,1)
$color-blue-active: rgba(100,169,237,1)
$color-indigo-active: rgba(101,115,208,1)
$color-violet-active: rgba(177,75,220,1)
$color-red-darkened: rgba(171,36,36,1)
$color-orange-darkened: rgba(194,98,0,1)
$color-yellow-darkened: rgba(240,173,5,1)
$color-green-darkened: rgba(42,105,45,1)
$color-blue-darkened: rgba(20,92,164,1)
$color-indigo-darkened: rgba(36,47,120,1)
$color-violet-darkened: rgba(90,23,119,1)
$color-red-contrast: rgba(255,235,238,1)
$color-orange-contrast: rgba(255,243,224,1)
$color-yellow-contrast: rgba(255,253,231,1)
$color-green-contrast: rgba(232,245,233,1)
$color-blue-contrast: rgba(227,242,253,1)
$color-indigo-contrast: rgba(232,234,246,1)
$color-violet-contrast: rgba(237,231,246,1)
$color-red-contrast-active: rgba(255,255,255,1)
$color-orange-contrast-active: rgba(255,255,255,1)
$color-yellow-contrast-active: rgba(255,255,255,1)
$color-green-contrast-active: rgba(255,255,255,1)
$color-blue-contrast-active: rgba(255,255,255,1)
$color-indigo-contrast-active: rgba(255,255,255,1)
$color-violet-contrast-active: rgba(255,255,255,1)
$color-red-contrast-darkened: rgba(255,184,195,1)
$color-orange-contrast-darkened: rgba(255,223,173,1)
$color-yellow-contrast-darkened: rgba(255,249,180,1)
$color-green-contrast-darkened: rgba(196,230,199,1)
$color-blue-contrast-darkened: rgba(179,220,250,1)
$color-indigo-contrast-darkened: rgba(195,201,232,1)
$color-violet-contrast-darkened: rgba(209,194,232,1)
$color-blue-highlight: rgba(25,118,210,0.5)
$color-red-highlight: rgba(211,47,47,0.5)
$color-green-highlight: rgba(56,142,60,0.5)
$color-invisible: rgba(0,0,0,0)
$base-url: /assets/
$mobile-screen-threshold: 1024
$framing-size: 40
$framing-size-large: 225
$text-font: , Helvetica, Arial, sans-serif
$text-font-size: 14
$heading-font: , Helvetica, Arial, sans-serif
$heading-font-size: 24
$code-font: , Courier New, DejaVu Sans Mono, Bitstream Vera Sans Mono, Monaco, monospace
$code-font-size: 14
$icon-font: , Arial, sans-serif
$icon-font-size: 14
$text-color: rgba(63,67,72,1)
$background-color: rgba(239,243,248,1)
$header-text-color: rgba(239,243,248,1)
$header-background-color: rgba(63,67,72,1)
$shadow-key-umbra-opacity: 0.07
$shadow-key-penumbra-opacity: 0.1
$shadow-ambient-shadow-opacity: 0.07
$glow-key-umbra-opacity: 0.3
$glow-key-penumbra-opacity: 0.24
$glow-ambient-shadow-opacity: 0.22
$border: , 1, solid
$border-hinted: , 1, solid
$padding: 12
$padding-xlarge: 36
$padding-large: 24
$padding-medium: 18
$padding-small: 6
$padding-smaller: 4
$padding-panels: 0.78
$border-radius: 3
$border-radius-large: 5
$toggle-size: 28
$toggle-v-offset: 6
$toggle-h-offset: 6
$toggle-padding: , 6, 6
$widget-size: 36
$widget-size-small: 30
$widget-offset: 0.1
$widget-padding: 0.1
$widget-font-size: 14
$widget-icon-font-size: 18
$widget-component-size: 20
$widget-component-height: 34
$widget-component-offset: 10
$animation-curve-fast-out-slow-in: cubic-bezier(0, 0.1, 0.4, 1)
$animation-curve-slow-out-fast-in: cubic-bezier(0.7, 0, 1, 0.7)
$animation-curve-linear-out-slow-in: cubic-bezier(0, 0, 0.2, 1)
$animation-curve-fast-out-linear-in: cubic-bezier(0.4, 0, 1, 1)
$animation-curve-default: cubic-bezier(0, 0.1, 0.4, 1)
$component-transition-properties: , display, color, background-color, border-color, box-shadow, width, height, border-radius
$layout-transition-properties: , display, width, height, margin, padding
$grid-screen-threshold: 1245
$grid-gutter-width: 20
$grid-columns: 12
$grid-padding: , 12, 0, 0, 24
$grid-breakpoints: {
    xs: 0
    sm: 576
    md: 768
    lg: 992
    xl: 1200 }
$grid-max-widths: {
    sm: 540
    md: 720
    lg: 960
    xl: 1140 }

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
