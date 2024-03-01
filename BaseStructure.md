The base structure for all builder objects.

## Properties
### .id : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)
The object ID.

### .createdAt : [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | null • *readonly*
The date at which the object was created.

### .createdTimestamp : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | null • *readonly*
The timestamp for when the object was created.

### .updatedAt : [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | null • *readonly*
The date at which the object was last updated.

### .updatedTimestamp : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | null • *readonly*
The timestamp for when the object was last updated.

## Methods
### .fetch(force?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Fetch this object.

| Name  | Type                                                                                                | Optional |
| ----- | --------------------------------------------------------------------------------------------------- | -------- |
| force | [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | Yes      |