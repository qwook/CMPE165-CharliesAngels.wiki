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