## Super Table field



```
{% for row in entry.superTablePlainText %}
    {{ row.plainText }}
{% endfor %}
```

## Static Super Table field


```
{{ entry.superTableRichText.richText }}
```

## Matrix in Super Table field



```
{% for row in entry.superTableMatrix %}
    {% for block in row.matrix %}
        {% if block.type == 'block1' %}
            {{ block.plainText }}
        {% endif %}
    {% endfor %}
{% endfor %}
```