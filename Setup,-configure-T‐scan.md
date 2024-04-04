To do this, you'll need to configure the field `TPositions` - add world coordinate of points that constitute the T-scan path.

Use the CConsole (press F2), or Unity Explorer to find you desired positions.

Also, don't forget to set `Position` to the starting point (i.e. the first point of `TPositions`) of the T-scan path.

There's no limit on the maximum number of traveling points.

Example setup:
```
"Position": {
  "x": 19.7000,
  "y": -10.9315,
  "z": 246.2032
},
"TPositions": [
  {
    "x": 19.7000,
    "y": -10.9315,
    "z": 246.2032
  },
  {
    "x": 19.6820,
    "y": -10.5484,
    "z": 252.1889
  }
  // add more points as you want
]
``` 

It is also possible to configure moving speed (velocity) of the T-scan, by setting `TMoveSpeedMulti` to a _positive value_:
```
"TMoveSpeedMulti": 0.5, // the T-scan will move slower by a factor of 0.5
```