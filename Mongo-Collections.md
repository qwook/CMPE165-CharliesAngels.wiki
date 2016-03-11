# Meteor.Users

```
{
	username: "",
	emails: [
			{ address: "example@example.com", verified: true }
		,
 		...
	],
	createdAt: <Date ()>
	profile: {
		name: "John Smith"
	},
	services: {
		...
	}
}
```

# Notifications
```
{
	ownerId: <ObjectId>
	title: "This is a title",
	description: "This is a notification description",
	url: "/gig/1239124"
}
```

# Applications
```
{
	ownerId: Meteor.UserId(),
	description: "I have played many gigs before. Please pick me.",
    dateApplied: 3/11/2016,
	url: "/gig/1239124"
}
```

# Contracts
Contracts are created after applications are agreed upon and completed.
```
{
	employerOwnerId: <ObjectId>
	employeeOwnerId: <ObjectId>,
	title: "This is a title",
	paymentSun: 20000
}
```