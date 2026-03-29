![Position](https://github.com/user-attachments/assets/3462cc73-becb-402d-97fc-049a1548f53a)

`UBTween.Position` interpolates the position of an object.

### Supported Objects:
| Component  | Value changed (Ref Global) | Value changed (Ref Local)|
| ------------- | ------------- | ------------- |
| `Transform`  | `Transform.position`  | `Transform.localPosition`  |
| `RectTransform`  | `RectTransform.position` | `RectTransform.localPosition`  |

***
<br>

## [1] Use Current Position As Start :
If the need is just to interpolate the current transform position to a new one the default Position method will do the job.
``` cs
UBTween.Position(
    transform,                  // Target Object
    new Vector3(0f, 1f, 0f),    // End Position
    1f);                        // Duration
```
![PositionCurrentToUp](https://github.com/user-attachments/assets/32c82e40-9866-4958-a586-c5d5509a6fdc)

## [2] Specify Start Position :


Code to recreate the gif :
``` cs
private void Start()
{
    UBTween.Position(transform, Vector3.up, 1)
        .SetEase(EaseType.OutExpo);

    UBTween.Position(transform, Vector3.up, Vector3.zero, 1)
        .SetDelay(1f)
        .SetEase(EaseType.OutBounce).OnFinished(Start);
}
```