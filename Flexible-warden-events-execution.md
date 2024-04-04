When the scan you're configuring is on-going, this plugin provide you 3 different means to execute warden events at desired moment.

NOTE: `AWO` events are also supported.

## 1. Execute events when the scan is done - by setting `EventsOnPuzzleSolved`:
```
"EventsOnPuzzleSolved": [
   {
      "Type": 0,
      "WardenIntel": "The bioscan / the entire cluster scan has been solved!"
   }
]
```

## 2. Execute events when a bioscan reaches certain progress:
```
"EventsOnBioscanProgress": [
  {
    "Progress": 0.1, 
    "Events": [
      {
         "Type": 0,
         "WardenIntel": "10% progress reached."
      }
    ]
  }
  // and add more as you like
],
```

Things to NOTE: `Progress` should be a field that lies between `0` (exclusive) and `1` (exclusive).
In the template, `Progress` is set to `-1.0`, which is an invalid value and won't take any effect. 

## 3. Execute events when certain number of children bioscan (of a cluster scan) is completed:
```
"EventsOnClusterProgress": [
  {
    "Count": 1,
    "Events": [
      {
         "Type": 0,
         "WardenIntel": "1st child solved"
      }
     ]
  },
  {
    "Count": 2,
    "Events": [
      {
         "Type": 0,
         "WardenIntel": "2nd child solved"
      }
     ]
  }
  // and all that....
],
```
Things to NOTE: `Count` is an integer that lies between `1` (inclusive) and `N` (the number of children of this cluster scan, inclusive). In the template it is set to `-1`, which won't take any effect.