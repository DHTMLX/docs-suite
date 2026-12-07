---
sidebar_label: setValue()
title: JavaScript Grid - setValue Method 
description: You can explore the setValue method of the header filter of Grid in the documentation of the DHTMLX JavaScript UI library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Suite.
---

# setValue()

@short: Sets the filter value

@signature: {'setValue(value: string | number | boolean | (string | number | boolean)[] | Date | Date[]): void;'}

@descr:
#### Usage

- for inputFilter, selectFilter

~~~jsx
setValue(value: string): void; 
~~~

- for comboFilter

~~~jsx
setValue(value: string | number | boolean | (string | number | boolean)[]): void;
~~~

- for dateFilter

~~~jsx
setValue(value: Date | Date[]): void; 
~~~

@params:
- `value: string | number | boolean | (string | number | boolean)[] | Date | Date[]` - the value to be set for the filter

@example:
grid.getHeaderFilter("country").setValue("Brazil");

@descr:
:::info
The [`dateFilter`](grid/configuration.md#headerfooter-filters) type of filter supports only the *Date object* values.
:::

Note that in case of the enabled `multiselection` or `range` modes, the method awaits the value to be passed as an array.

#### Values of `comboFilter`

In a column with number or boolean values, the value of `comboFilter` can be passed either as is or as a string, for example, `5` or `"5"`, `true` or `"true"`.

When `multiselection` is enabled for `comboFilter`, the method selects all the values of the passed array. The values that are missing from the options of the filter are skipped. Passing `null` or an empty array clears the filter:

~~~jsx
const statusFilter = grid.getHeaderFilter("status");

statusFilter.setValue(["Active", "Pending"]); // selects both options
statusFilter.setValue([]); // clears the filter
~~~

**Related article**: [Header/footer filters](grid/configuration.md#headerfooter-filters)

@changelog:

- The `value` parameter of `comboFilter` can be set as a number, a boolean or an array of such values since v9.4.4
- The `value` parameter can be set as a *Date* object or as an array of *Date[]* objects since v9.3
- Added in v8.0