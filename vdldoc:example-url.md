# Example URL (v1.2+)

The `vdldoc:example-url` element can be used to create a link which will
direct developers to example usage of the tag.

## Example `taglib.xml` usage:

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

## Example composite component usage:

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

## Sample Tag Page Output:

...

**Tag newTag**

...

Example usage of this component can be found at:


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[http://www.examplejsfshowcase.org/a/newTag](http://www.exampleshowcase.org/a/newTag)

...