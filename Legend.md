Displays a legend with signal labels and colors. The legend can be used to enable/disable specific signals.

## Properties
- **`label`**: *string* – the legend box label
- **`labelClassName`*string*: ** – name of the CSS class to use for rendering the legend label, defaults to "h4"
- **`configPath`**: *string[]* [R] – an array of field names that represent the "path" to a field (through the panel configuration object) containing the value of the configuration parameter describing signals.
- **`structure`**: *[ Node, ..., Node, Leaf ]* – describes how to access signal properties from elements of an array referred to by `configPath`. The structure array can contain zero or more *Node* objects preceding exactly one *Leaf* object. The *Node* objects describe a path to the *Leaf* object, while the *Leaf* object describes how to get the signal label, color, and selection state from an element of the array.
  - *Node*:
    - `childrenAttr`: *string* – name of the attribute in the configuration that leads either to the next *Node* or to the *Leaf* element.
  - *Leaf*:
    - `labelFn`: *(object) => string* – function that maps a configuration entry to signal label to be shown in the legend.
    - `labelAttr`: *string* – name of the configuration attribute holding the signal label, defaults to `"label"`. Only used if `labelFn` is undefined.
    - `colorFn`: *(object) => d3-color.color* – function that maps a configuration entry to signal color to be shown in the legend.
    - `colorAttr`: *string* – name of the configuration attribute holding the signal color, defaults to `"color"`. Only used if `colorFn` is undefined.
    - `selectionAttr`: *string* – name of the configuration attribute holding the signal selection state, defaults to "enabled".
- **`withSelector`**: *boolean* – displays a checkbox next to signal color and label, which allows any signal to be selected or unselected for display. Defaults to `false`.
- **`withConfigurator`**: *boolean* – allows the editing of the part of the panel configuration related to signal selection. If set to `true`, the `Legend` component must be provided with the definition of the configuration value (`configSpec`), which must match the respective part in the template configuration. 
- **`configSpec`**: *object* – [template parameter specifier object](Template-Parameters) describing signal properties such as label, color, and selection state.
- **`rowClassName`**: *string* – name of the CSS class to use for rendering legend rows, defaults to "col-12"