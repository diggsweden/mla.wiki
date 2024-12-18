```json
{
  "Display": [
    {
      "GroupNodes": true,
      "Id": "default", // A default view needs to be defined
      "Name": "Example",
      "Rules": [
        {
          "Color": "#ababab", // Color to assign the object when the rule applies
          "Equals": "true", // Property value to equal when the property is applied
          "Icon": "person_off", // Icon to apply to the entity 
          "PropertyTypeId": "propety_2",
          "TypeId": "entity_type"
        }
      ],
      "Show": [
        {
          "Color": "#54b946",
          "Icon": "person_fill",
          "LabelChart": "Person: {personE2} {personE3}", // Shown on the chart
          "LabelLong": "{personE1}\n{personE2} {personE3}", // Shown as description when hovering
          "LabelShort": "{personE2} {personE3}", // Short description shown in panels / timeline
          "Show": true, // Show or hide the entity for this view
          "TypeId": "person"
        }
      ]
    }
  ],
  "Domain": {
    "EntityTypes": [
      {
        "Attributes": [ // Attributes are shown in addition to the label, when the specified regex is matched
          {
            "Color": "#ababab",
            "PropertyTypeId": "prop_3",
            "Regex": "true",
            "ShowName": true, // display name of property in attribute
            "ShowValue": false // display value of property in attribute
          }
        ],
        "Description": "What is this entity",
        "GlobalType": "person",
        "MatchRules": [ // Rules for when this is the same as something on the chart (eg property that has id number is the same)
          {
            "PropertyTypeId": "id-prop",
            "Regex": "(?:19)?(\\d+)[-]?(\\d+)"
          }
        ],
        "Name": "Short name of the entity",
        "Properties": [
          {
            "TypeId": "id-prop",
            "Name": "Id number",
            "Description": "The unique id for the person",
            "FieldType": "String" // "String | Number | Boolean | Select | Date
          },
          {
            "TypeId": "gender-prop",
            "Name": "Gender",
            "Description": "Person gender",
            "FieldType": "Select",
            "FieldOptions": [
              {
                "Value": "M",
                "Name": "Man"
              },
              {
                "Value": "W",
                "Name": "Woman"
              },
              {
                "Value": "0",
                "Name": "Unknown"
              }
            ]
          }
        ],
        "TypeId": "person"
      }
    ],
    "LinkTypes": [
      {
        "AllowedRelations": [ // Specify what can be linked to and from
          {
            "FromEntityTypeId": "ABCD",
            "ToEntityTypeId": "ABCDEFGHIJKLMNOPQ"
          },
          {
            "FromEntityTypeId": "ABCDEFGHIJKLMNO",
            "ToEntityTypeId": "ABCDEFGHIJKLMNOPQ"
          },
          {
            "FromEntityTypeId": "ABCDEFGHIJKLMNOPQRSTUVWXYZABC",
            "ToEntityTypeId": "ABCDEFGHIJKLM"
          }
        ],
        "Attributes": [], // Same as entity
        "Description": "ABCDEFGHIJKLMNOPQRSTUVWXYZA",
        "GlobalType": "ABCDEFGHIJKLMNOPQRSTUVWX",
        "Id": "ABCDEFGHIJKLMNOPQRS",
        "Internal": true,
        "MatchRules": [], // Same as entity
        "Name": "ABCDEFGHIJKLMNOPQRSTUVWX",
        "Properties": [],
        "TypeId": "ABCDEFGHIJKL"
      }
    ],
    "EventTypes": [ // Events are occurences that happen, that can be counted or summed as links (eg. transfer of money)
      {
        "Generate": [
          {
            "LinkFrom": [
              {
                "EntityPropertyTypeId": "id-prop",
                "PropertyTypeId": "money-sum", // id of the property on the generated link
                "TypeId": "person"
              }
            ],
            "LinkTo": [
              {
                "EntityPropertyTypeId": "id-prop",
                "PropertyTypeId": "money-sum", // id of the property on the generated link
                "TypeId": "person"
              }
            ],
            "Properties": [
              {
                "TypeId": "EV1GP21",
                "Action": "sum",
                "Name": "Sum",
                "FieldType": "Number",
                "Description": "Total value of transactions",
                "TargetPropertyTypeId": "EV1P1"
              },
              {
                "TypeId": "EV1GP22",
                "Action": "count",
                "Name": "Count",
                "FieldType": "Number",
                "Description": "Total number of transactions"
              }
            ],
            "TypeId": "event-link-1"
          }
        ],
        "Name": "ABCDEFGHIJKLMNOPQR",
        "Properties": [
          {
            "TypeId": "EV1P2",
            "Name": "From",
            "Description": "From person",
            "FieldType": "String"
          },
          {
            "TypeId": "EV1P3",
            "Name": "To",
            "Description": "To person",
            "FieldType": "String"
          },
          {
            "TypeId": "EV1P1",
            "Name": "amount",
            "Description": "amouint in currency",
            "FieldType": "number"
          }
        ],
        "TypeId": "ev-transaction"
      }
    ]
  },
  "Language": "en", // currently supports sv and en
  "Integrations": {
    "Import": [
      {
        "Description": "Describe the import function",
        "Icon": "outlined_person_search",
        "Id": "import-data",
        "Name": "Data import",
        "TransformFunction": "global_special_function" // Use plugins to run js code to modify incoming data to MLA format
      }
    ],
    "Save": [
      {
        "Description": "Save to file",
        "Id": "save-fn",
        "Name": "Save to API",
        "Url": "internal-api.se/api/save-file"
      }
    ],
    "Search": [
      {
        "Description": "First api function",
        "Icon": "icon_first",
        "Id": "search-1",
        "Name": "First",
        "InTransform": "global_transfrom_in", // optional: transform incoming data from the API
        "OutTransform": "global_transform_out", // optional: transform the outgoing data to the API
        "Parameters": {
          "EntityConfiguration": "AND", // Specify if and or or is used
          "EntityTypes": [
            {
              "TypeId": "person",
              "Min": 1,
              "Max": 3
            }
          ],
          "GeoData": true
        },
        "RequestFunction": "global_request", // optional: use instead of URL to import using plugin js code 
        "Url": "internal-api.se/search"
      },
      {
        "Description": "Second api function",
        "Icon": "icon_second",
        "Id": "search-2",
        "Name": "Second",
        "Parameters": {
          "Form": {
            "Fields": [
              {
                "TypeId": "name",
                "Name": "Name",
                "FieldType": "String" // String | Number | Date | Boolean | Select
              }
            ]
          },
          "Url": "internal-api.se/search-by-name"
        }
      }
    ]
  },
  "MapConfiguration": { // Optional
    "Layers": [
      {
        "Attribution": "ABCDEFGHIJKLMNOPQRSTU",
        "Format": "ABCD",
        "Layers": "ABCDEFGHIJ",
        "Name": "ABCDEFGHIJKLMNOPQRSTUVWX",
        "Transparent": false,
        "Url": "ABCDEFGHIJKLMNOPQRSTU",
        "Version": "ABCDEFGHIJKLMNOPQRSTUVWXYZAB"
      }
    ],
    "MapLayers": [
      {
        "Attribution": "ABCDEFGHIJKLMNOPQ",
        "MaxZoom": 0.0,
        "MinZoom": 0.0,
        "Name": "ABCDEFGHIJKLMNOPQRS",
        "SubDomains": [
          "ABCDEFG",
          "ABCDEFGHIJKLMNOPQRSTUVWXYZABC",
          "ABCDEFGHIJKLMNOP",
          "ABCDEFGHIJKLMNOPQRSTUVWXYZAB",
          "ABCDEFGHIJKLM",
          "ABCDEFGHIJKL"
        ],
        "TMS": true,
        "Url": "ABCDEFGHIJKLMNOPQRST"
      }
    ],
    "WmsMapLayers": [
      {
        "Attribution": "ABCDEFGHIJKLMNOPQ",
        "Format": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
        "Layers": "ABCDEFGHIJKLMNOPQRSTUV",
        "Name": "ABCDEFGHIJKLMNOPQRSTUVW",
        "Transparent": true,
        "Url": "ABCDEFGHI",
        "Version": "ABCDEFGHIJKLMNOPQRSTU"
      }
    ]
  },
  "Menu": { // optional: use to override default values
    "Analysis": {
      "CommunityPreview": false,
      "SnaPreview": false
    },
    "Archive": {
      "Import": true,
      "Show": true
    },
    "Draw": {
      "Show": true
    },
    "Search": {
      "Show": true
    },
    "Start": {
      "Create": false,
      "Tools": true,
      "Undo": true,
      "ViewAll": false
    }
  },
  "Plugins": [ // link to js files to expose global functions
    "my-script.js"
  ],
  "Open": "file", // save to file or remote
  "Save": "file", // save to file or remote
  "SaveImage": "file", // save to file or remote
  "Theme": {
    "CustomContourColorPicklist": [
      {
        "Color": "#add8e6",
        "Name": "Special color"
      }
    ],
    "CustomIconColorPicklist": [
      {
        "Color": "#add8e6",
        "Name": "Special color"
      }
    ],
    "Icon": "#ffa500", // default icon color
    "Primary": "#ffa500", // default app color
    "Secondary": "#ffa500" // secondary app color
  },
  "TimeAnalysis": { // optional: entity to use for time analyusis
    "PhaseAnalysis": {
      "EntityTypeId": "ABCDEFGHIJKLMNOPQRSTU",
      "LinkPropertyId": "ABCDEFGHIJK",
      "LinkTypeId": "ABCDEFGHIJKLMN"
    }
  },
  "Version": "ABCDEFGHIJKLM",
  "Workflows": [ // optional: workflow configuration
    {
      "Actions": [
        {
          "ActionParameters": {},
          "ActionType": "RunQuery",
          "Description": "ABCDEFGHIJKLMNOP",
          "Icon": "ABCDEFGHIJKLMNOPQ",
          "Id": "ABCDEFGHIJK",
          "Name": "ABCDEFGHI"
        },
      ],
      "Id": "ABCDEFGHIJKLMNOP",
      "Name": "ABCDEFGHIJKLMNO",
      "ShowProgress": false
    }
  ]
}
```