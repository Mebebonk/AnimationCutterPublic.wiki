Welcome to the AnimationCutter wiki!

[JSON generator](https://github.com/Mebebonk/AnimationCutterSettingsGenerator).

To use animation cutter you will need:
* Animation sequence
* JSON settings preset file

Right click on the animation sequence you want to cut, then select existing JSON file to use with.

All settings for JSON you can find here:

[Animation Sequence Settings](https://github.com/LazyPanda07/AnimationCutterPublic/wiki/Animation-Sequence-Settings)  
[Files Generation Settings](https://github.com/LazyPanda07/AnimationCutterPublic/wiki/Files-Generation-Settings)  
[Frames Settings](https://github.com/LazyPanda07/AnimationCutterPublic/wiki/Frames-Settings)  
[Out Path Settings](https://github.com/LazyPanda07/AnimationCutterPublic/wiki/Out-Paths-Settings)

## Example

[Video demonstration](https://youtu.be/Kjjeju0Yl9Q)

``` json
{
    "step": 5,
    "animationLength": 2,
    "threshold": 40
    "isRelative": true,
    "outPath": "WeaponAnimations",
    "animationType": "meshSpace",
    "basePoseType": "animationFrame",
    "generationType": "postfixes",
    "postfixes": [
      "First",
      "Second",
      "Third",
      "Fourth",
      "Fifth",
      "Sixth",
      "Seventh",
      "Eighth",
      "Ninth"
    ]
}

```

