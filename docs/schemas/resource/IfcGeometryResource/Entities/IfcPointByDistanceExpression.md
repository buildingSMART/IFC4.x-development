# IfcPointByDistanceExpression

An _IfcPointByDistanceExpression_ describes a point relative to a basis curve according to distance along the basis curve.
The offsets default to the initial context of the curve relative to its tangent either specified in _IfcProduct.Placement_ or in the case of a segmented curve to the _IfcCurveSegment_ _StartPlacement_ where the values correspond to the following:

* lateral to the basis curve
* offset vertical to the basis curve
* optional additional offset parallel to the basis curve that may be used to address locations otherwise unreachable where the basis curve is tangentially discontinuous.
<!-- end of short definition -->

Figure 1 illustrates the application of an offset vertical to the basis curve.

![point_by_distance_exp_vert_offset](../../../../figures/ifcpointbydistanceexpression_offsetvertical.svg)

Figure 1 - OffsetVertical

Figure 2 illustrates the application of a longitudinal offset.

![point_by_distance_exp_long_offset](../../../../figures/ifcpointbydistanceexpression_offsetlongitudinal.svg)

Figure 2 - OffsetLongitudinal

Figure 3 illustrates the application of all three offsets.

![point_by_distance_exp_all](../../../../figures/ifcpointbydistanceexpression_directions.svg)

Figure 3 - Offset directions

## Attributes

### DistanceAlong
The distance along the basis curve measured as either a _IfcLengthMeasure_ or _IfcParameterValue_.

### OffsetLateral
Offset measured perpendicular to the tangent of the basis curve at DistanceAlong in the plane parallel to the horizontal plane,
where positive values indicate to the left of the basis curve as facing in the positive parametrization direction of the basis curve, and negative values indicate to the right.
If DistanceAlong coincides with a point of tangential discontinuity (within precision limits), then the tangent of the previous (incoming) segment governs.

### OffsetVertical
Offset orthogonal to the tangent of the basis curve at DistanceAlong that lies in the plane spanned by the tangent of the basis curve at DistanceAlong
and the vertical axis of the curve's context.
Positive values are in agreement with the positive values of the vertical axis of the curve's context.

### OffsetLongitudinal
Offset parallel to the tangent of the basis curve at DistanceAlong after applying OffsetLateral and OffsetVertical.

NOTE: This may be used to reach locations for the case of a tangentially discontinuous basis curve that would otherwise be unreachable.

### BasisCurve
