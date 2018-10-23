Dropdown
================
##### Dropdown: ver.0.0.0 
**Typical render usage:**

```js
const DropdownExample = () => (
  <Dropdown>
    <Dropdown.Toggle>Example Dropdown</Dropdown.Toggle>
    <Dropdown.Content>
      <span>Option 1</span>
      <span>Option 2</span>
      <span>Option 3</span>
      <span>Option 4</span>
      <span>Option 5</span>
      <span>Option 6</span>
    </Dropdown.Content>
  </Dropdown>
);

export default DropdownExample;
```
---
**Generated Styles:**
```css

.ui-dropdown {
  display: inline-block;
  position: relative;
  cursor: pointer !important;
  transition-property: height, box-shadow, color, background-color;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1); }
  .ui-dropdown:hover > .show-on-hover, .ui-dropdown:focus > .show-on-hover, .ui-dropdown.open > .show-on-hover {
    display: block; }
.ui-dropdown-toggle {
  color: rgba(0, 0, 0, 0.5);
  background-color: rgba(0, 0, 0, 0.033);
  position: relative;
  padding: 10px 24px 10px 12px;
  display: inline-block;
  line-height: 1;
  text-decoration: none;
  border: 1px solid transparent;
  border-radius: 3px;
  cursor: pointer;
  transition-property: height, box-shadow, color, background-color;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  box-shadow: 0px 0px 2px 0px rgba(0, 0, 0, 0.2), 0px 1px 4px -1px rgba(0, 0, 0, 0.2); }
  .ui-dropdown-toggle:hover > .show-on-hover, .ui-dropdown-toggle:focus > .show-on-hover, .ui-dropdown-toggle.open > .show-on-hover {
    display: block; }
.ui-dropdown-caret {
  font-size: 16px;
  padding: 0;
  position: absolute;
  right: 8px;
  top: 50%;
  margin-top: -8px; }
.ui-dropdown-content {
  display: block;
  position: absolute;
  padding: 0 !important;
  margin: 0 !important;
  background-color: white;
  border: none;
  min-width: 100%;
  list-style: none;
  height: 0;
  overflow: hidden;
  z-index: 69;
  box-shadow: none;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: height, border-shadow; }
  .ui-dropdown-content.open {
    height: auto !important;
    max-height: 320px !important;
    overflow-y: auto !important;
    border: 1px solid rgba(0, 0, 0, 0.3);
    box-shadow: 1px 2px 5px 1px rgba(0, 0, 0, 0.07), 1px 2px 8px -3px rgba(0, 0, 0, 0.3); }
.ui-dropdown-item,
.ui-dropdown-option {
  display: block;
  width: 100%;
  margin: 0;
  padding: 6px 20px 8px;
  text-decoration: none;
  white-space: nowrap;
  cursor: pointer;
  border-width: 0 0 1px 0 !important;
  border-style: solid;
  border-color: rgba(0, 0, 0, 0) rgba(0, 0, 0, 0) rgba(0, 0, 0, 0.2) rgba(0, 0, 0, 0) !important;
  text-align: -webkit-start;
  text-align: left;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: left;
  align-content: left; }
  .ui-dropdown-item > strong,
  .ui-dropdown-option > strong {
    font-weight: 700 !important; }
  .ui-dropdown-item:hover, .ui-dropdown-item:focus, .ui-dropdown-item.ui-dropdown-item-selected, .ui-dropdown-item.ui-dropdown-option-selected,
  .ui-dropdown-option:hover,
  .ui-dropdown-option:focus,
  .ui-dropdown-option.ui-dropdown-item-selected,
  .ui-dropdown-option.ui-dropdown-option-selected {
    background-color: rgba(0, 0, 0, 0.2); }
  .ui-dropdown-item.disabled:hover, .ui-dropdown-item.disabled:focus, .ui-dropdown-item.disabled.ui-dropdown-item-selected, .ui-dropdown-item.disabled.ui-dropdown-option-selected,
  .ui-dropdown-option.disabled:hover,
  .ui-dropdown-option.disabled:focus,
  .ui-dropdown-option.disabled.ui-dropdown-item-selected,
  .ui-dropdown-option.disabled.ui-dropdown-option-selected {
    background-color: transparent !important; }
.ui-dropdown-active {
  display: block; }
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
$dropdown-text-color: rgba(0,0,0,0.5)
$dropdown-background-color: rgba(0,0,0,0.033)
$dropdown-toggle-padding: , 10, 24, 10, 12
$dropdown-padding: , 4, 12
$dropdown-transition-properties: , height, box-shadow, color, background-color

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
