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
-Services are created by employers when they are looking to hire a musician. We refer to this collection when we search for job listens.
-Contracts are generated from Service objects. The 'live' property of a service object will be set to false once a contract is finalized.
```
{
	title: "Guitarist wanted for private party",
	description: "Having get-together with friends, need musician for entertainment",
	pay: 10000,
	keywords: "guitarist party awesome talent wanted",
	live: true/false,
	signedByEmployer: true/false,
	signedByMusician: true/false,
	employerSignedDate: new Date(), // specifies when employer signed
	musicianSignedDate: new Date()  // specifies when musician signed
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
