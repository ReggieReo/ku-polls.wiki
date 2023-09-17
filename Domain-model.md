## Ku-polls Domain model
<a href="https://ibb.co/fFhVGnw"><img src="https://i.ibb.co/Pj7sz9H/Untitled.png" alt="Domain Model" border="0" /></a>

The image above show how each model relate to each other, this domain model consist of four models which are:
* Question: Representing a poll's question.
* Choice: Representing a choice for a poll's question, which user can choose to cast a vote.
* Vote: Representing a vote casted by user.
* User: Representing the user accounts who can participate in polls.

## Relation 
* `Question` has a one to many relation with `Choice`, One question can have multiple choice.
* `Choice` can only be in one question.
* `Vote` is associated with `Choice`, and `User`, which is which a choice casted by which user.
* `User` can cast one vote for each `Question`