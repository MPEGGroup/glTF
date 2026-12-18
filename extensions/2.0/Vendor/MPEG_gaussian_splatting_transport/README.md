# MPEG_gaussian_splatting_transport

## Contributors

* ISO/IEC SC29 WG3 (MPEG Systems) - Scene Description Breakout Group
* Contacts
  * Thomas Stockhammer (MPEG-I Scene Description BoG Chair, tsto@qti.qualcomm.com)

## Status

MPEG Systems published the final draft of [Amendment 1 to ISO/IEC 23090-14:2025](https://www.iso.org/standard/90213.html) as WG 3 output document N1800.
This extension follows clause G.5 and Tables G.24 to G.27 of that document.

## Dependencies

This extension uses glTF 2.0 and requires [`KHR_gaussian_splatting`](https://github.com/KhronosGroup/glTF/blob/5fee79829eb718a9a62c5913de82ef0b02f81f05/extensions/2.0/Khronos/KHR_gaussian_splatting/README.md).
The mesh primitive has `mode` equal to `0` (`POINTS`). The `MPEG_gaussian_splatting_transport` object is carried in the `extensions` object of `KHR_gaussian_splatting` on that primitive.

[`MPEG_accessor_timed`](../MPEG_accessor_timed/README.md) is required only for timed accessors.
An accessor referenced by a primitive attribute or by this extension is timed if and only if its own `extensions` object contains `MPEG_accessor_timed`.
The buffer referenced by a timed accessor carries [`MPEG_buffer_circular`](../MPEG_buffer_circular/README.md) as specified in ISO/IEC 23090-14:2025, clauses 5.2.2 and 5.2.3.
A progressive stage may refer to both static and timed accessors. Listing an accessor in a stage does not make it timed.

A glTF asset using this extension lists `KHR_gaussian_splatting` and `MPEG_gaussian_splatting_transport` in `extensionsUsed`.
An asset with timed accessors also lists `MPEG_accessor_timed` and `MPEG_buffer_circular`. Each identifier occurs once.
The asset lists the extensions required to load or render it in `extensionsRequired`, a subset of `extensionsUsed`, as specified in [glTF 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#specifying-extensions).

## Overview

The extension describes how the receiver retrieves spherical harmonics (SH) coefficients and the order in which it may retrieve the associated accessors.
It also supports the attachment of Gaussian splats to a triangular mesh.
A receiver may display a point cloud using the available glTF attributes if the asset permits this fallback.

For timed data, the receiver uses the most recent complete set of attributes in the circular buffer at each rendering cycle.
If no new set is available, the receiver continues to use the previous set.

### Primitive attributes

The following table shows how the primitive attributes in Table G.24 are used.

| Attribute | Accessor type | Use |
|---|---|---|
| `POSITION` | `VEC3` | Center of each splat. Required. |
| `COLOR_0` | `VEC3` or `VEC4` | Recommended for point rendering. The receiver uses the RGB components when `dcFromColor0` is true. |
| `KHR_gaussian_splatting:ROTATION` | `VEC4` | Required quaternion in x, y, z, w order. |
| `KHR_gaussian_splatting:SCALE` | `VEC3` | Required scale along the three local axes. |
| `KHR_gaussian_splatting:OPACITY` | `SCALAR` | Required opacity in the range [0, 1]. |
| `KHR_gaussian_splatting:SH_DEGREE_0_COEF_0` | `VEC3` | Explicit degree-0 coefficients when `dcFromColor0` is false. |
| `KHR_gaussian_splatting:SH_DEGREE_l_COEF_n` for degrees 1 to 3 | `VEC3` | Used only for `khrPacked` up to `maxDegree`. Degree `l` has `2l + 1` coefficient vectors with indices from 0 to `2l`. |

**Compatibility with the ellipse kernel.** Table G.24 describes logarithmic scale values.
The ratified `KHR_gaussian_splatting` ellipse kernel uses nonnegative linear scale values and requires explicit degree-0 coefficients.
Reconstructing color from `COLOR_0` alone does not satisfy that attribute requirement.

### Schema organization

The seven schemas in this directory follow the object hierarchy in Tables G.25 and G.26.
The optional ordering is signaled by `shEncoding.progressive.stages` for any of the three layouts.
The [electronic insert referenced by A.20](https://standards.iso.org/iso-iec/23090/-14/ed-2/en/amd/1/schemas/MPEG_gaussian_splatting_transport.schema.json) places `progressive` at the extension root. The schemas here reject that placement.
The schemas allow only the properties listed for each object, including `extensions` and `extras`.

## glTF Schema Updates

The extension contains the required `shEncoding` object and the optional `stitching` object. The `shEncoding` object specifies the coefficient layout, the source of the degree-0 (DC) term and, optionally, the order in which the receiver retrieves accessors.

**`MPEG_gaussian_splatting_transport` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**shEncoding**|[`MPEG_gaussian_splatting_transport.shEncoding`](#reference-mpeg_gaussian_splatting_transport-shencoding)|Signals how SH coefficients are encoded for this splat primitive.| &#10003; Yes|
|**stitching**|[`MPEG_gaussian_splatting_transport.stitching`](#reference-mpeg_gaussian_splatting_transport-stitching)|Parameters to attach Gaussian splats to a 3D triangular mesh primitive.|No|
|**extensions**|`object`|JSON object with extension-specific objects.|No|
|**extras**|`any`|Application-specific data.|No|

Additional properties are not allowed.

* **JSON schema**: [MPEG_gaussian_splatting_transport.schema.json](./schema/MPEG_gaussian_splatting_transport.schema.json)

### MPEG_gaussian_splatting_transport.shEncoding

Signals how SH coefficients are encoded for this splat primitive. The object provides the receiver with the information needed to locate, decode, and reconstruct SH data regardless of the chosen layout.

* **Type**: [`MPEG_gaussian_splatting_transport.shEncoding`](#reference-mpeg_gaussian_splatting_transport-shencoding)
* **Required**: &#10003; Yes

### MPEG_gaussian_splatting_transport.stitching

Parameters to attach Gaussian splats to a 3D triangular mesh primitive. The receiver determines the attachment point from the vertex index or from the face index and barycentric weights.

* **Type**: [`MPEG_gaussian_splatting_transport.stitching`](#reference-mpeg_gaussian_splatting_transport-stitching)
* **Required**: No

### MPEG_gaussian_splatting_transport.extensions

JSON object with extension-specific objects.

* **Type**: `object`
* **Required**: No
* **Type of each property**: Extension

### MPEG_gaussian_splatting_transport.extras

Application-specific data.

* **Type**: `any`
* **Required**: No


---------------------------------------
<a name="reference-mpeg_gaussian_splatting_transport-shencoding"></a>
## MPEG_gaussian_splatting_transport.shEncoding

Signals how SH coefficients are encoded for this splat primitive.

Three SH encoding modes are supported:

* **khrPacked**: SH coefficients are stored directly using the `KHR_gaussian_splatting:SH_DEGREE_l_COEF_n` VEC3 attributes.
* **mpegProgressive**: SH coefficients are stored in SCALAR accessors organized by degree groups. The DC term is not stored in these accessors.
* **mpegPerChannel**: SH coefficients are stored in SCALAR accessors organized by color channel. The DC term is not stored in these accessors.

In both MPEG layouts, the DC (degree 0) term is not stored in the MPEG coefficient accessors. When `dcFromColor0` is true, the receiver shall reconstruct degree 0 from `COLOR_0.rgb` using rules consistent with the declared `KHR_gaussian_splatting` `colorSpace`. When `dcFromColor0` is false, degree 0 is carried explicitly using `KHR_gaussian_splatting:SH_DEGREE_0_COEF_0`.

**`MPEG_gaussian_splatting_transport.shEncoding` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**layout**|`string`|Indicates the encoding mode of the SH coefficients.| &#10003; Yes|
|**maxDegree**|`integer`|Maximum SH degree available to the receiver.| &#10003; Yes|
|**dcFromColor0**|`boolean`|If true, receivers reconstruct the degree-0 (DC) term from `COLOR_0.rgb`.| &#10003; Yes|
|**mpegProgressive**|[`MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive`](#reference-mpeg_gaussian_splatting_transport-shencoding-mpegprogressive)|Degree-group SH coefficient accessors.|For `layout` = `mpegProgressive`|
|**mpegPerChannel**|[`MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel`](#reference-mpeg_gaussian_splatting_transport-shencoding-mpegperchannel)|Per-channel SH coefficient accessors.|For `layout` = `mpegPerChannel`|
|**progressive**|[`MPEG_gaussian_splatting_transport.shEncoding.progressive`](#reference-mpeg_gaussian_splatting_transport-shencoding-progressive)|Progressive ordering of accessors for incremental download.|No|
|**extensions**|`object`|JSON object with extension-specific objects.|No|
|**extras**|`any`|Application-specific data.|No|

Additional properties are not allowed.

* **JSON schema**: [MPEG_gaussian_splatting_transport.shEncoding.schema.json](./schema/MPEG_gaussian_splatting_transport.shEncoding.schema.json)

### MPEG_gaussian_splatting_transport.shEncoding.layout

The `mpegProgressive` and `mpegPerChannel` layouts each require the object of the same name and exclude the other object. The `khrPacked` layout uses primitive attributes and excludes both objects. The optional `progressive` ordering is independent of this choice.

* **Type**: `string`
* **Required**: &#10003; Yes
* **Allowed values**:
    * `"khrPacked"`
    * `"mpegProgressive"`
    * `"mpegPerChannel"`

### MPEG_gaussian_splatting_transport.shEncoding.maxDegree

Maximum SH degree available to the receiver. The schema allows 0 through 3 for `khrPacked` and 1 through 3 for the two MPEG layouts.
For `mpegProgressive`, the schema implements the conditional presence of `second` in Table G.26 by requiring it for `maxDegree` equal to 2 or 3.
The `third` accessor is optional. When present, it requires `second`.

* **Type**: `integer`
* **Required**: &#10003; Yes
* **Minimum**: `0` for `khrPacked`, `1` otherwise
* **Maximum**: `3`

### MPEG_gaussian_splatting_transport.shEncoding.dcFromColor0

When `dcFromColor0` is true, G.5.3 specifies reconstruction of the degree-0 (DC) coefficients from `COLOR_0.rgb` using the declared `colorSpace`. When false, the coefficients are carried in `KHR_gaussian_splatting:SH_DEGREE_0_COEF_0`. The example below uses explicit coefficients.

* **Type**: `boolean`
* **Required**: &#10003; Yes

### MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive

Degree-group SH coefficient accessors. Required when `layout` is `"mpegProgressive"`.

* **Type**: [`MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive`](#reference-mpeg_gaussian_splatting_transport-shencoding-mpegprogressive)
* **Required**: For `layout` = `mpegProgressive`

### MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel

Per-channel SH coefficient accessors. Required when `layout` is `"mpegPerChannel"`.

* **Type**: [`MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel`](#reference-mpeg_gaussian_splatting_transport-shencoding-mpegperchannel)
* **Required**: For `layout` = `mpegPerChannel`

### MPEG_gaussian_splatting_transport.shEncoding.progressive

Progressive ordering of accessors for incremental download. Stages are ordered from lower to higher fidelity. A receiver may initially fetch only the first stage and render using whatever attributes are available. As additional stages become available, the receiver progressively refines the rendering without re-decoding previously available data.

* **Type**: [`MPEG_gaussian_splatting_transport.shEncoding.progressive`](#reference-mpeg_gaussian_splatting_transport-shencoding-progressive)
* **Required**: No

### MPEG_gaussian_splatting_transport.shEncoding.extensions

JSON object with extension-specific objects.

* **Type**: `object`
* **Required**: No
* **Type of each property**: Extension

### MPEG_gaussian_splatting_transport.shEncoding.extras

Application-specific data.

* **Type**: `any`
* **Required**: No


---------------------------------------
<a name="reference-mpeg_gaussian_splatting_transport-shencoding-mpegprogressive"></a>
## MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive

SH coefficients stored as degree-group SCALAR accessors. The DC term is excluded. Each accessor stores interleaved RGB triplets for all coefficients of a given degree. Per splat, `first` contains 9 values (3 RGB triplets for degree 1), `second` contains 15 values (5 RGB triplets for degree 2), and `third` contains 21 values (7 RGB triplets for degree 3).

**`MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**first**|`integer`|Accessor index for degree 1 coefficients (9 scalar values per splat).| &#10003; Yes|
|**second**|`integer`|Accessor index for degree 2 coefficients (15 scalar values per splat).|For `maxDegree` of 2 or 3, or when `third` is present|
|**third**|`integer`|Accessor index for degree 3 coefficients (21 scalar values per splat). Requires `second`.|No|
|**extensions**|`object`|JSON object with extension-specific objects.|No|
|**extras**|`any`|Application-specific data.|No|

Additional properties are not allowed.

* **JSON schema**: [MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive.schema.json](./schema/MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive.schema.json)

### MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive.first

The index of the accessor that contains degree 1 coefficients as 3 RGB triplets (coef 0..2), giving 9 scalar values per splat. The DC term is excluded.

* **Type**: `integer`
* **Required**: &#10003; Yes
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive.second

The index of the accessor that contains degree 2 coefficients as 5 RGB triplets (coef 0..4), giving 15 scalar values per splat. The DC term is excluded.

* **Type**: `integer`
* **Required**: For `maxDegree` of 2 or 3, or when `third` is present
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive.third

The index of the accessor that contains degree 3 coefficients as 7 RGB triplets (coef 0..6), giving 21 scalar values per splat. The DC term is excluded.

* **Type**: `integer`
* **Required**: No
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive.extensions

JSON object with extension-specific objects.

* **Type**: `object`
* **Required**: No
* **Type of each property**: Extension

### MPEG_gaussian_splatting_transport.shEncoding.mpegProgressive.extras

Application-specific data.

* **Type**: `any`
* **Required**: No


---------------------------------------
<a name="reference-mpeg_gaussian_splatting_transport-shencoding-mpegperchannel"></a>
## MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel

SH coefficients stored as per-channel SCALAR accessors. The DC term is excluded. Each channel accessor contains 15 values per splat for degrees 1 to 3, in order: degree 1 (3 values), degree 2 (5 values), degree 3 (7 values).

**`MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**r**|`integer`|Accessor index for red channel coefficients (15 scalar values per splat).| &#10003; Yes|
|**g**|`integer`|Accessor index for green channel coefficients (15 scalar values per splat).| &#10003; Yes|
|**b**|`integer`|Accessor index for blue channel coefficients (15 scalar values per splat).| &#10003; Yes|
|**extensions**|`object`|JSON object with extension-specific objects.|No|
|**extras**|`any`|Application-specific data.|No|

Additional properties are not allowed.

* **JSON schema**: [MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel.schema.json](./schema/MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel.schema.json)

### MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel.r

The index of the accessor that contains red channel coefficients (15 scalar values per splat) for degrees 1 to 3, in order: degree 1 (3), degree 2 (5), degree 3 (7). The DC term is excluded.

* **Type**: `integer`
* **Required**: &#10003; Yes
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel.g

The index of the accessor that contains green channel coefficients (15 scalar values per splat) for degrees 1 to 3, in order: degree 1 (3), degree 2 (5), degree 3 (7). The DC term is excluded.

* **Type**: `integer`
* **Required**: &#10003; Yes
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel.b

The index of the accessor that contains blue channel coefficients (15 scalar values per splat) for degrees 1 to 3, in order: degree 1 (3), degree 2 (5), degree 3 (7). The DC term is excluded.

* **Type**: `integer`
* **Required**: &#10003; Yes
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel.extensions

JSON object with extension-specific objects.

* **Type**: `object`
* **Required**: No
* **Type of each property**: Extension

### MPEG_gaussian_splatting_transport.shEncoding.mpegPerChannel.extras

Application-specific data.

* **Type**: `any`
* **Required**: No


---------------------------------------
<a name="reference-mpeg_gaussian_splatting_transport-shencoding-progressive"></a>
## MPEG_gaussian_splatting_transport.shEncoding.progressive

Progressive ordering of accessors for incremental download. To avoid partial states, a stage should correspond to complete attributes or complete SH degrees.

**`MPEG_gaussian_splatting_transport.shEncoding.progressive` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**stages**|[`MPEG_gaussian_splatting_transport.shEncoding.progressive.stage`](#reference-mpeg_gaussian_splatting_transport-shencoding-progressive-stage) `[1-*]`|Array of progressive stages ordered from lower to higher fidelity.| &#10003; Yes|
|**extensions**|`object`|JSON object with extension-specific objects.|No|
|**extras**|`any`|Application-specific data.|No|

Additional properties are not allowed.

* **JSON schema**: [MPEG_gaussian_splatting_transport.shEncoding.progressive.schema.json](./schema/MPEG_gaussian_splatting_transport.shEncoding.progressive.schema.json)

### MPEG_gaussian_splatting_transport.shEncoding.progressive.stages

Array of progressive stages ordered from lower to higher fidelity. A receiver may initially fetch only the first stage and begin rendering. As additional stages become available, the receiver progressively refines the rendering without re-decoding previously available data.

* **Type**: [`MPEG_gaussian_splatting_transport.shEncoding.progressive.stage`](#reference-mpeg_gaussian_splatting_transport-shencoding-progressive-stage) `[1-*]`
* **Required**: &#10003; Yes

### MPEG_gaussian_splatting_transport.shEncoding.progressive.extensions

JSON object with extension-specific objects.

* **Type**: `object`
* **Required**: No
* **Type of each property**: Extension

### MPEG_gaussian_splatting_transport.shEncoding.progressive.extras

Application-specific data.

* **Type**: `any`
* **Required**: No


---------------------------------------
<a name="reference-mpeg_gaussian_splatting_transport-shencoding-progressive-stage"></a>
## MPEG_gaussian_splatting_transport.shEncoding.progressive.stage

A progressive stage listing accessors that should be fetched together.

**`MPEG_gaussian_splatting_transport.shEncoding.progressive.stage` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**accessors**|`integer` `[1-*]`|Array of distinct accessor indices to fetch for this stage.| &#10003; Yes|
|**extensions**|`object`|JSON object with extension-specific objects.|No|
|**extras**|`any`|Application-specific data.|No|

Additional properties are not allowed.

* **JSON schema**: [MPEG_gaussian_splatting_transport.shEncoding.progressive.stage.schema.json](./schema/MPEG_gaussian_splatting_transport.shEncoding.progressive.stage.schema.json)

### MPEG_gaussian_splatting_transport.shEncoding.progressive.stage.accessors

Array of distinct accessor indices to fetch for this stage. An accessor is timed if and only if it carries `MPEG_accessor_timed`. Static and timed accessors may be mixed within the same stage.

* **Type**: `integer` `[1-*]`
    * Each index is nonnegative and occurs at most once within the stage.
* **Required**: &#10003; Yes

### MPEG_gaussian_splatting_transport.shEncoding.progressive.stage.extensions

JSON object with extension-specific objects.

* **Type**: `object`
* **Required**: No
* **Type of each property**: Extension

### MPEG_gaussian_splatting_transport.shEncoding.progressive.stage.extras

Application-specific data.

* **Type**: `any`
* **Required**: No


---------------------------------------
<a name="reference-mpeg_gaussian_splatting_transport-stitching"></a>
## MPEG_gaussian_splatting_transport.stitching

Parameters to attach Gaussian splats to a 3D triangular mesh primitive. This enables hybrid representations where splats are anchored to an underlying mesh geometry. The stitching mechanism is compatible with all SH encoding modes.

The sender identifies the target by `mesh`, `primitive`, or both. The schema requires at least one of these properties and exactly one attachment mode. The receiver needs the referenced mesh to check the primitive index and the number of primitives.

The following two attachment modes are mutually exclusive.

* **Vertex-based**: When `vertices` is present, each Gaussian splat is located at a vertex of the referenced mesh. The `faces` and `weights` properties shall not be present.
* **Face-based**: When `faces` is present, each Gaussian splat is located on a triangular face of the referenced mesh. The `weights` property is mandatory and `vertices` shall not be present.

**`MPEG_gaussian_splatting_transport.stitching` Properties**

|   |Type|Description|Required|
|---|---|---|---|
|**mesh**|`integer`|Index of the mesh in the glTF `meshes` array to which the Gaussian splats are stitched.|If `primitive` is absent|
|**primitive**|`integer`|Index of the mesh primitive to which the Gaussian splats are stitched.|If `mesh` is absent|
|**vertices**|`integer`|Accessor index containing vertex indices defining splat locations on mesh vertices.|For vertex attachment|
|**faces**|`integer`|Accessor index containing face indices defining splat locations on triangular faces.|For face attachment|
|**weights**|`integer`|Accessor index containing barycentric weight triplets (VEC3).|If `faces` is present|
|**distances**|`integer`|Accessor index containing scalar distance values along the vertex or face normal.|No|
|**displacement**|`integer`|Accessor index containing 3D displacement vectors (VEC3) from the mesh surface.|No|
|**extensions**|`object`|JSON object with extension-specific objects.|No|
|**extras**|`any`|Application-specific data.|No|

Additional properties are not allowed.

* **JSON schema**: [MPEG_gaussian_splatting_transport.stitching.schema.json](./schema/MPEG_gaussian_splatting_transport.stitching.schema.json)

### MPEG_gaussian_splatting_transport.stitching.mesh

Index of the mesh in the glTF `meshes` array to which the Gaussian splats are stitched. If `mesh` is present and `primitive` is not present, the referenced mesh shall have a single primitive, and that primitive is used as the stitching target. If both `mesh` and `primitive` are present, the splats are attached to `meshes[mesh].primitives[primitive]`.

* **Type**: `integer`
* **Required**: If `primitive` is absent
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.stitching.primitive

Index of the mesh primitive to which the Gaussian splats are stitched. If `mesh` is not present, `primitive` references a primitive within the same mesh object that contains the `KHR_gaussian_splatting` extension. If `mesh` is present, `primitive` references a primitive of the referenced mesh.

* **Type**: `integer`
* **Required**: If `mesh` is absent
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.stitching.vertices

Accessor index containing vertex indices that define the location of each Gaussian splat on a mesh vertex. When present, `faces` and `weights` shall not be present.

* **Type**: `integer`
* **Required**: For vertex attachment
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.stitching.faces

Accessor index containing face indices that define the location of each Gaussian splat on a triangular face. When present, `vertices` shall not be present and `weights` is mandatory.

* **Type**: `integer`
* **Required**: For face attachment
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.stitching.weights

Accessor index containing barycentric weight triplets (VEC3) that define the position of each Gaussian splat within a triangular face. Required when `faces` is present.

* **Type**: `integer`
* **Required**: If `faces` is present
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.stitching.distances

Accessor index containing scalar distance values. Each value represents the distance from the mesh surface along the normal of the referenced vertex or face.

* **Type**: `integer`
* **Required**: No
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.stitching.displacement

Accessor index containing displacement vectors (VEC3). Each vector represents the 3D displacement from the mesh surface for a Gaussian splat.

* **Type**: `integer`
* **Required**: No
* **Minimum**: ` >= 0`

### MPEG_gaussian_splatting_transport.stitching.extensions

JSON object with extension-specific objects.

* **Type**: `object`
* **Required**: No
* **Type of each property**: Extension

### MPEG_gaussian_splatting_transport.stitching.extras

Application-specific data.

* **Type**: `any`
* **Required**: No


## Example

The following glTF fragment shows the transport of three SH degrees in separate accessors. The asset requires both extensions for the intended presentation.
All accessors in this example are static. The fragment omits the accessor definitions, the buffers and the target mesh at index 1.
The receiver is assumed to have the target mesh and the stitching data in accessors 9, 10 and 11 before rendering the first stage.

```json
{
  "asset": {
    "version": "2.0"
  },
  "extensionsUsed": [
    "KHR_gaussian_splatting",
    "MPEG_gaussian_splatting_transport"
  ],
  "extensionsRequired": [
    "KHR_gaussian_splatting",
    "MPEG_gaussian_splatting_transport"
  ],
  "meshes": [
    {
      "primitives": [
        {
          "attributes": {
            "POSITION": 0,
            "COLOR_0": 1,
            "KHR_gaussian_splatting:ROTATION": 2,
            "KHR_gaussian_splatting:SCALE": 3,
            "KHR_gaussian_splatting:OPACITY": 4,
            "KHR_gaussian_splatting:SH_DEGREE_0_COEF_0": 5
          },
          "mode": 0,
          "extensions": {
            "KHR_gaussian_splatting": {
              "kernel": "ellipse",
              "colorSpace": "srgb_rec709_display",
              "sortingMethod": "cameraDistance",
              "projection": "perspective",
              "extensions": {
                "MPEG_gaussian_splatting_transport": {
                  "shEncoding": {
                    "layout": "mpegProgressive",
                    "maxDegree": 3,
                    "dcFromColor0": false,
                    "mpegProgressive": {
                      "first": 6,
                      "second": 7,
                      "third": 8
                    },
                    "progressive": {
                      "stages": [
                        { "accessors": [0, 1, 2, 3, 4, 5] },
                        { "accessors": [6] },
                        { "accessors": [7] },
                        { "accessors": [8] }
                      ]
                    }
                  },
                  "stitching": {
                    "mesh": 1,
                    "primitive": 0,
                    "faces": 9,
                    "weights": 10,
                    "distances": 11
                  }
                }
              }
            }
          }
        }
      ]
    }
  ]
}
```

**SH coefficients.** Accessor 5 carries the degree-0 coefficients. Accessors 6, 7 and 8 carry 9, 15 and 21 scalar values per splat, respectively. Each group of three values gives the red, green and blue components of one coefficient.

**Progressive download.** The first stage provides accessors 0 through 5. Each subsequent stage adds one complete SH degree. The receiver may refine the presentation as the coefficients become available.

**Stitching.** Accessor 9 identifies the face of `meshes[1].primitives[0]`. Accessor 10 provides the barycentric weights of the three vertices. Accessor 11 gives the displacement along the face normal.

## Known Implementations

No implementation is listed for this extension. The [ISO/IEC 23090-24 catalogue](https://standards.iso.org/iso-iec/23090/-24/) provides reference software and conformance assets for scene description.

## Resources

* [ISO/IEC 23090-14:2025](https://www.iso.org/standard/90191.html), clauses 5.2.2 and 5.2.3
* [ISO/IEC 23090-14:2025/Amd 1](https://www.iso.org/standard/90213.html), WG 3 N1800, G.5 and A.20
* [KHR_gaussian_splatting](https://github.com/KhronosGroup/glTF/blob/5fee79829eb718a9a62c5913de82ef0b02f81f05/extensions/2.0/Khronos/KHR_gaussian_splatting/README.md), ellipse kernel and extension rules
* [3D Gaussian Splatting for Real-Time Radiance Field Rendering](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/)
* [MPEGGroup/Scene-Description issue 33](https://github.com/MPEGGroup/Scene-Description/issues/33)

## License

Copyright ISO/IEC 2022

The use of the "MPEG scene description extensions" is subject to the license as accessible here: https://standards.iso.org/ and is subject to the IPR policy as accessible here: https://www.iso.org/iso-standards-and-patents.html.
