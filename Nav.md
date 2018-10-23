Nav
================
##### Nav: ver.0.0.0 
**Typical render usage:**

```js
const NavExample = () => (
  <Nav>
    Example Content
  </Nav>
);

export default NavExample;
```
---
**Generated Styles:**
```css

.ui-nav,
.ui-nav-content {
  color: inherit;
  background-color: inherit; }
.ui-nav-content {
  display: flex;
  flex-wrap: nowrap;
  align-content: space-evenly;
  justify-content: space-evenly;
  overflow: hidden; }
  .ui-nav-content.ui-nav-hidden {
    width: 0px !important;
    height: 0px !important; }
  @media screen and (max-width: 1024px) {
    .ui-nav-content {
      flex-wrap: wrap;
      flex-direction: column !important; } }
.ui-nav {
  width: auto;
  height: auto;
  padding: 0px;
  margin: 0px;
  display: block; }
  .ui-nav.ui-orientation-vertical {
    min-height: 100%;
    max-height: 100%;
    height: auto; }
    .ui-nav.ui-orientation-vertical > .ui-nav-content {
      width: auto;
      height: 100%;
      flex-direction: column; }
      .ui-nav.ui-orientation-vertical > .ui-nav-content > .ui-nav-item {
        display: block; }
  .ui-nav.ui-orientation-horizontal {
    min-width: 100%;
    max-width: 100%;
    height: 40px; }
    .ui-nav.ui-orientation-horizontal > .ui-nav-content {
      width: 100%;
      height: auto;
      flex-direction: row; }
      .ui-nav.ui-orientation-horizontal > .ui-nav-content > .ui-nav-item {
        display: inline-block;
        text-align: center !important; }
    @media screen and (max-width: 1024px) {
      .ui-nav.ui-orientation-horizontal {
        height: auto; } }
.ui-nav-item {
  position: relative;
  justify-content: space-between;
  text-align: left;
  height: 0px;
  width: 0px;
  margin: 0;
  padding: 0;
  cursor: pointer;
  color: inherit;
  overflow: hidden;
  background-color: rgba(0, 0, 0, 0);
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: all; }
  .ui-nav-item.visible {
    height: 40px;
    width: auto; }
  @media screen and (max-width: 1024px) {
    .ui-nav-item {
      display: block !important; } }
.ui-nav-item-link {
  display: inline-flex;
  height: 100%;
  width: 100%;
  border: none;
  color: inherit;
  background-color: inherit;
  font-weight: inherit; }
  .ui-nav-item-link:hover, .ui-nav-item-link:focus {
    color: inherit !important;
    background-color: rgba(0, 0, 0, 0); }
.ui-nav-item-icon {
  display: inline-block;
  min-width: 40px;
  max-width: 40px;
  font-size: 18px !important;
  line-height: 40px !important;
  text-align: center;
  vertical-align: middle;
  flex-basis: 40px; }
.ui-nav-item-info {
  display: inline;
  max-width: calc(100% - 40px);
  height: 100%;
  text-align: start;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  font-size: 16px !important;
  line-height: 40px !important;
  padding: 0 8px 0 0; }
.ui-nav-folder {
  z-index: 99;
  display: block;
  height: 0px;
  font-size: 12px !important;
  list-style-type: none;
  line-height: 1;
  padding: 0;
  margin: 0;
  border: none;
  color: #3F4348;
  background-color: #EFF3F8;
  box-shadow: none;
  transition-duration: 0.1s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: all;
  overflow: hidden;
  position: fixed !important; }
  .ui-nav-folder.open {
    width: auto;
    height: auto;
    max-width: 300px;
    border: 1px solid rgba(0, 0, 0, 0.3);
    box-shadow: 5px 8px 8px -2px rgba(0, 0, 0, 0.3), 2px 2px 2px 0px rgba(0, 0, 0, 0.2); }
.ui-nav-folder-item,
.ui-nav-folder-title {
  border: none;
  display: block;
  transition-duration: 0.3s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: width, height, padding;
  overflow: hidden; }
.ui-nav-folder-item {
  height: 36px;
  padding: 0;
  position: relative; }
.ui-nav-folder-title,
.ui-nav-folder-item-info {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis; }
.ui-nav-folder-title {
  padding: 12px 0 6px 12px;
  background-color: rgba(0, 0, 0, 0.2);
  font-size: 18px;
  font-weight: 600;
  text-align: left; }
.ui-nav-folder-item-info {
  display: inline-block;
  height: 36px;
  width: 181px;
  margin: 0;
  padding: 0;
  font-size: 12px !important;
  font-weight: 600;
  line-height: 36px;
  text-indent: 8px;
  text-align: start;
  vertical-align: middle;
  flex-basis: 181px; }
.ui-nav-folder-item-icon {
  width: 36px;
  height: 36px;
  margin: 0;
  padding: 0;
  font-size: 20px !important;
  line-height: 28px !important;
  text-align: center;
  vertical-align: middle;
  flex-basis: 36px; }
.ui-nav-item:hover, .ui-nav-item:focus,
.ui-nav-folder-item:hover,
.ui-nav-folder-item:focus {
  color: #EFF3F8;
  background-color: rgba(25, 118, 210, 0.5); }
.ui-nav-toggle {
  display: inline-block;
  color: inherit;
  text-align: -webkit-start;
  text-align: start;
  align-items: start;
  align-content: start; }
  @media screen and (max-width: 1024px) {
    .ui-nav-toggle {
      display: block !important; } }
.ui-nav-toggle-button {
  width: 40px;
  height: 40px;
  color: inherit;
  background-color: transparent;
  padding: 2px;
  font-size: 28px;
  border: none;
  border-radius: 0;
  box-shadow: none;
  outline: none !important; }
  .ui-nav-toggle-button:hover, .ui-nav-toggle-button:focus, .ui-nav-toggle-button:active {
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
$nav-padding: , 12, 24
$nav-item-size: 18
$nav-item-height: 40
$nav-item-padding: , 18, 21
$nav-icon-size: 40
$nav-icon-fontsize: 18
$nav-icon-width: 40
$nav-caret-fontsize: 12
$nav-caret-padding: 10
$nav-caret-width: 17
$nav-info-fontsize: 16
$nav-info-width: 181
$nav-list-line-height: 20
$nav-list-margin: , -10, 0, 0, 0
$nav-folder-item-font-color: rgba(239,239,239,0.7)
$nav-folder-item-font-color-hover: rgba(255,255,255,0.1)
$nav-folder-item-height: 36
$nav-folder-title-fontsize: 18
$nav-folder-title-padding: , 12, 0, 6, 12
$nav-folder-icon-fontsize: 20
$nav-folder-icon-line-height: 28
$nav-folder-icon-margin: , 8, 12, 8, 48
$nav-folder-info-fontsize: 12
$nav-folder-info-padding: 0
$nav-folder-caret-fontsize: 12
$nav-folder-caret-padding: , 17, 10, 17, 0

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
