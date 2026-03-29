## What Is It ?

The UBTweening System (for Un Bocal Tweening System) is an coroutine based interpolation manager. It can be used to make simple animations from code.

I wanted to make my own tweening system, since i used to make all my juiciness with tweens.

## Compatibility & Installation

You can download the plugin [here](https://github.com/dlupon/UBTweening) on the github page.
This plugin was made for Unity 2022.3.62f2 or greater. 

## How To Use The UBT-S
The UBTweening System is for moment only usable through scripts.

Before doing anything, you need to get the `UnBocal.Tweening` namespace.
```cs
using UnBocal.Tweening;
```

Each interpolation methods are static method of the class UBTween. They will always follow the same layout.

Here is an exemple of a translation from the current position to a target position :
``` cs
// Interpolate The Transform Position From Current Position To Target Position
UBTween.Position(transform, targetPosition, duration);
```
