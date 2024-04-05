### Robot actions guide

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