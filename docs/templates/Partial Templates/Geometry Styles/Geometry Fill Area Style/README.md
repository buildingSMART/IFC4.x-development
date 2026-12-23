Geometry Fill Area Style
========================



```
concept {
    IfcFillAreaStyle:Name -> IfcLabel
    IfcFillAreaStyle:FillStyles -> IfcColourRgb
    IfcFillAreaStyle:FillStyles -> IfcFillAreaStyleHatching
    IfcFillAreaStyle:ModelOrDraughting -> IfcBoolean
    IfcFillAreaStyleHatching:HatchLineAppearance -> IfcCurveStyle
    IfcFillAreaStyleHatching:StartOfNextHatchLine -> IfcVector
    IfcFillAreaStyleHatching:PointOfReferenceHatchLine -> IfcCartesianPoint_0
    IfcFillAreaStyleHatching:PatternStart -> IfcCartesianPoint_1
    IfcFillAreaStyleHatching:HatchLineAngle -> IfcPlaneAngleMeasure
}
```
