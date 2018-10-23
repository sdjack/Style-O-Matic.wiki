Pill
================
##### Pill: ver.0.0.0 
**Typical render usage:**

```js
const PillExample = () => [
  <Pill id="pill1" onAction={() => {}}>
    Action
  </Pill>,
  <Pill id="pill2" onRemove={() => {}}>
    Closable
  </Pill>,
  <Pill id="pill3" onAction={() => {}} onRemove={() => {}}>
    Both
  </Pill>,
  <Pill id="pill4" onAction={() => {}} onRemove={() => {}} disabled>
    Disabled
  </Pill>
];

export default PillExample;
```
---
**Generated Styles:**
```css

.ui-pill {
  display: inline-block;
  position: relative;
  height: 29px;
  min-width: 32px;
  padding: 0 0.2em;
  margin: 0px 0px 0px 12px;
  border: none;
  border-radius: 20px;
  letter-spacing: 0;
  text-decoration: none;
  color: rgba(0, 0, 0, 0.5);
  background-color: #DFE3E8;
  cursor: default;
  box-shadow: 0 0 1px 0 rgba(0, 0, 0, 0.2), 0px 1px 3px -1px rgba(0, 0, 0, 0.2);
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 0.05em;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center;
  overflow: hidden;
  transition: box-shadow 0.2s cubic-bezier(0.4, 0, 1, 1), background-color 0.2s cubic-bezier(0, 0.1, 0.4, 1), color 0.2s cubic-bezier(0, 0.1, 0.4, 1);
  outline: none; }
  .ui-pill:hover, .ui-pill:focus, .ui-pill:active {
    border: none; }
  .ui-pill.disabled {
    color: #F5F8FB !important;
    background-color: #CFD3D8 !important; }
    .ui-pill.disabled > .ui-pill-action {
      color: #F5F8FB !important;
      background-color: #CFD3D8 !important;
      cursor: default;
      box-shadow: none; }
      .ui-pill.disabled > .ui-pill-action:hover, .ui-pill.disabled > .ui-pill-action:focus, .ui-pill.disabled > .ui-pill-action:active {
        color: #F5F8FB !important;
        background-color: #CFD3D8 !important; }
.ui-pill-text {
  font-size: 12px;
  font-weight: 300;
  line-height: 28px;
  padding: 0px 7.25px 0px 7.25px; }
.ui-pill-action {
  display: inline-block;
  height: 24px;
  width: 24px;
  font-size: 20px;
  font-weight: 300;
  line-height: 24px;
  border: none;
  border-radius: 20px;
  color: rgba(0, 0, 0, 0.5);
  background-color: #F5F8FB;
  cursor: pointer;
  box-shadow: inset 0px 1px 2px #999999, 0px 1px 1px #FFFFFF;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
  .ui-pill-action > .ui-icon {
    padding-left: 0.08em; }
  .ui-pill-action:hover, .ui-pill-action:focus, .ui-pill-action:active {
    border: none; }
  .ui-pill-action:hover, .ui-pill-action:active {
    color: rgba(255, 255, 255, 0.8);
    background-color: rgba(0, 0, 0, 0.2); }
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
$pill-background-color: rgba(223,227,232,1)
$pill-background-color-disabled: rgba(207,211,216,1)
$pill-text-color: rgba(0,0,0,0.5)
$pill-text-color-disabled: rgba(245,248,251,1)
$pill-action-background-color: rgba(245,248,251,1)
$pill-action-active-background-color: rgba(0,0,0,0.2)
$pill-action-text-color: rgba(0,0,0,0.5)
$pill-action-active-text-color: rgba(255,255,255,0.8)
$pill-min-width: 32
$pill-height: 29
$pill-margin: , 0, 0, 0, 12
$pill-padding-calc: 7.25
$pill-padding: , 0, 7.25, 0, 7.25
$pill-line-height: 29
$pill-action-size: 24

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
