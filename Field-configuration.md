
Fields can be seen as the properties of an entry. Fields keep track of the value, how they are validated, how the input field should be rendered in the user interface and much more.

### Example

Field configurations are added to an entry configuration.

A typical field configuration for an entry would look something like this:

```php
[
    'key' => 'title',
    'type' => 'text',
    'config' => [
        'label' => 'The title of the post',
        'rules' => 'required|string|max:191',
    ],
],
```

#### Properties

The following properties can be used to configure any field. More properties can be available in the `config` property depending on the `type`.

| Property | Type | Description |
|----------|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `key` | string | **required** The value if this property is used as an identifier and should be unique within the same type of entry. This means you can have the same value for `key` in different type of entries. The value of this property will also be used as the accessor on the entry in your blade view. In this case that could be `$entry->title`, but more about this in the [rendering an entry](#rendering-an-entry) section. |
| `type` | string | **required** The type property is an indicator for the package which type of field it is handling. According to the value it might render a different input field or store the value in a different way. By default this value will be used as the `type` value attribute of an `input` element. However it is also possible to create your own custom types, more about this in the [field types](#field-types) section. |
| `config` | array | A configuration array that can contain multiple other properties that should help the application to handle the field. |
| `config.label` | string | This property will be used to display to the user, it is the label of the field. The package will try to translate this value, so a value like `inputs.title.label` might be translated. |
| `config.rules` | array | The value of the rules will be used to validate the input the user has given during creating or updating an entry. The rules are written exactly the same way as you are used to in a Laravel application. This means you could use custom rules, closures or other <a href="https://laravel.com/docs/master/validation" target="_blank">validation features</a> Laravel supplies. |


# DO NOT FORGET `INPUT_ATTRIBTUES`

### Field types

The `type` property will allow you to control how a field should behave.

#### Default field

By default all fields will be handled by the `InputField` class. This field class will render an `input` element with the value of `type` as its `type` attribute. This "default" field can be configured by changing the `cms.fields.classes.default` configuration.

#### Custom field

It is possible to create your own custom field classes. You might for example wish to render a more complex input field in the user interface or do some additional things during the saving to the database.

This can be done by creating a class that implements the `AbstractFieldInterface` and adding it to the `cms.fields.classes` configuration array. There is an `AbstractField` class available that implements all the interface methods except `renderInput`. Another option would be to extend from other existing field classes that might already have some implementations you need, `InputField` for example.

Example:

Write a custom field that renders a different view as input and does some additional things during the saving to the database.

```php
// app\Library\Fields\CustomField.php

namespace App\Library\Fields;

use LaraWhale\Cms\Library\Fields\AbstractField

class CustomField extends AbstractField
{
    /**
     * Returns a rendered input.
     *
     * @return string
     */
    public function renderInput(): string
    {
        // Render a custom view.
        return render('custom.field', [
            'value' => $this->inputValue(),
            ...,
        ]);
    }

    /**
     * Saves the field to the database.
     *
     * @param  \LaraWhale\Cms\Models\Entry  $entryModel
     * @param  mixed  $value
     * @return self
     */
    public function save(EntryModel $entryModel, $value): self
    {
        // Do some additional things before saving.

        return parent::save($entryModel, $value);
    }
}
```

Add the custom field class to the classes array of the fields configuration. In this array the key will be the `type` you use during your field configuration, where the value is a string of your class name.

```php
// config/cms.php

return [
    ...,
    'fields' => [
        'classes' => [
            'custom_field' => App\Library\Fields\CustomField::class,
        ],
    ],
    ...,
];

```

Use your newly created field in your entries configuration by using your new type in the `type` property.

```php
// resources/enties/my_entry.php

return [
    ...,
    'fields' => [
        [
            'key' => 'my_custom_field',
            'type' => 'custom_field',
        ],
    ],
];
```

Your new field will now be visible in the user interface and will do additional things during the saving to the database.
