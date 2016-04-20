```
// Setup your new EntryModel
$entry = new EntryModel();
$entry->getContent()->title = 'My Title';
$entry->sectionId = 1;
$entry->authorId = 1;

// Create your Super Table blocks. Make sure to change the `fields` array to reflect
// the handles of your fields in your Super Table field.
$superTableData = array();

// Get our Super Table field
$field = craft()->fields->getFieldByHandle('socialMedia');
$blockTypes = craft()->superTable->getBlockTypesByFieldId($field->id);
$blockType = $blockTypes[0]; // There will only ever be one SuperTable_BlockType

$superTableData['new1'] = array(
    'type' => $blockType->id,
    'enabled' => true,
    'fields' => array(
        'fieldOne' => 'Some string or data',
        'fieldTwo' => '12'
    )
);

// You can repeat this part for each block you want to add, just increment the newN number.
$superTableData['new2'] = array(
    'type' => $blockType->id,
    'enabled' => true,
    'fields' => array(
        'fieldOne' => 'Some more text',
        'fieldTwo' => '16'
    )
);

// Set the blocks for the Super Table field - ensure you change the handle to reflect your Super Table field handle
$entry->setContentFromPost(array('superTableField' => $superTableData));

// When you're done, save the entry
craft()->entries->saveEntry($entry);
```