For every layer, Illustrator will create a new \<g\> tag where the **ID = the layer name**:

- spaces will be converted to underscores
- dashes remain unchanged
- other characters are converted to HTML entities

So, a layer named **id menu-float** will produce **\<g id=”id_menu-float”\>**

This ID can then be used for animation or CSS.

If there is an Illustrator layer beginning with “id “, (like “id menu-float”, Pwika will give the overall SVG the specified ID. This can then be used to manipulate the SVG with javascript or CSS.
