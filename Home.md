# Metamaterials PINN

Physics-Informed Neural Networks for modelling surface plasmon polaritons on metamaterial interfaces.

## Quick Navigation
- [Getting Started](Getting-Started) - Installation and first steps
- [Theory & Physics](Theory-Physics) - Mathematical background
- [Architecture](Architecture) - Implementation details
- [API Reference](API-Reference) - Code documentation
- [Examples](Examples) - Working code samples
- [Development](Development) - Contributing guidelines

## Project Overview

Traditional electromagnetic simulation methods struggle with metamaterials due to:
- Poor computational scaling with frequency/structure size
- Prohibitive mesh requirements for subwavelength features
- Convergence issues near plasmonic resonances
- Limited parameter space generalisability

This PINN approach will embed Maxwell's equations directly into neural network training, achieving:
- Real-time field prediction across arbitrary geometries
- Mesh-free computation with automatic differentiation
- Inverse design capabilities for optimal metamaterial parameters
- Scalable simulation from nanoscale to macroscale

## Planned Features
- **Mesh-free computation**: No spatial discretisation required
- **Real-time inference**: Forward pass in milliseconds
- **Inverse design**: Optimise metamaterial parameters for target responses
- **Multi-scale**: Seamless nanoscale to macroscale transition