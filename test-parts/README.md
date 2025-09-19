# Test Parts

This directory contains the three benchmark parts that drive the learning process:

## Part Selection Strategy

Each part is chosen to demonstrate specific CAD/CAM concepts while building toward complete CNC software development understanding.

### 1. Hydraulic Cylinder End Cap
**Focus:** 3-axis milling fundamentals
- Standard machining operations (face, pocket, drill, tap)
- Operation sequencing and workholding considerations
- Typical manufacturing part complexity

### 2. Cylindrical Lathe Part  
**Focus:** Turning operations
- Lathe-specific operations (face, turn, groove, part-off)
- Different CAM workspace (turning vs milling)
- Cylindrical coordinate systems

### 3. Complex 5-Axis Part
**Focus:** Advanced multi-axis strategies
- 5-axis positioning and continuous toolpaths
- Collision avoidance and machine simulation
- Complex geometry requiring advanced approaches

## Directory Structure

Each part directory contains:
- `design/` - CAD files (.f3d, exported formats)
- `cam/` - CAM setup files and toolpath data
- `gcode/` - Generated G-code for different machines/post-processors
- `notes/` - Learning insights, challenges, solutions

## Validation Approach

All three parts serve as consistent benchmarks throughout the learning process:
- Week 1: Design all parts with manufacturing constraints
- Week 2: Generate basic toolpaths for each
- Week 3: Optimize and generate production-ready G-code
- Week 4: Use for data flow analysis and software integration testing
