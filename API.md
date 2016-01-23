# API

- [Bram.element](#bramelementoptions)
- [Bram.listen](#bramlisten)
- [Bram.send](#bramsend)

- [Bram.Binding](#brambinding)

## Bram.element(options)

```js
Bram.element({
  tag: 'my-element',
  template: '#template-id',

  created: function(){

  }
});
```

### options

Type: `object`

An object with the options used to create your element. The following options are possible:

- [tag](#tag)
- [template](#template)
- [useShadow](#useshadow)
- [props](#props)
- [created](#created)
- [attached](#attached)
- [detached](#detached)

#### tag

Type: `string`

The tag name for your element.

#### template

Type: `string` or `HTMLTemplateElement`

The element that will be used as the template. Prior to the [created](#created) callback being called, the template will be cloned and appended to the element's shadowRoot (If [useShadow](#useshadow) is `false` it will be appended as a child of the element).