# Minimum Size
The size of the assets shouldn't be bigger than 32x32.

# How many frames?
 Every player movements have to have no less than 8 frames.
![Example of a player's movement sprite sheet in a front view](file:///Users/nanemo00/Documents/GitHub/Advanced-Programming-Multiplayer-Game/static/assets/Akan%20Movements%2015.png)

```{"frames": [
  {
    "name": "Akan-01",
    "position": {
      "x": 0,
      "y": 0,
      "w": 32,
      "h": 32
    }
  },
  {
    "name": "Akan-02",
    "position": {
      "x": 32,
      "y": 0,
      "w": 32,
      "h": 32
    }
  },
  {
    "name": "Akan-03",
    "position": {
      "x": 64,
      "y": 0,
      "w": 32,
      "h": 32
    }
  },
  {
    "name": "Akan-04",
    "position": {
      "x": 0,
      "y": 32,
      "w": 32,
      "h": 32
    }
  },
  {
    "name": "Akan-05",
    "position": {
      "x": 32,
      "y": 32,
      "w": 32,
      "h": 32
    }
  },
  {
    "name": "Akan-06",
    "position": {
      "x": 64,
      "y": 32,
      "w": 32,
      "h": 32
    }
   },
   {
    "name": "Akan-07",
    "position": {
      "x": 0,
      "y": 64,
      "w": 32,
      "h": 32
    }
  },
  {
    "name": "Akan-08",
    "position": {
      "x": 32,
      "y": 64,
      "w": 32,
      "h": 32
    }
   }
]
}
```

# Guidelines for asset creation
1. JSON Files
We will first create a new file and name it as what you name "(Red)'''Name of the spritedata'''.json" ```spritedata = loadJSON('/assets/Akan.json');```.

2. Extra