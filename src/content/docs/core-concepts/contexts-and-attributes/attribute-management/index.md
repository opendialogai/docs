---
title: Attribute Management
description: Use OpenDialog Attribute Management to create new attributes throughout your conversation, and easily access existing attributes.
---

This section outlines how to personalise your conversation through the use of existing attributes, and how to create new attributes throughout the conversation engine.

## The basics

Attribute Management lets you see **all** the attributes available to your conversation, reserved and dynamic, wherever you can use one: in messages, conditions, intents, actions and webhooks.

It allows you to:

* Pick any existing attribute from suggestions as you type
* Create a new dynamic attribute when you need one, without leaving the page
* Set your attribute's name, type, example value and description
* Describe the structure of a composite or collection attribute with a [shape](/core-concepts/contexts-and-attributes/attribute-reference-editor#attribute-shapes)
* See the type and description of any attribute you've used

Every field that takes an attribute uses the same editor. [The Attribute Reference Editor](/core-concepts/contexts-and-attributes/attribute-reference-editor) describes it in full: its suggestions, the problems it checks for, and attribute shapes.

## Vocabulary

A <mark style="color:purple;">**reserved attribute**</mark> is an attribute that is global to the OpenDialog system. These attributes are used across all scenarios and cannot be modified or deleted. Reserved attributes appear in the suggestions alongside your own.

A <mark style="color:purple;">**dynamic attribute**</mark> is an attribute that is specific to your workspace. You create these, either from the **Dynamic attributes** page or as you type. Once created, they are ready to use throughout your scenarios.

## Where to find

### Message editor

To use attributes in a message:

* Go to your workspace overview (Scenarios)
* Select the scenario you would like to update
* Select the message section under 'Design' in the left-hand menu
* Select the message you would like to edit
* Click within the 'Text' block for your chosen message
* Type an opening curly brace `{` to see the contexts and attributes you can use

![](~/assets/attribute-reference-editor-suggestions.png)

*Typing `{user.` lists the attributes in the user context.*

The same works in button labels, link URLs, image fields and form fields.

### Conditions

To use an attribute in a condition:

* Go to your workspace overview (Scenarios)
* Select the scenario you would like to update
* Open the conversation designer, or a message's **Conditions** tab
* Add a new condition
* Start typing the attribute in the **Attribute** field

The attribute in a condition is a single reference, so it takes no curly braces. The **Value** field can include references in curly braces. See [Conditions and operators](/core-concepts/contexts-and-attributes/conditions-and-operators).

![](~/assets/condition-reference.png)

*A condition that compares `user.email` with another attribute.*

### Intents

To set an attribute's value from an intent:

* Go to your workspace overview (Scenarios)
* Select the scenario you would like to update
* Select the intent you would like to add an attribute to
* Click 'Add conditions, actions and attributes' at the bottom of the sidebar
* Select 'Add new attribute'
* Pick the attribute, then type its value in the 'Set attribute value' field. The value can include references in curly braces.

### Actions and webhooks

Fields that OpenDialog fills in when an action or webhook runs, such as a webhook's URL, headers and body, or a send-to-email action's subject and message, take references in curly braces too.

## Creating a new dynamic attribute

If the attribute you want doesn't exist yet, you can create it as you type:

* Type its name. The suggestions offer **Create attribute '…'**.
* Or, once you move on, choose **Create New Attribute** under the warning that the attribute isn't registered, or in the reference's hover card.

![](~/assets/attribute-reference-editor-problems.png)

*An attribute that isn't registered gets a warning with a link to create it.*

Either way, the attribute creation window opens with the name filled in. From here, you can input:

* Attribute name
* Attribute type
* Example value
* Description

For a composite or collection attribute you can also add a shape, by pasting a JSON Schema or by building one from example JSON. See [Attribute shapes](/core-concepts/contexts-and-attributes/attribute-reference-editor#attribute-shapes).

Click **Save attribute**. The attribute is added to your workspace and is suggested from then on.

:::note
You need permission to manage resources in the workspace to create attributes. Without it, the create options aren't shown.
:::

## Adding an existing attribute

Start typing the name of the attribute. The suggestions list every matching attribute with its type and description, and the list narrows as you type. Use the arrow keys and Enter, or click, to choose one.

Hover over a reference you've added to see its type, its description and, for a composite or collection, the keys it has.

![](~/assets/attribute-reference-editor-hover-card.png)

*The hover card for `user.email`.*

## Frequently asked questions

#### I can't find the attribute I want in the suggestions, what should I do?

First check your spelling. If it still isn't suggested, the attribute probably doesn't exist yet. Choose **Create attribute '…'** in the suggestions to create it.

#### How do I delete or edit an attribute?

To delete or change a dynamic attribute that you've created, simply add "<mark style="color:purple;">**/admin/dynamic-attributes**</mark>" to the end of your URL whilst in your OpenDialog workspace. This will take you to your attribute management dashboard where you can customise your list of attributes, including their shapes.
