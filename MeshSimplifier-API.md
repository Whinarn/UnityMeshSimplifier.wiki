## About

The **Mesh Simplifier API** is where the actual mesh simplification (or decimation) happens. The algorithm itself is deeply based on [Fast Quadric Mesh Simplification](https://github.com/sp4cerat/Fast-Quadric-Mesh-Simplification), with many modifications. When you want to reduce the triangle count of a mesh, this is the API that you want to use.

## API

You will find the API in the `MeshSimplifier` class of the `UnityMeshSimplifier` interface.

### Constructors
| Name | Summary |
| ------------- | ------------- |
| MeshSimplifier() | Creates a new mesh simplifier. |
| MeshSimplifier(Mesh mesh) | Creates a new mesh simplifier and initializes a mesh directly. |

### Properties
| Type | Name | Summary | Default value |
| ------------- | ------------- | ------------- | ------------- |
| [SimplificationOptions](#SimplificationOptions) | SimplificationOptions | Gets or sets all of the simplification options as a single block. | SimplificationOptions.Default |
| bool | Verbose | Gets or sets if verbose information should be printed to the console. | false |
| bool | TODO | More here! | false |

## SimplificationOptions
| Type | Name | Summary | Default value |
| ------------- | ------------- | ------------- | ------------- |
| bool | PreserveBorderEdges | If the border edges should be preserved. | false |
| bool | PreserveUVSeamEdges | If the UV seam edges should be preserved. | false |
| bool | PreserveUVFoldoverEdges | If the UV foldover edges should be preserved. | false |
| bool | PreserveSurfaceCurvature | If the discrete curvature of the mesh surface be taken into account during simplification. Taking surface curvature into account can result in good quality mesh simplification, but it can slow the simplification process significantly. | false |
| bool | EnableSmartLink | If a feature for smarter vertex linking should be enabled, reducing artifacts in the decimated result at the cost of a slightly more expensive initialization by treating vertices at the same position as the same vertex while separating the attributes. More info [here](https://github.com/Whinarn/UnityMeshSimplifier#the-smart-linking-feature). | true |
| double | VertexLinkDistance | The maximum distance between two vertices in order to link them. Note that this value is only used if EnableSmartLink is true. | double.Epsilon |
| int | MaxIterationCount | The maximum iteration count. Higher number is more expensive but can bring you closer to your target quality. Sometimes a lower maximum count might be desired in order to lower the performance cost. | 100 |
| double | Agressiveness | The agressiveness of the mesh simplification. Higher number equals higher quality, but more expensive to run. | 7.0 |
| bool | ManualUVComponentCount | If a manual UV component count should be used (set by UVComponentCount), instead of the automatic detection. | false |
| int | UVComponentCount | The UV component count. The same UV component count will be used on all UV channels. | 2 |

## Examples

### Simplify all MeshFilters on children of a game object

```c#
using UnityEngine;

public class SimplifyChildren: MonoBehaviour
{
    [SerializeField, Range(0f, 1f), Tooltip("The desired quality of the simplified mesh.")]
    private float quality = 0.5f;

    void Start()
    {
        Simplify();
    }

    private void Simplify()
    {
        var meshFilters = GetComponentsInChildren<MeshFilter>();
        foreach (MeshFilter meshFilter in meshFilters)
        {
            SimplifyMeshFilter(meshFilter);
        }
    }

    private void SimplifyMeshFilter(MeshFilter meshFilter)
    {
        Mesh sourceMesh = meshFilter.sharedMesh;
        if (sourceMesh == null) // verify that the mesh filter actually has a mesh
            return;

        // Create our mesh simplifier and setup our entire mesh in it
        var meshSimplifier = new UnityMeshSimplifier.MeshSimplifier();
        meshSimplifier.Initialize(sourceMesh);

        // This is where the magic happens, lets simplify!
        meshSimplifier.SimplifyMesh(quality);

        // Create our final mesh and apply it back to our mesh filter
        meshFilter.sharedMesh = meshSimplifier.ToMesh();
    }
}
```

### Simplify MeshFilter on game object manually with only vertices and indices

```c#
using UnityEngine;

[RequireComponent(typeof(MeshFilter))]
public class SimplifyExamples : MonoBehaviour
{
    [SerializeField, Range(0f, 1f), Tooltip("The desired quality of the simplified mesh.")]
    private float quality = 0.5f;

    void Start()
    {
        Simplify();
    }

    private void Simplify()
    {
        var meshFilter = GetComponent<MeshFilter>();
        if (meshFilter == null) // verify that there is a mesh filter
            return;

        Mesh sourceMesh = meshFilter.sharedMesh;
        if (sourceMesh == null) // verify that the mesh filter actually has a mesh
            return;

        // Create our mesh simplifier and setup our vertices and indices from all sub meshes in it
        var meshSimplifier = new UnityMeshSimplifier.MeshSimplifier();
        meshSimplifier.Vertices = sourceMesh.vertices;

        for (int i = 0; i < sourceMesh.subMeshCount; i++)
        {
            meshSimplifier.AddSubMeshTriangles(sourceMesh.GetTriangles(i));
        }

        // This is where the magic happens, lets simplify!
        meshSimplifier.SimplifyMesh(quality);

        // Create our new mesh and transfer vertices and indices from all sub meshes
        var newMesh = new Mesh();
        newMesh.subMeshCount = meshSimplifier.SubMeshCount;
        newMesh.vertices = meshSimplifier.Vertices;

        for (int i = 0; i < meshSimplifier.SubMeshCount; i++)
        {
            newMesh.SetTriangles(meshSimplifier.GetSubMeshTriangles(i), 0);
        }

        meshFilter.sharedMesh = newMesh;
    }
}
```