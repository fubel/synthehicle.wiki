# CARLA Installation

Follow the steps described in the [CARLA documentation](https://carla.readthedocs.io/en/latest/) to install CARLA 0.9.12+. Make sure to install and import the additional assets / maps.

# Synthetic Data Recording

The following steps explain how to generate data similar to our training and testing data. 2D and 3D tracking ground truths are generated and RGB, depth, instance, semantic and panoptic segmentations are saved.

First, start CARLA off-screen:

```
cd path/to/carla/root
./CarlaUE4.sh -RenderOffScreen -quality-level=Epic
````

Install all requirements:

```
pip install carla
pip install loguru
pip install numpy
```

Scenes can then be recorded using the `run.py` script in `carla/generate_carla_data/multi_camera`. The following example generates data similar to `Town03-O-dawn`:

```
python run.py --map_name Town03 --output_path ../ --number_of_frame 2000 --weather_option 1 --number-of-vehicles 200 --overlap
```

The output images for the recorded scene can be found in 

```
../scenes/Town03/dawn_{time_stamp}/
```

To record the non-overlapping scenes, drop the `--overlap` option. Available weather options are:

```
0: Day, 1: Dawn, 2: Rain, 4: Night
```

For more options, please have a look at the arg parse of `run.py`.

To record scenes in new locations, use CARLA in rendering mode to figure out your desired camera spawn positions. You can use `set_camera_position.py` as a starter to generate files similar to those in `../scenes/Town03/camera_1.txt`:

```
{
    "intrinsic_matrix": [
        [
            960.0000000000001,
            0.0,
            960.0
        ],
        [
            0.0,
            960.0000000000001,
            540.0
        ],
        [
            0.0,
            0.0,
            1.0
        ]
    ],
    "extrinsic_matrix": [
        [
            0.6767755746841431,
            -0.6369732022285461,
            -0.3691069483757019,
            105.60894012451172
        ],
        [
            0.6853692531585693,
            0.7281957268714905,
            -2.9802322387695312e-08,
            -92.41108703613281
        ],
        [
            0.2687821388244629,
            -0.2529745101928711,
            0.9293869137763977,
            33.29713439941406
        ],
        [
            0.0,
            0.0,
            0.0,
            1.0
        ]
    ],
    "x": -17.087514877319336,
    "y": 142.98675537109375,
    "z": 8.03507137298584,
    "pitch": -0.3780479339882486,
    "yaw": -0.7551106315312224,
    "roll": 3.206664721250541e-08
}
```

We will work on refactoring the code to make it easier to use. If you have any questions, please open an issue. 

