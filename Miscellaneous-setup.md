In addition, the following field serves for further scan customizability:

## Hide spline for a scan:
If you want to hide spline for a scan, like, a "CLASS I S ALARM", which has only 1 bioscan, simply set `HideSpline` to `true`:

```
"HideSpline": true,
```

However, if you want to hide spline of an entire cluster scan, you'll have to:
1. hide spline for the cluster parent
2. hide spline for all its children. 

## Override previous puzzle position:
Usage of this field is not straightforward. 

This field is added in response to a feature request: customize spline for an alarm that incorporates 2 consecutive cluster scans, so that the spline extends by the following means: `parent_1` -> `child_1_1` -> `child_2_1`, `parent_1` -> `child_1_2` -> `child_2_2`.

If you don't understand what it is, here's the feature request conversation: 
https://discord.com/channels/782438773690597389/782448951839555594/1225317440552964186