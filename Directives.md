
Structural directives modify interactions with the DOM layout.

|Directive            |Type      |Behavior                                                       |
|---------------------|----------|---------------------------------------------------------------|
|```slUseExisting```  |Structural|Create the element or, if it exists, use the existing element. |
|```slNoChanges```    |Structural|Only perform change detection on element's children.           |
|```slTrustChildren```|Structural|Render HTML string children.                                   |

Example directive usage:

```javascript
view() {
    return markup('div', {
        attrs: {
            id: 'divSheetContent'
        },
        children: [
            new SelectedPartHeaderComponent().view(),
            markup('div', {
                attrs: {
                    id: 'chartDiv',
                    slUseExisting: 'true',
                    style: 'width: 90vw;'
                }
            })
        ]
    })
}
```
