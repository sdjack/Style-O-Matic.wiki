Drawer
================
##### Drawer: ver.0.0.0 
**Typical render usage:**

```js
const DrawerExample = () => <Drawer>Example Content</Drawer>;

export default DrawerExample;
```
---
**Generated Styles:**
```css

.ui-drawer {
  display: flex;
  width: auto;
  height: auto;
  z-index: 99;
  padding: 0px;
  margin: 0px;
  flex-wrap: nowrap;
  justify-content: space-between;
  align-content: space-between;
  box-shadow: 0 0 0 0 rgba(0, 0, 0, 0); }
  .ui-drawer.active.ui-shadow {
    box-shadow: -1px 1px 2px -1px rgba(0, 0, 0, 0.23), 2px 1px 2px -1px rgba(0, 0, 0, 0.23); }
  .ui-drawer.ui-orientation-vertical {
    min-height: 100%;
    max-height: 100%;
    flex-direction: column; }
    .ui-drawer.ui-orientation-vertical > .ui-drawer-content {
      width: 0px;
      height: 100%; }
    .ui-drawer.ui-orientation-vertical.active > .ui-drawer-content {
      width: auto !important; }
  .ui-drawer.ui-orientation-horizontal {
    min-width: 100%;
    max-width: 100%;
    flex-direction: row; }
    .ui-drawer.ui-orientation-horizontal > .ui-drawer-content {
      height: 0px;
      width: 100%; }
    .ui-drawer.ui-orientation-horizontal.active > .ui-drawer-content {
      height: auto !important; }
.ui-drawer-content {
  display: block;
  overflow: hidden; }
.ui-drawer,
.ui-drawer-content {
  color: inherit;
  background-color: inherit;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: all; }
.ui-drawer-toggle {
  display: inline-block;
  text-align: -webkit-start;
  text-align: start;
  align-items: start;
  align-content: start; }
  .ui-drawer-toggle:hover {
    background-color: rgba(25, 118, 210, 0.5); }
.ui-drawer-toggle-button {
  width: 40px;
  height: 40px;
  color: #2F3338;
  background-color: transparent;
  padding: 2px;
  font-size: 28px;
  border: none;
  border-radius: 0;
  box-shadow: none;
  outline: none !important; }
  .ui-drawer-toggle-button:hover, .ui-drawer-toggle-button:focus, .ui-drawer-toggle-button:active {
    background-color: transparent;
    border: none;
    outline: none !important; }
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
$drawer-size-threshold: 1000

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
