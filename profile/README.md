# flamapy

**flamapy is a Python framework for the automated analysis of feature models.** It reads the model of a software product line and
answers questions about it: whether it has products and how many, which features are dead, or which constraint causes a conflict.
Each solver and each kind of model is a plugin, so you install only what you need and can add your own.

[Website](https://www.flamapy.org) · [Documentation](https://docs.flamapy.org) · [Try it in your browser](https://ide.flamapy.org) · [VS Code extension](https://marketplace.visualstudio.com/items?itemName=diversolab.flamapy)

```bash
pip install flamapy
```

```python
from flamapy.interfaces.python.flamapy_feature_model import FLAMAFeatureModel

model = FLAMAFeatureModel("model.uvl")
print(model.satisfiable())
print(model.dead_features())
```

## Core

| Repository | What it is |
|---|---|
| [flamapy](https://github.com/flamapy/flamapy) | The package to install: the main plugins, the command line and the Python interface |
| [flamapy_fw](https://github.com/flamapy/flamapy_fw) | The framework: it finds the plugins and connects them |

## Interfaces

| Repository | What it is |
|---|---|
| [flamapy-ide](https://github.com/flamapy/flamapy-ide) | The web IDE. It runs [in your browser](https://ide.flamapy.org), without a server |
| [vscode_extension](https://github.com/flamapy/vscode_extension) | The extension for [VS Code](https://marketplace.visualstudio.com/items?itemName=diversolab.flamapy) |
| [flamapy_rest](https://github.com/flamapy/flamapy_rest) | The REST API |
| [flamapy-mcp](https://github.com/flamapy/flamapy-mcp) | An MCP server, to use flamapy from language models (in early development) |
| [flamapy.conf](https://github.com/flamapy/flamapy.conf) | A configurator of products that runs in the browser |

## Framework plugins

The first four come with `pip install flamapy`, and the next three with `pip install "flamapy[all-solvers]"`.

| Repository | What it adds |
|---|---|
| [fm_metamodel](https://github.com/flamapy/fm_metamodel) | Feature models, and their formats: UVL, FeatureIDE, Glencoe, AFM, SPLOT and more |
| [pysat_metamodel](https://github.com/flamapy/pysat_metamodel) | Analysis with SAT solvers, and diagnosis of conflicts |
| [bdd_metamodel](https://github.com/flamapy/bdd_metamodel) | Analysis with binary decision diagrams |
| [z3_metamodel](https://github.com/flamapy/z3_metamodel) | Analysis with Z3, for features and attributes with values |
| [dnnf_metamodel](https://github.com/flamapy/dnnf_metamodel) | Exact counting in large models, with d-DNNF and d4 |
| [sdd_metamodel](https://github.com/flamapy/sdd_metamodel) | Exact counting and analysis with sentential decision diagrams |
| [sharpsat_metamodel](https://github.com/flamapy/sharpsat_metamodel) | Approximate counting and almost uniform sampling, with ApproxMC and UniGen |
| [cudd_native](https://github.com/flamapy/cudd_native) | Logic2BDD on CUDD, to build the BDDs of large models |
| [configurator_metamodel](https://github.com/flamapy/configurator_metamodel) | Configuration of a product step by step, by questions |

## Variability in the wild

### Cybersecurity dependency analysis

| Repository | What it adds |
|---|---|
| [dependency_network_metamodel](https://github.com/flamapy/dependency_network_metamodel) | Models of the dependencies of a software project |
| [smt_metamodel](https://github.com/flamapy/smt_metamodel) | Analysis of those models with SMT solvers: which configurations are valid, and which have the most or the least impact |

## Additional parsers

| Repository | What it is |
|---|---|
| [afmparser](https://github.com/flamapy/afmparser) | Parser of the AFM format, from the FaMa tool |

## IDE plugins

The same plugin works in the web IDE and in VS Code. Each page says how to install it.

| Repository | What it does |
|---|---|
| [FeatureDraw](https://github.com/flamapy/flamapyide-plugin-featuredraw) | Draws, arranges and exports feature models · [page](https://www.flamapy.org/flamapyide-plugin-featuredraw/) |
| [Doctor](https://github.com/flamapy/flamapyide-plugin-doctor) | Finds the problems of a model, explains them and offers checked fixes · [page](https://www.flamapy.org/flamapyide-plugin-doctor/) |
| [Paper](https://github.com/flamapy/flamapyide-plugin-paper) | Exports the diagram in TikZ, the metrics and the constraints for a paper · [page](https://www.flamapy.org/flamapyide-plugin-paper/) |
| [Lessons](https://github.com/flamapy/flamapyide-plugin-lessons) | Exercises to learn feature models, checked by flamapy · [page](https://www.flamapy.org/flamapyide-plugin-lessons/) |

[How to write one](https://github.com/flamapy/flamapy-ide/blob/develop/docs/plugin-authoring.md)

## Documentation

| Repository | What it is |
|---|---|
| [flamapy_docs](https://github.com/flamapy/flamapy_docs) | The [documentation](https://docs.flamapy.org) |
| [flamapy.github.io](https://github.com/flamapy/flamapy.github.io) | The [website](https://www.flamapy.org) |
| [tutorial](https://github.com/flamapy/tutorial) | A tutorial with notebooks and slides, on flamapy and the UVL ecosystem |

---

Did you find a problem, or do you miss something? Open an issue in the repository it is about, or in
[flamapy](https://github.com/flamapy/flamapy/issues) if you are not sure.
