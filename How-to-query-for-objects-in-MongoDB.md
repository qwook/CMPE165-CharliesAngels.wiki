So pretend you have a MongoDB collection called *Cats* and it contains basically a list of cats. Each cat has a *name*, *color*, and *favorite food*.  

MongoDB would basically store your collection like this:

```
[
	{
		_id: "1",
		name: "Professor Bigby",
		color: "grey",
		favoriteFood: "fish",
		age: 9
	},

	{
		_id: "2",
		name: "Scrumplemunch",
		color: "orange",
		favoriteFood: "fish",
		age: 11
	},

	{
		_id: "3",
		name: "Pookiepoo",
		color: "black",
		favoriteFood: "food pellets",
		age: 15
	}
]
```

# Finding all the cats
You would run this:
`Cats.find({})`

# Finding just the black cats
You would run this:
`Cats.find({color: "black"})`

# Finding cats named Pookiepoo and Scrumplemunch
You would run this:
`Cats.find({name: ["Pookiepoo", "Scrumplemunch"]})`

# Finding cats older than 10
You would run this:
`Cats.find({age: {$gt: 10}})`

Whoa what the heck is {$gt: 10}?? It's just another javascript object though! Are you trying to find an object named `$gt`? Well not really.
  
To translate, it means: `Cats.find( age < 10 )`
  
Most operators in MongoDB start with a dollar sign ($), for ex: $not, $gt, $lt, $gte, $lte. Can you guess what these means?

I'll give you a hint:

| Operator      | Meaning       |
| ------------- |---------------|
| $gt           | >             |
| $lt           | <             |
| $gte          | >=            |
| $lte          | <=            |
| $not          | !=            |
  
MongoDB's syntax is comprised mostly of that same syntax.
  
  