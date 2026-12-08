# ARKitTwoPointDistanceMeasure

| Attribute | Specification |
| :--- | :--- |
| Project Name | ARKitTwoPointDistanceMeasure |
| Primary Framework | ARKit |
| Supporting Technologies | RealityKit, SwiftUI, Combine, UIKit, SIMD math |
| Language | Swift 5.0 |
| Target Platform | iOS/iPadOS 26.2+ (LiDAR optional; iPhone 12 Pro or later recommended) |

## Overview
ARKitTwoPointDistanceMeasure is an interactive augmented reality application that measures real-world distances between two user-selected points using ARKit raycasting against detected planes and scene geometry. Each tap places a 3D marker in world space; a cylinder-shaped line entity is rendered between the two markers, and the computed distance is displayed in centimetres.

![Figure 1](docs/preview.png)

*Figure 1.*

## Key Features
- ARKit world tracking with horizontal and vertical plane detection and conditional LiDAR scene reconstruction on supported devices.
- Two-tap interaction cycle placing sphere markers at raycasted world positions, computing SIMD Euclidean distance and rendering a cylinder connector.
- Automatic measurement reset on the third tap, enabling successive measurements without explicit user intervention.
- Three-state status messaging guiding the user through first point, second point and computed result.
- @MainActor-annotated ObservableObject view model managing all AR scene mutations on the main thread.

## Technology Stack
- ARKit for world tracking, plane detection, raycasting and optional mesh reconstruction.
- RealityKit for anchor lifecycle, sphere and cylinder entities, and SimpleMaterial rendering.
- SwiftUI for the status overlay and reset control.
- UIViewRepresentable bridge (ARViewContainer) connecting ARView to SwiftUI; Combine for published state.

## Architecture and Components
- ARViewModel — @MainActor ObservableObject holding the ARView reference, world-space points, anchors and published distance/status state.
- ARViewContainer — UIViewRepresentable configuring the AR session and routing UITapGestureRecognizer events through a Coordinator.
- ContentView — SwiftUI view layering the AR view with a HUD capsule and reset button.
- AppDelegate — @main entry point hosting ContentView.

## System Requirements
- macOS 14.0 Sonoma or later.
- Xcode 26.3 or later.
- Physical iOS device with an A12 Bionic processor or later; the simulator cannot run AR raycasting.
- LiDAR-enhanced reconstruction requires iPhone 12 Pro, 13 Pro, 14 Pro or 15 Pro.

## Getting Started
1. Navigate to the project directory: cd arkit-two-point-distance-measure
2. Open the Xcode project: open "MeasureAR.xcodeproj"
3. Connect a physical iOS device and update the signing team
4. Build and run, point the camera at a textured surface and tap two points to measure the distance

## Implementation Notes
- Raycasting targets .estimatedPlane with .any alignment, providing broader coverage before plane anchors are confirmed.
- The connector orientation is computed with simd_quatf(from:to:), aligning the cylinder Y-axis with the measured direction vector.
- supportsSceneReconstruction(.mesh) is checked at runtime so the configuration also runs on non-LiDAR devices.

## Learning Outcomes
- Integrating ARKit raycasting with RealityKit entity placement in SwiftUI.
- Implementing MVVM with @MainActor guarantees in an AR context.
- Bridging ARView into SwiftUI using UIViewRepresentable and Coordinator delegation.
- Performing SIMD vector arithmetic for distance and 3D orientation.

## Limitations and Future Extensions
- The session stores at most two points; multi-segment polyline measurement would improve utility.
- No persistent measurement history is maintained.

## Academic Credits
Developed as part of the Apple Foundation Program 2026 – Advanced Course at the University of Palermo.
