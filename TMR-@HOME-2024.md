# Robot actions guide

By analyzing and cleaning the datasets generated for the fine-tuning, the actions required by the robot were defined as follows:

| Action | Complement | Description | Navigation | Manipulation | Vision | HRI |
| ---- | ----| ---- | ---- | ---- | ---- | ---- |
| `go` | `place` | Navigate to a place | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
| `find` | `person` or `object` or `object category` | Find something | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: |
| `identify` | `characteristic` + (`person` or `object`) | Determinate the object or person with the given characteristic and track it | :heavy_minus_sign: | :heavy_minus_sign: | :white_check_mark: | :heavy_minus_sign: |
| `count` | `characteristic` + (`person` or `object`) | Determinate how many objects or persons posses the given characteristic | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: |
| `approach` | `person` | Move near someone | :white_check_mark: | :heavy_minus_sign: | :white_check_mark: | :heavy_minus_sign: |
| `interact` | `request` | Process the request and communicate an interactive response. Doesn't expect follow-up | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :white_check_mark: |
| `ask` | `request` | Ask the required or expected information from the user | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :white_check_mark: |
| `follow` | `person` | Follow a person after announcing it | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | :white_check_mark: |
| `pick` | `object` | Pick an object standing in a surface (table, container, etc.) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: |
| `place` | `object` | Place an object standing in a surface (table, container, etc.) | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: |
| `open` | `entrance` | Open a door or a container (refrigerator, drawer) | :heavy_minus_sign: | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: |
| `close` | `entrance` | Close a door or a container (refrigerator, drawer) | :heavy_minus_sign: | :white_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: |
| `grab` | `object` | Grab an object from the person in front | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: |
| `give` | `object` | Give an object to the person in front | :heavy_minus_sign: | :white_check_mark: | :white_check_mark: | :heavy_minus_sign: |
| `remember` | `something` | Remember previous information from the previous action/location | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :white_check_mark: |

List of possible `characteristics`:
- Clothing color (e.g. wearing blue t-shirt)
- Person's pose (standing, sitting, laying)
- Arm gestures (waving, pointing left, raising right hand, etc.)
- Object size (smallest, biggest)
- Object's weight (lightest)

**This list is still tentative and in current development.**

# Human-Robot Interaction

## Speech

### Speaker and microphone in Jetson Xavier

For the robot's speaker, it is needed to run the node `say`, which is developed in `ws/src/speech/Say.py`.

To access the Jetson Xavier, connect to the robot's router, right now being `RoBorregosHome` with password `RoBorregosHome2024`. 
Verify your connection, and modify your IP to match the `192.168.31.XX` pattern.

The Jetson Xavier has its static IP as `192.168.31.23`, to access via SSH type:
```bash
ssh nvidia@192.168.31.23
```
Right now, the HRI repo is located in `home-hri` directory. Navigate there and access the Docker container:
```bash
docker start home-hri 
make hri.shell
```

Inside the container, verify the correct output device by running:
```bash
python3 -m sounddevice
```
Review the outputs and identify the device with the name `samplerate, ALSA` (in my case 31):
```bash
...
31 samplerate, ALSA (0 in, 128 out)
...
```
Pass this device number into the environment variable of `OUTPUT_DEVICE_INDEX`:
```bash
export OUTPUT_DEVICE_INDEX=31
```
**Testing speaker**

After the previous setup steps, inside the docker container in the Jetson Xavier execute:
```bash
source ws/devel/setup.bash
roslaunch speech speech.launch
```

And in another terminal run:
```bash
source ws/devel/setup.bash
rostopic pub /robot_text std_msgs/String "Hi, my name is Frida! I'm here to help you with your domestic tasks"
```