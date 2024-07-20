## Overview
The `<p>` tag is the paragraph tag and is the fundamental text tag.

Text without a tag other than `<body>` or `<gnpl>` will not be rendered. For simple text, always use `<p>` unless you want it formatted specifically.
## Example Usage
```
<gnpl>
    <head>

    </head>
    <body>
        This text will not render.
        <p>Welcome to the Goognet!</p>
    </body>
</gnpl>
```

***

**Output:**

Welcome to the Goognet!

***

```
<gnpl>
    <head>

    </head>
    <body>
        <p>At the end of the universe</p>
        <p>There is nothing but the embers of your soul</p>
    </body>
</gnpl>
```

**Output:**

At the end of the universe

There is nothing but the embers of your soul

*Note that the gap in actual browsers rendered smaller. To create a larger gap, use *`<br>`*.*
