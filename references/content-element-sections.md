# Main and additional sections of content elements

`tree_id` is the main section. Additional section links are stored separately
through `HasTrees` on `CmsContentElement` and its shop subclass.

The detailed MCP/REST results return integer IDs as `treeIds` in
`cms_content_element_get` and `element.treeIds` in `shop_product_get`.
An empty array means there are no additional links. Compact lists omit the
relation to avoid loading it for each row.

A mutation that supplies `treeIds` replaces all additional links. To add a
section, read the current IDs and save their union with the new ID. Omitting
`treeIds` leaves the additional links intact. Use `attributes.treeIds` for
content updates and `element.treeIds` for product updates.
