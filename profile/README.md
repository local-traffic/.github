# local-traffic

Count the traffic in your street - vehicles, speed and noise, measured by a Raspberry Pi in your window.


* **Privacy first:** video is processed on the device and never leaves it. The server receives counts and
  histograms and, visible only to the owner, a still snapshot of the camera view
* **Runs at the edge:** a Raspberry Pi 5 with Camera Module 3 and a Hailo AI accelerator (51 fps, YOLOv8n), or any PC
* **Counts on lines and in zones**, per class: car, truck, bus, motorcycle, bicycle, person, with direction and speed
* **Publish or keep local:** publish your statistics on the map at [localtraffic.live](https://localtraffic.live), run your
  own server, or keep everything on the device
* **Extensible:** detectors and trackers can be swapped

# Edge device (local network only)

| Live view | Statistics |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/local-traffic/.github/main/profile/images/edge_live_view.png" height="160" alt="Live view: lines across the street and the cars crossing them"> | <img src="https://raw.githubusercontent.com/local-traffic/.github/main/profile/images/edge_statistics.png" height="160" alt="Statistics on the device"> |
| **Speed calibration** | **Noise level** |
| <img src="https://raw.githubusercontent.com/local-traffic/.github/main/profile/images/edge_speed_calibration.png" height="160" alt="Speed calibration: a rectangle on the road with its real size turns pixels into meters"> | <img src="https://raw.githubusercontent.com/local-traffic/.github/main/profile/images/edge_noise.png" height="160" alt="Noise measurement: the microphone and the live noise level in dB(A)"> |

# Window Mount

A 3D-printable mount holds the Raspberry Pi 5 and its camera on the inside of a window: the camera aims on a ball
joint, and the unit lifts off a pad taped to the glass. Printed without supports, see
[rpi5-window-camera-mount](https://github.com/local-traffic/rpi5-window-camera-mount).

<a href="https://github.com/local-traffic/rpi5-window-camera-mount"><img src="https://raw.githubusercontent.com/local-traffic/rpi5-window-camera-mount/main/anim/purpose.gif" height="200" alt="The mount on a window: the camera aims on a ball joint, and the unit lifts off a pad taped to the glass"></a>

# Public server
To show the trafic data publicly register your device on [localtraffic.live](https://localtraffic.live). only 5 min traffic statistics 5 minute are sent to server.
On [localtraffic.live](https://localtraffic.live) the public cameras show up on a map: how many vehicles passed,
when the rush hours are, how fast they went and how loud they were. Owners of edge devices can link them to this server and report their statistics there.

<img src="https://raw.githubusercontent.com/local-traffic/.github/main/profile/images/server_map_statistics.png" height="300" alt="The map with the statistics of one camera">

## Repositories

| repository | what |
|---|---|
| [edge](https://github.com/local-traffic/edge) | the app on the Raspberry Pi: detection, tracking, counting, speed, web UI, reporting |
| [server](https://github.com/local-traffic/server) | the localtraffic.live server (Django): receives signed 5-minute reports and shows them on the map |
| [rpi5-window-camera-mount](https://github.com/local-traffic/rpi5-window-camera-mount) | 3D-printable window mount for the Pi 5 and Camera Module 3, printed without supports |
| [dev-workspace](https://github.com/local-traffic/dev-workspace) | for development: all components as submodules, the edge ↔ server contracts, end-to-end tests, tagged versions that work together |

## Build one

1. Get a Raspberry Pi 5, a Camera Module 3 and a Hailo AI Kit (optional, the CPU works too, slower)
2. Print the [window mount](https://github.com/local-traffic/rpi5-window-camera-mount)
3. Install [edge](https://github.com/local-traffic/edge#raspberry-pi) and draw your counting lines in its web UI
4. Optionally pair the device with [localtraffic.live](https://localtraffic.live) to put it on the map

## Planned

* Detecting dangerous traffic situations
* Reporting cut-through traffic
* Parking: which places are used over time, and which are free now

## Similar projects

* [speed-camera](https://github.com/pageauc/speed-camera): a long-running Raspberry Pi speed camera with OpenCV
  motion tracking, a web server and SQLite
* [OpenTrafficCam](https://github.com/OpenTrafficCam): records video on a Raspberry Pi
  ([OTCamera](https://github.com/OpenTrafficCam/OTCamera)), then detects and tracks road users
  ([OTVision](https://github.com/OpenTrafficCam/OTVision)) and analyses their trajectories
  ([OTAnalytics](https://github.com/OpenTrafficCam/OTAnalytics)) afterwards on a PC


