``` 
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "definitions": {
        "EventPropertyAction": {
            "enum": [
                "average",
                "count",
                "join",
                "sum"
            ],
            "type": "string"
        },
        "FieldType": {
            "enum": [
                "Boolean",
                "Date",
                "File",
                "Multiline",
                "Number",
                "Select",
                "String"
            ],
            "type": "string"
        },
        "IAction": {
            "properties": {
                "ActionParameters": {
                    "anyOf": [
                        {
                            "$ref": "#/definitions/IQueryAction"
                        },
                        {
                            "$ref": "#/definitions/IQueryAdd"
                        },
                        {
                            "$ref": "#/definitions/IChangeLayout"
                        },
                        {
                            "$ref": "#/definitions/IDelay"
                        }
                    ]
                },
                "ActionType": {
                    "enum": [
                        "Add",
                        "ChangeLayout",
                        "CloseDialog",
                        "Delay",
                        "RunQuery"
                    ],
                    "type": "string"
                },
                "Description": {
                    "type": "string"
                },
                "Icon": {
                    "type": "string"
                },
                "Id": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IAnalysisMenuConfiguration": {
            "properties": {
                "CommunityPreview": {
                    "type": "boolean"
                },
                "SnaPreview": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IArchiveMenuConfiguration": {
            "properties": {
                "Import": {
                    "type": "boolean"
                },
                "Show": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IAttribute": {
            "properties": {
                "Color": {
                    "type": "string"
                },
                "PropertyTypeId": {
                    "type": "string"
                },
                "Regex": {
                    "type": "string"
                },
                "ShowName": {
                    "type": "boolean"
                },
                "ShowValue": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IBaseViewConfiguration": {
            "properties": {
                "Color": {
                    "type": "string"
                },
                "Icon": {
                    "type": "string"
                },
                "LabelChart": {
                    "type": "string"
                },
                "LabelLong": {
                    "type": "string"
                },
                "LabelShort": {
                    "type": "string"
                },
                "Level": {
                    "type": "number"
                },
                "Show": {
                    "type": "boolean"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IChangeLayout": {
            "properties": {
                "LayoutId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IColor": {
            "properties": {
                "Color": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IDelay": {
            "properties": {
                "ms": {
                    "type": "number"
                }
            },
            "type": "object"
        },
        "IDrawMenuConfiguration": {
            "properties": {
                "Show": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IEntityConfiguration": {
            "properties": {
                "Attributes": {
                    "items": {
                        "$ref": "#/definitions/IAttribute"
                    },
                    "type": "array"
                },
                "Coordinates": {
                    "properties": {
                        "lat": {
                            "type": "number"
                        },
                        "lng": {
                            "type": "number"
                        }
                    },
                    "type": "object"
                },
                "Description": {
                    "type": "string"
                },
                "GlobalType": {
                    "type": "string"
                },
                "Id": {
                    "type": "string"
                },
                "Internal": {
                    "type": "boolean"
                },
                "MatchRules": {
                    "items": {
                        "$ref": "#/definitions/IMatchRule"
                    },
                    "type": "array"
                },
                "Name": {
                    "type": "string"
                },
                "Properties": {
                    "items": {
                        "$ref": "#/definitions/IPropertyConfiguration"
                    },
                    "type": "array"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IEntityTypeConfiguration": {
            "properties": {
                "Max": {
                    "type": "number"
                },
                "Min": {
                    "type": "number"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IEventConfiguration": {
            "properties": {
                "Generate": {
                    "items": {
                        "$ref": "#/definitions/IEventOperation"
                    },
                    "type": "array"
                },
                "GlobalType": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "Properties": {
                    "items": {
                        "$ref": "#/definitions/IPropertyConfiguration"
                    },
                    "type": "array"
                },
                "Source": {
                    "type": "string"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IEventOperation": {
            "properties": {
                "LinkFrom": {
                    "items": {
                        "$ref": "#/definitions/IEventTarget"
                    },
                    "type": "array"
                },
                "LinkTo": {
                    "items": {
                        "$ref": "#/definitions/IEventTarget"
                    },
                    "type": "array"
                },
                "Properties": {
                    "items": {
                        "$ref": "#/definitions/IEventPropertyAction"
                    },
                    "type": "array"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IEventPropertyAction": {
            "properties": {
                "Action": {
                    "$ref": "#/definitions/EventPropertyAction"
                },
                "Description": {
                    "type": "string"
                },
                "FieldType": {
                    "$ref": "#/definitions/FieldType"
                },
                "GlobalType": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "TargetPropertyTypeId": {
                    "type": "string"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IEventTarget": {
            "properties": {
                "EntityPropertyTypeId": {
                    "type": "string"
                },
                "PropertyTypeId": {
                    "type": "string"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IFormConfiguration": {
            "properties": {
                "Fields": {
                    "items": {
                        "$ref": "#/definitions/IPropertyConfiguration"
                    },
                    "type": "array"
                }
            },
            "type": "object"
        },
        "IImportConfiguration": {
            "properties": {
                "Description": {
                    "type": "string"
                },
                "Icon": {
                    "type": "string"
                },
                "Id": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "TransformFunction": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "ILinkConfiguration": {
            "properties": {
                "AllowedRelations": {
                    "items": {
                        "$ref": "#/definitions/ILinkRelationConfiguration"
                    },
                    "type": "array"
                },
                "Attributes": {
                    "items": {
                        "$ref": "#/definitions/IAttribute"
                    },
                    "type": "array"
                },
                "Description": {
                    "type": "string"
                },
                "GlobalType": {
                    "type": "string"
                },
                "Id": {
                    "type": "string"
                },
                "Internal": {
                    "type": "boolean"
                },
                "MatchRules": {
                    "items": {
                        "$ref": "#/definitions/IMatchRule"
                    },
                    "type": "array"
                },
                "Name": {
                    "type": "string"
                },
                "Properties": {
                    "items": {
                        "$ref": "#/definitions/IPropertyConfiguration"
                    },
                    "type": "array"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "ILinkRelationConfiguration": {
            "properties": {
                "FromEntityTypeId": {
                    "type": "string"
                },
                "ToEntityTypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IMapConfiguration": {
            "properties": {
                "Layers": {
                    "items": {
                        "$ref": "#/definitions/WmsConfiguration"
                    },
                    "type": "array"
                },
                "MapLayers": {
                    "items": {
                        "$ref": "#/definitions/TileConfiguration"
                    },
                    "type": "array"
                },
                "WmsMapLayers": {
                    "items": {
                        "$ref": "#/definitions/WmsConfiguration"
                    },
                    "type": "array"
                }
            },
            "type": "object"
        },
        "IMatchRule": {
            "properties": {
                "PropertyTypeId": {
                    "type": "string"
                },
                "Regex": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IMenuConfiguration": {
            "properties": {
                "Analysis": {
                    "$ref": "#/definitions/IAnalysisMenuConfiguration"
                },
                "Archive": {
                    "$ref": "#/definitions/IArchiveMenuConfiguration"
                },
                "Draw": {
                    "$ref": "#/definitions/IDrawMenuConfiguration"
                },
                "Search": {
                    "$ref": "#/definitions/ISearchMenuConfiguration"
                },
                "Start": {
                    "$ref": "#/definitions/IStartMenuConfiguration"
                }
            },
            "type": "object"
        },
        "IParameterConfiguration": {
            "properties": {
                "EntityConfiguration": {
                    "enum": [
                        "AND",
                        "OR"
                    ],
                    "type": "string"
                },
                "EntityTypes": {
                    "items": {
                        "$ref": "#/definitions/IEntityTypeConfiguration"
                    },
                    "type": "array"
                },
                "Form": {
                    "$ref": "#/definitions/IFormConfiguration"
                },
                "GeoData": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IPhaseConfiguration": {
            "properties": {
                "EntityTypeId": {
                    "type": "string"
                },
                "LinkPropertyId": {
                    "type": "string"
                },
                "LinkTypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IPropertyConfiguration": {
            "properties": {
                "Description": {
                    "type": "string"
                },
                "FieldOptions": {
                    "items": {
                        "$ref": "#/definitions/IPropertyValueSelect"
                    },
                    "type": "array"
                },
                "FieldType": {
                    "$ref": "#/definitions/FieldType"
                },
                "FieldValidation": {
                    "type": "string"
                },
                "GlobalType": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "Required": {
                    "type": "boolean"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IPropertyValueSelect": {
            "properties": {
                "Name": {
                    "type": "string"
                },
                "Value": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IQueryAction": {
            "properties": {
                "InputType": {
                    "enum": [
                        "Chart",
                        "Selection",
                        "Workflow"
                    ],
                    "type": "string"
                },
                "QueryId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IQueryAdd": {
            "properties": {
                "Filters": {
                    "items": {
                        "type": "string"
                    },
                    "type": "array"
                }
            },
            "type": "object"
        },
        "IQueryIntegration": {
            "properties": {
                "Description": {
                    "type": "string"
                },
                "Icon": {
                    "type": "string"
                },
                "Id": {
                    "type": "string"
                },
                "InTransform": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "OutTransform": {
                    "type": "string"
                },
                "Parameters": {
                    "$ref": "#/definitions/IParameterConfiguration"
                },
                "RequestFunction": {
                    "type": "string"
                },
                "Url": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IRuleConfiguration": {
            "properties": {
                "Color": {
                    "type": "string"
                },
                "Equals": {
                    "type": "string"
                },
                "Icon": {
                    "type": "string"
                },
                "PropertyTypeId": {
                    "type": "string"
                },
                "TypeId": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "ISaveIntegration": {
            "properties": {
                "Description": {
                    "type": "string"
                },
                "Id": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "Url": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "ISearchMenuConfiguration": {
            "properties": {
                "Show": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IStartMenuConfiguration": {
            "properties": {
                "Create": {
                    "type": "boolean"
                },
                "Tools": {
                    "type": "boolean"
                },
                "Undo": {
                    "type": "boolean"
                },
                "ViewAll": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IThemeConfiguration": {
            "properties": {
                "CustomContourColorPicklist": {
                    "items": {
                        "$ref": "#/definitions/IColor"
                    },
                    "type": "array"
                },
                "CustomIconColorPicklist": {
                    "items": {
                        "$ref": "#/definitions/IColor"
                    },
                    "type": "array"
                },
                "Icon": {
                    "type": "string"
                },
                "Primary": {
                    "type": "string"
                },
                "Secondary": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "IViewConfiguration": {
            "properties": {
                "GroupNodes": {
                    "type": "boolean"
                },
                "Id": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "Rules": {
                    "items": {
                        "$ref": "#/definitions/IRuleConfiguration"
                    },
                    "type": "array"
                },
                "Show": {
                    "items": {
                        "$ref": "#/definitions/IBaseViewConfiguration"
                    },
                    "type": "array"
                },
                "ShowLinks": {
                    "type": "boolean"
                }
            },
            "type": "object"
        },
        "IWorkflowConfiguration": {
            "properties": {
                "Actions": {
                    "items": {
                        "$ref": "#/definitions/IAction"
                    },
                    "type": "array"
                },
                "Id": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "ShowProgress": {
                    "type": [
                        "number",
                        "boolean"
                    ]
                }
            },
            "type": "object"
        },
        "Record<string,string>": {
            "type": "object"
        },
        "TileConfiguration": {
            "properties": {
                "Attribution": {
                    "type": "string"
                },
                "MaxZoom": {
                    "type": "number"
                },
                "MinZoom": {
                    "type": "number"
                },
                "Name": {
                    "type": "string"
                },
                "SubDomains": {
                    "items": {
                        "type": "string"
                    },
                    "type": "array"
                },
                "TMS": {
                    "type": "boolean"
                },
                "Url": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "WmsConfiguration": {
            "properties": {
                "Attribution": {
                    "type": "string"
                },
                "Format": {
                    "type": "string"
                },
                "Layers": {
                    "type": "string"
                },
                "Name": {
                    "type": "string"
                },
                "Transparent": {
                    "type": "boolean"
                },
                "Url": {
                    "type": "string"
                },
                "Version": {
                    "type": "string"
                }
            },
            "type": "object"
        }
    },
    "properties": {
        "Display": {
            "items": {
                "$ref": "#/definitions/IViewConfiguration"
            },
            "type": "array"
        },
        "Domain": {
            "properties": {
                "EntityTypes": {
                    "items": {
                        "$ref": "#/definitions/IEntityConfiguration"
                    },
                    "type": "array"
                },
                "EventTypes": {
                    "items": {
                        "$ref": "#/definitions/IEventConfiguration"
                    },
                    "type": "array"
                },
                "LinkTypes": {
                    "items": {
                        "$ref": "#/definitions/ILinkConfiguration"
                    },
                    "type": "array"
                }
            },
            "type": "object"
        },
        "Icons": {
            "$ref": "#/definitions/Record<string,string>"
        },
        "Integrations": {
            "properties": {
                "Import": {
                    "items": {
                        "$ref": "#/definitions/IImportConfiguration"
                    },
                    "type": "array"
                },
                "Save": {
                    "items": {
                        "$ref": "#/definitions/ISaveIntegration"
                    },
                    "type": "array"
                },
                "Search": {
                    "items": {
                        "$ref": "#/definitions/IQueryIntegration"
                    },
                    "type": "array"
                }
            },
            "type": "object"
        },
        "Language": {
            "type": "string"
        },
        "MapConfiguration": {
            "$ref": "#/definitions/IMapConfiguration"
        },
        "Menu": {
            "$ref": "#/definitions/IMenuConfiguration"
        },
        "Open": {
            "type": "string"
        },
        "Plugins": {
            "items": {
                "type": "string"
            },
            "type": "array"
        },
        "Save": {
            "type": "string"
        },
        "SaveImage": {
            "type": "string"
        },
        "Theme": {
            "$ref": "#/definitions/IThemeConfiguration"
        },
        "TimeAnalysis": {
            "properties": {
                "PhaseAnalysis": {
                    "$ref": "#/definitions/IPhaseConfiguration"
                }
            },
            "type": "object"
        },
        "Version": {
            "type": "string"
        },
        "Workflows": {
            "items": {
                "$ref": "#/definitions/IWorkflowConfiguration"
            },
            "type": "array"
        }
    },
    "type": "object"
}
```