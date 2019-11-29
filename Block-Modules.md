# Block Modules Framework

This plugin is a backbone for building modular blocks with Blade templating support.

This plugin is a work-in-progress.

## Example Plugin structure

The following structure conforms to the default values used by the registration classes.
```
├── block.php                # Registration filters
├── dist                     # Compiled assets
│   ├── scripts
│   │   ├── editor.js        # Compiled editor scripts
│   │   └── public.js        # Compiled public scripts
│   └── styles
│       ├── editor.css       # Compiled editor styles
│       └── public.css       # Compiled public styles
├── package.json
├── phpcs.xml
├── resources
│   ├── assets
│   │   ├── scripts
│   │   │   ├── editor.js    # Block editor scripts
│   │   │   └── public.js    # Public scripts
│   │   └── styles
│   │   │   ├── editor.scss  # Block editor styles
│   │   │   └── public.scss  # Public styles
│   └── views
│       └── block.blade.php  # Block template
├── webpack.mix.js
└── yarn.lock
```

Views
The framework provides block data to the view via the following variables: $attr, $layout, $content and $classname.

Block attributes: $attr
Attributes defined in the block's JS are passed to the view with $attr. Attributes can be single or multi-dimensional.

$attr->heading

const attributes = {
  heading: {
    type: `string`,
    default: `Hello, world.`,
  },
}
$attr->image['url']

const attributes = {
  image: {
    type: `object`,
  },
}
If your block supports alignment, you will find align here as well.

Block InnerContent: $content
Nested markup from <InnerBlocks /> is passed to the view with $content.

Block master layout reference: $layout
This is a reference to the block's master layout file. By default this file is block-modules/resources/views/layouts/block.blade.php.

It can be used with the @extends Blade directive.

The default layout wraps the block view in a div with the standard block classname and alignment classes.

You can also supply your own by specifying a layout key in during block registration:

$registrar->addBlock('tiny-pixel-blocks', [
  'handle' => 'tiny-pixel/block',
  'layout' => 'block-modules/resources/views/layouts/block.blade.php'
]);
Block classname: $classname
This is just a preformulated block classname.

Directives
Most of Laravel Blade's helper directives are available to a block view (@dd, @isset, @if, @foreach, etc.). For a complete list see the documentation for BladeOne.

There are also some additional block-specific directives:

@auth and @endauth
@auth and @endauth function as a control structure, only rendering their contents if a user is logged-in.

@auth
  <h2>Hello, logged in user!</h2>
@endauth
Additionally, a role can be passed as a secondary parameter:

@auth('admin')
  <h2>Hello, administrator!</h2>
@endauth
Example view
The following view presents single and multidimensional attributes along with <InnerBlocks /> content.

/resources/views/block.blade.php

@isset($attr->heading)
  <h2>
    {!! $attr->heading !!}
  </h2>
@endif

@isset($attr->image)
  <img src="{!! \get_attachment_url($attr->image['id']) !!}" alt="{!! $attr->image['alt'] !!}" />
@endif

@isset($content)
  <div class="innerBlocks">
    {!! $content !!}
  </div>
@endif
Global configuration filters
These filters effect all registered blocks.

Modify where cached views are stored:
Default: wp_upload_dir()['basedir'] . '/uploads/block/cache'

add_filter('blockmodules_cache', function ($cachePath) {
  return '/srv/www/mysite.com/current/app/custom/view/cache/';
});
For example, when storing uploads on Amazon S3 or Digital Ocean Spaces, the default cache path is actually an s3:// url, which causes problems. In order to store views on the local filesystem, you could apply a filter which doesn't reference wp_upload_dir():

add_filter('blockmodules_cache', function ($cacheDir) {
    return realpath(__DIR__ .'/../../uploads/blocks/cache/');
});
Change the block-modules base directory.
Default: WP_PLUGIN_DIR

add_filter('blockmodules_base', function ($basePath) {
  return '/views/relative/from/this/dir';
});
Disable @user and @guest directives
Default: false

add_filter('blockmodules_disable_user', function () {
  return true;
});
Enable debug mode
Default false

add_filter('blockmodules_debug', function () {
  return true;
})
Notes
Blade implementation
For Blade functionality, BlockModules utilizes EFTEC\BladeOne, a minimalist Blade implementation with zero dependencies.

Author notes
© 2019 Tiny Pixel Collective

Licensed MIT.
