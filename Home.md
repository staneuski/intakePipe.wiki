# Run
1. Geometry
    1. To recompilate any other pipe geometry make new folder (by copying existing _ver#/_) in the _run/_ directory . 
    2. In the _geometry/_ folder put geometry files of the new pipe, which it **must** be splitted by four parts: *inlet.stl*, *outlet.stl*, *valve.stl*, *walls.stl*.
    3. Valve **must** be closed! Script moves it later automaticaly.

2. Mesh
    In _<newVer>/0/system/_ for new dimensions of the pipe change:

    1. Parameters of the _blockMeshDict_ .
    2. Parameters of the _snappyHexMeshDict_:
     - *line 63*: set _radius_ for the radius of the valve
     - *line 105*: in _features_ change refinement level nearby walls
     - _line 139_: in _refinementSurfaces_ change refinement levels
     - _line 202_: set _locationInMesh_ anywhere **inside** pipe geometry
     - _line 252_: in _addLayersControls_ change refinement parameters

3. Boundary condtions
    In _<newVer>/0/0/_ for new dimensions of the pipe change boundary conditions in files: *p*, *U*, *epsilon*, *k*

4. Set number of valve strokes and other parameters using _intakePipeDict_

# Post-process
## Python
- In _postProcessingDict.py_ change values for your geometry

## ParaView
- Change data in *swirlNumberFilter.py*

- Every _ver#/#/case_ folder has got a *caseState.pvsm* file when you open it in the ParaView with "_Load State..._" it calculates swirl numbers in the cylinder automatically. But a swirl numbers plot of one version of geometry you have to make manually. **_¯\\(ツ)/¯_**

