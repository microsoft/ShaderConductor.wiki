Here is a table about in ShaderConductor, which shader stage is available in which shading language.

| Stage           | To GLSL       | To ESSL    | To MSL | To HLSL    |
| --------------- |:------------- |:---------- |:------ |:---------- |
| Vertex Shader   | 3.0 to 4.6    | 3.0 to 3.1 | Yes    | 3.0 to 5.1 |
| Pixel Shader    | 3.0 to 4.6    | 3.0 to 3.1 | Yes    | 3.0 to 5.1 |
| Geometry Shader | 3.0 to 4.6    | 3.0 to 3.1 | No<sup>1</sup> | No<sup>2</sup> |
| Hull Shader     | 3.0 to 4.6    | 3.0 to 3.1 | Yes    | No<sup>2</sup> |
| Domain Shader   | 3.0 to 4.6    | 3.0 to 3.1 | Yes    | No<sup>2</sup> |
| Compute Shader  | 3.0 to 4.6    | 3.1        | Yes    | 5.0 to 5.1 |

<sup>1</sup> MSL doesn't have geometry shader.

<sup>2</sup> Convert GS, HS, or DS to HLSL haven't been supported yet. Check this issue for details: https://github.com/KhronosGroup/SPIRV-Cross/issues/121.