# `vdldoc` Namespace Elements

Vdldoc has recently added some new features so that you can add more
information to your documentation. Each of these new features require
the use of the `vdldoc` namespace in your `taglib.xml` file or your
composite component `.xhtml` file. To utilize the new `vdldoc`
namespace, simply add `xmlns:vdldoc="http://vdldoc.omnifaces.org"` to the
`facelet-taglib` element in your `taglib.xml` file, or if you are using
the namespace in a composite component, add it to the `ui:component`
element in your `.xhtml` file.

---
**Note:** Vdldoc 1.2 uses the namespace `http://vdldoc.org/vdldoc`.
Version 2.0+ uses the namespace `http://vdldoc.omnifaces.org`.

---
**Note:** If you want to specify the `.xml` schema to your file for
validation purposes, you can specify it in the `xsi:schemaLocation`
attribute. For a `taglib.xml`, specify the following schema in the
`xsi:schemaLocation` attribute:

```
http://vdldoc.omnifaces.org https://raw.githubusercontent.com/omnifaces/vdldoc/master/src/main/resources/org/omnifaces/vdldoc/resources/vdldoc.taglib.xml.xsd
```

If want to specify the schema in you composite component `.xhtml` file,
point to the `.xsd` for composite components instead as shown below:

```
http://vdldoc.omnifaces.org https://raw.githubusercontent.com/omnifaces/vdldoc/master/src/main/resources/org/omnifaces/vdldoc/resources/vdldoc-cc.xhtml.xsd
```
---

## Deprecated (v2.1+)

The `vdldoc:deprecated` element can be used to let developers know that
the tag has been deprecated. When this element is used on a tag, its
name and attribute name(s) will be ~~strikethrough~~ formatted. If
specified, a deprecation message for the tag will preceed the tag
description.

### Example `taglib.xml` usage:

```xml
<tag>
    ...
    <description>This is a:oldTag.</description>
    <tag-name>oldTag</tag-name>
    ...
    <tag-extension>
        ...
        <vdldoc:deprecated>Please use a:newTag instead.</vdldoc:deprecated>
        ...
    </tag-extension>
    ...
</tag>
```

### Example composite component usage:

```xml
<cc:interface shortDescription="This is a:oldTag.">
    ...
    <cc:extension>
        ...
        <vdldoc:deprecated value="Please use a:newTag instead." />
        ...
    </cc:extension>
    ...
</cc:interface>
```

### Sample Tag Page Output:

---
...

**Tag ~~column~~**

**Description:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Deprecated.** Please use a:newTag instead. This is a:oldTag.

...

---


## Deprecation (v1.2-2.1)

**Note:** the `vdldoc:deprecation` element has been deprecated as of version
2.1. Please use `vdldoc:deprecated` instead.

---
The `vdldoc:deprecation` element can be used to let developers know that
the tag has been deprecated. When this element is used on a tag, its
name and attribute name(s) will be ~~strikethrough~~ formatted. If
specified, a deprecation message for the tag will preceed the tag
description.

### Example `taglib.xml` usage:

```xml
<tag>
    ...
    <description>This is a:oldTag.</description>
    <tag-name>oldTag</tag-name>
    ...
    <tag-extension>
        ...
        <vdldoc:deprecation>
            <vdldoc:deprecated>true</vdldoc:deprecated>
            <vdldoc:description>Please use a:newTag instead.</vdldoc:description>
        </vdldoc:deprecation>
        ...
    </tag-extension>
    ...
</tag>
```

### Example composite component usage:

```xml
<cc:interface shortDescription="This is a:oldTag.">
    ...
    <cc:extension>
        ...
        <vdldoc:deprecated value="true" shortDescription="Please use a:newTag instead." />
        ...
    </cc:extension>
    ...
</cc:interface>
```

### Sample Tag Page Output:

---
...

**Tag ~~column~~**

**Description:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Deprecated.** Please use a:newTag instead. This is a:oldTag.

...

---


## Example URL (v1.2+)

The `vdldoc:example-url` element can be used to create a link which will
direct developers to example usage of the tag.

### Example `taglib.xml` usage:

```xml
<tag>
    ...
    <description>This is a:newTag.</description>
    <tag-name>newTag</tag-name>
    ...
    <tag-extension>
        ...
        <vdldoc:example-url>http://www.exampleshowcase.org/a/newTag</vdldoc:example-url>
        ...
    </tag-extension>
    ...
</tag>
```

### Example composite component usage:

```xml
<cc:interface shortDescription="This is a:newTag.">
    ...
    <cc:extension>
        ...
        <vdldoc:example-url value="http://www.exampleshowcase.org/a/newTag" />
        ...
    </cc:extension>
    ...
</cc:interface>
```

### Sample Tag Page Output:

---
...

**Tag newTag**

...

Example usage of this component can be found at:


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[http://www.examplejsfshowcase.org/a/newTag](http://www.exampleshowcase.org/a/newTag)

...

---

## Since (v1.2+)

The `vdldoc:since` element can be used to display version information to
developers.

### Example `taglib.xml` usage:

```xml
<tag>
    ...
    <description>This is a:newTag.</description>
    <tag-name>newTag</tag-name>
    ...
    <tag-extension>
        ...
        <vdldoc:since>2.2.6</vdldoc:since>
        ...
    </tag-extension>
    ...
</tag>
```

### Example composite component usage:

```xml
<cc:interface shortDescription="This is a:newTag.">
    ...
    <cc:extension>
        ...
        <vdldoc:since value="2.2.6" />
        ...
    </cc:extension>
    ...
</cc:interface>
```

### Sample Tag Page Output:

---
...

**Tag newTag**

...

Since:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2.6

...

---
