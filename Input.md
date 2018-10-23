Input
================
##### Input: ver.0.0.0 
**Typical render usage:**

```js
const InputExample = () => (
  <Input>
    Example Content
  </Input>
);

export default InputExample;
```
---
**Generated Styles:**
```css
@charset "UTF-8";
.invalid {
  border-color: #eb4d37;
  background-color: rgba(235, 77, 55, 0.1); }
.invalid-label {
  color: #e32; }
.required-label:after {
  color: #e32;
  content: ' *  ';
  display: inline;
  font-size: 18px;
  vertical-align: text-bottom;
  margin-right: 2px; }
.prepend-icon {
  padding-left: 36px; }
.append-icon {
  padding-right: 36px; }
.prepend-button {
  display: inline-block;
  height: 100%;
  float: left;
  border-width: 0 1px 0 0;
  box-shadow: none;
  padding-top: 0;
  padding-bottom: 0; }
.append-button {
  display: inline-block;
  height: 100%;
  float: right;
  border-width: 0 0 0 1px;
  box-shadow: none;
  padding-top: 0;
  padding-bottom: 0; }
.unstyled {
  background-color: transparent !important;
  background: none !important;
  border-radius: 0 !important;
  border: none !important; }
.ui-input-icon {
  display: inline-block;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 0;
  padding-right: 0;
  position: absolute;
  top: 0.1em;
  bottom: 0.1em;
  width: 36px;
  height: 36px;
  line-height: 36px;
  text-align: center;
  background: transparent; }
  .ui-input-icon.prepended {
    left: 0.1em; }
  .ui-input-icon.appended {
    right: 0.1em; }
.ui-input-text,
.ui-input-textarea,
.ui-input-select,
.ui-input-password,
.ui-input-tel,
.ui-input-number,
.ui-input-date,
.ui-input-time,
.ui-input-file,
.ui-input-url,
.ui-input-email,
.ui-input-color,
.ui-input-checkbox,
.ui-input-radio {
  display: inline-block;
  position: relative;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 0;
  padding-right: 0;
  line-height: 1; }
  .ui-input-text > input,
  .ui-input-text > select,
  .ui-input-text > textarea,
  .ui-input-textarea > input,
  .ui-input-textarea > select,
  .ui-input-textarea > textarea,
  .ui-input-select > input,
  .ui-input-select > select,
  .ui-input-select > textarea,
  .ui-input-password > input,
  .ui-input-password > select,
  .ui-input-password > textarea,
  .ui-input-tel > input,
  .ui-input-tel > select,
  .ui-input-tel > textarea,
  .ui-input-number > input,
  .ui-input-number > select,
  .ui-input-number > textarea,
  .ui-input-date > input,
  .ui-input-date > select,
  .ui-input-date > textarea,
  .ui-input-time > input,
  .ui-input-time > select,
  .ui-input-time > textarea,
  .ui-input-file > input,
  .ui-input-file > select,
  .ui-input-file > textarea,
  .ui-input-url > input,
  .ui-input-url > select,
  .ui-input-url > textarea,
  .ui-input-email > input,
  .ui-input-email > select,
  .ui-input-email > textarea,
  .ui-input-color > input,
  .ui-input-color > select,
  .ui-input-color > textarea,
  .ui-input-checkbox > input,
  .ui-input-checkbox > select,
  .ui-input-checkbox > textarea,
  .ui-input-radio > input,
  .ui-input-radio > select,
  .ui-input-radio > textarea {
    border-radius: 3px; }
    .ui-input-text > input:focus + label,
    .ui-input-text > select:focus + label,
    .ui-input-text > textarea:focus + label,
    .ui-input-textarea > input:focus + label,
    .ui-input-textarea > select:focus + label,
    .ui-input-textarea > textarea:focus + label,
    .ui-input-select > input:focus + label,
    .ui-input-select > select:focus + label,
    .ui-input-select > textarea:focus + label,
    .ui-input-password > input:focus + label,
    .ui-input-password > select:focus + label,
    .ui-input-password > textarea:focus + label,
    .ui-input-tel > input:focus + label,
    .ui-input-tel > select:focus + label,
    .ui-input-tel > textarea:focus + label,
    .ui-input-number > input:focus + label,
    .ui-input-number > select:focus + label,
    .ui-input-number > textarea:focus + label,
    .ui-input-date > input:focus + label,
    .ui-input-date > select:focus + label,
    .ui-input-date > textarea:focus + label,
    .ui-input-time > input:focus + label,
    .ui-input-time > select:focus + label,
    .ui-input-time > textarea:focus + label,
    .ui-input-file > input:focus + label,
    .ui-input-file > select:focus + label,
    .ui-input-file > textarea:focus + label,
    .ui-input-url > input:focus + label,
    .ui-input-url > select:focus + label,
    .ui-input-url > textarea:focus + label,
    .ui-input-email > input:focus + label,
    .ui-input-email > select:focus + label,
    .ui-input-email > textarea:focus + label,
    .ui-input-color > input:focus + label,
    .ui-input-color > select:focus + label,
    .ui-input-color > textarea:focus + label,
    .ui-input-checkbox > input:focus + label,
    .ui-input-checkbox > select:focus + label,
    .ui-input-checkbox > textarea:focus + label,
    .ui-input-radio > input:focus + label,
    .ui-input-radio > select:focus + label,
    .ui-input-radio > textarea:focus + label {
      outline: 1px dotted #000;
      outline: -webkit-focus-ring-color auto 5px; }
.ui-input-text,
.ui-input-select,
.ui-input-password,
.ui-input-tel,
.ui-input-number,
.ui-input-date,
.ui-input-time,
.ui-input-file,
.ui-input-url,
.ui-input-email,
.ui-input-color {
  width: 100%;
  max-width: 100%;
  height: 36px;
  background-color: white;
  border-radius: 3px;
  border: 1px solid rgba(0, 0, 0, 0.3); }
  .ui-input-text > input,
  .ui-input-text > select,
  .ui-input-select > input,
  .ui-input-select > select,
  .ui-input-password > input,
  .ui-input-password > select,
  .ui-input-tel > input,
  .ui-input-tel > select,
  .ui-input-number > input,
  .ui-input-number > select,
  .ui-input-date > input,
  .ui-input-date > select,
  .ui-input-time > input,
  .ui-input-time > select,
  .ui-input-file > input,
  .ui-input-file > select,
  .ui-input-url > input,
  .ui-input-url > select,
  .ui-input-email > input,
  .ui-input-email > select,
  .ui-input-color > input,
  .ui-input-color > select {
    width: 100%;
    height: 100%;
    background-color: transparent !important;
    background: none !important;
    border: none !important; }
.ui-input-textarea {
  width: 100%;
  max-width: 100%;
  background-color: white;
  border-radius: 3px;
  border: 1px solid rgba(0, 0, 0, 0.3); }
  .ui-input-textarea > textarea {
    width: 100%;
    height: 100%;
    min-height: 36px;
    background-color: transparent !important;
    background: none !important;
    border: none !important;
    overflow: auto;
    resize: vertical; }
.ui-input-number {
  background-color: white;
  border-radius: 3px;
  border: 1px solid rgba(0, 0, 0, 0.3); }
  .ui-input-number > input {
    position: absolute;
    display: inline-block;
    left: 0;
    top: 0;
    bottom: 0;
    right: 22px;
    background-color: transparent !important;
    background: none !important;
    border-radius: 0 !important;
    border: none !important; }
.ui-input-number-up,
.ui-input-number-down {
  position: absolute;
  display: inline-block;
  right: -20px;
  height: 17px;
  width: 20px;
  border-left: 1px solid rgba(0, 0, 0, 0.3);
  cursor: pointer;
  text-align: center;
  font-family: "Trebuchet MS", Helvetica, sans-serif;
  line-height: 1;
  background-color: white;
  -webkit-transform: translateX(-100%);
  transform: translateX(-100%);
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  -o-user-select: none;
  user-select: none; }
  .ui-input-number-up:hover,
  .ui-input-number-down:hover {
    border-left: rgba(0, 0, 0, 0.4);
    background-color: rgba(0, 0, 0, 0.2); }
.ui-input-number-up {
  top: 0;
  border-bottom: 1px solid rgba(0, 0, 0, 0.3);
  border-radius: 0 3px 0 0; }
  .ui-input-number-up:hover {
    border-bottom: rgba(0, 0, 0, 0.4); }
.ui-input-number-down {
  bottom: 0;
  border-radius: 0 0 3px 0; }
.ui-input-file > label {
  display: inline-block;
  width: 100%;
  height: 100%;
  position: relative;
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  text-indent: 6px;
  border-radius: 0 !important;
  border: none !important;
  font-size: 14px;
  font-weight: 300;
  line-height: 1;
  letter-spacing: 0.05em;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  line-height: 34px;
  cursor: pointer;
  text-indent: 42px; }
  .ui-input-file > label:before {
    content: "\1F5B3";
    font-size: 32px;
    display: inline-block;
    position: absolute;
    left: -38px;
    bottom: 0px; }
  .ui-input-file > label:hover {
    background-color: rgba(0, 0, 0, 0.1); }
  .ui-input-file > label > input[type="file"] {
    width: 0.1px;
    height: 0.1px;
    opacity: 0;
    overflow: hidden;
    position: absolute;
    z-index: -1; }
.ui-input-checkbox,
.ui-input-radio {
  margin: 10px; }
  .ui-input-checkbox > label,
  .ui-input-radio > label {
    line-height: 1;
    font-size: 18px; }
    .ui-input-checkbox > label > input,
    .ui-input-radio > label > input {
      width: 20px;
      height: 20px; }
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

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
