### 1. Simple text replacement (Jinja)
Assuming the following data
```json
{
   "my_string": "Test",
   "my_list": [1, 2, 3, 4, 5],
   "url": "https://my-image.jpg",
   "image-alt": "image-alt"
}
```
Before
```jinja
    <div class="container">
      <p>My string: {{my_string}}</p>
      <p>Value from the list: {{my_list[3]}}</p>
      <p>Loop through the list:</p>
      <ul>
        {% for n in my_list %}
        <li>{{n}}</li>
        {% endfor %}
      </ul>
      <img src="{{ url }}" alt="{{ image-alt }}">
    </div>
```
After
```html
    <div class="container">
      <p>My string: Test</p>
      <p>Value from the list: 4</p>
      <p>Loop through the list:</p>
      <ul>
        <li>1</li>
        <li>2</li>
        <li>3</li>
        <li>4</li>
        <li>5</li>
      </ul>
      <img src="https://my-image.jpg" alt="image-alt">
    </div>
```

### 1. Simple text replacement ()
