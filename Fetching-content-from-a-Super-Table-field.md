The below is by no means a full solution, but will certainly assist in querying content from a Super Table field.

```
$criteria = craft()->elements->getCriteria('SuperTable_Block');
$criteria->ownerId = '149081'; // Element ID - commonly an entry
$criteria->fieldId = '563'; // Super Table field ID
$blocks = $criteria->find();

foreach ($blocks as $block) {
    $values = array();

    foreach ($block->getFieldLayout()->getFields() as $fieldLayoutField) {
        $field = $fieldLayoutField->getField();

        $value = $block->getFieldValue($field->handle);

        $values[$field->handle] = $value;
    }
    
    // This will be an array indexed by each row's field handle
    var_dump($values);
}
```

Or the equivalent in Twig

```
{% set blocks = craft.superTable.blocks({ ownerId: '149081', fieldId: '563' }) %}

{% for block in blocks %}
    {% for fieldLayoutField in block.getFieldLayout().getFields() %}
        {% set field = fieldLayoutField.getField() %}
    {% endfor %}
{% endfor %}
```