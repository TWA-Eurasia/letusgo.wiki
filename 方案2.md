## 存储结构

```javascript
var Item = new Schema({
  disable: {type: Boolean, default: false}
  name: String,
  unit: String,
  price: Number,
  image: String,
  description: String,
  categories: [{type: Schema.ObjectId, ref: 'Category'}],
  specification: {}
});

var User = new Schema({
  name: String,
  cart:[{item: {type: Schema.ObjectId, ref: 'Item'},
   number: Number,
   isPaid: {type: Boolean, default: false}]
})

var Store = new Schema({
  [item: {type: Schema.ObjectId, ref: 'Item'},
    number: Number
  ]
})
```