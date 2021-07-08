

## Profile page 

### Skills 

- List of skills exists on profile page
- Signed in user can edit their skills
- Signed in user can add their own hashtag 

### About you section

- User can change name, profile pic, bio and other info 
- User can change and verify email if they didn't use it to sign in
- User can add social media handles 

### Anonymized profile page

- Profile information is hidden in anonymous view
- Big invitation to join is added to profile page 
- Anonymized information on reserves, trades, leverage, is visible

## Staking and reserves 

### On ramp / off ramp 

- User can 'add stake' by moving currency from their wallet to their 'stake'
- User can see their current 'stake' 
- User can withdraw 'stake' to their wallet 
- User without 3rd party wallet software gets warning if stake goes too high 
- User can see current 'accessible' reserves and who they belong to
- User is linked to a page explaining how to load money into their wallet
- User is linked to a page on how to withdraw 
- User is linked to a page about tax implications 

### Risk estimation

- Member can see current leverage, addressable reserves, stake for each user
- Member can see a rudimentary risk estimate for a user 
    + Member can see a summary information based on upcoming promises and get a sense where - they stand

## Trades 

### View trades 

- Member can see a list of trades on their profile page 
- Members can see a list of recent trades anywhere in network on home page
- Anon can see anonymized list of recent trades anywhere in network on home page
- Member can view tiny version of current state of 'check' for each trade

### View trade detail

- Member can see basic information from check in text form
- Member can see note underneath trade detail
- Member can see an attractive version of check representing its current state
- Member can track information on trade balance
    + Can see that check balancee is adjusted by any reciprocities or payments 
    + Can see that check balances are vested / how much vestted 
    + Can see that check balances are adjusted by demurrage

- Profile images and links to profile pages for relevant parties 

### Trade detail sharing 

- When shared over social media, preview image includes rendered image of check
- Rendered image of check updates periodically in a way that updates on social
- When shared over social media, note from user and other info is visible 

### Anonymized view

- Anonymized view of trade resembles social media sharing in terms of data provided 
- Anonymized version of links to profiles involved

### Create trade/create check

- Member can send check to someone off the system 
- Member can find recipient by name or email when sending check
- Member can enter amount of check and see rate card 
- Member can 'back' a check with skill hours or reserves/stake
    + Taken to 'set up skills' if they don't have skills
    + Taken to 'set up stake' if they don't have a wallet or any stake yet 
    + Can't continue without setting up some form of backing 
- Member can click on skills card to pay for something specific 
    + Amount is shown only in that rate card 

### Withdraw from incoming trade 

- Member can withdraw available funds on cheque 
- Member can see if their stake is lower than amount owning 

### Notifications about trades

- Member receives notification as their outgoing cheques vest / demurr
    + Exact timing tbd
- Member receives notification as their incoming cheques vest / demurr
    + Exact timing tbd
- Member receives notification if stake is at risk of going less than amount owing

## Reciprocities and payments 

- Can log in with a user with admin powers
    + All information still published to ssb, just under the account for that user
    + App hard coded to have one admin feed (for now)

- Admin can create a proposed reciprocity 
    + humans need to spot them
    + can add the affected nodes to a list
    + system confirms reciprocity exists then lets it be saved 

- Recipient can mark a check as paid 
    + Enter amount paid 'off line', accepted as truth 

- Recipient can request payment of vested funds even if no reserves 
    + "fifty fucking whacks" protocol
    + Email with delay function - some details tbd

- Email to all affected parties proposing recpiprocity (can be offline email)
- Manually lock in the reciprocity (for non-reserves aspect)
- Cancel reciprocity if note from recipient indicates they dont want to
- Email to all affected parties notifying of outcome of reciprocity

## Sign in / connect 

### Connect wallet

- Tor.us wallet
    + User can connect with gmail/twitter/facebook via tor.us

- Metamask wallet
    + User can connect wallet with metamask

- Email address
    Accept email adddress, send verification email, and redirect to create checkbook - page

- After wallet 'connect'
    + If no identity record exists, send to create checkbook page
    + if identity record exists, login 

### Signed in state

- Indication that the user is signed in, and connected at top right
- Components have access to signed in user state
- Disconnect wallet 
    + Immediately show state disconnected 

- Disconnect signed in
    + If user hasn't verified email address pop up a big warning
    + Ask a second time to confirm

### Create check book 

- Lost member story 
    As a signed-out-member, without wallet, if I attempt to 'create check book' I see - explanation that I have to check email
    As a signed-out-member with wallet if I attempt to 'create check book', I see only 'connect wallet options' and not other info on that page

- Email only sign up 
    + Fill in email address, and profile, and sign in, login button gets sent 

- Sign up with wallet 
    + At any stage user can connect wallet via pop up 
    + Once wallet is connected show ethereum public address   

- Verification of email address 
    + As a user for whom email address hasn't been 'verified' I see a reminder to verify 
    + Email addresses are verified 


## Network graph 

### Network graph API 

- List of users (nodes) appears in graphql end point 
- List of active trades (edges) appears in graphql end point
- List of reciprocities (loops) appears in graphql end point  
- Current status of reserves/stakes appears in graphql end point 
- Rudimentary risk estimate information is avialable in graphql end point 
- Given a userid list of related trades/users is efficient 

### Member home page 

- Member can see a graph of all trades laid out dynamically 
- Every member appears on graph, with their face
    If they haven't got a trade they are placed randomly or (ideally) according to - their hashtags
    + Clicking on the face takes you to their profile page
- Trades appear as edges on the graph 
    + Color indicates current status (vesting etc)
    + Clicking on the trade takes you to the page for that trade
    + Hovering over an edge reveals its value/s
- Reciprocities appear on the graph
    + Color of cycle indicates status (proposed, etc)
- Stake appears on the graph
    + Numbers near to each node, reserves indication 
- Every reciprocity appears on the graph 
- Hashtags appear on graph somehow
    + Maybe as a filter, maybe as floating hashtags
    Perhaps with hidden edges that affect layout (group people/trades w similar - hashtags together)
- List of recent trades appears underneath homepage

### Anonymized network graph 

- Anonymized network graph appears on signed-out home page
    + Nodes identified by the start of their public address @sdf12e34...
    + Faces are anonymized
    + Edges show color etc as before
    + Clicking trade takes you to the anonymized trade view 
    + Can't click on user 

### Network graph for user 

- Direct relationship graph 
    + A smaller graph that appears in top right of profile page
    + Shows only the focus user and their direct trades and maybe one or two steps out 

## Future features 

### Add support for 'Hour for hour' trades 
- User can skip adding a 'rate' for skill and choose 'hour for hour'
- When paying user can choose to pay 'hour for hour' instead of via $ amount

### Information comes and goes based on follow range 

- View the profile page of another (not in follow range)

### Community control 

- As an admin you can create a list of default hash tags

## Cashless Check / Reciprocity improvements 

- Sender can mark a check as paid 
    + Enter amount paid 'off line', marked as pending
- Email to user indicating sender marked as paid
- If no action, sender statement assumed true
- If action, cancel 'offline payment' type reciprpocity
