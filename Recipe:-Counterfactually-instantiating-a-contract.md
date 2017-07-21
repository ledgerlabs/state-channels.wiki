*Warning: still under construction*

How to sign off-chain consents that will allow any participant to create the desired contract if they need to.

#### You will need:

The address for the [Unanimous Consent](https://github.com/ledgerlabs/toy-state-channels/blob/master/contracts/UnanimousConsent.sol) contract of the open state channel, a factory for the type of contract you want to counterfactually instantiate, and a unique counterfactual id to refer to the contract by.

#### Steps:

1. Compose the action which the Unanimous Consent contract will use to instantiate the object. *needs more detail*
2. Hash this action.
3. Sign this hash or a list of hashes containing this hash.
4. Send it to the other channel participants for countersigning.
5. Once every participant has a complete set of signatures, the contract is counterfactually instantiated.  To call the contract counterfactually, use the unique id as the counterfactual address to look it up in the bulletin board where it is counterfactually registered.