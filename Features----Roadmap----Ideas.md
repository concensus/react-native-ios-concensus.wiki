Some notes I quickly wrote down about certain functionality that will be required to remove any hardcoding/fallbacks we had implemented. And also some notes that further detail the lifecycle of a Poll when the Main/Meh timer are active.

One thing I realized (and this is a philosophical decentralized debate), the Poll creator can dictate the minimum Consensus Percentage (e.g. Votes Required). How would one guard against the Poll creator from lowering this requirement? Something simple could be a minimum of 50%.

* Introduce Redux
    * Store
        * Active Account/Session
        * Active Poll?

* Account/Session
    * Dev
        * Read accounts from web3
        * Create SelectAccountScreen
            * Reads from navigation params the array of accounts to display
        * Upon account selection
            * Set as active account in Redux store
            * Pop navigation stack
        * Create Poll
            * Passes account info as param
        * Vote
            * Passes account info as param
        * Comment
            * Passes account info as param
    * Stage
        * Uport to manage identity
        * Configure auth flow
            * Expo Linking Scheme?
        * Set active account after Uport auth flow
* Poll
    * Dev
        * Create Poll
            * Submit form
            * Take response/instance and encode QR code to be displayed
            * Push navigation to PollScreen
                * Add QR code to PollScreen
        * Main Timer
            * Upon expiry
                * Push to ResultsScreen
        * Meh Timer
            * Pauses main timer when active
            * Resumes main timer when inactive
        * Non-consensus Poll
            * Author
                * Push navigation to EditPollScreen
            * Participants
                * Await updated poll
                * Upon poll updated, push to Poll Screen again.
    