# CarryMyLuggage

## Installation

See [Software setup](https://github.com/CoreSenseEU/CoreSense4Home/wiki/C-Software-Setup)

## Launch current carry my luggage implementation

First kill move_group node inside [tiago robot](http://10.68.0.1/startup). 

![image](https://github.com/CoreSenseEU/CoreSense4Home/assets/44479765/443b85cd-8abe-4187-867b-3423dc849507)

Then in separate terminals launch:

```bash
ros2 launch navigation_system navigation_system.launch.py rviz:=True
```
```bash
ros2 launch attention_system attention.launch.py
```
```bash
ros2 launch robocup_bringup carry_my_luggage_dependencies.launch.py
``` 
```bash
ros2 launch whisper_bringup whisper.launch.py
```
Finally:

```bash
ros2 run bt_test carry_my_luggage_test
```

## Launch current receptionist implementation

First kill move_group node inside tiago robot. Then in separate terminals launch:

```bash
ros2 launch navigation_system navigation_system.launch.py rviz:=True
```
```bash
ros2 launch attention_system attention.launch.py
```
```bash
ros2 launch robocup_bringup receptionist_dependencies.launch.py
``` 
```bash
ros2 launch whisper_bringup whisper.launch.py
```

```bash
ros2 launch llama_bringup marcoroni.launch.py
```

Finally:

```bash
ros2 run bt_test receptionist_test
```