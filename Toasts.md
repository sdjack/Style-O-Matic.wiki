Toasts
================
##### Toasts: ver.0.0.0 
**Typical render usage:**

```js
const ToastsExample = () => <Toasts>Example Content</Toasts>;

export default ToastsExample;
```
---
**Generated Styles:**
```css

.ui-toasts {
  border: none;
  display: block;
  padding: 0;
  margin: 0;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center;
  z-index: 199; }
.ui-toasts-toast {
  width: 100%;
  height: 0px;
  line-height: 0px;
  padding: 0px;
  display: block;
  position: relative;
  box-sizing: border-box;
  background: #262626;
  border-bottom: none;
  text-align: -webkit-center;
  text-align: center;
  vertical-align: -webkit-baseline-middle;
  vertical-align: middle;
  align-items: center;
  align-content: center;
  transition-duration: 0.2s;
  transition-timing-function: cubic-bezier(0, 0.1, 0.4, 1);
  overflow: hidden;
  transition-property: height, padding, line-height; }
  .ui-toasts-toast.active {
    height: 36px;
    line-height: 36px;
    padding: 0 24px;
    border-bottom: 1px solid #1f1f1f; }
.ui-toasts-toast-msg {
  display: inline-block;
  font-size: 1em;
  font-weight: 600;
  line-height: 36px;
  color: #ffffff;
  -webkit-animation: bounceInLeft 0.66s ease-in-out;
  animation: bounceInLeft 0.66s ease-in-out; }
.ui-toasts-toast-icon,
.ui-toasts-toast-close {
  display: inline-block;
  position: absolute;
  font-weight: 600;
  top: 0;
  color: #ffffff; }
.ui-toasts-toast-icon {
  left: 12px;
  font-size: 1.4em;
  line-height: 1.4em;
  -webkit-animation: bounceInLeft 0.77s ease-in-out;
  animation: bounceInLeft 0.77s ease-in-out; }
.ui-toasts-toast-close {
  right: 12px;
  font-size: 1em;
  line-height: 36px;
  cursor: pointer;
  -webkit-animation: bounceInRight 0.77s ease-in-out;
  animation: bounceInRight 0.77s ease-in-out; }
  .ui-toasts-toast-close:hover {
    color: rgba(0, 0, 0, 0.33); }
@-webkit-keyframes bounceInLeft {
  0% {
    opacity: 0.2;
    -webkit-transform: translateX(100px); }
  100% {
    opacity: 1;
    -webkit-transform: translateX(0); } }
@keyframes bounceInLeft {
  0% {
    opacity: 0;
    transform: translateX(100px); }
  100% {
    opacity: 1;
    transform: translateX(0); } }
@-webkit-keyframes bounceInRight {
  0% {
    opacity: 0.2;
    -webkit-transform: translateX(-100px); }
  100% {
    opacity: 1;
    -webkit-transform: translateX(0); } }
@keyframes bounceInRight {
  0% {
    opacity: 0;
    transform: translateX(-100px); }
  100% {
    opacity: 1;
    transform: translateX(0); } }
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
$toasts-offset: 2
$toasts-height: 36
$toasts-padding: , 0, 24

```
---
**Created using StyleGuide-O-Matic**
##### License
Copyright (c) 2018 Steven Jackson
Licensed under the MIT license.
