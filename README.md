# HairCurveTool

Author: Baoz

Version 1.13.1 uses the B-curve Python package, operator namespace, stored property names, and B-Curve.blend Geometry Nodes asset.

## Installation

Download `HairCurveTool/HairCurveTool-1.13.1-Blender-5.x.zip`. In Blender, open Preferences > Add-ons > Install from Disk and select the ZIP. Disable the previous Hcurve package before enabling Bcurve. The add-on display name remains HairCurveTool.

The package passed the existing functional smoke tests in Blender 5.0.0 and Blender 5.2.4 LTS: registration, sidebar preferences, card creation, setting transfers, mesh conversion, and save/reload.

The Python package and stored-property namespace changed. Existing preferences and scripts using the old namespace require updating; automatic migration of old saved custom settings has not been verified.
