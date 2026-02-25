---
tags: [geometry, differential-geometry, physics, stub]
connections: [topology/what-is-topology, connections/symmetry-everywhere, geometry/fiber-bundles, geometry/curvature]
---

# Differential Geometry

*Stub — to be expanded. Key ideas this file will develop:*

## The Core Question
How do you do calculus on curved spaces?

## The Setup: Smooth Manifolds
A smooth manifold is a space that locally looks like Rⁿ. The key structures:
- Atlas: a collection of coordinate charts
- Transition maps: smooth maps between overlapping charts
- Tangent space TₚM at each point p: the "infinitesimal linear approximation"
- Tangent bundle TM: the collection of all tangent spaces

## The Riemannian Structure
A **Riemannian metric** g is a smoothly varying inner product on each tangent space. It gives:
- Lengths of curves (integrate |γ'(t)| dt)
- Angles between vectors
- Volume forms (integration on manifolds)
- Geodesics: length-minimizing curves (the "straight lines" of curved geometry)

## The Levi-Civita Connection
To differentiate vector fields on a manifold, you need a **connection**: a rule for "parallel transport" of vectors along curves. The Levi-Civita connection is the unique connection that:
- Is compatible with the metric (preserves inner products)
- Is torsion-free (covariant derivative is symmetric)

## Curvature
The failure of parallel transport to be path-independent is **curvature**. Transport a vector around a small loop — it comes back rotated. The rotation is proportional to the area enclosed and the curvature.

- Riemann tensor R: the full curvature
- Ricci tensor Ric = tr(R): contraction, appears in Einstein's equations
- Scalar curvature R = tr(Ric): a single number at each point

## The Connection to Physics
Einstein's field equations: Ric - (R/2)g = 8πG · T

Mass-energy curves spacetime; the curvature tells matter how to move (geodesics). This is General Relativity.

## Key Results to Know
- Gauss-Bonnet theorem: ∫_M K dA = 2π χ(M) (curvature integrates to Euler characteristic)
- Hopf-Rinow: complete connected Riemannian manifolds have geodesics between any two points
- Synge's theorem: an even-dimensional orientable Riemannian manifold of positive sectional curvature is simply connected
- The sphere theorem: if 1/4 < K ≤ 1, the manifold is homeomorphic to a sphere

## The Gauge Theory Connection
A connection on a principal G-bundle is a generalization of the Levi-Civita connection. The curvature is the gauge field strength. This is the mathematical foundation of Yang-Mills theory. See [[geometry/fiber-bundles]].
