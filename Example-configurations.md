<div align="center">
<img src="https://raw.githubusercontent.com/music-bg/music_bg/master/images/logo.png" width=700>
</div>

# Centered cover

### Config
```json
{
  "set_command": "feh --bg-fill \"{0}\"",
  "reset_command": "nitrogen --restore",
  "screen_resolution_command": "xrandr | grep '*' | cut -d' ' -f4 | sort --human-numeric-sort --reverse | head -n 1",
  "layers": [{
      "name": "background",
      "processors": [{
          "name": "fit",
          "args": {
            "width": "{screen.width}",
            "height": "{screen.height}"
          }
        }
      ]
    },
    {
      "name": "foreground",
      "processors": [{
        "name": "resize",
        "args": {
          "width": 650,
          "height": 650
        }
      }]
    }
  ]
}
```
### Screenshot
![](https://raw.githubusercontent.com/music-bg/music_bg/master/images/wiki/config1.png)

----------------
# Blurred back (music_bg_extra required)

### Config
```json
{
  "set_command": "feh --bg-fill \"{0}\"",
  "reset_command": "nitrogen --restore",
  "screen_resolution_command": "xrandr | grep '*' | cut -d' ' -f4 | sort --human-numeric-sort --reverse | head -n 1",
  "layers": [
    {
      "name": "background",
      "processors": [
        {
          "name": "fit",
          "args": {
            "width": "{screen.width}",
            "height": "{screen.height}"
          }
        },
        {
          "name": "gaussian_blur",
          "args": {
            "radius": "6"
          }
        }
      ]
    },
    {
      "name": "foreground",
      "processors": [
        {
          "name": "resize",
          "args": {
            "width": 650,
            "height": 650
          }
        }
      ]
    }
  ]
}
```
### Screenshot
![](https://raw.githubusercontent.com/music-bg/music_bg/master/images/wiki/config2.png)

----------------
# Blurred background with circled center (music_bg_extra required)

### Config
```json
{
  "set_command": "feh --bg-fill \"{0}\"",
  "reset_command": "nitrogen --restore",
  "screen_resolution_command": "xrandr | grep '*' | cut -d' ' -f4 | sort --human-numeric-sort --reverse | head -n 1",
  "layers": [
    {
      "name": "background",
      "processors": [
        {
          "name": "fit",
          "args": {
            "width": "{screen.width}",
            "height": "{screen.height}"
          }
        },
        {
          "name": "gaussian_blur",
          "args": {
            "radius": "6"
          }
        }
      ]
    },
    {
      "name": "foreground",
      "processors": [
        {
          "name": "resize",
          "args": {
            "width": 650,
            "height": 650
          }
        },
        {
          "name": "circle"
        }
      ]
    }
  ]
}
```
### Screenshot
![](https://raw.githubusercontent.com/music-bg/music_bg/master/images/wiki/config3.png)

# Pop cover (music_bg_extra required)

### Config

```json
{
  "set_command": "feh --bg-fill \"{0}\"",
  "reset_command": "nitrogen --restore",
  "screen_resolution_command": "xrandr | grep '*' | cut -d' ' -f4 | sort --human-numeric-sort --reverse | head -n 1",
  "layers": [
    {
      "name": "background",
      "processors": [
        {
          "name": "fit",
          "args": {
            "width": "{screen.width}",
            "height": "{screen.height}"
          }
        },
        {
          "name": "gaussian_blur",
          "args": {
            "radius": "6"
          }
        }
      ]
    },
    {
      "name": "foreground",
      "processors": [
        {
          "name": "resize",
          "args": {
            "width": 600,
            "height": 600
          }
        },
        {
          "name": "pop_filter",
          "args": {
            "offset_x": 120,
            "offset_y": 120
          }
        }
      ]
    }
  ]
}
```

### Screenshot
![](https://raw.githubusercontent.com/music-bg/music_bg/master/images/wiki/config4.png)
