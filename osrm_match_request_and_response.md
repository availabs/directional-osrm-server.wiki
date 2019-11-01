# OSRM Match Service Request and Response

[Match Service API Documentation](https://github.com/Project-OSRM/osrm-backend/blob/HEAD/docs/http.md#match-service)

## Request
```json
{
    "method": "GET",
    "uri": "http://127.0.0.1:5000/match/v1/driving/-73.774154,42.664811;-73.774382,42.664583;-73.774739,42.664209;-73.77515,42.663839;-73.77515,42.663839;-73.77531,42.663694;-73.775337,42.66367;-73.775367,42.663645;-73.77587,42.663193;-73.776202,42.66289;-73.776202,42.66289;-73.776314,42.662787;-73.777113,42.662033;-73.777113,42.662033;-73.77718676058265,42.661963140403316?annotations=true",
    "headers": {
        "User-Agent": "Request-Promise"
    },
    "json": true
}
```

# Response

```json
{
    "code": "Ok",
    "matchings": [
        {
            "confidence": 0.979941,
            "geometry": "_~kcGh_haMj@n@fAjAjApA??\\\\BDDDxA`B|@~@??TTtC~C??LN",
            "legs": [
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357337,
                            41337251,
                            41357344
                        ],
                        "datasources": [
                            0,
                            0
                        ],
                        "speed": [
                            11,
                            13.2
                        ],
                        "weight": [
                            2.5,
                            0.3
                        ],
                        "duration": [
                            2.5,
                            0.3
                        ],
                        "distance": [
                            27.514526,
                            3.964783
                        ]
                    },
                    "steps": [],
                    "distance": 31.5,
                    "duration": 2.8,
                    "summary": "",
                    "weight": 2.8
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41337251,
                            41357344,
                            41357347
                        ],
                        "datasources": [
                            0,
                            0
                        ],
                        "speed": [
                            10.6,
                            12.7
                        ],
                        "weight": [
                            4.2,
                            0.5
                        ],
                        "duration": [
                            4.2,
                            0.5
                        ],
                        "distance": [
                            44.367701,
                            6.361155
                        ]
                    },
                    "steps": [],
                    "distance": 50.7,
                    "duration": 4.7,
                    "summary": "",
                    "weight": 4.7
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357344,
                            41357347
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            10.6
                        ],
                        "weight": [
                            5
                        ],
                        "duration": [
                            5
                        ],
                        "distance": [
                            53.147687
                        ]
                    },
                    "steps": [],
                    "distance": 53.1,
                    "duration": 5,
                    "summary": "",
                    "weight": 5
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357344,
                            41357347
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            0
                        ],
                        "weight": [
                            0
                        ],
                        "duration": [
                            0
                        ],
                        "distance": [
                            0
                        ]
                    },
                    "steps": [],
                    "distance": 0,
                    "duration": 0,
                    "summary": "",
                    "weight": 0
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357344,
                            41357347,
                            41357350,
                            41357352
                        ],
                        "datasources": [
                            0,
                            0,
                            0
                        ],
                        "speed": [
                            10.2,
                            11.3,
                            14.3
                        ],
                        "weight": [
                            0.9,
                            0.9,
                            0.1
                        ],
                        "duration": [
                            0.9,
                            0.9,
                            0.1
                        ],
                        "distance": [
                            9.222111,
                            10.176208,
                            1.430581
                        ]
                    },
                    "steps": [],
                    "distance": 20.8,
                    "duration": 1.9,
                    "summary": "",
                    "weight": 1.9
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357350,
                            41357352
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            11.4
                        ],
                        "weight": [
                            0.3
                        ],
                        "duration": [
                            0.3
                        ],
                        "distance": [
                            3.412916
                        ]
                    },
                    "steps": [],
                    "distance": 3.4,
                    "duration": 0.3,
                    "summary": "",
                    "weight": 0.3
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357350,
                            41357352
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            12.3
                        ],
                        "weight": [
                            0.3
                        ],
                        "duration": [
                            0.3
                        ],
                        "distance": [
                            3.688848
                        ]
                    },
                    "steps": [],
                    "distance": 3.7,
                    "duration": 0.3,
                    "summary": "",
                    "weight": 0.3
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357350,
                            41357352,
                            41357354,
                            41357357
                        ],
                        "datasources": [
                            0,
                            0,
                            0
                        ],
                        "speed": [
                            8.9,
                            10.8,
                            12.4
                        ],
                        "weight": [
                            0.4,
                            5,
                            0.6
                        ],
                        "duration": [
                            0.4,
                            5,
                            0.6
                        ],
                        "distance": [
                            3.550879,
                            54.003961,
                            7.415331
                        ]
                    },
                    "steps": [],
                    "distance": 65,
                    "duration": 6,
                    "summary": "",
                    "weight": 6
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357354,
                            41357357
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            10.8
                        ],
                        "weight": [
                            4
                        ],
                        "duration": [
                            4
                        ],
                        "distance": [
                            43.200077
                        ]
                    },
                    "steps": [],
                    "distance": 43.2,
                    "duration": 4,
                    "summary": "",
                    "weight": 4
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357354,
                            41357357
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            0
                        ],
                        "weight": [
                            0
                        ],
                        "duration": [
                            0
                        ],
                        "distance": [
                            0
                        ]
                    },
                    "steps": [],
                    "distance": 0,
                    "duration": 0,
                    "summary": "",
                    "weight": 0
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357354,
                            41357357,
                            1828142746
                        ],
                        "datasources": [
                            0,
                            0
                        ],
                        "speed": [
                            9.8,
                            12.5
                        ],
                        "weight": [
                            1,
                            0.4
                        ],
                        "duration": [
                            1,
                            0.4
                        ],
                        "distance": [
                            9.762113,
                            4.981446
                        ]
                    },
                    "steps": [],
                    "distance": 14.7,
                    "duration": 1.4,
                    "summary": "",
                    "weight": 1.4
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357357,
                            1828142746
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            10.7
                        ],
                        "weight": [
                            9.9
                        ],
                        "duration": [
                            9.9
                        ],
                        "distance": [
                            106.324024
                        ]
                    },
                    "steps": [],
                    "distance": 106.3,
                    "duration": 9.9,
                    "summary": "",
                    "weight": 9.9
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357357,
                            1828142746
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            0
                        ],
                        "weight": [
                            0
                        ],
                        "duration": [
                            0
                        ],
                        "distance": [
                            0
                        ]
                    },
                    "steps": [],
                    "distance": 0,
                    "duration": 0,
                    "summary": "",
                    "weight": 0
                },
                {
                    "annotation": {
                        "metadata": {
                            "datasource_names": [
                                "lua profile"
                            ]
                        },
                        "nodes": [
                            41357357,
                            1828142746
                        ],
                        "datasources": [
                            0
                        ],
                        "speed": [
                            10.9
                        ],
                        "weight": [
                            0.9
                        ],
                        "duration": [
                            0.9
                        ],
                        "distance": [
                            9.824991
                        ]
                    },
                    "steps": [],
                    "distance": 9.8,
                    "duration": 0.9,
                    "summary": "",
                    "weight": 0.9
                }
            ],
            "distance": 402.2,
            "duration": 37.2,
            "weight_name": "routability",
            "weight": 37.2
        }
    ],
    "tracepoints": [
        {
            "alternatives_count": 0,
            "waypoint_index": 0,
            "matchings_index": 0,
            "location": [
                -73.774131,
                42.664798
            ],
            "name": "1010089",
            "distance": 2.374865,
            "hint": "7xQDAIszHIAZAAAAHAAAAAAAAAAAAAAAMyHcQY-t6EEAAAAAAAAAABkAAAAcAAAAAAAAAAAAAACHAwAAzUua-14DiwK2S5r7awOLAgAAXwJbqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 1,
            "matchings_index": 0,
            "location": [
                -73.774368,
                42.664575
            ],
            "name": "1555152",
            "distance": 1.451464,
            "hint": "8BQDgDgVAwADAAAAKgAAAAAAAAAAAAAA8MN9QMN8MUIAAAAAAAAAAAMAAAAqAAAAAAAAAAAAAACHAwAA4Eqa-38CiwLSSpr7hwKLAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 2,
            "matchings_index": 0,
            "location": [
                -73.774754,
                42.664218
            ],
            "name": "1459852",
            "distance": 1.584735,
            "hint": "ORUDgJM1HAAFAAAAOwAAAAAAAAAJAAAAC5LLQN1-eUIAAAAA1dEiQQUAAAA7AAAAAAAAAAkAAACHAwAAXkma-xoBiwJtSZr7EQGLAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 3,
            "matchings_index": 0,
            "location": [
                -73.775155,
                42.663842
            ],
            "name": "1459852",
            "distance": 0.528245,
            "hint": "ORUDgJM1HAA3AAAACQAAAAAAAAAJAAAABA1uQsaQE0EAAAAA1dEiQTcAAAAJAAAAAAAAAAkAAACHAwAAzUea-6L_igLSR5r7n_-KAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 4,
            "matchings_index": 0,
            "location": [
                -73.775155,
                42.663842
            ],
            "name": "1459852",
            "distance": 0.528245,
            "hint": "ORUDgJM1HAA3AAAACQAAAAAAAAAJAAAABA1uQsaQE0EAAAAA1dEiQTcAAAAJAAAAAAAAAAkAAACHAwAAzUea-6L_igLSR5r7n_-KAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 5,
            "matchings_index": 0,
            "location": [
                -73.775311,
                42.663694
            ],
            "name": "1932717",
            "distance": 0.081972,
            "hint": "lDUcgJc1HAABAAAACgAAAAAAAAAyAAAApiK3P9V0KkEAAAAAuQhYQgEAAAAKAAAAAAAAADIAAACHAwAAMUea-w7_igIyR5r7Dv-KAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 6,
            "matchings_index": 0,
            "location": [
                -73.775337,
                42.66367
            ],
            "name": "1932717",
            "distance": 0,
            "hint": "lDUcgJc1HAAEAAAABwAAAAAAAAAyAAAAhAGbQKCw50AAAAAAuQhYQgQAAAAHAAAAAAAAADIAAACHAwAAF0ea-_b-igIXR5r79v6KAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 7,
            "matchings_index": 0,
            "location": [
                -73.775365,
                42.663644
            ],
            "name": "1932717",
            "distance": 0.198034,
            "hint": "lDUcgJc1HAAHAAAABAAAAAAAAAAyAAAAW4cIQXFGY0AAAAAAuQhYQgcAAAAEAAAAAAAAADIAAACHAwAA-0aa-9z-igL5Rpr73f6KAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 8,
            "matchings_index": 0,
            "location": [
                -73.775858,
                42.663186
            ],
            "name": "1010596",
            "distance": 1.253891,
            "hint": "mDUcgJo1HAAGAAAAMgAAAAAAAAAAAAAAT0vtQLPZU0IAAAAAAAAAAAYAAAAyAAAAAAAAAAAAAACHAwAADkWa-xL9igICRZr7Gf2KAgAAnw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 9,
            "matchings_index": 0,
            "location": [
                -73.776178,
                42.662877
            ],
            "name": "1010596",
            "distance": 2.440449,
            "hint": "mDUcgJo1HAAuAAAACgAAAAAAAAAAAAAAxHZKQo8xHEEAAAAAAAAAAC4AAAAKAAAAAAAAAAAAAACHAwAAzkOa-937igK2Q5r76vuKAgAAnw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 10,
            "matchings_index": 0,
            "location": [
                -73.776178,
                42.662877
            ],
            "name": "1010596",
            "distance": 2.440449,
            "hint": "mDUcgJo1HAAuAAAACgAAAAAAAAAAAAAAxHZKQo8xHEEAAAAAAAAAAC4AAAAKAAAAAAAAAAAAAACHAwAAzkOa-937igK2Q5r76vuKAgAAnw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 11,
            "matchings_index": 0,
            "location": [
                -73.776288,
                42.662772
            ],
            "name": "149277",
            "distance": 2.705321,
            "hint": "nDUcgKA1HAAEAAAAbQAAAAAAAAALAAAAjGufQJjd6EIAAAAAXxU2QQQAAABtAAAAAAAAAAsAAACHAwAAYEOa-3T7igJGQ5r7g_uKAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 12,
            "matchings_index": 0,
            "location": [
                -73.777094,
                42.662022
            ],
            "name": "149277",
            "distance": 1.9796,
            "hint": "nDUcgKA1HABnAAAACgAAAAAAAAALAAAAQ6DeQpWgIUEAAAAAXxU2QWcAAAAKAAAAAAAAAAsAAACHAwAAOkCa-4b4igInQJr7kfiKAgAArw1bqMG-"
        },
        {
            "alternatives_count": 0,
            "waypoint_index": 13,
            "matchings_index": 0,
            "location": [
                -73.777094,
                42.662022
            ],
            "name": "149277",
            "distance": 1.9796,
            "hint": "nDUcgKA1HABnAAAACgAAAAAAAAALAAAAQ6DeQpWgIUEAAAAAXxU2QWcAAAAKAAAAAAAAAAsAAACHAwAAOkCa-4b4igInQJr7kfiKAgAArw1bqMG-"
        },
        {
            "alternatives_count": 7,
            "waypoint_index": 14,
            "matchings_index": 0,
            "location": [
                -73.777169,
                42.661953
            ],
            "name": "149277",
            "distance": 1.846906,
            "hint": "nDUcgKA1HABwAAAAAQAAAAAAAAALAAAAA0fyQllejT4AAAAAXxU2QXAAAAABAAAAAAAAAAsAAACHAwAA7z-a-0H4igLdP5r7S_iKAgAArw1bqMG-"
        }
    ]
}
```
