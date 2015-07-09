[![](http://glvis.github.io/images/logo-300.png)](https://github.com/glvis/glvis/wiki/Gallery)

GLVis is a _lightweight_ OpenGL tool for _accurate_ visualization of _serial_ and _parallel_ finite element meshes and functions. Its features include:
  * Accurate finite element mesh and function representation through interactive refinement.
  * [Server mode](https://github.com/glvis/glvis/wiki/Options-And-Use#server-mode) accepting multiple and/or persistent socket connections.
  * Support for triangular, quadrilateral, tetrahedral and hexahedral elements with [curved boundaries](https://github.com/glvis/glvis/wiki/Mesh-Formats#curvilinear-and-more-general-meshes).
  * 2D and 3D, arbitrary high-order H1, H(curl), H(div), L2 and [NURBS](NURBS.md) elements.
  * Visualization of [parallel](https://github.com/glvis/glvis/wiki/Parallel-Visualization) meshes and solutions.
  * ... and [many more](Features.md).

GLVis is based on the [MFEM](http://mfem.org)  library and is currently used in the [BLAST](http://www.llnl.gov/casc/blast), _[hypre](http://www.llnl.gov/casc/hypre)_ and [XBraid](http://www.llnl.gov/casc/xbraid) projects. See also our [Gallery](Gallery.md).

## Latest Release
#### [glvis-3.0.tgz](http://goo.gl/HcdvqY) | [User documentation](https://raw.githubusercontent.com/glvis/glvis/master/README) | [Code documentation](http://glvis.github.io/doxygen/html/index.html) | [New features](https://raw.githubusercontent.com/glvis/glvis/master/CHANGELOG)

_Please use the GitHub [issue tracker](https://github.com/glvis/glvis/issues) to report [bugs](https://github.com/glvis/glvis/issues/new) or post [questions or comments](https://github.com/glvis/glvis/issues/new)_. For older releases see [all releases](https://github.com/glvis/glvis/wiki/Releases).

## Documentation
The best starting point for new users is the [options and general use](https://github.com/glvis/glvis/wiki/Options-And-Use) tutorial.

[Building MFEM](https://github.com/mfem/mfem/wiki/Building) | [Mesh formats](https://github.com/glvis/glvis/wiki/Mesh-Formats) | [Parallel visualization](https://github.com/glvis/glvis/wiki/Parallel-Visualization) | [VTK meshes](https://github.com/glvis/glvis/wiki/Curvilinear-VTK-Meshes) | [NURBS meshes and solutions](https://github.com/glvis/glvis/wiki/NURBS) | [MFEM tutorials](https://github.com/mfem/mfem/wiki)

GLVis is being developed at [CASC](http://computation.llnl.gov/casc/), [LLNL](https://www.llnl.gov/). It can be cited with
<pre>
@misc{glvis-tool,<br>
title = {{GLVis}: Accurate finite element visualization},<br>
howpublished = {\url{glvis.org}}<br>
}</pre>
See also our list of [Publications](https://github.com/mfem/mfem/wiki/Publications).