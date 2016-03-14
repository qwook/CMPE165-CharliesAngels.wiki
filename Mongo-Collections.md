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

# Services
Services are created by employers when they are looking to hire a musician. We refer to this collection when we search for job listens
```
{
	title: "Guitarist wanted for private party",
	description: "Having get-together with friends, need musician for entertainment",
	pay: 10000,
	keywords: "guitarist party awesome talent wanted"
}
```

# Applications
Applications are created by musicians who apply to services. Applications will be sent to the user.
```
{
	ownerId: Meteor.UserId(),
	employerId: Meteor.UserId(), // user id of employer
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
	musicianOwnerId: <ObjectId>,
	title: "This is a title",
	paymentSun: 20000,
	signedByEmployer: true/false,
	signedByMusician: true/false
}
```