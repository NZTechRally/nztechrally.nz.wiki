# Adding and using an icon

[Technique by Christopher Kirk-Nielsen](https://chriskirknielsen.com/blog/manage-your-svg-files-with-eleventys-render-plugin/#updated-method)

1. Add `.svg` file to `src/_includes/svg/`

2. Add `.njk` extension to the file

3. Open the new svg file and make these edits:

   - Set any colour to `currentColor`, and uncoloured background to `transparent`
   - Ensure `<svg>` tag has these attribute settingd `class="icon {{ class }}" aria-hidden="{{ false if title else true }}"`
   - Add `{% if title %}<title>{{ title }}</title>{% endif %}` as first child of `<svg>`

4. To use in template files, include icons you've just added like this:

   ```njk
   {% svg "icon-file-name" %}
   ```

   To add custom clas name or Icon title...

   ```njk
   {% svg "icon-file-name", { class: "icon-class", title: "Icon name" } %}
   ```

   For a regular SVG file, with the isNjk property set to false

   ```njk
   {% svg "grid", { isNjk: false } %}
   ```