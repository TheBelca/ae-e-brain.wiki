
# Layer
## Layer Index
`(index)`

### Usage example
`layerNum = (index-1);`

## Layer Name
`(name)`

### Usage example
`layerName = layer(name);`

`layerNum = layerName.slice(0, 5);`

## Text
`myText = comp("Title bar copy 8").layer("Header").text.sourceText;`

## Text with no Source Text
`myText == ""`

# Math
## Math Round
`Math.round()`

Round the number to the closest full number. Example: 0.2 will be 0, 1.8 will be 2.
### Useful cases
Effect Control Slider

### Usage example
`Math.round(mySlider);`

