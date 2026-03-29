# Plan
- What Is It
- What Is It


## What Is It :

The UBTweening System (for Un Bocal Tweening System) is an coroutine based interpolation manager. It can be used to make simple animations from code.

I wanted to make my own tweening system, since i used to make all my juiciness with tweens.

***
<br>

## Compatibility & Installation :

You can download the plugin [here](https://github.com/dlupon/UBTweening) on the github page.
This plugin was made for Unity 2022.3.62f2 or greater. 

***
<br>

## How To Use :
### Import :
The UBTweening System is for moment only usable through scripts.

Before doing anything, you need to get the `UnBocal.Tweening` namespace.
```cs
using UnBocal.Tweening;
```

***
<br>

### Method General Structure :
Each interpolation method is static and can be called from the UBTween class.

Here is an exemple of a translation from the current position to a target position :
``` cs
// Interpolate The Transform Position From Current Position To Target Position In 1 Second
UBTween.Position(transform, transform.position, targetPosition, 1f);

// An Other Way Of  Doing The Same Action
UBTween.Position(transform, targetPosition, 1f);
```

***
<br>


### Controls :
To control the behavior of an interpolation you can use the controls method at the end of the instruction such as :

#### `SetDelay(float duration)` :
To add a delay before the execution of the interpolation.
``` cs
// Start Interpolate After delay seconds
UBTween.Position(transform, targetPosition, 1f)
    .SetDelay(1f);
```
> *Note that for the moment, the start position will be the position of the transform at the moment where the method is called.*
<br>


#### `SetEase(EaseType ease)` :
To ease the interpolation and give it a little style. :]
``` cs
// Ease The Interpolation
UBTween.Position(transform, targetPosition, 1f)
    .SetEase(EaseType.InOutExpo);
```
<br>



#### `SetCurve(AnimationCurve curve)`
To ease the interpolation following a curve.
``` cs
// Ease The Interpolation Based On A Curve
UBTween.Position(transform, targetPosition, 1f)
    .SetCurve(curve);
```
<br>

#### `SetLoop()` 
To loop the interpolation.
``` cs
// Every 
UBTween.Position(transform, targetPosition, 1f)
    .SetLoop()
```
<br>

#### And you can combine them !
``` cs
// Start Interpolate After delay seconds
UBTween.Position(transform, targetPosition, 1f)
    .SetDelay(1f)
    .SetEase(EaseType.InOutExpo)
```
<br><br>

***

### Callbacks :
You have three callbacks possible :

#### `OnStart(UnityAction method)`
Will be called when the interpolation starts (After the delay).
``` cs
UBTween.Position(transform, targetPosition, 1f)
    .OnStart(method);
```
<br>

#### `OnLoop(UnityAction method)`
Will be called at the end of every loop.
``` cs
UBTween.Position(transform, targetPosition, 1f)
    .SetLoop()
    .OnLoop(method);
```
<br>

#### `OnFinished(UnityAction method)`
Will be called when the interpolation stops.
``` cs
UBTween.Position(transform, targetPosition, 1f)
    .OnFinished(method);
```
<br>