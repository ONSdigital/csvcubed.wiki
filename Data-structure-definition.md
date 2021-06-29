We specify the structure of a data cube by adding JSON-LD `qb:component` properties (`[1]`) and using the CSVW's `tableSchema` property (`[2]`). 

```jsonc
{   
    // "url": "[DATACUBE_CSV]"
    // ...
            "qb:structure": {
                "@id": "[DATACUBE_URI]#structure",
                "@type": "qb:DataStructureDefinition",
                "qb:component": [
                    // [1]
                ]
            },
            "tableSchema": {
                "columns": [
                    // [2]
                ]
            }
    // ...
}
```

For each column in a user's `CSV` file the user can provide column metadata, or metadata can be derived from a provided dataframe.

| attribute           | type    | description                                                                         | necessity |
| ------------------- | ------- | ----------------------------------------------------------------------------------- | --------- |
| `[COLUMN_TITLE]`    | string  | must match the string contained in the column header in the `.csv` being described. | required  |
| `[SUPPRESS_OUTPUT]` | boolean | a flag which if true indicates the column should not be transformed into RDF.       | optional  |

If the user provides a `[SUPPRESS_OUTPUT] == TRUE` flag then no further column metadata is required, and the following is added to the CSVW.

```jsonc
// [1]
    {
        "titles": ["[COLUMN_TITLE]"],
        "suppressOutput": "[SUPPRESS_OUTPUT]"
    },
```

Otherwise, the user may provide additional column metadata (or further metadata derived from a provided dataframe).

| attribute              | type         | description                                                                                                             | necessity   |
| ---------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------- | ----------- |
| `[COLUMN_TITLE]`       | string       | must match the string contained in the column header in the `.csv` being described.                                     | required    |
| `[COLUMN_LABEL]`       | string       | a human-readable label for the column, which may differ from the title.                                                 | recommended |
| `[COLUMN_DESCRIPTION]` | string       | a human-readable description for the column.                                                                            | recommended |
| `[DATATYPE]`           | string       | one of the datatypes mentioned in the [CSVW specification](https://www.w3.org/TR/2015/REC-csv2rdf-20151217/#datatypes). | recommended |
| `[PROPERTY_URI]`       | URI          | a URI which represents the column as an RDF property.                                                                   | optional    |
| `[VALUE_URI]`          | URI template | a [URI template](https://tools.ietf.org/html/rfc6570) which represents each cell of a column as an RDF property.        | optional    |

We derive four additional attributes:

- Set `[COLUMN_NAME]` to be a `snake_case`'d version of `[COLUMN_TITLE]`.
- Set `[KEBAB_NAME]` to be a `kebab-case`'d version of `[COLUMN_TITLE]`.
- Set `[PASCAL_NAME]` to be a `UpperCamelCase`'d version of `[COLUMN_TITLE]`.
- Set `[COMPONENT_URI] = [DATACUBE_URI]#component/[COLUMN_NAME]`.

Additionally, the user will need to indicate a `[COMPONENT_TYPE]` (or one heuristically derived from the dataframe) which controls the RDF representation of the data - one of `dimension`, `measure`, `measure_dimension`, `measure_value` or `attribute`.

Together, these attributes are used to populate JSON-LD and CSVW column descriptions. The user may specify arbitrary RDF to express further information about the columns, either through arbitrary JSON-LD or by populating additional CSVW attributes as detailed in [the specification](https://w3c.github.io/csvw/metadata/#columns).

If `[PROPERTY_URI]`, or `[VALUE_URI]` are not provided these will be set by interpreting the `[COMPONENT_TYPE]`.

Additions are made to the CSVW, using the above metadata, depending on the value given to a column's `[COMPONENT_TYPE]` as detailed in the following sections.

### `[COMPONENT_TYPE] == "dimension"`

If no `[PROPERTY_URI]` is provided, a URI which represents the column as an RDF property is coined.

```
[PROPERTY_URI] = [DATACUBE_URI]#dimension/[KEBAB_NAME]
[DIMENSION_RANGE] = [DATACUBE_URI]#class/[PASCAL_NAME]
```

If no `[VALUE_URI]` is provided, a URI template is coined.

```
[VALUE_URI] = [DATACUBE_URI]#concept/{[COLUMN_NAME]}
```

The following two JSON structures should be added to the `tableSchema` and `qb:component` properties respectively.

```jsonc
// [1]
    {
        "name": "[COLUMN_NAME]",
        "titles": ["[COLUMN_TITLE]"],
        "datatype": "[DATATYPE]",
        "propertyUrl": "[PROPERTY_URI]",
        "valueUrl": "[VALUE_URI]"
    },
```

```jsonc
// [2]
    {
        "@id": "[COMPONENT_URI]",
        "qb:dimension": {
            "@id": "[PROPERTY_URI]",
            "@type": "qb:DimensionProperty",
            "qb:codeList": { // See [codelists] section for details of how this is implemented.
                "@id": "[CODELIST_URI]",
                "@type": "skos:ConceptScheme"
            },
            "rdfs:range": {
                "@id": "[DIMENSION_RANGE]"
            },
            "rdfs:label": "[COLUMN_LABEL]",
            "rdfs:comment": "[COLUMN_DESCRIPTION]"
        },
        "@type": "qb:ComponentSpecification",
        "qb:componentProperty": {
            "@id": "[PROPERTY_URI]"
        }
    },
```

Details of how codelists are implemented can be found in [codelists](#codelists).

### `[COMPONENT_TYPE] == "measure"`


If no `[PROPERTY_URI]` is provided, a URI which represents the column as an RDF property is coined.

```
[PROPERTY_URI] = [DATACUBE_URI]#measure/[KEBAB_NAME]
[DATATYPE] = decimal
[DATATYPE_URI] = http://www.w3.org/2001/XMLSchema#[DATATYPE]
```

The user cannot specify both a `measure` and a `measure_dimension`.

The user shouldn't specify a `[VALUE_URI]` related to the measure (though there may be some rare edge cases where it makes sense for a measure to point at an RDF resource, for example if the measure was of a time period).

The following two JSON structures should be added to the `tableSchema` and `qb:component` properties respectively.

```jsonc
// [1]
    {
        "name": "[COLUMN_NAME]",
        "titles": ["[COLUMN_TITLE]"],
        "datatype": "[DATATYPE]",
        "propertyUrl": "[PROPERTY_URI]"
    },
```

```jsonc
// [2]
    {
        "@id": "[COMPONENT_URI]",
        "qb:measure": {
            "@id": "[PROPERTY_URI]",
            "@type": "qb:MeasureProperty",
            "rdfs:range": {
                "@id": "[DATATYPE_URI]"
            },
        "rdfs:label": "[COLUMN_LABEL]",
        "rdfs:comment": "[COLUMN_DESCRIPTION]"
        },
        "@type": "qb:ComponentSpecification",
        "qb:componentProperty": {
            "@id": "[PROPERTY_URI]"
        }
    },
```

A measure type is defined and attached to every observation. 

```jsonc
// [1]
    {
        "name": "virtual_measure_type",
        "virtual": true,
        "propertyUrl": "http://purl.org/linked-data/cube#measureType",
        "valueUrl": "[PROPERTY_URI]"
    },
```

```jsonc
// [2]
    {
        "@id": "[COMPONENT_URI]",
        "qb:dimension": {
            "@id": "http://purl.org/linked-data/cube#measureType",
            "@type": "qb:DimensionProperty",
            "rdfs:range": {
                "@id": "http://purl.org/linked-data/cube#MeasureProperty"
            }
        },
        "@type": "qb:ComponentSpecification",
        "qb:componentProperty": {
            "@id": "http://purl.org/linked-data/cube#measureType"
        }
    },
```

- The user **may** specify a `[UNITS_URI]` relating to the measure.
- If the user specifies `[UNITS_URI]`, set `[UNITS_COMPONENT_URI] = [DATACUBE_URI]#component/unit`.

```jsonc
// [1]
    {
        "name": "virtual_units",
        "virtual": true,
        "propertyUrl": "http://purl.org/linked-data/sdmx/2009/attribute#unitMeasure",
        "valueUrl": "[UNITS_URI]"
    },
```

```jsonc
// [2]
    {
        "@id": "[UNITS_COMPONENT_URI]",
        "qb:attribute": {
            "@id": "http://purl.org/linked-data/sdmx/2009/attribute#unitMeasure",
            "@type": "qb:AttributeProperty"
        },
        "@type": "qb:ComponentSpecification",
        "qb:componentProperty": {
            "@id": "http://purl.org/linked-data/sdmx/2009/attribute#unitMeasure"
        }
    }
```

### `[COMPONENT_TYPE] == "measure_dimension"`

- If a `measure_dimension` column exists then a `measure_value` column must exist.
- The user **may not** specify both a `measure` and a `measure_dimension`.

```jsonc
// [1]
    {
        "name": "[COLUMN_NAME]",
        "titles": ["[COLUMN_TITLE]"],
        "propertyUrl": "http://purl.org/linked-data/cube#measureType",
        "valueUrl": "[PROPERTY_URI]"
    },
```

```jsonc
// [2]
    {
        "@id": "[COMPONENT_URI]",
        "qb:dimension": {
            "@id": "http://purl.org/linked-data/cube#measureType",
            "@type": "qb:DimensionProperty",
            "rdfs:range": {
                "@id": "http://purl.org/linked-data/cube#MeasureProperty"
            }
        },
        "@type": "qb:ComponentSpecification",
        "qb:componentProperty": {
            "@id": "http://purl.org/linked-data/cube#measureType"
        }
    },
```

The user must specify metadata for each of the measures which feature in their `measure_dimension` column.

```jsonc
// [2]
    {
        "@id": "[MEASURE_COMPONENT_URI]",
        "qb:measure": {
            "@id": "[MEASURE_URI]",
            "@type": "qb:MeasureProperty",
            "rdfs:range": {
                "@id": "[DATATYPE_URI]"
            },
        "rdfs:label": "[MEASURE_LABEL]",
        "rdfs:comment": "[MEASURE_DESCRIPTION]"
        },
        "@type": "qb:ComponentSpecification",
        "qb:componentProperty": {
            "@id": "[MEASURE_URI]"
        }
    },
```

### `[COMPONENT_TYPE] == "measure_value"`

Set `[MEASURE_URI]` to the `[PROPERTY_URI]` of the associated `measure_dimension` column.

```jsonc
// [1]
    {
        "name": "[COLUMN_NAME]",
        "titles": ["[COLUMN_TITLE]"],
        "datatype": "[DATATYPE]",
        "propertyUrl": "[MEASURE_URI]"
    },
```


### `[COMPONENT_TYPE] == "attribute"`

```jsonc
// [1]
    {
        "name": "[COLUMN_NAME]",
        "titles": ["[COLUMN_TITLE]"],
        "datatype": "[DATATYPE]",
        "propertyUrl": "[PROPERTY_URI]"
    },
```

```jsonc
    {
        "@id": "[COMPONENT_URI]",
        "qb:attribute": {
            "@id": "[PROPERTY_URI]",
            "@type": "qb:AttributeProperty",
            "rdfs:label": "[COLUMN_LABEL]",
            "rdfs:comment": "[COLUMN_DESCRIPTION]"
        },
        "@type": "qb:ComponentSpecification",
        "qb:componentProperty": {
            "@id": "[PROPERTY_URI]"
        }
    },
```

--------------------------------------------------------------------------------

### Observations 

Each row of the CSV will have metadata indicating its type as a `qb:Observation` and which `qb:DataSet` the observation belongs to, added as virtual columns.

```jsonc
// [1]
    {
        "name": "virtual_observation_dataset",
        "virtual": true,
        "propertyUrl": "http://purl.org/linked-data/cube#dataSet",
        "valueUrl": "[DATACUBE_URI]"
    },
    {
        "name": "virtual_observation_type",
        "virtual": true,
        "propertyUrl": "http://www.w3.org/1999/02/22-rdf-syntax-ns#type",
        "valueUrl": "http://purl.org/linked-data/cube#Observation"
    }
```

Each observation will have a URI coined as the concatenation of 

```
[OBSERVATION_URL] = [DATACUBE_URL]/[DIMENSION_1]/.../[DIMENSION_N]
```

Each dimension will be added as a foreign key constraint.

```jsonc
{
    //...
    "tableSchema": {
        //...
        "columns": [
            //...
        ],
        "aboutUrl": "[OBSERVATION_URL]",
        "primaryKeys": ["[DIMENSION_1]", ..., "[DIMENSION_N]"]
        //...
    }

```