```
{
  "MainLevelLayout": 0, // make sure you specify the correct id

  // There're 2 types of puzzles you can override: CP_Bioscan_Core, CP_Cluster_Core
  // CP_Bioscan_Core: the actual scan, including: 
  //     -> single scan, 
  //     -> child scan of a cluster scan, 
  //     -> T-Scan.

  // CP_Cluster_Core: refers to the cluster position, from which child puzzles extend.
  //     -> changing position of CP_Cluster_Core would change the clustering position.

  "Puzzles": [
    {
      // The `PuzzleOverrideIndex`, specifies which puzzles to override.
      // Check the Bep Logs to find the index.
      // Puzzle index starts from 1, which means "Index": 0 here doesn't specify any of the puzzles.
      // To find the corresponding index for a scan: drop into your level, 
      // and when the elevator drop is completely done, check your BepInEx console.
      "Index": 0,
      "Position": {
        "x": 0,
        "y": 0,
        "z": 0
      },
      "Rotation": {
        "x": 0,
        "y": 0,
        "z": 0
      },
      "HideSpline": false,
      "PrevPosOverride": {
        "x": 0,
        "y": 0,
        "z": 0
      },
      "ConcurrentCluster": false,
      "TMoveSpeedMulti": -1,
      "EventsOnBioscanProgress": [
        {
          "Progress": -1,
          "Events": []
        }
      ],
      "EventsOnClusterProgress": [
        {
          "Count": -1,
          "Events": []
        }
      ],
      "TPositions": [
        {
          "x": 0,
          "y": 0,
          "z": 0
        }
      ],
      "RequiredItemsIndices": [
        0
      ],
      "EventsOnPuzzleSolved": []
    }
  ]
}
```