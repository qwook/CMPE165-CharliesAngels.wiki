# Meteor.Users
Users encompass both employers and musicians (employee). All users have a unique _id that helps distinguish them from different users.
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
Notifications let the user know that something has happened that may need their attention. 
Example notifications are: Employers being notified of applicants to their listing, musicians being notified
about their application being accepted, etc.
```
{
            //user that the notification is going to
            userId: notificationObj.userId,
            // what kind of notification is going, aka gig, application, friend request, etc
            objectType: notificationObj.objectType,
            //what specific thing you are referencing. aka gig id, user id, etc
            objectTypeId: notificationObj.objectTypeId,
            //notification title
            title: notificationObj.title,
            //description of notification
            description: notificationObj.description,
            //lets you know if the notification was read
            read: false
}
```

# Services
-Services are created by employers when they are looking to hire a musician. We refer to this collection when we search for job listens.
-Contracts are generated from Service objects. The 'live' property of a service object will be set to false once a contract is finalized.
```
{
	title: "Guitarist wanted for private party",
	employer: <Meteor.User objectId>
	description: "Having get-together with friends, need musician for entertainment",
	wage: 10000,
    dateCreated: date.now //takes the current date stamp and uses a package to decode into user-friendly dates later
	keywords: "guitarist party awesome talent wanted",
	live: true/false,
	signedByEmployer: true/false,
	signedByMusician: true/false,
	employerSignedDate: new Date(), // specifies when employer signed
	musicianSignedDate: new Date()  // specifies when musician signed

}
```

# Applications
Applications are created by musicians who apply to services. Applications will be sent to the employer.
```
{
	    //user that is applying for position
            userId: applicationObj.userId,
            //gig id that the application is for
            gigId: applicationObj.gigId,
            //employer id --NOT IN USE YET--
            //file upload --NOT IN USE YET--
            dateCreated: date.now //takes the current date stamp and uses a package to decode into user-friendly dates later
            //new, processing, accepted, or declined
            status: "new"
}
```

# Contract
Contracts are created after a musician signs a contract
```
{
            // Service that the contract is being signed for
            serviceId: contractObj.serviceId
            // Application that the user applied with
            applicationId: contractObj.applicationId
            // Employer that accepted the applicant
            employerId: contractObj.employerId
            // Applicant that was accepted
            musicianId: contractObj.musicianId
            // Date that the contract was signed
            dateSigned: new Date()
}
```
# SoundCloud
```
{
	owner: <Meteor.Users id>
	html: "<iframe>...</iframe>"
}
```
  
# Feedback
```
{
	from: <Meteor.Users id>,
	to: <Meteor.Users id>,
	rating: 1-5,
	description: <String>,
	service: <Service id>
}
```