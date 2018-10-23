Card
================
##### Card: ver.0.0.0 
**Typical render usage:**

```js
const CardExample = () => (
  <Card align="center" styled round>
    <Card.Header>
      <Card.Icon icon="star" />
      Card Header
      <Card.Icon icon="star" />
    </Card.Header>
    <Card.Content>Card Content</Card.Content>
    <Card.Footer>
      <Card.Icon icon="star" />
      Card Footer
      <Card.Icon icon="star" />
    </Card.Footer>
  </Card>
);

export default CardExample;
```
---
**Generated Styles:**
```css

.ui-card {
  display: flex;
  flex-flow: column;
  flex-wrap: nowrap;
  position: relative;
  height: 100%;
  width: 96%;
  z-index: 0;
  border: solid 1px rgba(0, 0, 0, 0.14);
  border-radius: 0;
  background-color: #FFFFFF;
  padding: 0;
  margin: 1em 2%;
  overflow: hidden;
  box-shadow: 1px 1px 3px 0 rgba(0, 0, 0, 0.04), 1px 2px 6px -2px rgba(0, 0, 0, 0.14); }
.ui-card-header,
.ui-card-content,
.ui-card-footer {
  width: 100%;
  margin: 0; }
.ui-card-header,
.ui-card-content {
  position: relative;
  padding: 0px 10px;
  line-height: 38px; }
.ui-card-header {
  border-bottom: 1px solid rgba(0, 0, 0, 0.033); }
.ui-card-footer {
  font-size: 11px;
  position: absolute;
  bottom: 0;
  padding: 6px 10px;
  border-top: 1px solid rgba(0, 0, 0, 0.033); }
  .ui-card-footer > .ui-card-icon {
    height: 20px;
    font-size: 18px;
    line-height: 14px;
    margin: 0; }
.ui-card-icon {
  display: inline-block;
  padding: 0;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
.ui-card-title {
  display: inline-block;
  position: relative;
  margin: 0 0 2px 0; }
.ui-card-subtitle {
  display: inline-block;
  margin: 0 0 2px 0; }
.ui-card-title,
.ui-card-subtitle {
  padding: 0; }
.ui-card-title,
.ui-card-subtitle {
  height: 20px;
  width: 100%; }
.ui-card-media {
  background-color: #3F4348;
  background-repeat: repeat;
  background-position: 50% 50%;
  background-size: cover;
  background-origin: padding-box;
  background-attachment: scroll;
  box-sizing: border-box; }
.ui-card-icon-frame {
  height: 30px;
  width: 32px;
  font-size: 18px;
  line-height: 22px;
  margin: 4px 0px;
  background-color: rgba(0, 0, 0, 0.33);
  border: 1px solid rgba(255, 255, 255, 0.8); }
.ui-card-align-center {
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
  .ui-card-align-center > .ui-card-header > .ui-card-icon,
  .ui-card-align-center > .ui-card-footer > .ui-card-icon {
    float: none;
    margin-right: 10px;
    margin-left: 10px; }
.ui-card-align-left {
  text-align: -webkit-start;
  text-align: left;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: left;
  align-content: left; }
  .ui-card-align-left > .ui-card-header > .ui-card-icon,
  .ui-card-align-left > .ui-card-footer > .ui-card-icon {
    float: left;
    margin-right: 10px; }
.ui-card-align-right {
  text-align: -webkit-end;
  text-align: right;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: right;
  align-content: right; }
  .ui-card-align-right > .ui-card-header > .ui-card-icon,
  .ui-card-align-right > .ui-card-footer > .ui-card-icon {
    float: right;
    margin-left: 10px; }
.ui-card-styled {
  border-radius: 6px; }
  .ui-card-styled > .ui-card-header,
  .ui-card-styled > .ui-card-footer {
    background-color: #EFF3F8; }
.ui-card-round {
  border-radius: 50px; }
  .ui-card-round > .ui-card-header,
  .ui-card-round > .ui-card-footer {
    padding-left: 40px;
    padding-right: 40px; }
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
$card-background-color: rgb(#FFFFFF)
$card-image-placeholder-color: rgba(63,67,72,1)
$card-body-actions-text-color: rgba(63,67,72,1)
$card-border-color: rgba(0,0,0,0.1)
$card-padding: 8
$card-margin: 12
$card-min-width: 20.5
$card-max-width: 24.1
$card-height: 325
$card-responsive-min-width: 300
$card-responsive-max-width: 380
$card-responsive-height: 380
$card-header-height: 40
$card-badge-offset: 70
$card-body-height: 300
$card-horizontal-padding: 16
$card-vertical-padding: 16
$card-font-size: 16
$card-header-font-size: 20
$card-header-perspective-origin-x: 165
$card-header-perspective-origin-y: 56
$card-header-transform-origin-x: 165
$card-header-transform-origin-y: 56
$card-header-horizontal-padding: 0
$card-header-vertical-padding: 12
$card-header-text-transform-origin-x: 149
$card-header-text-transform-origin-y: 48
$card-header-text-font-weight: 300
$card-body-line-height: 18
$card-body-font-size: 13
$card-body-actions-font-size: 16
$card-body-horizontal-padding: 0
$card-body-vertical-padding: 8
$card-z-index: 1
$card-cover-image-height: 186
$card-background-image-url: 

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
