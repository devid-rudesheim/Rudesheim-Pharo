# Rudesheim-Pharo

Thin aggregator baseline for the published `*-Rudesheim-Pharo` repositories. It contains only
`BaselineOfRudesheim` and loads no code of its own — it exists so that all fourteen split repositories
can be loaded together with a single Metacello baseline, and so that mutual compatibility across
repositories can be checked before promoting any of them from `develop` to `main`.

Aggregated repositories:

- [Kernel-Rudesheim-Pharo](https://github.com/devid-rudesheim/Kernel-Rudesheim-Pharo)
- [Utility-Rudesheim-Pharo](https://github.com/devid-rudesheim/Utility-Rudesheim-Pharo)
- [Table-Query-Rudesheim-Pharo](https://github.com/devid-rudesheim/Table-Query-Rudesheim-Pharo)
- [Tooling-Rudesheim-Pharo](https://github.com/devid-rudesheim/Tooling-Rudesheim-Pharo)
- [OpenCL-Rudesheim-Pharo](https://github.com/devid-rudesheim/OpenCL-Rudesheim-Pharo)
- [MachineLearning-Rudesheim-Pharo](https://github.com/devid-rudesheim/MachineLearning-Rudesheim-Pharo)
- [NeuralNetwork-Rudesheim-Pharo](https://github.com/devid-rudesheim/NeuralNetwork-Rudesheim-Pharo)
- [GeneticAlgorithm-Rudesheim-Pharo](https://github.com/devid-rudesheim/GeneticAlgorithm-Rudesheim-Pharo)
- [Pipe-Rudesheim-Pharo](https://github.com/devid-rudesheim/Pipe-Rudesheim-Pharo)
- [HTTP-Rudesheim-Pharo](https://github.com/devid-rudesheim/HTTP-Rudesheim-Pharo)
- [MobileLab-Rudesheim-Pharo](https://github.com/devid-rudesheim/MobileLab-Rudesheim-Pharo)
- [Objective-C-Rudesheim-Pharo](https://github.com/devid-rudesheim/Objective-C-Rudesheim-Pharo)
- [TouchBar-Rudesheim-Pharo](https://github.com/devid-rudesheim/TouchBar-Rudesheim-Pharo)
- [OpenGL-Rudesheim-Pharo](https://github.com/devid-rudesheim/OpenGL-Rudesheim-Pharo)

## Branches

- `main` — pins all fourteen repositories at their own `main` branch. Represents the last promoted,
  stable combination.
- `develop` — pins all fourteen repositories at their own `develop` branch. Moves continuously as any
  repository's `develop` advances; used to check cross-repository compatibility before promoting a
  `develop` branch to `main` in any of the fourteen repositories.

## Usage

```smalltalk
Metacello new
	baseline: 'Rudesheim';
	repository: 'github://devid-rudesheim/Rudesheim-Pharo:main';
	load: #tests.
```
