# Drone Disaster Response Mapping System

This repository contains the poster and documentation for a drone-based disaster response mapping project. The system uses computer vision, SLAM, and path planning methods to help generate maps and support search tasks in simulated environments.

---

## Project Summary

Our project focuses on building an autonomous mapping workflow for multiple drones operating in disaster-affected areas. The system combines:

- **2D and 3D map generation** using OpenDroneMap  
- **Camera pose estimation** with ORB-SLAM3  
- **Object detection** using TPH-YOLOv5  
- **Image cleanup** (shadow removal, blur removal, propeller masking)  
- **Image inpainting** with LaMa  
- **Path planning** using A*  
- **Visual-semantic search** using CLIP  
- **Simulation** inside the Pegasus drone simulator  

The goal is to help responders quickly understand building conditions and locate areas of interest after earthquakes or similar disasters.

---

## Poster

For a full overview of the workflow, methods, and results:

👉 [Click here to view the project poster](./poster.pdf)

---

## Main Components

- **Computer Vision:** detection, masking, shadow removal  
- **Mapping:** orthomosaics, 3D reconstruction  
- **SLAM:** ORB-SLAM3 camera tracking  
- **Planning:** A* route planning  
- **Search:** CLIP-based similarity search  
- **Simulation:** flight and camera simulation using Pegasus  

---

## Team

- **Shuquan Wang**  
- **Yincheng Lu**  
- **Chen-yuan Lin**  
- **Supervisor:** Prof. Ali Berehyi  
- **Admin:** Prof. Steve Mann  

---

## Notes

This repository is for documentation and demonstration only.  
No production code is included.
