# Animation Sequence Settings
* animationType - possible values: ```localSpace```, ```meshSpace```, ```none```
* basePoseType - works only with ```localSpace``` and ```meshSpace``` values from **animationType**. Possible values: ```skeletonReferencePose```, ```animationScaled```, ```animationFrame```, ```none```
* interpolationType - possible values: ```linear```, ```step```

## Example
``` json
{
    "animationType": "meshSpace",
    "basePoseType": "animationFrame",
    "interpolationType": "linear"
}
```