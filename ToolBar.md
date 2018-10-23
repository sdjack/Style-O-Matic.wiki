ToolBar
================
##### ToolBar: ver.0.0.0 
**Typical render usage:**

```js
const ToolBarExample = () => (
  <ToolBar raised>
    <ToolBar.Content contentAlign="left">
      <ToolBar.Title>TITLE</ToolBar.Title>
      <ToolBar.Button>Button</ToolBar.Button>
      <ToolBar.Button>Button</ToolBar.Button>
    </ToolBar.Content>
    <ToolBar.Content contentAlign="right">
      <ToolBar.Text>Raised</ToolBar.Text>
      <ToolBar.Text>Example</ToolBar.Text>
    </ToolBar.Content>
  </ToolBar>
);

export default ToolBarExample;
```
---
**Generated Styles:**
```css

.ui-toolbar {
  width: 100%;
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap;
  justify-content: space-around;
  align-content: space-around;
  background-color: inherit;
  color: inherit;
  margin: 0;
  padding: 0;
  border: none;
  overflow: hidden;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: display, width, height, margin, padding; }
.ui-toolbar-content {
  z-index: 8;
  display: flex;
  flex: 1 1 auto;
  margin: 0;
  padding: 0;
  text-align: -webkit-center;
  text-align: center;
  align-items: center;
  align-content: center; }
.ui-toolbar-title {
  display: inline-block;
  padding: 10px 6px;
  font-size: 20px;
  line-height: 1;
  margin: 0;
  border: none;
  color: inherit;
  background-color: transparent; }
.ui-toolbar-item,
.ui-toolbar-text,
.ui-toolbar-button,
.ui-toolbar-icon {
  display: inline-block;
  position: relative;
  height: 100%;
  justify-content: space-between;
  margin: 0;
  border-radius: 0;
  font-size: 14px;
  color: inherit;
  background-color: transparent;
  text-align: -webkit-center;
  text-align: center;
  align-items: center;
  align-content: center; }
  .ui-toolbar-item > .fa,
  .ui-toolbar-item > .devicon,
  .ui-toolbar-text > .fa,
  .ui-toolbar-text > .devicon,
  .ui-toolbar-button > .fa,
  .ui-toolbar-button > .devicon,
  .ui-toolbar-icon > .fa,
  .ui-toolbar-icon > .devicon {
    display: inline-block;
    font-size: 20px !important;
    padding: 6px !important; }
.ui-toolbar-button {
  line-height: 1;
  border-left: 1px solid rgba(215, 215, 215, 0.08);
  border-right: 1px solid rgba(0, 0, 0, 0.05); }
.ui-toolbar-item,
.ui-toolbar-text {
  cursor: pointer;
  border: none;
  line-height: 1; }
.ui-toolbar-item {
  padding: 10px 12px; }
.ui-toolbar-text {
  padding: 12px 5px; }
.ui-toolbar-button {
  padding: 5px; }
.ui-toolbar-logo {
  display: inline-block;
  padding: 10px 20px;
  margin: 0;
  height: 100%;
  cursor: pointer;
  border: none; }
  .ui-toolbar-logo > img {
    padding: 0;
    height: 100%; }
.ui-toolbar-list {
  display: inline-block;
  padding: 0px 12px;
  margin: 0;
  letter-spacing: 1px;
  font-size: 15px;
  line-height: 1;
  list-style-type: none;
  text-align: -webkit-end;
  text-align: end;
  align-items: end;
  align-content: end; }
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
$toolbar-height: 40
$toolbar-inner-height: 20
$toolbar-item-v-offset: 10
$toolbar-item-h-offset: 5
$toolbar-font-size: 15
$toolbar-item-height: 16
$toolbar-text-padding: , 12, 5
$toolbar-item-padding: , 10, 12
$toolbar-button-padding: 5
$toolbar-title-padding: , 10, 6
$toolbar-title-font-size: 20
$toolbar-item-font-size: 14
$toolbar-icon-height: 16
$toolbar-icon-font-size: 20
$toolbar-icon-padding: 6
$toolbar-list-padding: , 0, 12
$toolbar-list-font-size: 15
$toolbar-toggle-size: 20

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
