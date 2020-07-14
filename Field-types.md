The `type` property will allow you to control how a field should behave.

The following field types are available:

| Type | Value |
|-|-|
| [Input](#input) | `'text' 'date' '...'` |
| [Checkbox](#checkbox) | `'checkbox'` |
| [Checkboxes](#checkbox) | `'checkboxes'` |
| [Entry select](#entry-select) | `'entry_select'` |
| [Fields](#fields) | `'fields'` |
| [File](#file) | `'file'` |
| [Image](#image) | `'image'` |
| [Model select](#model-select) | `'model_select'` |
| [Multi entry select](#multi-entry-select) | `'multi_entry_select'` |
| [Multi model select](#multi-model-select) | `'multi_model_select'` |
| [Multi select](#multi-select) | `'multi_select'` |
| [Radio](#Radio) | `'radio'` |
| [Radios](#Radio) | `'radios'` |
| [Select](#Select) | `'select'` |
| [Textarea](#Textarea) | `'textarea'` |

<br />

---

<br />

### Default

By default all fields will be handled by the [input](#input) field. This means this package will use this type whenever a value for `type` in the field configuration is used that has not been configured in the `cms.fields.classes` array.

<br />

---

<br />

### Input

Usage: `'type' => 'text'|'date'|...` <br />
Class: [`InputField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/InputField.php)

This field is focused on rendering an `<input>` element. It will use the value of `type` that has been configured in your field configuration as the `type` attribute of the `<input>` element.

`'type' => 'date'` will lead to `<input type="date">`. All possible input types could be found [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#%3Cinput%3E_types).

Remeber that this field is used as fallback when no other field type can be found in the configured `cms.fields.classes`.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `input_attributes` | array | An array that is used to pass on additional attributes to the rendered `<input>` element. All possible attributes could for example be found [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes). |


<br />

---

<br />

### Checkbox

Usage: `'type' => 'checkbox'` <br />
Class: [`CheckableField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/CheckableField.php)

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `inline` | bool | Determines if the label and input should be stacked vertically or horizontally. |

<br />

---

<br />

### Checkboxes

Usage: `'type' => 'checkboxes'` <br />
Class: [`CheckboxesField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/CheckboxesField.php)

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `inline` | bool | Determines if the label and input should be stacked vertically or horizontally. |

<br />

---

<br />

### Entry select

Usage: `'type' => 'entry_select'` <br />
Class: [`EntrySelectField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/EntrySelectField.php)

This field will render a `<select>` element with `<option>` that represent entries of the configured `entry_type`.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `entry_type` | string | A type of entry that is used to fetch from the database. |
| `input_attributes` | array | An array that is used to pass on additional attributes to the rendered `<select>` element. All possible attributes could for example be found [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#Attributes). |
| `list_item_label_key` | string | A string of a property name from the model that is used to display as option label. This value can be dot notated to retrieve deep properties. |
| `query_constraint` | callable | A callback that is used to alter the query that fetches records from the database. Eg: `'query_constraint' => function ($q) { $q->limit(15); }` |
<!-- Do not add documentation of `model_class` yet. It is not really possible yet to have a custom entry model class. -->

<br />

---

<br />

### Fields

Usage: `'type' => 'fields'` <br />
Class: [`FieldsField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/FieldsField.php)

A field that will render child fields.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `fields` | array | An array of fields configured exactly the same way as how one would do for entries. |

<br />

---

<br />

### File

Usage: `'type' => 'file'` <br />
Class: [`FileField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/FileField.php)

A field that will render an input where the user can select a file to upload.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `file_path` | string | A path to a directory in your default storage disk where the files should be stored. |

<br />

---

<br />

### Image

Usage: `'type' => 'image'` <br />
Class: [`ImageField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/ImageField.php)

A field that will render an input where the user can select an image to upload. The selected image is previewed.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `image_path` | string | A path to a directory in your default storage disk where the images should be stored. |
| `preview_height` | string\|integer | The max height of the container in which the image should be previewed. The image itself will be contained in the height of the container |
| `preview_width` | string\|integer | The max width of the container in which the image should be previewed. The image itself will be contained in the width of the container |

<br />

---

<br />

### Model select

Usage: `'type' => 'model_select'` <br />
Class: [`ModelSelectField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/ModelSelectField.php)

This field will render a `<select>` element with `<option>` that represent database records of the configured `model_class`.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `list_item_label_key` | string | A string of a property name from the model that is used to display as option label. This value can be dot notated to retrieve deep properties. |
| `input_attributes` | array | An array that is used to pass on additional attributes to the rendered `<select>` element. All possible attributes could for example be found [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#Attributes). |
| `model_class` | string | A class name of the model that is used to fetch records from the database |
| `query_constraint` | callable | A callback that is used to alter the query that fetches records from the database. Eg: `'query_constraint' => function ($q) { $q->limit(15); }` |

<br />

---

<br />

### Multi entry select

Usage: `'type' => 'multi_entry_select'` <br />
Class: [`MultiEntrySelectField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/MultiEntrySelectField.php)

A field that renders a dropdown where the user can select multiple entries. This field is a combination of the [entry select](#entry-select) and [multi select](#multi-select) fields.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `entry_type` | string | A type of entry that is used to fetch from the database. |
| `list_item_label_key` | string | A string of a property name from the model that is used to display as option label. This value can be dot notated to retrieve deep properties. |
| `query_constraint` | callable | A callback that is used to alter the query that fetches records from the database. Eg: `'query_constraint' => function ($q) { $q->limit(15); }` |
<!-- Do not add documentation of `model_class` yet. It is not really possible yet to have a custom entry model class. -->

<br />

---

<br />

### Multi model select

Usage: `'type' => 'multi_model_select'` <br />
Class: [`MultiModelSelectField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/MultiModelSelectField.php)

A field that renders a dropdown where the user can select multiple models. This field is a combination of the [model select](#model-select) and [multi select](#multi-select) fields.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `list_item_label_key` | string | A string of a property name from the model that is used to display as option label. This value can be dot notated to retrieve deep properties. |
| `model_class` | string | A class name of the model that is used to fetch records from the database |
| `query_constraint` | callable | A callback that is used to alter the query that fetches records from the database. Eg: `'query_constraint' => function ($q) { $q->limit(15); }` |

<br />

---

<br />

### Multi select

Usage: `'type' => 'multi_select'` <br />
Class: [`MultiSelectField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/MultiSelectField.php)

A field that renders a dropdown where the user can select multiple options.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `list` | array | An array of options that will be rendered in the dropdown where the key is the value that is being stored and the value is the label being displayed. |

<br />

---

<br />

### Radio

Usage: `'type' => 'radio'` <br />
Class: [`CheckableField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/CheckableField.php)

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `inline` | bool | Determines if the label and input should be stacked vertically or horizontally. |

<br />

---

<br />

### Radios

Usage: `'type' => 'radios'` <br />
Class: [`RadiosField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/RadiosField.php)

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `inline` | bool | Determines if the label and input should be stacked vertically or horizontally. |

<br />

---

<br />

### Select

Usage: `'type' => 'select'` <br />
Class: [`SelectField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/SelectField.php)

This field will render a `<select>` element with `<option>` elements that are configured in the `list` property.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `input_attributes` | array | An array that is used to pass on additional attributes to the rendered `<select>` element. All possible attributes could for example be found [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#Attributes). |
| `list` | array | An array of options that will be rendered as `<option>` elements where the key is the value that is being stored and the value is the label being displayed. |

<br />

---

<br />

### Textarea

Usage: `'type' => 'textarea'` <br />
Class: [`TextAreaField`](https://github.com/larawhale/cms/blob/master/src/app/Library/Fields/TextAreaField.php)

A field that will render a `<textarea>` element.

**Additional configuration**

This field allows additional configuration in the `config` property.

| Property | Type | Description |
|-|-|-|
| `input_attributes` | array | An array that is used to pass on additional attributes to the rendered `<textarea>` element. All possible attributes could for example be found [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#Attributes). |

<br />
