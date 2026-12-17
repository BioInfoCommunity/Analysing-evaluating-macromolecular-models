---
layout: default
title: 'Predição da Estrutura de Proteínas com AlphaFold e Avaliação com AlphaMissense'
---

# Outras considerações importantes

Embora as métricas de qualidade globais e locais, juntamente com a inspeção visual dos dados experimentais, forneçam uma base sólida para avaliar uma estrutura macromolecular, vários outros fatores podem influenciar significativamente a fiabilidade, a completude e a relevância de um modelo para a sua investigação. Compreender estas considerações ajudará a tomar decisões mais informadas ao selecionar e interpretar dados estruturais.

## Regiões em falta / Cobertura estrutural da cadeia proteica

Ao observar uma estrutura 3D no PDB, poderá notar que partes da sequência esperada da proteína ou do ácido nucleico não estão incluídas no modelo atómico. Isto significa que o modelo de estrutura depositado pode não representar toda a molécula estudada experimentalmente.

Tenha em atenção que um modelo de estrutura depositado pode não representar toda a molécula estudada experimentalmente.

Estas regiões em falta ocorrem por várias razões:

* A razão mais comum é que estas partes da molécula estão desordenadas ou são altamente flexíveis no cristal (raios-X) ou na amostra congelada (criomicroscopia eletrónica). Isto significa que não adotam uma única conformação 3D fixa, mas estão em vez disso a mover-se significativamente. Uma vez que as técnicas experimentais como a difração de raios-X e a criomicroscopia eletrónica capturam uma imagem média ao longo do tempo e em muitas moléculas, as regiões altamente flexíveis frequentemente não produzem dados experimentais claros e bem definidos. Portanto, não é possível determinar ou modelar experimentalmente as posições atómicas destas partes. No PDB, estes segmentos em falta são normalmente indicados nos detalhes da entrada e, por vezes, representados visualmente como linhas tracejadas em visualizadores de moléculas.
* Por vezes, mesmo que uma região não esteja completamente desordenada, a qualidade dos dados experimentais pode ser demasiado baixa nessa área específica para construir um modelo com confiança. Ocasionalmente, os investigadores podem omitir intencionalmente partes de uma cadeia se os dados forem ambíguos ou se estiverem focados apenas na modelação de um domínio bem ordenado.

Em contraste, as estruturas derivadas de RMN normalmente não têm este problema de “região em falta” da mesma forma. Conjuntos de estruturas de RMN frequentemente incluem várias conformações diferentes para regiões flexíveis, permitindo-lhe escolher uma ou usá-las todas, fornecendo informações sobre a natureza dinâmica da molécula em vez de simplesmente omitir as partes flexíveis.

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

Gráfico de propriedades de resíduos para a Protease SIV (ID PDB: [1AZ5](https://www.wwpdb.org/pdb?id=pdb_00001az5)) mostrando uma faixa cinzenta para os resíduos não modelados. Este gráfico de propriedades de resíduos, extraído do relatório de validação para o ID PDB 1AZ5, confirma visualmente a presença de regiões ausentes na cadeia proteica.

A presença de regiões ausentes é importante a considerar. Se a parte não modelada estiver numa área crítica para a sua investigação (por exemplo, um sítio de ligação, um sítio de modificação pós-traducional ou uma interface de interação), o modelo incompleto pode não ser suficiente para os seus propósitos. Infelizmente, não existe uma solução simples para este problema, além de modelar coordenadas para as porções ausentes (programas de modelação molecular podem ajudar com isto). Este problema pode ser significativo, uma vez que os ciclos flexíveis estão frequentemente envolvidos no sítio ativo ou sítio de ligação da proteína.

Embora por vezes tentador, usar métodos computacionais como a modelação por homologia para “preencher” regiões ausentes deve ser feito com cautela. A precisão de tais ciclos ou terminais modelados depende muito da qualidade do modelo utilizado e pode não refletir a verdadeira conformação no sistema experimental, especialmente se a região for genuinamente flexível. Existem também casos em que um ciclo ausente pode ser adicionado usando os dados cristalográficos mais estruturas homólogas ([van Beusekom et al., 2018](https://doi.org/10.1107/S2052252518010552))

## Determinação estrutural de proteínas grandes e multi-domínio

Para proteínas muito grandes, particularmente aquelas com múltiplas partes móveis, determinar a estrutura completa pode ser desafiador ou até impossível usando uma única abordagem experimental. Nesses casos, os investigadores empregam frequentemente uma abordagem por partes. Isto envolve decompor a proteína em fragmentos ou domínios mais pequenos e gerenciáveis, e a estrutura de cada peça isolada é então determinada independentemente usando métodos experimentais. Para compreender a proteína completa, estas peças individuais devem então ser remontadas nas suas orientações relativas corretas.

Um desafio fundamental com esta abordagem é que não existe um recurso abrangente que o ajude automaticamente a juntar a molécula funcional completa a partir dos seus fragmentos resolvidos individualmente. Para compreender a forma geral e como estes domínios interagem, normalmente consultará dados de sequência, juntamente com relatórios de estudos de biologia molecular e bioquímica que descrevem a arquitetura e a função da proteína completa.

Este é o local onde a **PDBe-KB (Protein Data Bank in Europe – Knowledge Base)** se torna uma ferramenta inestimável. Como um consórcio aberto e colaborativo, a PDBe-KB dedica-se a integrar e enriquecer dados de estrutura 3D com anotações funcionais, oferecendo uma vista agregada única da informação proteica crucial para a investigação básica e translacional. Uma característica fundamental da PDBe-KB é a sua organização em torno dos **IDs UniProt**. Isto significa que, para qualquer proteína dada, a PDBe-KB serve como um excelente centro central onde pode encontrar **todas as anotações e estruturas disponíveis** relacionadas com essa entrada UniProt específica. Embora não “reúna” automaticamente fragmentos, ao agrupar entradas por ID UniProt, a PDBe-KB ajuda a contextualizar estruturas de domínios individuais, fornecendo uma visão geral holística e facilmente pesquisável do panorama estrutural e funcional de uma proteína. Isto inclui modelos experimentais do PDB, comparações com modelos AlphaFold e uma galeria abrangente de pequenas moléculas conhecidas por interagir com a proteína de interesse, tudo sob um único identificador proteico.

<div style="width: 800px; margin: 0 auto; text-align: center;">
<img loading="lazy" decoding="async" width="1024" height="977" src="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-1024x977.png" alt="" class="wp-image-1749" srcset="https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-1024x977.png 1024w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-300x286.png 300w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17-768x733.png 768w, https://www.ebi.ac.uk/training/online/courses/analysing-evaluating-macromolecular-models/wp-content/uploads/sites/297/2025/07/Screenshot-2025-07-25-at-16.44.17.png 1188w" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Esta imagem mostra a página abrangente da PDBe-KB para NCK1 (ID UniProt:  <a href="https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins/P16333" target="_blank" rel="noreferrer noopener">P16333</a>), ilustrando como agrega todos os modelos estruturais disponíveis juntamente com anotações, ligandos, interações e publicações, tudo organizado por ID UniProt.</figcaption>

## Átomos de hidrogénio

Ao avaliar um modelo macromolecular, poderá notar que nem todos os átomos estão explicitamente presentes no ficheiro de coordenadas, particularmente os átomos de hidrogénio. A inclusão de átomos de hidrogénio depende fortemente do método experimental utilizado.

A maioria dos experimentos cristalográficos não resolvem átomos de hidrogénio; portanto, a maioria dos ficheiros de coordenadas cristalográficas no arquivo PDB inclui apenas posições para os átomos não hidrogénio (pesados). As estruturas determinadas por RMN, por outro lado, incluem mais frequentemente todos os átomos de hidrogénio na estrutura. Isto porque grande parte da informação experimental obtida em experimentos de RMN consiste em distâncias e ângulos envolvendo estes átomos de hidrogénio.

Compreender quais átomos são explicitamente modelados e porquê é crucial para a interpretação precisa das redes de ligações de hidrogénio e outras interações de detalhe fino.

## Variabilidade conformacional

As macromoléculas biológicas não são objetos rígidos e estáticos; são dinâmicas e podem sofrer alterações significativas na sua forma tridimensional, ou conformação, como parte da sua função. O estado funcional da proteína alvo é, portanto, um fator importante a considerar ao selecionar uma estrutura do PDB. Por exemplo, uma enzima pode alterar a sua forma ao ligar-se a um substrato, ou uma proteína transportadora pode alternar entre conformações voltadas para o interior e para o exterior.

Quando obtém uma estrutura do PDB, esta representa a molécula num estado específico capturado nas condições experimentais utilizadas (por exemplo, ligada a um ligando, na presença de um ião específico ou em condições de tampão particulares). É importante perguntar: esta estrutura representa o estado biológico que me interessa?

Mol\* Viewer

##### Alteração conformacional após a ligação de cálcio na Calmodulina (IDs do PDB: [1CLL](https://www.ebi.ac.uk/pdbe/entry/pdb/1CLL) e [1CFD](https://www.ebi.ac.uk/pdbe/entry/pdb/1CFD))

A estrutura laranja (ID do PDB: 1CLL) representa a Calmodulina no seu estado ligado ao cálcio, enquanto a estrutura verde (ID do PDB: 1CFD) mostra a Calmodulina no seu estado apo (sem cálcio).
Isto ilustra visualmente como as macromoléculas biológicas são dinâmicas e podem sofrer alterações significativas na sua forma tridimensional, ou conformação, como parte da sua função.
Neste exemplo, a ligação de iões cálcio induz uma alteração conformacional notável na Calmodulina. Isto realça a importância de selecionar um modelo estrutural que represente com precisão o estado biológico específico relevante para a sua investigação.

Se estiver interessado no estado ativo ou no sítio ativo da proteína, deve escolher uma estrutura do PDB da proteína em complexo com o seu ligando natural ou uma molécula semelhante. Se estiver a estudar um modo de ligação de um inibidor, não deve selecionar uma estrutura na forma apo (sem ligando) ou uma ligada a um agonista. Estas formas são suscetíveis de estarem em diferentes conformações. Neste caso, deve procurar uma estrutura ligada a um inibidor, preferencialmente um que tenha um modo de ligação semelhante ao do(s) seu(s) ligando(s).

Em alguns casos, poderá não encontrar uma estrutura ligada a um inibidor, mas sim apenas na forma apo. Pode utilizá-la com precaução. Poderá precisar de empregar um protocolo de encaixe flexível ou executar uma simulação de dinâmica molecular para ter em conta as possíveis diferentes conformações entre as formas não ligadas (apo) e ligadas (holo) da sua estrutura alvo.

Comparar estruturas da mesma molécula determinadas em diferentes estados ou por diferentes métodos experimentais pode fornecer informações valiosas sobre as alterações conformacionais e a dinâmica molecular.

## Mutações

Ao selecionar uma estrutura da PDB, é crucial considerar se alguma mutação foi introduzida na sequência nativa (tipo selvagem) da proteína. Se o seu objetivo é estudar a proteína tipo selvagem (WT), irá querer evitar estruturas mutadas. Isto é especialmente importante se a mutação estiver localizada numa região chave de interesse, como um local de ligação de um ligando ou um local ativo, pois pode alterar a estrutura e a função de formas que não são representativas da proteína nativa. Se estiver interessado numa forma mutante da proteína, deverá escolher deliberadamente uma estrutura PDB desse mutante específico.
