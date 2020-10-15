### 1. User Schama
- Username
- Email id *( preferably webmail, for proving one-person one-account)*
- Password
- Array of objects containing
				- the name of the group the user is part of
				- Number of tokens he/she has left in it.*(Encrypted)*

### 2. Group Schama
- Name
- Admin(s)
- Array of members
- Array of poll Schemas

### 3. Poll Schema
- Question
- array of options
- polling data, time duration
- Group the poll is a part of 
- array of votes
- result ( ? ) *(Ambiguity: If we store it in plain someone not part of the group will be able to see the result. If we encrypt it with the admin's master key, the admin might be able to manipulate the result)*

## 3. Main work
*Stuff, which requires a lot more research.*
1. Figure out a zero-knowledge proof for the verifying vote
2. Develop a secure MPC model.

## 4. Ambiguities

1. All voters need to be present to perform MPC.
2. Verifying the integrity of the vote while performing MPC.
3. What's the use of storing encrypted votes in the database.
4. Storing the result of a vote,