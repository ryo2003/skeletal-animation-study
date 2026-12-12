# Skeletal animation

C++ · OpenGL · GLM · [Portfolio](https://ryo2003.github.io/#work)

When an elbow bends, vertices near the joint should follow both bones. In this coursework project I implemented linear blend skinning to deform a mesh from a skeleton pose.

## How it works

```mermaid
flowchart TD
    A["Bind pose"] --> B["Joint transforms"] --> C["Weighted vertices"] --> D["GPU buffers"]
```

For each joint I multiply its current world transform by its inverse bind transform. Each vertex receives a weighted sum of the transformed positions. Normals use inverse-transpose matrices and are normalized before upload.

## Worked example or test

For a vertex at (1, 0), one stationary bone and one rotated 90 degrees about the origin give (1, 0) and (0, 1). Equal weights move it to (0.5, 0.5). Its distance from the origin falls from 1 to about 0.71.

## Limitations

That loss of radius illustrates why twisting joints can lose volume. Deformation runs on the CPU and uploads new positions and normals each frame. A useful next experiment would compare GPU skinning at increasing vertex counts.

This public case study omits private source and original datasets.
