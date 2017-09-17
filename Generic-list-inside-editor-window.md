<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Examples]]</sup>

﻿Items from generic lists can be presented using custom item drawers. A custom item drawer
is essentially a delegate which is called to draw each list item. The generic list adaptor
can be subclassed instead if items of varying heights are needed (see [Custom list adaptor](custom-list-adaptor.md)).

>
> **Tip** - Consider using [serialized properties]() instead if undo/redo support is needed.
>

```csharp
using Rotorz.Games.Collections;
using System.Collections.Generic;
using UnityEditor;
using UnityEngine;

public class GenericListWindow : EditorWindow
{
    private List<string> nameList;


    private void OnEnable()
    {
        this.nameList = new List<string>();
    }

    private void OnGUI()
    {
        ReorderableListGUI.ListField(this.nameList, DrawListItem);
    }


    private string DrawListItem(Rect position, string value)
    {
        // Text fields do not like null values!
        if (value == null) {
            value = "";
        }
        return EditorGUI.TextField(position, value);
    }
}
```


<br/>[[&lt; Previous Page|Serialized property inside custom inspector]] | [[Next Page &gt;|Serialized property inside editor window]]


<sub>Source: [topics/Generic-list-inside-editor-window.md](https://github.com/rotorz/unity3d-reorderable-list/blob/master/docs/topics/Generic-list-inside-editor-window.md)</sub>
