[Google Doc Link](https://docs.google.com/spreadsheets/d/1TrDT_WWU2Yp6mAj2T1E8CvFK-x8jR5JtsQ-QKWNU4g4/edit?usp=sharing)

***

`Use Case Name`  	DisplayReviews  
`Participating Actors` 	Borrowers and Lenders  
`Goal`	To display a list of reviews that the borrower or lender has received on the app  
`Trigger`	The user navigates to the review section of another users profile  
`Precondition`	The user is on the user profile page to access the review section  
`Postcondition`	A list of any reviews of the user is displayed  
	
***

`Use Case Name`	StoreReviews  
`Participating Actors`	Borrowers and Lenders  
`Goal`	To store a list of reviews that the borrower or lender has received on the app  
`Trigger`	An new review is added when a borrower returns a book, or a loaner receives one back, and they use the opportunity to review their counterpart  
`Precondition`	A book has been returned  
`Postcondition`	If the user has chosen to review the other user, then that review is added to their list of reviews
	
***

`Use Case Name`	DisplayReview  
`Participating Actors`	Borrowers and Lenders  
`Goal`	To display the details of a single review that the borrower or lender has received on the app  
`Trigger`	A review from the list of reviews is clicked on  
`Precondition`	The user is on another users profile page, viewing the list of their reviews  
`Postcondition`	The details of the review that was clicked on is displayed  
	
***

`Use Case Name`	GenerateReview  
`Participating Actors`	Borrowers and Lenders  
`Goal`	To provide an interface for the user to generate a review of another user  
`Trigger`	When a borrower returns a book, or a loaner receives one back, then they each get the opportunity to review their counterpart  
`Precondition`	A book has been returned  
`Postcondition`	A review is added to the list of reviews of the user that was reviewed  