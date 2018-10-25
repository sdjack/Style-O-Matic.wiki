Table
================
##### Table: ver.0.0.0 
**Typical render usage:**

```js
<Table bordered panel>
   {Table.FactoryData({
     head: [
       [
         {
           content: "Name",
           filterable: true
         },
         {
           content: "Email",
           editable: true
         },
         {
           content: "ID",
           sortable: true
         }
       ]
     ],
     body: [
       ["Default User", "generic@email.com", "001"],
       ["Another User", "another@email.com", "002"],
       ["Mystery User", "mystery@email.com", "003"],
       ["Ignored User", "ignored@email.com", "004"],
       ["Broken User", null, "005"],
       [null, "ghost@email.com", "000"]
     ]
   })}
 </Table>
```
---
**Generated Styles:**
```css

.ui-table {
  position: relative;
  width: 100%;
  max-width: 100%;
  border: none;
  border-collapse: collapse;
  white-space: wrap;
  font-size: 12px;
  line-height: 16px; }
.ui-table-thead {
  background-color: #3F4348;
  color: #CFD3D8; }
.interactive {
  cursor: pointer;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: color, background-color; }
  .interactive:hover {
    color: rgba(255, 255, 255, 0.5);
    background-color: rgba(0, 0, 0, 0.3); }
.interactive.sorted-asc:after {
  content: "\2B07";
  display: inline-block;
  position: absolute;
  right: 4px; }
.interactive.sorted-desc:after {
  content: "\2B06";
  display: inline-block;
  position: absolute;
  right: 4px; }
.interactive.filtered:before {
  content: "\26B2";
  display: inline-block;
  position: absolute;
  left: 4px; }
.ui-table-bordered {
  border-right: 1px solid rgba(0, 0, 0, 0.12); }
  .ui-table-bordered > .ui-table-tbody > .ui-table-tbody-row {
    border: 0px solid rgba(0, 0, 0, 0);
    border-bottom: 1px solid rgba(0, 0, 0, 0.12); }
    .ui-table-bordered > .ui-table-tbody > .ui-table-tbody-row > .ui-table-cell {
      border: 0px solid rgba(0, 0, 0, 0);
      border-left: 1px solid rgba(0, 0, 0, 0.12); }
  .ui-table-bordered > .ui-table-tfoot > .ui-table-tfoot-row {
    border: 0px solid rgba(0, 0, 0, 0);
    border-bottom: 1px solid rgba(0, 0, 0, 0.12); }
    .ui-table-bordered > .ui-table-tfoot > .ui-table-tfoot-row > .ui-table-cell {
      border: 0px solid rgba(0, 0, 0, 0);
      border-left: 1px solid rgba(0, 0, 0, 0.12); }
.ui-table-padded {
  padding: 12px; }
  .ui-table-padded > .ui-table-tbody > .ui-table-tbody-row > .ui-table-cell {
    padding: 12px; }
  .ui-table-padded > .ui-table-tfoot > .ui-table-tfoot-row > .ui-table-cell {
    padding: 12px; }
.ui-table-hover > .ui-table-tbody > .ui-table-tbody-row:hover {
  background-color: rgba(0, 180, 255, 0.08) !important; }
.ui-table-hover > .ui-table-tbody > .ui-table-tbody-row > .ui-table-cell {
  transition-duration: 0.28s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: background-color; }
  .ui-table-hover > .ui-table-tbody > .ui-table-tbody-row > .ui-table-cell:hover {
    background-color: rgba(0, 0, 0, 0.033); }
.ui-table-hover > .ui-table-tfoot > .ui-table-tfoot-row:hover {
  background-color: rgba(0, 180, 255, 0.08) !important; }
.ui-table-hover > .ui-table-tfoot > .ui-table-tfoot-row > .ui-table-cell {
  transition-duration: 0.28s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  transition-property: background-color; }
  .ui-table-hover > .ui-table-tfoot > .ui-table-tfoot-row > .ui-table-cell:hover {
    background-color: rgba(0, 0, 0, 0.033); }
.ui-table-spaced {
  line-height: 20px; }
  .ui-table-spaced > .ui-table-tbody > .ui-table-tbody-row > .ui-table-cell {
    padding-top: 12px; }
  .ui-table-spaced > .ui-table-tfoot > .ui-table-tfoot-row > .ui-table-cell {
    padding-top: 12px; }
.ui-table-striped {
  line-height: 20px; }
  .ui-table-striped > .ui-table-tbody .ui-table-tbody-row:nth-child(odd) {
    background-color: rgba(0, 0, 0, 0.033); }
.sort-button {
  padding: 0 4px;
  float: right; }
.table-filter {
  width: 100%;
  background-color: #3F4348;
  display: none;
  position: absolute;
  left: 0;
  right: 0;
  top: 100%;
  z-index: 9999; }
  .table-filter.active {
    display: block; }
.table-filter-outer-wrapper {
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap;
  justify-content: space-around;
  align-content: space-around;
  max-width: 100%;
  padding: 3px 0px; }
.table-filter-input-wrapper {
  display: inline-block;
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: 100%;
  padding: 0px 4px;
  margin-left: auto;
  margin-right: auto; }
.table-filter-button-wrapper {
  display: inline-block;
  width: 44px;
  padding-right: 4px; }
.table-filter-input {
  display: inline-block;
  position: relative;
  width: 100%;
  max-width: 100%;
  height: 28px;
  background-color: white;
  padding: 0;
  line-height: 1; }
.table-filter-button {
  display: inline-block;
  position: relative;
  width: 40px !important;
  height: 28px;
  color: white;
  background: #575c63 !important;
  padding: 0 !important;
  line-height: 1; }
  .table-filter-button:hover, .table-filter-button:focus:not(:active), .table-filter-button:active {
    background: #6f767e !important; }
@media (min-width: 40em) {
  .ui-table {
    font-size: 13px; } }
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
$table-border-color: rgba(0,0,0,0.12)
$table-borders: , 1, solid
$table-row-height: 48
$table-header-bg-color: rgba(63,67,72,1)
$table-header-fg-color: rgba(207,211,216,1)
$table-divider-color: rgba(0,0,0,0.12)
$table-hover-color: rgba(238,238,238,1)
$table-selection-color: rgba(224,224,224,1)
$table-dividers: , 1, solid
$table-last-row-height: 56
$table-header-height: 56
$table-column-spacing: 36
$table-column-padding: 18
$table-tile-header-height: 64
$table-tile-title-top: 20
$table-tile-padding: 24
$table-button-padding-right: 16
$table-cell-top: 12
$table-interactive-background-color: rgba(0,0,0,0.3)
$table-interactive-text-color: rgba(255,255,255,0.5)

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
