# IDOR (Insecure Direct Object Reference)

## The concept

IDOR (Insecure Direct Object Reference) is a vulnerability that happens when the system doesn't verify if the data belongs to the logged-in user. To exploit it, you need to manually change the ID in the URL to see other users' data. If I am logged in to my account and I try to look at another user's note, I shouldn't be able to do it, but when the system doesn't verify if that note belongs to me, I can simply access it.

Authentication means that the system verifies who I am. Authorization means that the system verifies if I am the owner of the data I want to access. In IDOR, authentication works, but authorization fails. It is a common security mistake that can cost users their privacy.

## How it works

When I am logged in to a specific account, such as Alice's, and I want to see note 2, I add the number 2 to the URL, making it /notes/2. The server takes the ID from the URL and looks up the note by that number. The database searches for it with `SELECT * FROM notes WHERE id = ?`. The problem is that nothing checks whether the note belongs to the user who is trying to read it.

The correct query is `SELECT * FROM notes WHERE id = ? AND user_id = ?`, where the first value comes from the URL and the second comes from the login. Both conditions are necessary. Without `id = ?`, the query would return all the notes of the logged-in user instead of the requested one. Without `user_id = ?`, the authorization wouldn't happen.

## The diagnostic path

Before attacking other users' notes, I verified that I could change the note I was reading by changing the ID in the URL, using my own notes. To confirm that the code didn't check authorization, I opened the lab's code and used Ctrl+F to search for VULNERABILITY. Then I compared the vulnerable route with a safe one. The safe route checks both the note ID and the owner (`user_id = ?`), but the vulnerable one only searches by the note ID, assuming that users will only access their own notes. Inside the lab, I changed the ID to a note that didn't belong to the account I was logged in to, and I could still access and read it, proving that there was no authorization check.

## Real-world relevance

IDOR is really relevant in the real world, because it would expose real information from real users, unlike in a simulated lab. In my example, notes would be leaked, but in real life it could be passwords, confidential information from big companies, or any other data that attackers would love to have in order to access systems. In my example, the sequential note IDs made the attack even easier, because I just had to add one to the ID in the URL each time, so I could read several notes in a short time. A script could change the ID much faster than I could manually. A company could notice this in its logs by checking who requested specific data recently, because a user who looked at information that wasn't theirs would appear there.

## Key commands

- `Ctrl+F` → `VULNERABILITY`: I used it to find the parts of the code that had vulnerabilities. It worked because this was a lab. In the real world, nobody labels the vulnerabilities in their code.
- `/notes/2`: I used it to change the ID and read a different note.
- `SELECT * FROM notes WHERE id = ? AND user_id = ?`: this query checks authorization, so it is the correct one to use in real code.
