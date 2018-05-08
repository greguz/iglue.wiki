### text

```html
<h1 i-text="data.label"></h1>
```

```html
<h1>{ data.label }</h1>
```
### html

```html
<h1 i-html="data.label"></h1>
```

### if

```html
<label i-if="item.rendered">Hello world</label>
```

### each

```html
<th i-each:column="data.columns">{ $index }: { column.label }</th>
```
