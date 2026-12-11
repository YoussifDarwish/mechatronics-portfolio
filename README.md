# Youssif Attia | Mechatronics Portfolio

I’m a final-year mechatronics student at Warsaw University of Technology. My projects cover mechanical design, industrial automation and machine vision.

| Project | What to look at |
| --- | --- |
| [Motorized smartphone tracker](#motorized-smartphone-tracker) | Thesis CAD, belt drive and electronics packaging |
| [Vibratory feeder tooling](#vibratory-feeder-tooling) | Four sorting traps, assembly and exploded drawing |
| [Traffic sign detection](#traffic-sign-detection) | Dataset splits, bounding boxes and a detection workflow |
| [Force and displacement test rig](#force-and-displacement-test-rig) | Sensor and actuator integration, assembly drawing |
| [Go-kart design](#go-kart-design) | Frame and component layout in Autodesk Inventor |
| [Headset technical drawings](#headset-technical-drawings) | Dimensioned assembly and part drawings |

## Motorized smartphone tracker

**Bachelor’s thesis in progress · Autodesk Inventor**

I developed the CAD design for a tabletop mount that pans a smartphone while filming. The assembly combines an adjustable cradle, a belt-driven turntable and a split enclosure with mounts for the controller and motor driver. The motor mount slides to adjust belt tension, and the exposed drive view shows how the transmission and bearing frame fit together.

The CAD package contains 27 custom part files. The latest review package documents clearances and hardware dimensions that still need physical verification before fabrication.

![Complete CAD assembly with the phone mounted above the enclosure](assets/tracker-assembly.jpg)

[See the exposed belt drive](assets/tracker-drive.jpg)

## Vibratory feeder tooling

**Industrial automation team project · Autodesk Inventor**

Our team designed four trap geometries for a vibratory feeder track to guide and orient parts. We documented how the traps, extension and fasteners fit together in a sectioned assembly drawing, an exploded view and a parts list.

![Exploded CAD drawing of four feeder traps and the track assembly](assets/feeder-exploded.jpg)

## Traffic sign detection

**Machine vision coursework · Python, OpenCV, YOLO, Google Colab**

I prepared an object-detection workflow for three Polish road sign classes: pedestrian crossing, STOP and tram warning. The project organized 150 images into 105 training, 30 validation and 15 test images, with 50 examples for each class. The labeling notebook converts pixel coordinates into YOLO-format bounding boxes. The image-processing notebook includes augmentation operations that update the bounding boxes when an image is geometrically transformed.

![A labeled STOP sign on a synthetic test image](assets/traffic-sign-annotation.jpg)

*Annotation preview on a synthetic test image.*

The inference notebook sets up a side-by-side comparison of detection outputs. The available project material documents the dataset and workflow. Final accuracy figures are pending.

## Force and displacement test rig

**Team design project · Autodesk Inventor**

The team assembly combines a linear actuator, a load cell and a laser displacement sensor. We laid out the moving plate, guide rods, enclosure and sensor mounts in CAD, then documented the component positions with section views, an exploded view and a parts list.

![Exploded CAD drawing of the test rig and its components](assets/test-rig-exploded.jpg)

## Go-kart design

**Mechanical CAD project · Autodesk Inventor**

The CAD model includes a tubular frame and the layout of the seat, engine and shaft assembly. The project files include a frame model and exploded presentation for reviewing component placement.

![CAD render of the go-kart frame and seat](assets/go-kart.jpg)

## Headset technical drawings

**Mechanical drafting project · Autodesk Inventor**

The four-sheet drawing set documents the assembly and its three custom part types: the headband frame, ear holder and earcup. The assembly sheet includes orthographic and isometric views, dimensions and a parts list.

[View the assembly drawing](assets/headset-drawing.jpg)
