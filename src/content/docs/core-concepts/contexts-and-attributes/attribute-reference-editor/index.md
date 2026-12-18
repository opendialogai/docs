---
title: The Attribute Reference Editor
description: Write attribute references with suggestions as you type, and see problems with a reference before your conversation runs.
---

Every field in OpenDialog that takes an attribute uses the same editor. It suggests contexts, attributes, keys and [filters](/core-concepts/contexts-and-attributes/attribute-filters) as you type, and checks each reference so you see a problem in the designer instead of in a live conversation.

## Where you'll find it

The editor is used in:

* message text, including button labels, link URLs, image fields and form fields
* LLM action prompts and semantic classifier prompts
* conditions on intents, conversations, scenes, turns and messages
* an intent's **Set attribute value**
* webhook URLs, headers, request bodies and authentication settings
* action settings, such as the subject and body of a send-to-email action
* every field where you pick an attribute by name, such as an action's output attributes

Fields that hold text, such as a message or a prompt, take references inside curly braces: `{user.first_name}`. Fields that take a single attribute, such as the attribute in a condition, take the reference on its own, without braces. Fields that only need an attribute's name, such as an output attribute, take the name alone.

## Suggestions

Start typing a reference and the editor shows what can come next:

* type `{` in a text field to see the contexts and attributes
* type a context and `.` to see the attributes in that context
* type `[` after a composite or collection attribute to see the keys it has
* type `|` to see the filters, then a space to see a filter's options

![](~/assets/attribute-reference-editor-suggestions.png)

*Typing `{user.` in a message lists the attributes in the user context, with each one's type and description.*

![](~/assets/attribute-reference-editor-filters.png)

*Typing `|` after an attribute lists the filters that take its kind of value.*

Use the arrow keys to move through the list, and press Enter or click to choose. A filter that doesn't take the kind of value at that point is shown greyed out, with the kinds it does take.

Suggestions for keys come from the attribute's [shape](#attribute-shapes). If an attribute has no shape, the editor can't suggest its keys, though you can still type them.

## Checking references

The editor checks each reference shortly after you stop typing. A problem is underlined in the field and described underneath it:

* **Error**: the reference won't work as written. For example, the context doesn't exist (`sesion.name`), the filter doesn't exist, or a filter is missing a parameter it needs. A conversation reading the reference would get a different value from the one you meant, or none at all.
* **Warning**: the reference may work, but OpenDialog can't confirm it. For example, the attribute isn't registered, or a key isn't in the attribute's shape.

![](~/assets/attribute-reference-editor-problems.png)

*Two attributes that aren't registered get a warning, and a filter that doesn't exist gets an error.*

Hover over a reference to see a card with its type, its description, the keys it has and any problems. Click a problem under the field to select the part of the reference it is about.

![](~/assets/attribute-reference-editor-hover-card.png)

*The hover card for `user.email` shows its type and descriptions.*

While you are still typing a reference, the editor holds back problems such as an unknown name until you move on, so it doesn't flag a name you haven't finished.

Saving is never blocked. If you save something that has a reference with an error, a message after the save tells you, so you can go back and fix it.

:::note
What is saved doesn't change. References you wrote before this editor existed load and work as they did.
:::

## Creating an attribute as you type

If you type the name of an attribute that doesn't exist yet, the suggestions offer **Create attribute '…'**. Choose it to open the attribute creation window with the name filled in. You can also choose **Create New Attribute** under the warning for that attribute, or in its hover card.

You need permission to manage resources in the workspace to create attributes. See [Attribute Management](/core-concepts/contexts-and-attributes/attribute-management) for more about creating attributes.

## Attribute shapes

A [composite or collection attribute](/core-concepts/contexts-and-attributes/attributes) can have a **shape**: a description of its structure, meaning the names and types of its parts. A shape never holds values.

The editor uses an attribute's shape to suggest its keys, to tell you when a key doesn't exist, and to know what kind of value a key holds, so it can offer the filters that fit.

You can add a shape when you create a composite or collection attribute, whether from the **Dynamic attributes** page or from the editor, and when you edit one. You can either:

* paste a **JSON Schema** of the structure, or
* paste **example JSON**, and OpenDialog builds the schema from it

Both boxes are code editors with JSON highlighting. Use the expand button to open either one in a larger editor. Below them, the shape is shown as a tree. **Remove shape** takes the shape off the attribute.

The example JSON is sent to OpenDialog only to work out its structure. Its values aren't saved, but its property names are, so check them before you save.

For example, for a `user.profile` attribute with this example JSON:

```json
{
  "plans": [
    { "name": "Gold", "interval": "MONTHLY", "amount": 30 }
  ]
}
```

OpenDialog builds this shape:

![](~/assets/attribute-shape.png)

*A shape built from example JSON, as a JSON Schema and as a tree.*

The editor then suggests `['plans']` after `user.profile`, and then the keys of a plan, so you can write:

```
{ user.profile['plans'] | where interval MONTHLY | count }
```
