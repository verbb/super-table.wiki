## Super Table field

![](https://raw.githubusercontent.com/engram-design/SuperTable/master/screenshots/field_supertable.png)

```
{% for row in entry.superTablePlainText %}
    {{ row.plainText }}
{% endfor %}
```

## Static Super Table field

![](https://raw.githubusercontent.com/engram-design/SuperTable/master/screenshots/field_supertable_static.png)

```
{{ entry.superTableRichText.richText }}
```

## Matrix in Super Table field

![](https://raw.githubusercontent.com/engram-design/SuperTable/master/screenshots/field_supertable_matrix.png)

![](https://raw.githubusercontent.com/engram-design/SuperTable/master/screenshots/field_supertable_matrix_settings.png)

```
{% for row in entry.superTableMatrix %}
    {% for block in row.matrix %}
        {% if block.type == 'block1' %}
            {{ block.plainText }}
        {% endif %}
    {% endfor %}
{% endfor %}
```