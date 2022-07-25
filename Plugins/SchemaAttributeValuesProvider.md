# `de.wwu.scdh.oxbytei.extensions.SchemaAttributeValuesProvider`

The plugin
`de.wwu.scdh.oxbytei.extensions.SchemaAttributeValuesProvider`
provides labelled entries for attribute values from possible values
defined in the XML schema. It is based on oXygen schema manager.

## Arguments

This plugin takes no arguments.

## sample configuration

```xml
        <plugin>
            <class>de.wwu.scdh.oxbytei.extensions.SchemaAttributeValuesProvider</class>
            <type>de.wwu.scdh.teilsp.services.extensions.ILabelledEntriesProvider</type>
            <configurations>
                <configuration>
                    <conditions>
                        <condition domain="context">true()</condition>
                        <condition domain="priority">10</condition>
                        <condition domain="nodeType">attributeValue</condition>
                        <condition domain="nodeName">*</condition>
                    </conditions>
                    <arguments/>
                </configuration>
            </configurations>
        </plugin>
```

