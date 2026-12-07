<div align="center">

# 3D Reconstruction from 2D Images

**A semester literature review by Abdul Basit, supervised by Dr. Hedi Tabia.**

</div>

> **Problem.** How can a system recover the appearance or geometry of a 3D scene from photographs, especially when objects hide parts of the scene or only a few viewpoints are available?
>
> **Answer.** The review compares six methods by what they represent, how they use the input views, and where they spend compute. A method suited to rendering new views may serve a different purpose from one designed to recover a detailed surface.

<div align="center">

[Read the six-page review](Abdul_Basit_Semester_Project.pdf) · [See the poster](project_poster.pdf) · [Browse the comparison workbook](3D%20Reconstruction.xlsx)

</div>

## What changes across the methods?

```mermaid
flowchart LR
    A["2D images from available views"]
    A --> B["Render unseen viewpoints"]
    A --> C["Work with a few input views"]
    A --> D["Recover detailed geometry"]
    B --> E["NeRF · Instant-NGP · 3D Gaussian Splatting"]
    C --> F["PixelNeRF · SparseFusion"]
    D --> G["Neuralangelo"]
    classDef input fill:#e9f1fb,stroke:#31669a,color:#102a43
    classDef goal fill:#e8f4f1,stroke:#2e7d6a,color:#123d34
    classDef method fill:#fff3df,stroke:#a26722,color:#492b10
    class A input
    class B,C,D goal
    class E,F,G method
```

The diagram groups methods by the question they help answer. Several also apply to other branches.

| Method | What the review examines | Why it matters |
| --- | --- | --- |
| [NeRF](https://www.matthewtancik.com/nerf) | A continuous network predicts color and density for volume rendering. | A baseline for understanding how a fitted scene representation generates new views. |
| [Instant-NGP](https://nvlabs.github.io/instant-ngp/) | Multiresolution hash features feed a compact network. | Shows how the choice of spatial encoding can reduce the cost of fitting a neural field. |
| [3D Gaussian Splatting](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/) | Explicit 3D Gaussians represent the scene and are projected into each rendered view. | Connects the choice of representation to efficient view rendering. |
| [PixelNeRF](https://alexyu.net/pixelnerf/) | Pixel-aligned image features condition a radiance field trained across scenes. | Explores how a learned prior helps when a new scene has just one or a few input views. |
| [SparseFusion](https://sparsefusion.github.io/) | A view-conditioned diffusion prior guides fitting a consistent 3D representation. | Makes the ambiguity of unseen surfaces explicit when few views are available. |
| [Neuralangelo](https://research.nvidia.com/labs/dir/neuralangelo/) | A signed distance field and multiresolution hash grids recover a surface from multiple views. | Focuses on surface detail as an output. |

## Evidence and reading guide

| Artifact | What you will find |
| --- | --- |
| [Semester report](Abdul_Basit_Semester_Project.pdf) | The six-method review, architecture figures, qualitative comparisons, and references. |
| [Project poster](project_poster.pdf) | An at-a-glance comparison and illustrative renderings from NeRF, SparseFusion, and PixelNeRF. |
| [State-of-the-art notes](SOA%203-D%20Abdul%20Basit.pdf) and [slides](ML%20in%203-D%20Reconstrcution.pptx) | A deeper walk-through of NeRF, Instant-NGP, PixelNeRF, and Neuralangelo. |
| [Comparison workbook](3D%20Reconstruction.xlsx) | A broader reference covering neural, geometric, and depth-sensing approaches. |

The deliverable is a qualitative literature review. The examples illustrate the methods discussed in the report and poster. For benchmark scores, training procedures, and runnable implementations, see the original projects linked above.

## Credits and license

Abdul Basit prepared the semester review under the supervision of Dr. Hedi Tabia at Université d’Évry Paris-Saclay. Original methods and figures belong to their respective authors. See the [repository license](LICENSE).
