---
description: "A step-by-step guide to passing data between workflow nodes in Caido using references and data aliases for complex automation sequences."
---

# Passing Data Between Nodes

To use the output of a workflow node as the input of a connected downstream node, **click** on the <code><Icon icon="fas fa-link" /></code> button in a node's editor and select the data alias from the drop-down menu:

<img alt="Selecting a reference." src="/_images/workflows_reference.png" center>

::: tip
View the [Workflow Node Data Types](/app/reference/workflow_data_types.md) reference to learn which input and output types are exact matches, compatible, and incompatible with one another.
:::

::: tip
To insert node output into finding text, use [interpolation](/app/reference/workflow_interpolation.md) in the `Create Finding` `Title` and `Description` fields.
:::
