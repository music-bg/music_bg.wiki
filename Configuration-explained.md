<div align="center">
<img src="https://raw.githubusercontent.com/music-bg/music_bg/master/images/logo.png" width=700>
</div>

Table of contents:
* [Explanation how it works](#explanation-how-it-works)
* [Syntax of the configuration file](#syntax-of-the-configuration-file)


## Explanation how it works

![](https://raw.githubusercontent.com/music-bg/music_bg/master/images/wiki/processing-explain.svg)

### Wallpaper
Every wallpaper has layers, and every layer is an image. This is the main idea.
You can build image by merging multiple image into one.

### Layers
Every layer in music_bg is an image that is produced by processors in a processor-pipeline.
So in config file we must define all layers and processors for each layer.

Image is copied in each layer so processors can change it in a way they want.
To form a resulting image, image is passed through all processors in a layer **sequentially**.

All layers are processed in parallel to speed up building resulting image.

### Processors

Each processor is a function with at least one input parameter and exactly one output (a resulting image).
Every processor may has additional parameters, so users can adjust them through config file.


You can list available processors by running
```
music_bg info -p
```

### Variables

Variables are defined keywords that you can use in your configuration file.
You can pass the in arguments for processors like this:

```json
{
   "name": "fit",
   "args": {
      "width": "{screen.width}",
      "height": "{screen.height}"
   }
}
```

screen is a default variable. You can install additional variables by installing plugins.

You can list available variables by running the following command:
```bash
music_bg info -v
```

## Syntax of the configuration file

Let's take a look on a configuration file
with two layers.

```json
{
  "log_level": "DEBUG",
  "blender": [],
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

### log_level
This is parameter that defines level of logging.
Possible values are:
* ERROR (Only errors will be printed out);
* INFO  (Errors and some basic infO);
* DEBUG (Everything will be printed);

### blender
Blender is an array of layer names, that shows how layers must be merged.
If blender is empty or undefined, layers merged sequentially (Each next layer placed in the center of previous one).

for example you have 2 layers with following names:
* foreground
* background

And you want to place foreground on top of background. To achieve this use this blender: 
```
"blender": ["background", "foreground"]
```
That's it.

### set_command

Command that executed to set new wallpaper. The "{0}" is replaced with actual path to image.

### reset_command

Command to reset background to it's original state.

### screen_resolution_command

This command is used to determine resolution of the biggest screen. 
This command must return a string with format as "WIDTHxHEIGHT" E.G "1920x1080".

### layers

List of layers.

#### Layer

Each layer has name and list of processors.
names are used in blender or simply ignored.

As an example:
```
{
   "name": "layer1",
   "processors": [
      ...
   ]
}
```

### processors

Each processor has name and optional args.

E.G. processor without args:
```json
{
   "name": "noop"
}
```

Processor with args:
```json
{
   "name": "resize", 
   "args": {
      "width": 650,
      "height": 650 
   }
}
```

You can list all available processors by running:
```bash
music_bg info -p
```