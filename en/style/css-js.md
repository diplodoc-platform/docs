# Connecting CSS and JavaScript

{% note warning %}

Free inclusion of JavaScript files is only allowed in static builds.

{% endnote %}

CSS styles and JavaScript files allow you to adapt the design and add interactivity to the documentation — from fine-tuning individual elements to creating a unique visual style and behavior.

To connect your style or script to the project:

1. In the project root, create a file with the style or script, for example:
    - for css: `_assets/style/custom.css`
    - for js: `_assets/script/custom.js`
2. Add the CSS or JavaScript code to the corresponding file.
3. In the configuration file `.yfm`, add the required block:
    ```yaml
    resources:
      style:
        - _assets/style/custom.css
      script:
        - _assets/script/custom.js
    ```
4. Build the project with the flag `--allow-custom-resources`.

## The `--allow-custom-resources` flag

The `--allow-custom-resources` flag allows the build to load the custom resources listed in the `resources` block of the `.yfm` file into the statically generated pages. Without it, those resources are not attached to the pages and are not copied to the build output, so your custom styles and scripts will not take effect even if they are listed in `.yfm`.

The flag is disabled by default. Enable it in either of these ways:

- Pass it to the build command:

    ```bash
    yfm build -i . -o ./docs-output --allow-custom-resources
    ```

- Or set the equivalent option in the `.yfm` configuration file:

    ```yaml
    allow-custom-resources: true
    ```

The same option is also available as `allowCustomResources` in the settings reference. The flag only affects resources declared in `resources` (and in page metadata); it does not change how built-in styles and scripts are loaded. Only enable it for resources you trust, because custom JavaScript runs in the generated pages.

For an example of using styles, see the [Diplodoc repository](https://github.com/diplodoc-platform/docs).
