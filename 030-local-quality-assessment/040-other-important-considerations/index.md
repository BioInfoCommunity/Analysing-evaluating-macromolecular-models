---
layout: default
title: 'Other important considerations'
---

# Other important considerations

While global and local quality metrics, along with visual inspection of experimental data, provide a strong foundation for assessing a macromolecular structure, several other factors can significantly influence a model’s overall reliability, completeness, and relevance to your research. Understanding these considerations will help you make more informed decisions when selecting and interpreting structural data.

## Missing regions/ Structural coverage of the protein chain

When you look at a 3D structure in the PDB, you might notice that parts of the expected protein or nucleic acid sequence are not included in the atomic model. This means that the deposited structure model may not represent the entire molecule studied experimentally.

Be aware that a deposited structure model may not represent the entire molecule studied experimentally.

These missing regions occur for several reasons:

* The most common reason is that these parts of the molecule are disordered or highly flexible in the crystal (X-ray) or in the frozen sample (cryo-EM). This means they don’t adopt a single, fixed 3D conformation but are instead moving around significantly. Since experimental techniques like X-ray diffraction and cryo-EM capture an average picture over time and across many molecules, highly flexible regions often don’t produce clear, well-defined experimental data. It’s therefore not possible to experimentally determine or model the atomic positions for these parts. In the PDB, these missing segments are typically indicated in the entry’s details and sometimes visually represented as dashed lines in molecular viewers.
* Sometimes, even if a region isn’t completely disordered, the experimental data quality might be too low in that specific area to confidently build a model. Occasionally, researchers might intentionally omit parts of a chain if the data is ambiguous or if they are only focused on modelling a specific, well-ordered domain.

In contrast, structures derived from NMR typically do not have this “missing region” problem in the same way. Ensembles of NMR structures often include several different conformations for flexible regions, allowing you to choose one or use them all, providing insight into the molecule’s dynamic nature rather than simply omitting flexible parts.

<div class="molstar-viewer">
    <link rel="stylesheet" type="text/css" href="https://molstar.org/viewer/molstar.css" />
    <style>
      .container {
          display: flex;
          justify-content: space-around; /* Adjust as needed */
          flex-wrap: wrap; /* Allow items to wrap to the next line */
      }
      .item {
          flex: 1;
          margin: 5px; /* Adjust margin as needed */
          text-align: center; /* Center text within each item */
          display: flex;
          flex-direction: column;
          align-items: center; /* Center content horizontally */
      }
      .item .app {
            height: 500px;
            width: 500px;
            position: relative;
        }
      .item .text {
          text-align: center; /* Center the text */
          margin-top: 0px; /* Adjust margin as needed */
      }
      .item h5 {
          text-align: center;
          margin-block-start: 0.5em !important;;
          margin-block-end: 0.5em !important;;
      }
      .msp-plugin small {
        display: initial !important;
        color: inherit !important;
    }
  </style>
  <div class="container">
    <div class="item">
        <div id="app1" class="app"></div>
        <div id="text">
          <h5>Unliganded SIV Protease structure in an &#8220;open&#8221; conformation (PDB ID: <a href="https://www.ebi.ac.uk/pdbe/entry/pdb/1AZ5" target="_blank" rel="noreferrer noopener">1AZ5</a>)</h5>
          <p style="text-align: center; margin-top: 5px; margin-left:20px; margin-right:20px; font-size: 16px; color: #54585a;">
             This particular PDB entry is used here to illustrate missing regions in a structural model.
             In the PDB, such missing segments are indicated in the entry&#8217;s details and can sometimes be visualized as dashed lines in molecular viewers.</p>
        </div>
      </div>
    </div>
    <script type="text/javascript" src="https://molstar.org/viewer/molstar.js"></script>
    <script type="text/javascript">
        const state = //FROM HERE//
       {
  "timestamp": 1751633667331,
  "version": "4.18.0",
  "current": "Bc9BLt1d3HEqCGjwSz5KJg",
  "playback": {
    "isPlaying": false,
    "nextSnapshotDelayInMs": 1500
  },
  "entries": [
    {
      "timestamp": 1751633667330,
      "snapshot": {
        "id": "Bc9BLt1d3HEqCGjwSz5KJg",
        "data": {
          "tree": {
            "transforms": [
              {
                "parent": "-=root=-",
                "transformer": "build-in.root",
                "params": {},
                "ref": "-=root=-",
                "version": "Mjb2iHAqi3-QRtq_a4f9bw"
              },
              {
                "parent": "-=root=-",
                "transformer": "ms-plugin.download",
                "params": {
                  "url": {
                    "kind": "url",
                    "id": "9p-HxU8bkmFGVNz6QZVJMg",
                    "url": "https://www.ebi.ac.uk/pdbe/entry-files/download/1az5.bcif"
                  },
                  "label": "PDBe: 1az5 (updated cif)",
                  "isBinary": true
                },
                "state": {
                  "isGhost": true
                },
                "ref": "6qnlWKThI_VckQ_uJyz6yA",
                "version": "ii6imyf4PIBLxswpfGflyA"
              },
              {
                "parent": "6qnlWKThI_VckQ_uJyz6yA",
                "transformer": "ms-plugin.parse-cif",
                "params": {},
                "state": {
                  "isGhost": true
                },
                "ref": "5RENJBV4lcBzgTdwre1QBQ",
                "version": "OEwLYJizQfzZPh8GQNrMcA"
              },
              {
                "parent": "5RENJBV4lcBzgTdwre1QBQ",
                "transformer": "ms-plugin.trajectory-from-mmcif",
                "params": {},
                "ref": "0jkwxrGmkK1EYL-LpriUZQ",
                "version": "FkCvaJvkFXyyPlbt_px5Ug"
              },
              {
                "parent": "0jkwxrGmkK1EYL-LpriUZQ",
                "transformer": "ms-plugin.model-from-trajectory",
                "params": {
                  "modelIndex": 0
                },
                "ref": "cEn-nLDmkaTYdF-5LIAtdw",
                "version": "8D31d_T0BwDk_p_VjcxOrg"
              },
              {
                "parent": "cEn-nLDmkaTYdF-5LIAtdw",
                "transformer": "ms-plugin.custom-model-properties",
                "params": {
                  "autoAttach": [
                    "sifts_sequence_mapping"
                  ],
                  "properties": {
                    "asym_id_offset": {
                      "value": {
                        "auth": 0,
                        "label": 0
                      }
                    },
                    "index": {
                      "value": 0
                    },
                    "max_index": {
                      "value": 0
                    },
                    "sifts_sequence_mapping": {},
                    "pdbe_structure_quality_report": {
                      "serverUrl": "https://www.ebi.ac.uk/pdbe/api/validation/residuewise_outlier_summary/entry/"
                    },
                    "rcsb_validation_report": {
                      "source": {
                        "name": "server",
                        "params": {
                          "baseUrl": "https://files.rcsb.org/pub/pdb/validation_reports"
                        }
                      }
                    },
                    "mvs-is-mvs-model": {
                      "isMvs": false
                    },
                    "mvs-annotations": {
                      "annotations": []
                    }
                  }
                },
                "ref": "jmOY8bgThogYtF6noFkjqg",
                "version": "Nwtq0sT3fHjwoLyk1zGXuw"
              },
              {
                "parent": "jmOY8bgThogYtF6noFkjqg",
                "transformer": "ms-plugin.structure-from-model",
                "params": {
                  "type": {
                    "name": "assembly",
                    "params": {
                      "id": "1",
                      "dynamicBonds": false
                    }
                  }
                },
                "ref": "nKwUQrffIn220LzZMzZRtQ",
                "version": "7Eq06nf64Gch1M0Ye7_L6g"
              },
              {
                "parent": "nKwUQrffIn220LzZMzZRtQ",
                "transformer": "ms-plugin.custom-structure-properties",
                "params": {
                  "autoAttach": [],
                  "properties": {
                    "index": {
                      "value": 0
                    },
                    "max_index": {
                      "value": 0
                    },
                    "molstar_accessible_surface_area": {
                      "numberOfSpherePoints": 92,
                      "probeSize": 1.4,
                      "nonPolymer": false,
                      "traceOnly": false
                    },
                    "molstar_computed_interactions": {
                      "providers": {
                        "ionic": {
                          "name": "off",
                          "params": {}
                        },
                        "pi-stacking": {
                          "name": "on",
                          "params": {
                            "distanceMax": 5.5,
                            "offsetMax": 2,
                            "angleDevMax": 30
                          }
                        },
                        "cation-pi": {
                          "name": "on",
                          "params": {
                            "distanceMax": 6,
                            "offsetMax": 2
                          }
                        },
                        "halogen-bonds": {
                          "name": "on",
                          "params": {
                            "distanceMax": 4,
                            "angleMax": 30
                          }
                        },
                        "hydrogen-bonds": {
                          "name": "on",
                          "params": {
                            "distanceMax": 3.5,
                            "backbone": true,
                            "accAngleDevMax": 45,
                            "ignoreHydrogens": false,
                            "donAngleDevMax": 45,
                            "accOutOfPlaneAngleMax": 90,
                            "donOutOfPlaneAngleMax": 45,
                            "water": false,
                            "sulfurDistanceMax": 4.1
                          }
                        },
                        "weak-hydrogen-bonds": {
                          "name": "off",
                          "params": {}
                        },
                        "hydrophobic": {
                          "name": "off",
                          "params": {}
                        },
                        "metal-coordination": {
                          "name": "on",
                          "params": {
                            "distanceMax": 3
                          }
                        }
                      },
                      "contacts": {
                        "lineOfSightDistFactor": 1
                      }
                    },
                    "molstar_computed_secondary_structure": {
                      "type": {
                        "name": "auto",
                        "params": {}
                      }
                    },
                    "molstar_computed_valence_model": {
                      "assignCharge": "auto",
                      "assignH": "auto"
                    },
                    "molstar_struct_symmetry": {
                      "serverType": "rcsb",
                      "serverUrl": "https://data.rcsb.org/graphql",
                      "symmetryIndex": 0
                    },
                    "anvil_computed_membrane_orientation": {
                      "numberOfSpherePoints": 175,
                      "stepSize": 1,
                      "minThickness": 20,
                      "maxThickness": 40,
                      "asaCutoff": 40,
                      "adjust": 14,
                      "tmdetDefinition": false
                    },
                    "mvs-custom-tooltips": {
                      "tooltips": []
                    },
                    "mvs-annotation-tooltips": {
                      "tooltips": []
                    }
                  }
                },
                "ref": "d6V3-6pZNddX0LDwP5T5PA",
                "version": "KtV5nRAmTOeTBxG_rC7pJA"
              },
              {
                "parent": "d6V3-6pZNddX0LDwP5T5PA",
                "transformer": "ms-plugin.structure-component",
                "params": {
                  "type": {
                    "name": "static",
                    "params": "polymer"
                  },
                  "nullIfEmpty": true,
                  "label": ""
                },
                "tags": [
                  "structure-component-static-polymer"
                ],
                "ref": "3NNzi5WjpytXjFBne4cUMw",
                "version": "OQ7GGeWQXjT0XTsasBhb7Q"
              },
              {
                "parent": "3NNzi5WjpytXjFBne4cUMw",
                "transformer": "ms-plugin.structure-representation-3d",
                "params": {
                  "type": {
                    "name": "cartoon",
                    "params": {
                      "alpha": 1,
                      "quality": "auto",
                      "material": {
                        "metalness": 0,
                        "roughness": 1,
                        "bumpiness": 0
                      },
                      "clip": {
                        "variant": "pixel",
                        "objects": []
                      },
                      "emissive": 0,
                      "density": 0.1,
                      "instanceGranularity": false,
                      "lod": [
                        0,
                        0,
                        0
                      ],
                      "cellSize": 200,
                      "batchSize": 2000,
                      "doubleSided": false,
                      "flipSided": false,
                      "flatShaded": false,
                      "ignoreLight": true,
                      "celShaded": false,
                      "xrayShaded": false,
                      "transparentBackfaces": "off",
                      "bumpFrequency": 2,
                      "bumpAmplitude": 1,
                      "unitKinds": [
                        "atomic",
                        "spheres"
                      ],
                      "includeParent": false,
                      "sizeFactor": 0.2,
                      "aspectRatio": 5,
                      "arrowFactor": 1.5,
                      "tubularHelices": false,
                      "roundCap": false,
                      "helixProfile": "elliptical",
                      "nucleicProfile": "square",
                      "detail": 0,
                      "linearSegments": 8,
                      "radialSegments": 16,
                      "thicknessFactor": 1,
                      "sizeAspectRatio": 1,
                      "solidInterior": true,
                      "colorMode": "default",
                      "tryUseImpostor": true,
                      "clipPrimitive": false,
                      "approximate": false,
                      "alphaThickness": 0,
                      "lodLevels": [],
                      "visuals": [
                        "polymer-trace",
                        "polymer-gap"
                      ]
                    }
                  },
                  "colorTheme": {
                    "name": "chain-id",
                    "params": {
                      "asymId": "auth",
                      "palette": {
                        "name": "colors",
                        "params": {
                          "list": {
                            "kind": "set",
                            "colors": [
                              1810039,
                              14245634,
                              7696563,
                              15149450,
                              6727198,
                              15117058,
                              10909213,
                              6710886,
                              14948892,
                              3636920,
                              5091146,
                              9981603,
                              16744192,
                              16777011,
                              10901032,
                              16220607,
                              10066329,
                              6734501,
                              16551266,
                              9281739,
                              15174339,
                              10934356,
                              16767279,
                              15058068,
                              11776947
                            ]
                          }
                        }
                      }
                    }
                  },
                  "sizeTheme": {
                    "name": "uniform",
                    "params": {
                      "value": 1
                    }
                  }
                },
                "tags": [
                  "polymer"
                ],
                "ref": "LJ-8YjmevqDqwMixa0y7_A",
                "version": "-kDd9r4sPOOV2w1wq0Bn9A"
              },
              {
                "parent": "LJ-8YjmevqDqwMixa0y7_A",
                "transformer": "ms-plugin.overpaint-structure-representation-3d-from-bundle",
                "params": {
                  "layers": [
                    {
                      "bundle": {
                        "hash": 1310819726,
                        "elements": [
                          {
                            "groupedUnits": [
                              [
                                0,
                                2
                              ]
                            ],
                            "set": [],
                            "ranges": [
                              0,
                              882
                            ]
                          }
                        ]
                      },
                      "color": 16024115,
                      "clear": false
                    }
                  ]
                },
                "tags": [
                  "overpaint-controls"
                ],
                "ref": "Hok9E7pxN0hwfk1C4EqhnA",
                "version": "22KyhHg5wfCrr58J-Rf9sg"
              },
              {
                "parent": "d6V3-6pZNddX0LDwP5T5PA",
                "transformer": "ms-plugin.structure-component",
                "params": {
                  "type": {
                    "name": "static",
                    "params": "water"
                  },
                  "nullIfEmpty": true,
                  "label": ""
                },
                "state": {
                  "isHidden": true
                },
                "tags": [
                  "structure-component-static-water"
                ],
                "ref": "E-cN6uRLLp_0vawogC4zyA",
                "version": "GxiuDY0cvwscpvIls7oXVw"
              },
              {
                "parent": "E-cN6uRLLp_0vawogC4zyA",
                "transformer": "ms-plugin.structure-representation-3d",
                "params": {
                  "type": {
                    "name": "ball-and-stick",
                    "params": {
                      "alpha": 0.6,
                      "quality": "auto",
                      "material": {
                        "metalness": 0,
                        "roughness": 1,
                        "bumpiness": 0
                      },
                      "clip": {
                        "variant": "pixel",
                        "objects": []
                      },
                      "emissive": 0,
                      "density": 0.1,
                      "instanceGranularity": false,
                      "lod": [
                        0,
                        0,
                        0
                      ],
                      "cellSize": 200,
                      "batchSize": 2000,
                      "doubleSided": false,
                      "flipSided": false,
                      "flatShaded": false,
                      "ignoreLight": true,
                      "celShaded": false,
                      "xrayShaded": false,
                      "transparentBackfaces": "off",
                      "bumpFrequency": 0,
                      "bumpAmplitude": 1,
                      "unitKinds": [
                        "atomic"
                      ],
                      "includeParent": false,
                      "sizeFactor": 0.15,
                      "solidInterior": true,
                      "clipPrimitive": false,
                      "approximate": false,
                      "alphaThickness": 0,
                      "lodLevels": [],
                      "detail": 0,
                      "ignoreHydrogens": false,
                      "ignoreHydrogensVariant": "all",
                      "traceOnly": false,
                      "tryUseImpostor": true,
                      "stride": 1,
                      "sizeAspectRatio": 0.6666666666666666,
                      "colorMode": "default",
                      "linkScale": 0.45,
                      "linkSpacing": 1,
                      "linkCap": false,
                      "aromaticScale": 0.3,
                      "aromaticSpacing": 1.5,
                      "aromaticDashCount": 2,
                      "dashCount": 4,
                      "dashScale": 0.8,
                      "dashCap": true,
                      "stubCap": true,
                      "radialSegments": 16,
                      "includeTypes": [
                        "covalent",
                        "metal-coordination",
                        "hydrogen-bond",
                        "disulfide",
                        "aromatic",
                        "computed"
                      ],
                      "excludeTypes": [],
                      "aromaticBonds": true,
                      "multipleBonds": "symmetric",
                      "adjustCylinderLength": false,
                      "visuals": [
                        "element-sphere",
                        "intra-bond",
                        "inter-bond"
                      ]
                    }
                  },
                  "colorTheme": {
                    "name": "element-symbol",
                    "params": {
                      "carbonColor": {
                        "name": "element-symbol",
                        "params": {}
                      },
                      "saturation": 0,
                      "lightness": 0.2,
                      "colors": {
                        "name": "default",
                        "params": {}
                      }
                    }
                  },
                  "sizeTheme": {
                    "name": "physical",
                    "params": {
                      "scale": 1
                    }
                  }
                },
                "state": {
                  "isHidden": true
                },
                "tags": [
                  "water"
                ],
                "ref": "cgnB56ghWEuJSN7TbfNKOg",
                "version": "fIPh1sl-TnINY9TFDG0X1g"
              },
              {
                "parent": "cgnB56ghWEuJSN7TbfNKOg",
                "transformer": "ms-plugin.overpaint-structure-representation-3d-from-bundle",
                "params": {
                  "layers": [
                    {
                      "bundle": {
                        "hash": 1310819726,
                        "elements": [
                          {
                            "groupedUnits": [
                              [
                                1,
                                3
                              ]
                            ],
                            "set": [],
                            "ranges": [
                              0,
                              56
                            ]
                          }
                        ]
                      },
                      "color": 16024115,
                      "clear": false
                    }
                  ]
                },
                "tags": [
                  "overpaint-controls"
                ],
                "ref": "IXONrJhu6K-ZQ-yWwgzDOQ",
                "version": "y7kmvKjk5NHsTkTEYat-Ig"
              },
              {
                "parent": "jmOY8bgThogYtF6noFkjqg",
                "transformer": "ms-plugin.model-unitcell-3d",
                "params": {
                  "alpha": 1,
                  "quality": "auto",
                  "material": {
                    "metalness": 0,
                    "roughness": 1,
                    "bumpiness": 0
                  },
                  "clip": {
                    "variant": "pixel",
                    "objects": []
                  },
                  "emissive": 0,
                  "density": 0.2,
                  "instanceGranularity": false,
                  "lod": [
                    0,
                    0,
                    0
                  ],
                  "cellSize": 200,
                  "batchSize": 2000,
                  "doubleSided": false,
                  "flipSided": false,
                  "flatShaded": false,
                  "ignoreLight": false,
                  "celShaded": false,
                  "xrayShaded": false,
                  "transparentBackfaces": "off",
                  "bumpFrequency": 0,
                  "bumpAmplitude": 1,
                  "cellColor": 16753920,
                  "cellScale": 2,
                  "ref": "model",
                  "attachment": "corner"
                },
                "state": {
                  "isHidden": true
                },
                "ref": "Pp7IzFtWetBOhCf60avK0w",
                "version": "RVFTbzY5WHB4GuEo5_iUQA"
              },
              {
                "parent": "-=root=-",
                "transformer": "ms-plugin.create-group",
                "params": {
                  "label": "Measurements",
                  "description": ""
                },
                "tags": [
                  "measurement-group"
                ],
                "ref": "_sA2k4B8VFDNCeU_ROLZsA",
                "version": "VwC_EviviZBrpYxpiPnh0g"
              }
            ]
          }
        },
        "animation": {
          "state": {
            "params": {
              "current": "built-in.animate-model-index"
            },
            "animationState": "stopped"
          },
          "current": {
            "paramValues": {
              "mode": {
                "name": "loop",
                "params": {
                  "direction": "forward"
                }
              },
              "duration": {
                "name": "fixed",
                "params": {
                  "durationInS": 5
                }
              }
            },
            "state": {}
          }
        },
        "camera": {
          "current": {
            "mode": "perspective",
            "fov": 0.7853981633974483,
            "position": [
              38.630263587337915,
              21.51871933131073,
              83.27894061809276
            ],
            "up": [
              0.9942830601954044,
              -0.1008857362295989,
              -0.034975197410850485
            ],
            "target": [
              34.04883708560984,
              0.1930510204081632,
              14.550836361009248
            ],
            "radius": 33.35231837940644,
            "radiusMax": 62.92890260265366,
            "fog": 15,
            "clipFar": true,
            "minNear": 5,
            "minFar": 0
          },
          "transitionStyle": "animate",
          "transitionDurationInMs": 250
        },
        "canvas3dContext": {
          "props": {
            "resolutionMode": "auto",
            "pixelScale": 1,
            "pickScale": 0.25,
            "transparency": "wboit"
          }
        },
        "canvas3d": {
          "props": {
            "camera": {
              "mode": "perspective",
              "helper": {
                "axes": {
                  "name": "on",
                  "params": {
                    "alpha": 0.51,
                    "colorX": 16711680,
                    "colorY": 32768,
                    "colorZ": 255,
                    "scale": 0.33,
                    "location": "bottom-left",
                    "locationOffsetX": 0,
                    "locationOffsetY": 0,
                    "originColor": 8421504,
                    "radiusScale": 0.075,
                    "showPlanes": true,
                    "planeColorXY": 8421504,
                    "planeColorXZ": 8421504,
                    "planeColorYZ": 8421504,
                    "showLabels": false,
                    "labelX": "X",
                    "labelY": "Y",
                    "labelZ": "Z",
                    "labelColorX": 8421504,
                    "labelColorY": 8421504,
                    "labelColorZ": 8421504,
                    "labelOpacity": 1,
                    "labelScale": 0.25
                  }
                }
              },
              "stereo": {
                "name": "off",
                "params": {}
              },
              "fov": 45,
              "manualReset": false
            },
            "cameraFog": {
              "name": "on",
              "params": {
                "intensity": 15
              }
            },
            "cameraClipping": {
              "far": true,
              "radius": 47,
              "minNear": 5
            },
            "cameraResetDurationMs": 250,
            "sceneRadiusFactor": 1,
            "transparentBackground": false,
            "dpoitIterations": 2,
            "pickPadding": 3,
            "userInteractionReleaseMs": 250,
            "viewport": {
              "name": "canvas",
              "params": {}
            },
            "postprocessing": {
              "occlusion": {
                "name": "on",
                "params": {
                  "samples": 32,
                  "multiScale": {
                    "name": "off",
                    "params": {}
                  },
                  "radius": 5,
                  "bias": 0.8,
                  "blurKernelSize": 15,
                  "blurDepthBias": 0.5,
                  "resolutionScale": 1,
                  "color": 0,
                  "transparentThreshold": 0.4
                }
              },
              "shadow": {
                "name": "off",
                "params": {}
              },
              "outline": {
                "name": "on",
                "params": {
                  "scale": 1,
                  "color": 0,
                  "threshold": 1,
                  "includeTransparent": true
                }
              },
              "dof": {
                "name": "off",
                "params": {}
              },
              "antialiasing": {
                "name": "smaa",
                "params": {
                  "edgeThreshold": 0.1,
                  "maxSearchSteps": 16
                }
              },
              "sharpening": {
                "name": "off",
                "params": {}
              },
              "background": {
                "variant": {
                  "name": "off",
                  "params": {}
                }
              },
              "bloom": {
                "name": "on",
                "params": {
                  "strength": 1,
                  "radius": 0,
                  "threshold": 0,
                  "mode": "emissive"
                }
              }
            },
            "marking": {
              "enabled": true,
              "highlightEdgeColor": 13119595,
              "selectEdgeColor": 51712,
              "edgeScale": 1,
              "highlightEdgeStrength": 1,
              "selectEdgeStrength": 1,
              "ghostEdgeStrength": 0.3,
              "innerEdgeFactor": 1.5
            },
            "multiSample": {
              "mode": "temporal",
              "sampleLevel": 2,
              "reduceFlicker": true,
              "reuseOcclusion": true
            },
            "illumination": {
              "enabled": false,
              "maxIterations": 5,
              "denoise": true,
              "denoiseThreshold": [
                0.15,
                1
              ],
              "ignoreOutline": true,
              "rendersPerFrame": [
                1,
                16
              ],
              "targetFps": 30,
              "steps": 32,
              "firstStepSize": 0.01,
              "refineSteps": 4,
              "rayDistance": 256,
              "thicknessMode": "auto",
              "minThickness": 0.5,
              "thicknessFactor": 1,
              "thickness": 4,
              "bounces": 4,
              "glow": true,
              "shadowEnable": false,
              "shadowSoftness": 0.1,
              "shadowThickness": 0.5
            },
            "hiZ": {
              "enabled": false,
              "maxFrameLag": 10,
              "minLevel": 3
            },
            "renderer": {
              "backgroundColor": 16579577,
              "pickingAlphaThreshold": 0.5,
              "interiorDarkening": 0.5,
              "interiorColorFlag": true,
              "interiorColor": 5000268,
              "colorMarker": true,
              "highlightColor": 16737945,
              "selectColor": 3407641,
              "dimColor": 16777215,
              "highlightStrength": 0.3,
              "selectStrength": 0.3,
              "dimStrength": 0,
              "markerPriority": 1,
              "xrayEdgeFalloff": 1,
              "celSteps": 5,
              "exposure": 1,
              "light": [
                {
                  "inclination": 150,
                  "azimuth": 320,
                  "color": 16777215,
                  "intensity": 0.6
                }
              ],
              "ambientColor": 16777215,
              "ambientIntensity": 0.4
            },
            "trackball": {
              "noScroll": true,
              "rotateSpeed": 5,
              "zoomSpeed": 7,
              "panSpeed": 1,
              "moveSpeed": 0.75,
              "boostMoveFactor": 5,
              "flyMode": false,
              "animate": {
                "name": "off",
                "params": {}
              },
              "staticMoving": true,
              "dynamicDampingFactor": 0.2,
              "minDistance": 5,
              "maxDistance": 333.8167502379151,
              "gestureScaleFactor": 1,
              "maxWheelDelta": 0.02,
              "bindings": {
                "dragRotate": {
                  "triggers": [
                    {
                      "buttons": 1,
                      "modifiers": {
                        "shift": false,
                        "alt": false,
                        "control": false,
                        "meta": false
                      }
                    }
                  ],
                  "action": "Rotate",
                  "description": "Drag using ${triggers}"
                },
                "dragRotateZ": {
                  "triggers": [
                    {
                      "buttons": 1,
                      "modifiers": {
                        "shift": true,
                        "alt": false,
                        "control": true,
                        "meta": false
                      }
                    }
                  ],
                  "action": "Rotate around z-axis (roll)",
                  "description": "Drag using ${triggers}"
                },
                "dragPan": {
                  "triggers": [
                    {
                      "buttons": 2,
                      "modifiers": {
                        "shift": false,
                        "alt": false,
                        "control": false,
                        "meta": false
                      }
                    },
                    {
                      "buttons": 1,
                      "modifiers": {
                        "shift": false,
                        "alt": false,
                        "control": true,
                        "meta": false
                      }
                    }
                  ],
                  "action": "Pan",
                  "description": "Drag using ${triggers}"
                },
                "dragZoom": {
                  "triggers": [],
                  "action": "",
                  "description": ""
                },
                "dragFocus": {
                  "triggers": [
                    {
                      "buttons": 8,
                      "modifiers": {
                        "shift": false,
                        "alt": false,
                        "control": false,
                        "meta": false
                      }
                    }
                  ],
                  "action": "Focus",
                  "description": "Drag using ${triggers}"
                },
                "dragFocusZoom": {
                  "triggers": [
                    {
                      "buttons": 4,
                      "modifiers": {
                        "shift": false,
                        "alt": false,
                        "control": false,
                        "meta": false
                      }
                    }
                  ],
                  "action": "Focus and zoom",
                  "description": "Drag using ${triggers}"
                },
                "scrollZoom": {
                  "triggers": [
                    {
                      "buttons": 4,
                      "modifiers": {
                        "shift": false,
                        "alt": false,
                        "control": false,
                        "meta": false
                      }
                    }
                  ],
                  "action": "Zoom",
                  "description": "Scroll using ${triggers}"
                },
                "scrollFocus": {
                  "triggers": [
                    {
                      "buttons": 4,
                      "modifiers": {
                        "shift": true,
                        "alt": false,
                        "control": false,
                        "meta": false
                      }
                    }
                  ],
                  "action": "Clip",
                  "description": "Scroll using ${triggers}"
                },
                "scrollFocusZoom": {
                  "triggers": [],
                  "action": "",
                  "description": ""
                },
                "keyMoveForward": {
                  "triggers": [
                    {
                      "code": "KeyW"
                    }
                  ],
                  "action": "Move forward",
                  "description": "Press ${triggers}"
                },
                "keyMoveBack": {
                  "triggers": [
                    {
                      "code": "KeyS"
                    }
                  ],
                  "action": "Move back",
                  "description": "Press ${triggers}"
                },
                "keyMoveLeft": {
                  "triggers": [
                    {
                      "code": "KeyA"
                    }
                  ],
                  "action": "Move left",
                  "description": "Press ${triggers}"
                },
                "keyMoveRight": {
                  "triggers": [
                    {
                      "code": "KeyD"
                    }
                  ],
                  "action": "Move right",
                  "description": "Press ${triggers}"
                },
                "keyMoveUp": {
                  "triggers": [
                    {
                      "code": "KeyR"
                    }
                  ],
                  "action": "Move up",
                  "description": "Press ${triggers}"
                },
                "keyMoveDown": {
                  "triggers": [
                    {
                      "code": "KeyF"
                    }
                  ],
                  "action": "Move down",
                  "description": "Press ${triggers}"
                },
                "keyRollLeft": {
                  "triggers": [
                    {
                      "code": "KeyQ"
                    }
                  ],
                  "action": "Roll left",
                  "description": "Press ${triggers}"
                },
                "keyRollRight": {
                  "triggers": [
                    {
                      "code": "KeyE"
                    }
                  ],
                  "action": "Roll right",
                  "description": "Press ${triggers}"
                },
                "keyPitchUp": {
                  "triggers": [
                    {
                      "modifiers": {
                        "shift": true,
                        "alt": false,
                        "control": false,
                        "meta": false
                      },
                      "code": "ArrowUp"
                    }
                  ],
                  "action": "Pitch up",
                  "description": "Press ${triggers}"
                },
                "keyPitchDown": {
                  "triggers": [
                    {
                      "modifiers": {
                        "shift": true,
                        "alt": false,
                        "control": false,
                        "meta": false
                      },
                      "code": "ArrowDown"
                    }
                  ],
                  "action": "Pitch down",
                  "description": "Press ${triggers}"
                },
                "keyYawLeft": {
                  "triggers": [
                    {
                      "modifiers": {
                        "shift": true,
                        "alt": false,
                        "control": false,
                        "meta": false
                      },
                      "code": "ArrowLeft"
                    }
                  ],
                  "action": "Yaw left",
                  "description": "Press ${triggers}"
                },
                "keyYawRight": {
                  "triggers": [
                    {
                      "modifiers": {
                        "shift": true,
                        "alt": false,
                        "control": false,
                        "meta": false
                      },
                      "code": "ArrowRight"
                    }
                  ],
                  "action": "Yaw right",
                  "description": "Press ${triggers}"
                },
                "boostMove": {
                  "triggers": [
                    {
                      "code": "ShiftLeft"
                    }
                  ],
                  "action": "Boost move",
                  "description": "Press ${triggers}"
                },
                "enablePointerLock": {
                  "triggers": [
                    {
                      "modifiers": {
                        "shift": false,
                        "alt": false,
                        "control": true,
                        "meta": false
                      },
                      "code": "Space"
                    }
                  ],
                  "action": "Enable pointer lock",
                  "description": "Press ${triggers}"
                }
              },
              "autoAdjustMinMaxDistance": {
                "name": "on",
                "params": {
                  "minDistanceFactor": 0,
                  "minDistancePadding": 5,
                  "maxDistanceFactor": 10,
                  "maxDistanceMin": 20
                }
              }
            },
            "interaction": {
              "maxFps": 30,
              "preferAtomPixelPadding": 3
            },
            "debug": {
              "sceneBoundingSpheres": false,
              "visibleSceneBoundingSpheres": false,
              "objectBoundingSpheres": false,
              "instanceBoundingSpheres": false
            },
            "handle": {
              "handle": {
                "name": "off",
                "params": {}
              }
            }
          }
        },
        "interactivity": {
          "props": {
            "granularity": "model"
          }
        },
        "structureFocus": {},
        "structureComponentManager": {
          "options": {
            "hydrogens": "all",
            "visualQuality": "auto",
            "ignoreLight": true,
            "materialStyle": {
              "metalness": 0,
              "roughness": 1,
              "bumpiness": 0
            },
            "clipObjects": {
              "variant": "pixel",
              "objects": []
            },
            "interactions": {
              "providers": {
                "ionic": {
                  "name": "off",
                  "params": {}
                },
                "pi-stacking": {
                  "name": "on",
                  "params": {
                    "distanceMax": 5.5,
                    "offsetMax": 2,
                    "angleDevMax": 30
                  }
                },
                "cation-pi": {
                  "name": "on",
                  "params": {
                    "distanceMax": 6,
                    "offsetMax": 2
                  }
                },
                "halogen-bonds": {
                  "name": "on",
                  "params": {
                    "distanceMax": 4,
                    "angleMax": 30
                  }
                },
                "hydrogen-bonds": {
                  "name": "on",
                  "params": {
                    "distanceMax": 3.5,
                    "backbone": true,
                    "accAngleDevMax": 45,
                    "ignoreHydrogens": false,
                    "donAngleDevMax": 45,
                    "accOutOfPlaneAngleMax": 90,
                    "donOutOfPlaneAngleMax": 45,
                    "water": false,
                    "sulfurDistanceMax": 4.1
                  }
                },
                "weak-hydrogen-bonds": {
                  "name": "off",
                  "params": {}
                },
                "hydrophobic": {
                  "name": "off",
                  "params": {}
                },
                "metal-coordination": {
                  "name": "on",
                  "params": {
                    "distanceMax": 3
                  }
                }
              },
              "contacts": {
                "lineOfSightDistFactor": 1
              }
            }
          }
        },
        "durationInMs": 1500
      }
    }
  ]
};
        molstar.Viewer.create('app1', {
            layoutShowControls: false,
            layoutIsExpanded: false,
            viewportShowControls: false,
            viewportShowExpand: false,
            viewportShowSettings: false,
            viewportShowSelectionMode: false,
        }).then(viewer => {
            var data64 = btoa(JSON.stringify(state));
            viewer.loadSnapshotFromUrl(`data:text/plain;base64,${data64}`, 'molj');
        });
    </script>
</div>

![](http://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-04-at-13.56.40.png)

Residue property plot for SIV Protease (PDB ID: [1AZ5](https://www.wwpdb.org/pdb?id=pdb_00001az5)) showing a grey stretch for non-modelled residues. This residue property plot, extracted from the validation report for PDB ID 1AZ5, visually confirms the presence of missing regions in the protein chain.

The presence of missing regions is important to consider. If the unmodelled part is in an area critical to your research (e.g., a binding site, a site of post-translational modification, or an interaction interface), the incomplete model might not be sufficient for your purposes. Unfortunately, there is no simple solution to this problem apart from modelling coordinates for the missing portions (molecular modelling programs can help with this). This problem can be significant, since flexible loops are often involved in the active site or binding site of the protein.

While sometimes tempting, using computational methods like homology modelling to “fill in” missing regions should be done with caution. The accuracy of such modelled loops or termini is highly dependent on the quality of the template used and may not reflect the true conformation in the experimental system, especially if the region is genuinely flexible. There are also cases where a missing loop can be added using the crystallographic data plus homologous structures (​​[van Beusekom et al., 2018](https://doi.org/10.1107/S2052252518010552))

## Structural determination of large, multi-domain proteins

For very large proteins, particularly those with multiple movable parts, determining the complete structure can be challenging or even impossible using a single experimental approach. In such cases, researchers often employ a piecewise approach. This involves breaking down the protein into smaller, more manageable fragments or individual domains, and the structure of each isolated piece is then determined independently using experimental methods. To understand the full protein, these individual pieces must then be reassembled in their correct relative orientations.

A key challenge with this approach is that there isn’t a comprehensive resource that automatically helps you piece together the complete functional molecule from its individual solved fragments. To understand the overall form and how these domains interact, you will typically consult sequence data, along with reports from molecular biology and biochemical studies that describe the full protein’s architecture and function.

This is where **PDBe-KB (Protein Data Bank in Europe – Knowledge Base)** becomes an invaluable tool. As an open, collaborative consortium, PDBe-KB is dedicated to integrating and enriching 3D-structure data with functional annotations, offering a unique aggregated view of protein information crucial for basic and translational research. A key feature of PDBe-KB is its organisation around **UniProt IDs**. This means that for any given protein, PDBe-KB serves as an excellent central hub where you can find **all available annotations and structures** related to that specific UniProt entry. While it doesn’t automatically “piece together” fragments, by grouping entries by UniProt ID, PDBe-KB helps you contextualise individual domain structures by providing a holistic and easily searchable overview of a protein’s overall structural and functional landscape. This includes experimental models from the PDB, comparisons with AlphaFold models, and a comprehensive gallery of small molecules known to interact with the protein of interest, all under a single protein identifier.

<div style="width: 800px; margin: 0 auto; text-align: center;">
<img loading="lazy" decoding="async" width="1024" height="977" src="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-1024x977.png" alt="" class="wp-image-1749" srcset="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-1024x977.png 1024w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-300x286.png 300w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-768x733.png 768w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17.png 1188w" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">This image shows PDBe-KB&#8217;s comprehensive page for NCK1 (UniProt ID:  <a href="https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins/P16333" target="_blank" rel="noreferrer noopener">P16333</a>), illustrating how it aggregates all available structural models alongside annotations, ligands, interactions, and publications, all organised by UniProt ID.</figcaption>

## Hydrogen atoms

When evaluating a macromolecular model, you might notice that not all atoms are explicitly present in the coordinate file, particularly hydrogen atoms. The inclusion of hydrogen atoms depends heavily on the experimental method used.

Most crystallographic experiments do not resolve hydrogen atoms; therefore, most crystallographic coordinate files in the PDB archive only include positions for the non-hydrogen (heavy) atoms. NMR-determined structures, on the other hand, most often include all of the hydrogen atoms in the structure. This is because much of the experimental information obtained in NMR experiments consists of distances and angles involving these hydrogen atoms.

Understanding which atoms are explicitly modelled and why is crucial for the accurate interpretation of hydrogen bonding networks and other fine-detail interactions.

## Conformational variability

Biological macromolecules are not rigid, static objects; they are dynamic and can undergo significant changes in their 3D shape, or conformation, as part of their function. The functional state of the target protein is therefore an important factor to consider when selecting a PDB structure. For example, an enzyme might change shape upon binding a substrate, or a transporter protein might alternate between inward-facing and outward-facing conformations.

When you obtain a structure from the PDB, it represents the molecule in a specific state captured under the experimental conditions used (e.g., bound to a ligand, in the presence of a specific ion, or under particular buffer conditions). It’s important to ask: Does this structure represent the biological state I am interested in?






Mol\* Viewer



##### Conformational change upon calcium binding in Calmodulin (PDB IDs: [1CLL](https://www.ebi.ac.uk/pdbe/entry/pdb/1CLL) and [1CFD](https://www.ebi.ac.uk/pdbe/entry/pdb/1CFD))

The orange structure (PDB ID: 1CLL) represents Calmodulin in its calcium-bound state, while the green structure (PDB ID: 1CFD) shows Calmodulin in its apo (calcium-free) state.
This visually illustrates how biological macromolecules are dynamic and can undergo significant changes in their three-dimensional shape, or conformation, as part of their function.
In this example, the binding of calcium ions induces a notable conformational change in Calmodulin. This highlights the importance of selecting a structural model that accurately represents the specific biological state relevant to your research.

If you are interested in the protein’s active state or active site, you should choose a PDB structure of the protein in complex with its natural ligand or a similar molecule. If you are studying an inhibitor binding mode, you should not select a structure in the apo form (without a ligand) or one bound to an agonist. These forms are likely to be in different conformations. In this case, you should be looking for a structure bound to an inhibitor, preferably one that has a similar binding mode to your ligand(s).

In some cases, you may not find a structure bound to an inhibitor, but rather in the apo form only. You can use this with caution. You may need to employ a flexible docking protocol or run a molecular dynamics simulation to account for the possible different conformations between the unbound (apo) and bound (holo) forms of your target structure.

Comparing structures of the same molecule determined in different states or by different experimental methods can provide valuable insights into conformational changes and molecular dynamics.

## Mutations

When selecting a structure from the PDB, it’s crucial to consider if any mutations were introduced to the protein’s native (wild type) sequence. If your goal is to study the wild type (WT) protein, you will want to avoid mutated structures. This is especially important if the mutation is located within a key region of interest, such as a ligand binding site or an active site, as it could alter the structure and function in ways that are not representative of the native protein. If you are interested in a mutant form of the protein, you should deliberately choose a PDB structure of that specific mutant.