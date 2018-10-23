DatePicker
================
##### DatePicker: ver.0.0.0 
**Typical render usage:**

```js
const DatePickerExample = () => (
  <DatePicker label="DatePicker" inputenabled iconenabled />
);

export default DatePickerExample;
```
---
**Generated Styles:**
```css
@charset "UTF-8";
.ui-datepicker {
  display: inline-block;
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: 100%;
  padding: 0 4px;
  margin-left: auto;
  margin-right: auto;
  cursor: pointer;
  opacity: 1; }
  .ui-datepicker.muted > .ui-datepicker-text {
    opacity: 0.5; }
.ui-datepicker-text {
  opacity: 1; }
.ui-datepicker-toggle {
  width: 100%;
  height: 100%;
  font-size: 14px;
  font-family: "Trebuchet MS", Helvetica, sans-serif;
  padding: 0; }
  .ui-datepicker-toggle > input {
    height: 100%;
    width: 100%;
    font-weight: 200 !important; }
  .ui-datepicker-toggle > .fa-calendar {
    margin-right: 10px;
    font-size: 18px; }
.ui-datepicker-expired {
  color: #f00 !important; }
.ui-datepicker-range {
  display: inline-block;
  padding: 0; }
  .ui-datepicker-range > .ui-datepicker-toggle > input {
    text-align: center !important; }
.ui-datepicker-icon {
  font-size: 26px !important;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center;
  display: inline-block;
  position: absolute;
  right: 4px;
  top: 3px; }
.ui-datepicker-window {
  position: absolute;
  overflow: hidden;
  border: none;
  width: auto !important;
  height: 0;
  z-index: 69;
  box-shadow: none;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: height, border-shadow; }
  .ui-datepicker-window.open {
    height: auto !important;
    max-height: 320px !important;
    overflow-y: auto !important;
    border: 1px solid rgba(0, 0, 0, 0.3);
    box-shadow: 1px 2px 5px 1px rgba(0, 0, 0, 0.07), 1px 2px 8px -3px rgba(0, 0, 0, 0.3); }
.ui-datepicker-clear {
  font-size: 10px;
  letter-spacing: 1px;
  text-transform: uppercase;
  line-height: 22px !important;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
.ui-datepicker-table {
  position: relative;
  width: 330px;
  height: 272px;
  border: 1px solid rgba(0, 0, 0, 0.22);
  border-collapse: collapse;
  white-space: nowrap;
  line-height: 20px;
  background: #FFFFFF;
  font-family: "Trebuchet MS", Helvetica, sans-serif;
  font-size: 12px !important; }
.ui-datepicker-control-cell,
.ui-datepicker-header-cell,
.ui-datepicker-year-cell,
.ui-datepicker-month-cell,
.ui-datepicker-foot-cell {
  padding: 0 !important;
  background: rgba(0, 0, 0, 0.5);
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
  .ui-datepicker-control-cell:hover, .ui-datepicker-control-cell:focus,
  .ui-datepicker-header-cell:hover,
  .ui-datepicker-header-cell:focus,
  .ui-datepicker-year-cell:hover,
  .ui-datepicker-year-cell:focus,
  .ui-datepicker-month-cell:hover,
  .ui-datepicker-month-cell:focus,
  .ui-datepicker-foot-cell:hover,
  .ui-datepicker-foot-cell:focus {
    background: rgba(0, 0, 0, 0.8); }
.ui-datepicker-weekday-cell,
.ui-datepicker-day-cell {
  padding: 2px 0 !important;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
.ui-datepicker-control-cell,
.ui-datepicker-header-cell,
.ui-datepicker-foot-cell {
  height: 32px !important; }
.ui-datepicker-year-cell {
  width: 25%; }
.ui-datepicker-month-cell {
  width: 33%; }
.ui-datepicker-weekday-cell {
  min-height: 18px;
  background: rgba(0, 0, 0, 0.1);
  box-shadow: inset -1px -1px 1px rgba(0, 0, 0, 0.2); }
.ui-datepicker-day-cell {
  width: 50px;
  height: 46px;
  background: #FFFFFF;
  box-shadow: inset -1px -1px 1px rgba(0, 0, 0, 0.033); }
  .ui-datepicker-day-cell:hover, .ui-datepicker-day-cell:focus {
    background: #3F4348; }
  .ui-datepicker-day-cell.ui-datepicker-day-active {
    background: #388E3C; }
.ui-datepicker-cell-active {
  background: rgba(0, 0, 0, 0.1); }
.ui-datepicker-cell-disabled {
  background: rgba(0, 0, 0, 0.2); }
  .ui-datepicker-cell-disabled.ui-datepicker-day-active {
    background: #388E3C; }
  .ui-datepicker-cell-disabled:hover, .ui-datepicker-cell-disabled:focus {
    background: rgba(0, 0, 0, 0.2); }
.ui-datepicker-bordered-b {
  box-shadow: inset 0 -1px 1px rgba(0, 0, 0, 0.033); }
.ui-datepicker-bordered-r {
  box-shadow: inset -1px 0 1px rgba(0, 0, 0, 0.033); }
.ui-datepicker-bordered-b-r {
  box-shadow: inset -1px -1px 1px rgba(0, 0, 0, 0.033); }
.ui-datepicker-control,
.ui-datepicker-day,
.ui-datepicker-weekday,
.ui-datepicker-foot,
.ui-datepicker-clear {
  display: inline-block;
  cursor: pointer;
  box-shadow: none !important;
  width: 100%;
  height: 100%;
  border-radius: 0 !important; }
.ui-datepicker-control,
.ui-datepicker-day,
.ui-datepicker-foot {
  font-size: 14px !important; }
.ui-datepicker-control,
.ui-datepicker-year,
.ui-datepicker-month,
.ui-datepicker-foot {
  color: #FFFFFF;
  background: transparent !important;
  border: none !important;
  line-height: 32px !important;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
  .ui-datepicker-control:hover, .ui-datepicker-control:focus,
  .ui-datepicker-year:hover,
  .ui-datepicker-year:focus,
  .ui-datepicker-month:hover,
  .ui-datepicker-month:focus,
  .ui-datepicker-foot:hover,
  .ui-datepicker-foot:focus {
    color: #FFFFFF; }
.ui-datepicker-control,
.ui-datepicker-year,
.ui-datepicker-month,
.ui-datepicker-weekday {
  padding: 0 !important;
  text-transform: uppercase; }
.ui-datepicker-weekday {
  line-height: 16px !important;
  letter-spacing: 0;
  color: rgba(0, 0, 0, 0.5);
  font-size: 10px !important; }
.ui-datepicker-day {
  padding: 0 !important;
  line-height: 40px;
  color: #3F4348;
  background: transparent !important;
  border: none !important;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center; }
  .ui-datepicker-day:hover, .ui-datepicker-day:focus, .ui-datepicker-day.ui-datepicker-day-active {
    color: #FFFFFF; }
.ui-datepicker-disabled {
  opacity: 0.5; }
.ui-datepicker-foot {
  padding: 0 !important; }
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
