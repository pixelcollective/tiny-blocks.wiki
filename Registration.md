# Registration

Registration is done using the blockmodules filter. Everything can be done within a single filter callback. Multiple plugins can extend the same instance of the Block Modules framework. The Block Modules classes have several actions hooked on init, so registration needs to take place before it fires.

```
/**
 * Plugin Name: Tiny Pixel Blocks
 * Description: WordPress block editor components
 */
add_filter('blockmodules', function ($registrar) {
    $registrar->addPlugin('tiny-pixel-blocks', [
        'dir'  => 'tiny-pixel-blocks',
    ]);

    $registrar->addBlock('tiny-pixel-blocks', [
      'handle'    => 'tiny-pixel/block',
      'dir'       => 'block',            // Path to block (relative to plugin root)
      'filepaths' => [
        'views' => 'resources/views',  // Path to block views (relative to block root)
        'dist'  => 'dist',             // Path to block dist (relative to block root)
      ],
      'editor'  => [
        'js'  => 'scripts/editor',     // Path to editor scripts (relative to dist)
        'css' => 'styles/editor',      // Path to editor styles (relative to dist)
      ],
      'public'  => [
        'js'  => 'scripts/public',     // Path to public scripts (relative to dist)
        'css' => 'styles/public',      // Path to public styles (relative to dist)
      ],
      'view'   => 'block.blade.php',       // Filename of the main view file
      'layout' => 'block-modules/resources/views/layouts/block.blade.php'
  ]);
});
```