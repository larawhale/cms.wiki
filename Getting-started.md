The following will help you install and start using the package.

# Installation

## Requirements

Before you can install you make sure your system meets the following requirements:

- `"php": "^7.4"`
- `"laravel/framework": "^7.12"`

## Composer

This package can be installed using composer:

```
composer require larawhale/cms
```

## Database

After installation you should run the migrations:

```
php artisan migrate
```

## Publish

Last but not least you should publish the resources by using the `cms` tag:

```
php artisan vendor:publish --tag=cms
```

This package also provides separate publishing tags to prevent your application from being cluttered with files you do not need.

  - `cms.assets` **(required)**<br>
    All public asset files required for the user interface, this includes fonts, css and javascript.
  - `cms.config`<br>
    The configuration file to add custom fields, change the user provider and more.
  - `cms.entries`<br>
    One or more pre made entry configurations.
  - `cms.views`<br>
    All the views that are rendered as the user interface.
  - `cms.lang`<br>
    The translations used in the user interface.

# Creating a user

A user needs to be present in the database in order to gain access to the user interface. A user can be created by running a command:

```
php artisan cms:create-user
```

This command will prompt for a few answers before the user will be created.

The user may now login at `/cms/login` after it has been created.

# Entry configuration

Entries are simply configured using php files located in the default `resources/entries` folder. An example entry configuration might look like:

```php
return [
    'type' => 'post',
    'name' => 'Post',
    'view' => 'entries.post',
    'fields' => [
        [
            'key' => 'route',
            'type' => 'route',
            'config' => [
                'rules' => 'required',
                'label' => 'Url',
            ],
        ],
        [
            'key' => 'title',
            'type' => 'text',
            'config' => [
                'rules' => 'required|string|max:191',
                'label' => 'Title',
            ],
        ],
        [
            'key' => 'body',
            'type' => 'textarea',
            'config' => [
                'rules' => 'required|string|max:1000',
                'label' => 'Body',
            ],
        ],
    ],
];
```

More information about entry and field configuration can be found in the [entries configuration](#entries-configuration) and [fields configuration](#fields-configuration) section.

The fields will now be rendered in the forms of the user interface and you may access the data in your views.

```
<h1>{{ $entry->title }}</h1>

<p>{{ $entry->body }}</p>
```
