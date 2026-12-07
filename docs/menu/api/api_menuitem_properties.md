---
sidebar_label: Menu MenuItem properties
title: JavaScript Menu - MenuItem Properties 
description: You can explore the MenuItem properties of Menu in the documentation of the DHTMLX JavaScript UI library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Suite.
---

# Menu MenuItem properties

### Usage

~~~js
const data = [
    {
        type?: "menuItem",
        id?: string | number,
        parent?: string,
        value?: string,
        items?: IMenuElement[],
    
        count?: number,
        countColor?: "danger" | "secondary" | "primary" | "success", // "danger" by default
        hotkey?: string,
        html?: string,
        icon?: string,
        
        css?: string | string[],
        disabled?: boolean, // false by default
        hidden?: boolean, // false by default
    }
]
~~~

### Description

<table>
    <tbody>
        <tr>
            <td><b>type</b></td>
            <td>(optional) the type of a control, set it to "menuItem"</td>
        </tr>
        <tr>
            <td><b>id</b></td>
            <td>(optional) the id of a control, auto-generated if not set</td>
        </tr>
        <tr>
            <td><b>parent</b></td>
            <td>(optional) the parent of the item</td>
        </tr>
        <tr>
            <td><b>value</b></td>
            <td>(optional) a value for the menu item. You need to set either the <b>value</b> or <b>html</b> property to the item</td>
        </tr>
        <tr>
            <td><b>items</b></td>
            <td>(optional) an array of children controls (note that all the children should have the type <i>menuItem</i>)</td>
        </tr>
        <tr>
            <td><b>count</b></td>
            <td>(optional) a badge with a number</td>
        </tr>
        <tr>
            <td><b>countColor</b></td>
            <td>(optional) the color of a badge with number: <i>"danger"</i> | <i>"secondary"</i> | <i>"primary"</i> | <i>"success"</i>; <i>"danger"</i> by default </td>
        </tr>
        <tr>
            <td><b>hotkey</b></td>
            <td>(optional) the name of a keyboard shortcut for a menu item. The keys are joined with the "+" sign, for example, "Ctrl+N". A special character is written as it is typed, for example, "Ctrl++" or "Ctrl+-", without the "Shift" modifier</td>
        </tr>
        <tr>
            <td><b>html</b></td>
            <td>(optional) a string with HTML that should be inserted into the menu item</td>
        </tr>
        <tr>
            <td><b>icon</b></td>
            <td>(optional) the name of an <a href="../../customization/">icon</a> from the used icon font</td>
        </tr>
        <tr>
            <td><b>css</b></td>
            <td>(optional) adds style classes</td>
        </tr>
        <tr>
            <td><b>disabled</b></td>
            <td>(optional) defines whether an item is disabled, <i>false</i> by default</td>
        </tr>
        <tr>
            <td><b>hidden</b></td>
            <td>(optional) defines whether a control is hidden, <i>false</i> by default</td>
        </tr>
    </tbody>
</table>

### Example

<iframe src="https://snippet.dhtmlx.com/qkxeer2h?mode=js" frameborder="0" class="snippet_iframe" width="100%" height="600"></iframe>

**Related article:** [MenuItem](menu/configuring_menu_items.md#menuitem)