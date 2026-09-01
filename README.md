# JS Clock

A collection of analogue Clock implentations.

## Original

Uses `Divs` with `setInterval` but there is a fault as the hour hand indicates the hour within a 24hr time frame.

## Corrected

Correction of the Original version.

## RAF

Replaces the `setInterval` with a `requestAnimationFrame` call that is executed at 60 frames/second but only updates when the time (in ms) changes by more than 1000ms.

## CSS

Replaces the JS code for updating the hands to use a CSS animation offset by the `data-` attribute.

## Canvas

Replaces the `Divs` used in the RAF version for an HTML `Canvas` element.
