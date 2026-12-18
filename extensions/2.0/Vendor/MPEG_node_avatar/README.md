# MPEG_node_avatar

## Contributors

* ISO/IEC SC29 WG3 (MPEG Systems) - Scene Description Breakout Group
* Contacts
  * Thomas Stockhammer (MPEG-I Scene Description BoG Chair, tsto@qti.qualcomm.com)

## Status

Specified in [ISO/IEC 23090-14:2025](https://www.iso.org/standard/90191.html), clause 8.3, Tables 53 and 54.

## Dependencies

This extension uses glTF 2.0. It does not require another glTF extension.
An asset that uses `MPEG_node_avatar` lists it in [`extensionsUsed`](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#specifying-extensions).

## Overview

An application reconstructs and animates an avatar using the components of the avatar representation.
The presentation engine renders the resulting mesh. The `MPEG_node_avatar` extension identifies the representation scheme and associates parts of the avatar with child nodes in the scene.

For example, a scene author may associate an interaction with the node that represents the right hand.
The application can use the same interaction when it changes the avatar representation, provided it maps the right hand to the same node.

The following figure depicts the reconstruction and rendering of an avatar.

<figure>
<img src="./figures/pipeline.png" width="1000" alt="Avatar reconstruction, animation and rendering pipeline"/>
<figcaption><em>Avatar media pipeline.</em></figcaption>
</figure>

## Semantics

The `MPEG_node_avatar` extension is attached to a glTF node. The application uses `type` to select the avatar reconstruction method.
The following table shows the properties of the extension.

| Property | Type | Required | Description |
|---|---|---|---|
| `type` | string | Yes | Uniform Resource Name (URN) identifying the avatar representation scheme. The scheme defines the format of the components used to reconstruct and animate the avatar. |
| `mappings` | array of mapping objects | Yes | Associates child nodes with avatar paths. The path of a mapped parent node shall be a prefix of the path of each of its mapped child nodes. |

The following table shows the properties of each mapping object.

| Property | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | [Path](#avatar-path-definition) of the avatar segment. |
| `node` | integer | Yes | Index in the glTF `nodes` array of the child node corresponding to that segment. |

## MPEG reference avatar

The [MPEG reference avatar](https://standards.iso.org/iso-iec/23090/-14/ed-2/en/referenceAvatar/) described in Annex H of ISO/IEC 23090-14:2025 is identified by `urn:mpeg:sd:2023:avatar`.
The application specifies `type` even when it uses the MPEG reference avatar.

## Avatar path definition

An avatar path identifies a segment by concatenating the names of the parts from the root to that segment, using `/` as the separator.
For example, clause 8.3.4 identifies the right hand by `/full_body/upper_body/arm_right/hand_right`.

The following example depicts the hierarchy of a humanoid avatar. The labels illustrate the path components. The hierarchy itself is not part of the extension object.

```
"full_body": {
    "upper_body":{
        "head":{
            "face":{
                "mouth",
                "lower_jaw",
                "upper_jaw",
                "eye_right",
                "eye_left"
            },
            "neck",
            "ear_right",
            "ear_left",
            "back"
        },
        "thorax":{
            "chest_front",
            "chest_back",
            "shoulder_front_right",
            "shoulder_front_left",
            "shoulder_back_right",
            "shoulder_back_left"
        },
        "arm_right":{
            "upper_arm_right",
            "lower_arm_right",
            "hand_right":{
                "thumb_proximal_right":{
                    "thumb_intermediate_right":{
                        "thumb_distal_right"
                    }
                },
                "index_proximal_right":{
                    "index_intermediate_right":{
                        "index_distal_right":{
                            "index_top_right"
                        }
                    }
                },
                "middle_proximal_right":{
                    "middle_intermediate_right":{
                        "middle_distal_right":{
                            "middle_top_right"
                        }
                    }
                },
                "ring_proximal_right":{
                    "ring_intermediate_right":{
                        "ring_distal_right":{
                            "ring_top_right"
                        }
                    }
                },
                "little_proximal_right":{
                    "little_intermediate_right":{
                        "little_distal_right":{
                            "little_top_right"
                        }
                    }
                }
            }
        },
        "arm_left":{
            "upper_arm_left",
            "lower_arm_left",
            "hand_left":{
                "thumb_proximal_left":{
                    "thumb_intermediate_left":{
                        "thumb_distal_left"
                    }
                },
                "index_proximal_left":{
                    "index_intermediate_left":{
                        "index_distal_left":{
                            "index_top_left"
                        }
                    }
                },
                "middle_proximal_left":{
                    "middle_intermediate_left":{
                        "middle_distal_left":{
                            "middle_top_left"
                        }
                    }
                },
                "ring_proximal_left":{
                    "ring_intermediate_left":{
                        "ring_distal_left":{
                            "ring_top_left"
                        }
                    }
                },
                "little_proximal_left":{
                    "little_intermediate_left":{
                        "little_distal_left":{
                            "little_top_left"
                        }
                    }
                }
            }
        }
    },
    "lower_body":{
        "pelvis":{
            "pelvis_front":{
                "pelvis_front_right",
                "pelvis_front_left"
            },
            "pelvis_back":{
                "pelvis_back_right",
                "pelvis_back_left"
            }
        },
        "leg_right":{
            "upper_leg_right",
            "lower_leg_right",
            "foot_right":{
                "toes_right"
            }
        },
        "leg_left":{
            "upper_leg_left",
            "lower_leg_left",
            "foot_left":{
                "toes_left"
            }
        }
    }
}
```

## Processing model

The mesh elements referenced by the avatar node are reconstructed from the avatar representation.
The following fragment of `nodes[0]` associates the right hand with node 1. The scene can refer to node 1 when defining an interaction with the hand.

```json
{
  "children": [1],
  "extensions": {
    "MPEG_node_avatar": {
      "type": "urn:mpeg:sd:2023:avatar",
      "mappings": [
        { "path": "/full_body/upper_body/arm_right/hand_right", "node": 1 }
      ]
    }
  }
}
```

## Schema

* [Avatar node extension](./schema/MPEG_node_avatar.schema.json)
* [Mapping object](./schema/MPEG_node_avatar.mapping.schema.json)

The schemas check the presence and types of the properties. Checking that the referenced node is a child of the avatar node and that the paths follow the hierarchy requires the scene description.

## Known Implementations

* [ISO/IEC 23090-24:2025/Amd 1:2026](https://www.iso.org/standard/87584.html) includes reference software for avatar integration. The [reference software archive](https://standards.iso.org/iso-iec/23090/-24/ed-1/en/amd/1/) contains the implementation in `pympegsd`.

The example above follows Tables 53 and 54 and the path example in clause 8.3.4.
The implementation in `reference-v3.0.zip` also checks for `isAvatar` and uses paths without the initial `/` for the reference avatar.
For the little fingers, the published example and this implementation use the prefix `litttle_`. The hierarchy above retains the spelling `little_` used in this repository.

## Resources

* [ISO/IEC 23090-14:2025](https://www.iso.org/standard/90191.html), clause 8.3 and Annex H
* [Electronic insert for MPEG_node_avatar](https://standards.iso.org/iso-iec/23090/-14/ed-2/en/MPEG_node_avatar/)
* [MPEGGroup/Scene-Description issue 34](https://github.com/MPEGGroup/Scene-Description/issues/34)

## License

Copyright ISO/IEC 2022

The use of the "MPEG scene description extensions" is subject to the license as accessible here: https://standards.iso.org/ and is subject to the IPR policy as accessible here: https://www.iso.org/iso-standards-and-patents.html.
