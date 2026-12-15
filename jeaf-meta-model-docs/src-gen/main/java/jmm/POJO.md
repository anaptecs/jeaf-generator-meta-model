---
title: "UML Modeling Guide"
subtitle: "Stereotype «POJO»"
toc: false
menubar: jmm_menu
---

# Stereotype `«POJO»`
Stereotype `«POJO»` can be used to model a POJO (Plain old Java object). It depends on your individual programming model what POJOs will be used for. 

<br>

| **Stereotype**          | `«POJO»` | |
| ----------------------- | -------------- | |
| **Applicable Elements** | `Class`        |
| **Tagged Values**       |                       |                                                                                                                                                                                                          |
| **Name**                | **Type**              | **Description**                                                                                                                                                                                          |
| `hasCustomImplementation`   | `Boolean` | Tagged value can be used to define if the class has some custom implementation. If set to `true` then a base class with all the information from the UML model will be generated and an empty class for the custom implementation |
| `hasCustomSerialization`   | `Boolean` | Tagged value can be used to define that a classes has a custom serialization mechanism. |
| `customizeGenericBuilder`   | `Boolean` | Tagged value can be used to further customize the generated generic builder. This e.g. allows to add custom operations to a generated builder.<br><br>This option only becomes active if a class has a custom implementation. |
| `compositeDataType`   | `Boolean` | Tagged value can be used to mark the class as composite data type. A composite data type consists of several properties in Java but is represented as a single String, e.g. in JSON or as REST path or query parameter.<br><br>If Maven plugin parameter `generatePublicObjectView` is `true`, the class contains only this String representation (field named by `compositeDataTypePublicFieldName`) instead of its properties. Otherwise the properties are generated and the generated REST controllers convert between the String representation and the object.<br><br>Default value: `false` |
| `compositeDataTypePublicFieldName`   | `String` | Tagged value defines the name of the String field that holds the representation of a composite data type. Getter, setter and builder are named after it.<br><br>Only relevant if `compositeDataType` is `true` and Maven plugin parameter `generatePublicObjectView` is set. |
| `compositeDataTypeReadonly`   | `Boolean` | Tagged value defines whether the String representation of a composite data type can be changed after the object was created. If set to `true` the field is `final` and no setter is generated.<br><br>Only relevant if `compositeDataType` is `true`.<br><br>Default value: `true` |
| `compositeDataTypeCustomSerialization`   | `Boolean` | Tagged value can be used to define that a composite data type converts between its properties and its String representation with own code. If set to `true` the class gets the operations `serialize()` and `deserialize(String)`, which have to be implemented in the custom implementation of the class.<br><br>Only relevant if `compositeDataType` is `true`.<br><br>Default value: `false` |
| `technicalBaseClass`   | `Boolean` | Tagged value can be used to mark a class as technical base class. A technical base class only provides common properties or behavior for its subclasses and is not part of the type hierarchy from a JSON / OpenAPI perspective: polymorphism (type information and subtype mapping) starts at its direct subclasses.<br><br>If set to `true` then the type information for polymorphism (Jackson annotations `@JsonTypeInfo` and `@JsonSubTypes` as well as the discriminator in OpenAPI) is not generated for this class but for its direct subclasses that have subclasses themselves. Thus each of these subclasses acts as top level element of its own type hierarchy.<br><br>Default value: `false` |
| `readOnly`   | `Boolean` | Tagged value can be used to make the class read-only. If set to `true` all its properties are generated as `final` fields without setters, so their values can only be set when the object is created with its builder.<br><br>Maven plugin parameter `generateImmutableClasses` does this for all POJOs.<br><br>Default value: `false` |
| `validateOnBuild`   | `Boolean` | Tagged value defines whether objects of the class are validated when they are created. If set to `true` method `build()` of the generated builder validates the new object (Bean Validation) before it is returned.<br><br>Maven plugin parameter `generateObjectValidationInBuilder` does this for all classes.<br><br>Default value: `false` |
| `ofMethod`   | `OfMethodType` | Tagged value defines whether the class gets a static operation `of(...)` that creates an object from the passed values, and which properties it takes (including those of superclasses):<br><br>- `DEFAULT`: as defined by Maven plugin parameter `generateOfOperation` (for «OpenAPIDataType» `generateOfOperationForOpenAPIDataType`), with the required properties<br>- `NONE`: no `of(...)` operation<br>- `REQUIRED_PROPERTIES`: `of(...)` with the required properties (lower multiplicity of at least 1, or «NotNull», «NotEmpty», «NotBlank»)<br>- `ALL_PROPERTIES`: `of(...)` with all properties<br><br>Default value: `DEFAULT` |
| `suppressSubtypesMapping`   | `Boolean` | Tagged value can be used to suppress the generation of the subtype mapping (`@JsonSubTypes`) on the top-level class of a class hierarchy. The type information is still generated. This is useful if subtypes are registered elsewhere, e.g. because they are defined in another module.<br><br>Default value: `false` |
| `ignoreUnknownSubtypes`   | `TriState` | Tag can be used to define if unknown subtypes should be ignored during Jackson deserialization of the `«POJO»`.<br><br>This information is only relevant during Jackson deserialization when no explicit type mapping is available for the detected type. A typical scenario is when the client and server use different versions of the same API and a new class has been introduced into an existing class hierarchy.<br><br>In addition to this tag here, it is also possible to control behavior using stereotype `«JSONDefaultImpl»`. |

<br>

For further information please refer to:
- [How to model POJOs](/uml-modeling-guide/how-tos/how-to-model-pojos)
- [Generating Code for POJOs](/developer-guide/code-for-pojos)


<br>

<div style="text-align: right"><code>Generated by JEAF Generator</code></div>

    