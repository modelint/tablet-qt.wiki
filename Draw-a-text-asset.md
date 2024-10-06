Text Assets are placed using the TextElement class as shown:

```
TextElement.add_block(layer=my_tablet.layer['diagram'], asset='transition name', lower_left=Position(500, 500),
                              text=['Floor requested', 'going( dir: Direction )'])
```