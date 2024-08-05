## Philosophy

You can read about the principles and concepts driving the development
of oXbytei in the comparison with [ediarum](ediarum).

## Usage and Customization #

[![apparatus](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/sheetsscript-24.png)](Apparatus)
[![select witness](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/sheetsquestion-24.png)](Apparatus#select-witness)
[![annotate](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/annotate-24.png)](Annotations)
[![language](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/lang-24.png)](Language)
[![person](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/person-24.png)](Persons)
[![place](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/pin-24.png)](Places)
[![bibref](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/bibref-24.png)](Bibliography)
[![attribute](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/attribute-editor-24.png)](Attributes)

<!--
[![](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/-24.png)]() 
-->

## Usage ##

- [![Apparatus](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/sheetsscript-24.png)](Apparatus)
  [Critical apparatus](Apparatus)

- [![annotate](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/annotate-24.png)](Annotations)
  [Interpretative annotations](Annotations)

- [![language](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/lang-24.png)](Language)
  [Selecting language](Language)

- [![person](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/person-24.png)](Persons)
  [Linking persons](Persons)

- [![place](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/pin-24.png)](Places)
  [Linking places](Places)
  
- [![bibref](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/bibref-24.png)](Bibliography)
  [Bibliographic references](Bibliography)

- [![attribute](https://raw.githubusercontent.com/SCDH/oxbytei/main/framework/frameworks/oxbytei/images/attribute-editor-24.png)](Attributes)
  [Schema Attribute Editor](Attributes)


- [Keeping the header up to date](Update_Header)


## Messages ##

![rolling back message](images/rollback.png)

Most of oXbytei's actions are chains of atomized manipulations of the
document. When pressing *Cancel* on a user interaction, it is
desirable to stop this whole chain of actions and to roll back to the
state before the chain was started. Since oXygen does not have a
transaction mechanism, there is no other possibility than throwing an
exception to halt the chain an roll back. This **rolling back**
message is the error message. It is intended. Just click OK.


## Customization ##

- [Customzing the configuration file](Configuration)
- [Plugins](Plugins)
- [Operations](Operations)

## Example files ##

Take a look at the folder
[`frameworks/oxbytei/samples`](https://github.com/SCDH/oxbytei/tree/main/framework/frameworks/oxbytei/samples)
for sample resources. Download them and play on fatherandson.xml.

